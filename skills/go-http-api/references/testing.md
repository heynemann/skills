# Testing

Product tests run on in-memory doubles: fast, parallel, no Docker, no network.
The doubles are real enough to test through: [pgmem](https://github.com/shibukawa/pgmem)
is PostgreSQL 18 compiled to Go, and [miniredis](https://github.com/alicebob/miniredis)
is a Redis server in the test process. The same contract tests then run against
the real servers in containers, so a double that behaves differently is caught.

| Level | What | Runs on | Command |
| --- | --- | --- | --- |
| Service and handler | business rules, partial updates, feature error → typed spec response | the real repository on pgmem | `make test` |
| API | contract (validator), wiring, middleware, auth | full fx graph on pgmem + miniredis, `app.Test` | `make test` |
| Contract (`TestContract…`) | what the code relies on from Postgres and Redis: constraint → error, keyset order, cache invalidation, the limiter's Lua script | first the doubles, then real Postgres + Redis in containers | `make test`, then `make test-integration` |

Every feature gets at least: one test per service rule, one contract test per
translated database error, one API test per operation's happy path plus its most
important error.

- `make test` is the check before every push. It needs neither Docker nor the
  network once modules are downloaded. The first run compiles pgmem (about a
  minute); later runs reuse the build cache.
- `make test-integration` runs only the `TestContract…` tests, with the
  `integration` build tag and the race detector. Don't repeat the whole suite in
  containers: a failure there should point at a difference between a double and
  the real server. When it does, fix the double or its setup; never skip the test.
- `make test-race` runs every test with `-race` after a change to concurrent
  code. It uses the containers too, because pgmem's generated code takes too much
  memory to compile with the race detector.

## No mock expectations

Assert the result: the returned value, the stored row, the response. A mock that
lists expected calls passes when the SQL is wrong and fails when a correct
refactoring changes the calls. To test a failure the database won't produce on
demand, embed the interface and override one method:

```go
type failingUpdate struct{ projects.Repository }

func (failingUpdate) Update(context.Context, *projects.Project) error {
	return errors.New("connection reset")
}
```

Generate a mock only when the call itself is the behaviour, such as "charges the
card once".

## Service and handler tests

`internal/projects/service_test.go`

```go
package projects_test

import (
	"context"
	"testing"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"example.com/acme/taskmanager/internal/platform/pagination"
	"example.com/acme/taskmanager/internal/projects"
)

func seed(t *testing.T, repo projects.Repository, slugs ...string) []projects.Project {
	t.Helper()
	rows := make([]projects.Project, len(slugs))
	for i, slug := range slugs {
		rows[i] = projects.Project{Slug: slug, Name: slug, Team: "design"}
		require.NoError(t, repo.Create(t.Context(), &rows[i]))
	}
	return rows
}

func TestServiceListSetsNextCursorOnlyWhenMoreRowsExist(t *testing.T) {
	t.Parallel()
	repo, tx := newRepo(t)
	svc := projects.NewService(repo, tx)
	rows := seed(t, repo, "a1", "b2", "c3")
	limit := 2

	first, err := svc.List(t.Context(), nil, &limit)
	require.NoError(t, err)
	assert.Len(t, first.Items, 2)
	assert.Equal(t, pagination.Encode(rows[1].ID), first.NextCursor) // newest first

	last, err := svc.List(t.Context(), &first.NextCursor, &limit)
	require.NoError(t, err)
	assert.Len(t, last.Items, 1)
	assert.Empty(t, last.NextCursor)
}

func TestServiceListRejectsForeignCursor(t *testing.T) {
	t.Parallel()
	svc := projects.NewService(newRepo(t))
	bad := "not-a-cursor!"

	_, err := svc.List(t.Context(), &bad, nil)

	assert.ErrorIs(t, err, pagination.ErrInvalidCursor)
}

func TestServiceUpdateChangesOnlyProvidedFields(t *testing.T) {
	t.Parallel()
	repo, tx := newRepo(t)
	svc := projects.NewService(repo, tx)
	id := seed(t, repo, "old")[0].ID
	name := "New"

	_, err := svc.Update(t.Context(), id, projects.UpdateInput{Name: &name})
	require.NoError(t, err)

	stored, err := repo.Get(t.Context(), id)
	require.NoError(t, err)
	assert.Equal(t, "New", stored.Name)
	assert.Equal(t, "old", stored.Slug)
	assert.Equal(t, "design", stored.Team)
}

type failingUpdate struct{ projects.Repository }

func (failingUpdate) Update(context.Context, *projects.Project) error {
	return assert.AnError
}

func TestServiceUpdateReturnsStorageFailure(t *testing.T) {
	t.Parallel()
	repo, tx := newRepo(t)
	svc := projects.NewService(failingUpdate{repo}, tx)
	id := seed(t, repo, "old")[0].ID
	name := "New"

	_, err := svc.Update(t.Context(), id, projects.UpdateInput{Name: &name})

	assert.ErrorIs(t, err, assert.AnError)
}
```

`internal/projects/handler_test.go`

```go
package projects_test

import (
	"testing"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"example.com/acme/taskmanager/gen/go/projectsapi"
	"example.com/acme/taskmanager/internal/projects"
)

func TestHandlerMapsFeatureErrorsToSpecResponses(t *testing.T) {
	t.Parallel()
	repo, tx := newRepo(t)
	h := projects.NewHandler(projects.NewService(repo, tx))
	seed(t, repo, "mobile-app")

	resp, err := h.CreateProject(t.Context(), projectsapi.CreateProjectRequestObject{
		Body: &projectsapi.CreateProjectJSONRequestBody{Slug: "mobile-app", Name: "B", Team: "x"},
	})

	require.NoError(t, err)
	conflict, ok := resp.(projectsapi.CreateProject409ApplicationProblemPlusJSONResponse)
	require.True(t, ok, "got %T", resp)
	assert.Equal(t, 409, conflict.Status)
}
```

## The test kit: one server per package, one database per test

`TestMain` starts one Postgres per package, applies the real goose migrations
once, and gives each test its own copy, so tests run in parallel and never see
each other's rows. The build tag picks what is behind it: pgmem and miniredis by
default, containers with `-tags integration`. Tests can't tell the difference.

`internal/testkit/testkit.go`

```go
// Package testkit gives tests a migrated Postgres, a Redis and the real fx app.
package testkit

import (
	"context"
	"database/sql"
	"fmt"
	"os"
	"testing"

	"github.com/gofiber/fiber/v3"
	_ "github.com/jackc/pgx/v5/stdlib" // the pgx driver goose migrates through
	"github.com/pressly/goose/v3"
	"go.uber.org/fx"
	"go.uber.org/fx/fxtest"

	"example.com/acme/taskmanager/internal/app"
	"example.com/acme/taskmanager/internal/platform/config"
	"example.com/acme/taskmanager/migrations"
)

// Main is called from TestMain.
//
//	var env *testkit.Env
//	func TestMain(m *testing.M) { testkit.Main(m, &env) }
func Main(m *testing.M, env **Env) {
	ctx := context.Background()
	e, err := start(ctx)
	if err != nil {
		fmt.Fprintln(os.Stderr, "testkit:", err)
		os.Exit(1)
	}
	*env = e
	code := m.Run()
	if err := e.stop(ctx); err != nil {
		fmt.Fprintln(os.Stderr, "testkit:", err)
	}
	os.Exit(code)
}

func migrate(ctx context.Context, dsn string) error {
	db, err := sql.Open("pgx", dsn)
	if err != nil {
		return err
	}
	defer func() { _ = db.Close() }() // the template must have no open connections to be copied
	p, err := goose.NewProvider(goose.DialectPostgres, db, migrations.FS)
	if err != nil {
		return err
	}
	_, err = p.Up(ctx)
	return err
}

// NewApp boots the full service graph against a fresh database and returns the public
// Fiber app for app.Test. Listeners bind to random ports; overrides win over defaults.
func (e *Env) NewApp(t *testing.T, overrides config.Source, opts ...fx.Option) *fiber.App {
	t.Helper()
	src := config.Source{
		"DB_DSN":                    e.NewDatabase(t),
		"REDIS_URL":                 e.NewRedis(t),
		"HTTP_ADDR":                 "127.0.0.1:0",
		"ADMIN_ADDR":                "127.0.0.1:0",
		"HTTP_SHUTDOWN_DRAIN_DELAY": "0s",
		"LOG_LEVEL":                 "warn",
		"OTEL_TRACES_EXPORTER":      "none",
	}
	for k, v := range overrides {
		src[k] = v
	}
	var api *fiber.App
	fxApp := fxtest.New(t, append([]fx.Option{
		app.Modules(),
		fx.Replace(src),
		fx.Populate(&api),
	}, opts...)...)
	fxApp.RequireStart()
	t.Cleanup(fxApp.RequireStop)
	return api
}
```

`internal/testkit/memory.go`

```go
//go:build !integration

package testkit

import (
	"context"
	"errors"
	"testing"

	"github.com/alicebob/miniredis/v2"
	"github.com/shibukawa/pgmem"
)

// Env is shared by every test in one package (started in TestMain).
type Env struct {
	template *pgmem.Server
	migrated *pgmem.Snapshot
}

func start(ctx context.Context) (*Env, error) {
	server, err := pgmem.Start(ctx, pgmem.Options{Database: "app"})
	if err != nil {
		return nil, err
	}
	if err := migrate(ctx, server.DSN()); err != nil {
		return nil, errors.Join(err, server.Close())
	}
	snapshot, err := server.Snapshot(ctx, pgmem.SnapshotOptions{})
	if err != nil {
		return nil, errors.Join(err, server.Close())
	}
	return &Env{template: server, migrated: snapshot}, nil
}

func (e *Env) stop(context.Context) error {
	return errors.Join(e.migrated.Close(), e.template.Close())
}

// NewDatabase returns the DSN of t's own copy of the migrated database.
func (e *Env) NewDatabase(t testing.TB) string {
	t.Helper()
	fork, err := e.migrated.Fork(t.Context())
	if err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { _ = fork.Close() })
	return fork.DSN()
}

// NewRedis returns the URL of t's own Redis.
func (*Env) NewRedis(t testing.TB) string {
	t.Helper()
	return "redis://" + miniredis.RunT(t).Addr() + "/0"
}
```

`internal/testkit/containers.go`

```go
//go:build integration

package testkit

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"net/url"
	"sync/atomic"
	"testing"

	"github.com/testcontainers/testcontainers-go"
	tcpostgres "github.com/testcontainers/testcontainers-go/modules/postgres"
	tcredis "github.com/testcontainers/testcontainers-go/modules/redis"
)

const templateDB = "app_template"

// Env is shared by every test in one package (started in TestMain).
type Env struct {
	pg       *tcpostgres.PostgresContainer
	redis    *tcredis.RedisContainer
	baseDSN  *url.URL
	redisURL string
	seq      atomic.Int64
}

func start(ctx context.Context) (*Env, error) {
	e := &Env{}
	if err := e.run(ctx); err != nil {
		return nil, errors.Join(err, e.stop(ctx))
	}
	return e, nil
}

func (e *Env) run(ctx context.Context) error {
	var err error
	e.pg, err = tcpostgres.Run(ctx, "postgres:18-alpine",
		tcpostgres.WithDatabase(templateDB),
		tcpostgres.WithUsername("test"),
		tcpostgres.WithPassword("test"),
		tcpostgres.BasicWaitStrategies(),
	)
	if err != nil {
		return err
	}
	dsn, err := e.pg.ConnectionString(ctx, "sslmode=disable")
	if err != nil {
		return err
	}
	if e.baseDSN, err = url.Parse(dsn); err != nil {
		return err
	}
	if err = migrate(ctx, dsn); err != nil {
		return err
	}
	if e.redis, err = tcredis.Run(ctx, "redis:8-alpine"); err != nil {
		return err
	}
	e.redisURL, err = e.redis.ConnectionString(ctx)
	return err
}

func (e *Env) stop(context.Context) error {
	var errs []error
	if e.redis != nil {
		errs = append(errs, testcontainers.TerminateContainer(e.redis))
	}
	if e.pg != nil {
		errs = append(errs, testcontainers.TerminateContainer(e.pg))
	}
	return errors.Join(errs...)
}

// NewDatabase returns the DSN of t's own copy of the migrated database.
func (e *Env) NewDatabase(t testing.TB) string {
	t.Helper()
	name := fmt.Sprintf("test_%d", e.seq.Add(1))
	admin := e.dsnFor("postgres")
	exec(t, admin, fmt.Sprintf("CREATE DATABASE %s TEMPLATE %s", name, templateDB))
	t.Cleanup(func() { exec(t, admin, fmt.Sprintf("DROP DATABASE %s WITH (FORCE)", name)) })
	return e.dsnFor(name)
}

// NewRedis returns the shared Redis: cache keys contain UUIDv7 ids, so tests don't collide.
func (e *Env) NewRedis(testing.TB) string { return e.redisURL }

func (e *Env) dsnFor(db string) string {
	u := *e.baseDSN
	u.Path = "/" + db
	return u.String()
}

func exec(t testing.TB, dsn, stmt string) {
	t.Helper()
	db, err := sql.Open("pgx", dsn)
	if err != nil {
		t.Fatal(err)
	}
	defer func() { _ = db.Close() }()
	if _, err := db.ExecContext(context.Background(), stmt); err != nil {
		t.Fatalf("%s: %v", stmt, err)
	}
}
```

`internal/projects/main_test.go`

```go
package projects_test

import (
	"testing"

	"example.com/acme/taskmanager/internal/testkit"
)

var env *testkit.Env

func TestMain(m *testing.M) { testkit.Main(m, &env) }
```

## Repository contract

`internal/projects/repository_test.go`

```go
package projects_test

import (
	"testing"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
	"gorm.io/driver/postgres"
	"gorm.io/gorm"
	"gorm.io/gorm/logger"

	"example.com/acme/taskmanager/internal/platform/db"
	"example.com/acme/taskmanager/internal/projects"
)

// newRepo returns the real repository on t's own database.
func newRepo(t *testing.T) (projects.Repository, db.Transactor) {
	t.Helper()
	g, err := gorm.Open(postgres.Open(env.NewDatabase(t)), &gorm.Config{Logger: logger.Discard})
	require.NoError(t, err)
	sqlDB, err := g.DB()
	require.NoError(t, err)
	t.Cleanup(func() { _ = sqlDB.Close() })
	tm := db.NewTxManager(g)
	return projects.NewRepository(tm), tm
}

func TestContractRepositoryTranslatesDuplicateSlug(t *testing.T) {
	t.Parallel()
	repo, _ := newRepo(t)
	ctx := t.Context()
	require.NoError(
		t,
		repo.Create(ctx, &projects.Project{Slug: "mobile-app", Name: "A", Team: "x"}),
	)

	err := repo.Create(ctx, &projects.Project{Slug: "mobile-app", Name: "B", Team: "x"})

	assert.ErrorIs(t, err, projects.ErrSlugTaken)
}

func TestContractRepositoryListPagesNewestFirstWithoutGapsOrRepeats(t *testing.T) {
	t.Parallel()
	repo, _ := newRepo(t)
	ctx := t.Context()
	var created []string
	for _, slug := range []string{"a1", "b2", "c3", "d4", "e5"} {
		r := &projects.Project{Slug: slug, Name: slug, Team: "x"}
		require.NoError(t, repo.Create(ctx, r))
		created = append([]string{slug}, created...) // newest first
	}

	var seen []string
	page, err := repo.List(ctx, [16]byte{}, 2)
	for err == nil && len(page) > 0 {
		for _, r := range page {
			seen = append(seen, r.Slug)
		}
		page, err = repo.List(ctx, page[len(page)-1].ID, 2)
	}

	require.NoError(t, err)
	assert.Equal(t, created, seen)
}
```

## API tests (fxtest + app.Test)

The real module graph boots with `fx.Replace(config.Source{...})`; listeners
bind to `127.0.0.1:0`, and requests go through `app.Test` on the populated
`*fiber.App`, so the whole middleware chain and validator run.

`internal/projects/api_test.go`

```go
package projects_test

import (
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
	"time"

	"github.com/bytedance/sonic"
	"github.com/gofiber/fiber/v3"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"example.com/acme/taskmanager/internal/platform/config"
)

func do(t *testing.T, app *fiber.App, method, path, body string) (*http.Response, map[string]any) {
	t.Helper()
	req := httptest.NewRequest(method, path, strings.NewReader(body))
	if body != "" {
		req.Header.Set("Content-Type", "application/json")
	}
	resp, err := app.Test(req, fiber.TestConfig{Timeout: 5 * time.Second})
	require.NoError(t, err)
	defer resp.Body.Close()
	raw, err := io.ReadAll(resp.Body)
	require.NoError(t, err)
	var out map[string]any
	if len(raw) > 0 {
		require.NoError(t, sonic.Unmarshal(raw, &out), string(raw))
	}
	return resp, out
}

func TestAPIRejectsContractViolationsWithFieldErrors(t *testing.T) {
	t.Parallel()
	app := env.NewApp(t, nil)

	resp, body := do(t, app, http.MethodPost, "/v1/projects", `{"slug":"Not A Slug","name":"x"}`)

	assert.Equal(t, http.StatusBadRequest, resp.StatusCode)
	assert.Equal(t, "application/problem+json", resp.Header.Get("Content-Type"))
	locations := map[string]bool{}
	for _, e := range body["errors"].([]any) {
		locations[e.(map[string]any)["location"].(string)] = true
	}
	assert.True(t, locations["body.slug"], body)
	assert.True(t, locations["body.team"], body)
}

func TestAPIDuplicateSlugIsProblemConflict(t *testing.T) {
	t.Parallel()
	app := env.NewApp(t, nil)
	do(
		t,
		app,
		http.MethodPost,
		"/v1/projects",
		`{"slug":"q4-roadmap","name":"A","team":"marketing"}`,
	)

	resp, body := do(
		t,
		app,
		http.MethodPost,
		"/v1/projects",
		`{"slug":"q4-roadmap","name":"B","team":"marketing"}`,
	)

	assert.Equal(t, http.StatusConflict, resp.StatusCode)
	assert.Equal(t, "application/problem+json", resp.Header.Get("Content-Type"))
	assert.NotEmpty(t, body["request_id"])
}

func TestContractAPIUpdateIsVisibleThroughCache(t *testing.T) {
	t.Parallel()
	app := env.NewApp(t, nil)
	_, created := do(
		t,
		app,
		http.MethodPost,
		"/v1/projects",
		`{"slug":"onboarding-flow","name":"Onboarding Flow","team":"growth"}`,
	)
	path := "/v1/projects/" + created["id"].(string)
	do(t, app, http.MethodGet, path, "") // populate cache

	resp, _ := do(t, app, http.MethodPatch, path, `{"name":"Curry Palace"}`)
	require.Equal(t, http.StatusOK, resp.StatusCode)
	_, got := do(t, app, http.MethodGet, path, "")

	assert.Equal(t, "Curry Palace", got["name"])
}

func TestContractAPIRateLimitReturns429Problem(t *testing.T) {
	t.Parallel()
	app := env.NewApp(t, config.Source{
		"RATE_LIMIT_ENABLED": "true",
		"RATE_LIMIT_RATE":    "2",
		"RATE_LIMIT_BURST":   "2",
		"RATE_LIMIT_PERIOD":  "1m",
	})
	// app.Test uses 0.0.0.0 as client IP; other tests run with the limiter off, so the key is ours.
	for range 2 {
		resp, _ := do(t, app, http.MethodGet, "/v1/projects", "")
		require.Equal(t, http.StatusOK, resp.StatusCode)
	}

	resp, body := do(t, app, http.MethodGet, "/v1/projects", "")

	assert.Equal(t, http.StatusTooManyRequests, resp.StatusCode)
	assert.NotEmpty(t, resp.Header.Get("Retry-After"))
	assert.EqualValues(t, 429, body["status"])
}
```

Extra modules or replacements go in the variadic `opts`, e.g.
`env.NewApp(t, authEnv, auth.Module)`.

## Rules

- Assert behaviour the client can see (status, body, headers) or the invariant
  the code exists for, never which calls were made to get there.
- Name a test `TestContract…` when it proves something about Postgres or Redis
  that the code relies on. Those run on the doubles and on the real servers.
- A test for a bug must fail before the fix. When unsure a test detects
  anything, break the code once and watch it fail.
- No `time.Sleep` for synchronisation; no shared mutable fixtures across tests;
  every test creates its own data and calls `t.Parallel()`. Test timeouts and
  retries with `testing/synctest`, away from pgmem and the network.
- `testkit` is for tests only: production code never imports it.
