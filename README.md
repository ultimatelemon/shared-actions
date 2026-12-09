# shared-actions

Shared CI building blocks for UltimateLemon repositories.

## Repository conventions

Every repository names its workflows the same way, so the Actions tab and the
status checks read alike everywhere.

| What                    | Single app            | Monorepo, per deployable app      |
| ----------------------- | --------------------- | --------------------------------- |
| Checks file             | `code-quality.yml`    | `<app>-code-quality.yml`          |
| Checks `name:`          | `Code Quality`        | `<App> Code Quality`              |
| Deploy file             | `deployment.yml`      | `<app>-deployment.yml`            |
| Deploy `name:`          | `Deployment`          | `<App> Deployment`                |
| Job ids                 | `quality`, `publish`, `deploy` | same, in each app's files |
| Deploy webhook secret   | `DOKPLOY_DEPLOY_URL`  | `DOKPLOY_DEPLOY_URL_<APP>`        |

- `code-quality.yml` runs on `pull_request` and `workflow_call`.
  `deployment.yml` runs on `push` to `main` (with a `paths` filter in a
  monorepo) and on `workflow_dispatch`, and calls `code-quality.yml` as its
  `quality` job before `publish` and `deploy`.
- Other workflows get a full-word, kebab-case file name and a Title Case
  `name:` (`release.yml` / `Release`, `squeeze-schema.yml` / `Squeeze Schema`).
  No abbreviations such as `ci.yml`.
- Node runs on 26 everywhere: the default here, `node:26-alpine` in
  Dockerfiles and `"engines": { "node": ">=26" }`.

## `node-quality.yml`

A reusable workflow that owns the entire quality job for a Node project:
checkout, Node setup, dependency install and every check, in one runner job.

```yaml
name: Code Quality

on:
  push:
    branches: [main]
  pull_request:

permissions: {}

concurrency:
  group: code-quality-${{ github.ref }}
  cancel-in-progress: true

jobs:
  quality:
    uses: ultimatelemon/shared-actions/.github/workflows/node-quality.yml@v2
    permissions:
      contents: read
```

### Which checks run

Not decided by inputs. Every step is `run --if-present`, so a repository opts
in by having the script in its `package.json`. In order:

| Script         | Suggested command      |
| -------------- | ---------------------- |
| `lint`         | `eslint src/`          |
| `format:check` | `prettier --check ...` |
| `typecheck`    | `tsc --noEmit`         |
| `test`         | `jest` / `vitest run`  |
| `build`        | `next build`           |
| `verify`       | *(anything repo-own)*  |

A missing script is skipped silently. Adding a check to a repository means
adding a script, not editing this workflow.

`verify` runs last and exists for checks that are real but specific to one
repository: a migration drift check, an extra bundle step, a generated file
that must match its source. Put them behind a `verify` script instead of
keeping a hand-written workflow next to this one.

`typecheck` runs before `lint` on purpose. In a Next.js project it is the step
that generates `next-env.d.ts` and the route types, and type-aware ESLint
rules report everything as `error typed` without them.

**Next.js projects**: `tsc --noEmit` alone fails on a fresh checkout. Image and
stylesheet imports get their types from `next-env.d.ts`, which Next generates
and which belongs in `.gitignore`, so it is absent until something generates
it. Use `next typegen && tsc --noEmit` — `typegen` writes that file and the
route types without running a full build.

All checks run even when an earlier one fails (`if: !cancelled()`), so one
run reports every problem. The job still fails.

### Caches

On `ulcloud-ci` these go to the cache server in the cluster, not to
GitHub, so restoring takes seconds.

- The package manager's download cache, through `setup-node`.
- `node_modules`, keyed on the OS, the Node version, the package manager and
  the lockfile. A hit skips the install, and the repository's own
  `preinstall`, `install`, `postinstall` and `prepare` scripts run instead,
  for things like `prisma generate` that read files outside the lockfile.
  There is no partial restore, and workspaces (`pnpm-workspace.yaml` or
  `workspaces` in `package.json`) always install, since only the root
  `node_modules` is cached.
- `.next/cache` when the directory has a `next.config.*`, keyed on the
  lockfile and the sources and falling back to the newest cache for the same
  lockfile, so `next build` only rebuilds what changed.

A change that only works after a fresh install, such as a dependency patched
in place, needs a lockfile change to get past the cache.

### Inputs

| Input               | Default         | Purpose                              |
| ------------------- | --------------- | ------------------------------------ |
| `node-version`      | `26`            | Node.js version.                     |
| `package-manager`   | `npm`           | `npm` or `pnpm`.                     |
| `working-directory` | `.`             | Where `package.json` lives.          |
| `runs-on`           | `ulcloud-ci` | Runner label.                     |
| `container-image`   | `ci-base:latest` | Job container (see below).         |
| `postgres-image`    | *(empty)*       | Postgres image; empty runs no database. |
| `postgres-db`       | `ci`            | Database in the service container.   |
| `postgres-user`     | `ci`            | User in the service container.       |
| `postgres-password` | `ci`            | Password for that user.              |

Keep this list short. A repository that needs something genuinely different
is better off with its own workflow than with another input here.

### Tests against a real Postgres

A repository whose tests need a database passes an image. Nothing else
changes: the job and its check stay `quality`, with or without a database (see
[Branch protection](#branch-protection)).

```yaml
  quality:
    uses: ultimatelemon/shared-actions/.github/workflows/node-quality.yml@v2
    with:
      working-directory: apps/web
      postgres-image: postgres:18.6-trixie
```

Pin the image to an exact version and distro. Another glibc means other
collations, and a test that asserts on sort order then fails for a reason
that has nothing to do with the change.

The image must be Postgres 16 or later: the service is initialised with
`fsync`, `synchronous_commit` and `full_page_writes` off, through `initdb -c`.
A throwaway database loses nothing by it, and without it `CREATE DATABASE`
and `DROP DATABASE` take seconds on the cluster. Never copy these settings to
a real database.

Once Postgres answers, every later step gets both `TEST_DATABASE_URL` and
`DATABASE_URL`, pointing at the same container. Without `postgres-image`
neither is set. `DATABASE_URL` is there because `drizzle-kit` and `prisma`
read it by convention, so a drift check in `verify` needs no extra wiring. It
is safe: the container is created for this job and thrown away with the
runner, and a runner has no route to a production database. The one thing to
know is that a `build` which prerenders against a database now finds one
instead of failing fast.

The defaults `ci` / `ci` / `ci` are the credentials of that throwaway
container, not a secret. Override them only when the tests hardcode a
database name.

### One job, one set of steps

The workflow has a single job, `quality`. Its `postgres` service takes its
image from `postgres-image`, and a service with an empty image is never
started: the runner logs that it "will not be started because the container
definition has an empty image" and goes on. The `wait for postgres` step only
runs when an image is set, and it is also the step that exports the database
URLs, so a repository without a database gets none.

The steps live in `.github/actions/node-checks`, a composite action in this
repository, referenced by its full name and tag. Inside a reusable workflow a
relative `uses: ./...` resolves against the *calling* repository, which would
look for the action in every repository that calls this workflow.

### Branch protection

Require one status check: `<caller job id> / quality`, which is
`quality / quality` for a caller whose job is called `quality`. Adding or
removing `postgres-image` later does not change it, so the required check
always runs the checks. (The same holds for `go-quality.yml`.)

Until `v2` moved to the single job, the database ran in a second job,
`quality-postgres`, and every pull request showed one of the two as skipped.
Drop `quality-postgres` from a ruleset once the repository calls a version
with one job; a required check that never reports again blocks every pull
request.

### Private registries

A project that installs from a private npm registry passes the `.npmrc` as a
secret instead of committing it. The registry lines are not secret, so only
the token comes from a repository secret:

```yaml
    secrets:
      npmrc: |
        @awesome.me:registry=https://npm.fontawesome.com/
        @fortawesome:registry=https://npm.fontawesome.com/
        //npm.fontawesome.com/:_authToken=${{ secrets.FONTAWESOME_NPM_AUTH_TOKEN }}
```

It is written to the runner's home directory, never the working directory, so
it cannot reach a build context or a diff.

## `go-quality.yml`

The same idea for a Go module: one job that checks out, sets up Go in the
version of `go.mod` and runs gofmt, `go vet`, the sqlc check when it is on,
`go test -race ./...`, `go build ./...` and golangci-lint, each with
`if: !cancelled()` so one run reports every problem.

```yaml
name: Code Quality

on:
  pull_request:
  workflow_call:

permissions: {}

concurrency:
  group: code-quality-${{ github.ref }}
  cancel-in-progress: true

jobs:
  quality:
    uses: ultimatelemon/shared-actions/.github/workflows/go-quality.yml@v2
    permissions:
      contents: read
    with:
      sqlc: true
```

For a module in a subdirectory, add `working-directory: apps/bot`.

### Inputs

| Input                   | Default            | Purpose                                 |
| ----------------------- | ------------------ | --------------------------------------- |
| `working-directory`     | `.`                | Where `go.mod` lives.                   |
| `go-version`            | *(empty)*          | Go version; empty reads `go.mod`.       |
| `golangci-lint-version` | `v2.15.0`          | Release tag, `v` included.              |
| `sqlc`                  | `false`            | Check the generated sqlc code.          |
| `sqlc-version`          | `v1.31.1`          | sqlc release tag, `v` included.         |
| `runs-on`               | `ulcloud-ci` | Runner label.                           |
| `container-image`       | `ci-base:latest`   | Job container (see below).              |
| `postgres-image`        | *(empty)*          | Postgres image; empty runs no database. |
| `postgres-db`           | `ci`               | Database in the service container.      |
| `postgres-user`         | `ci`               | User in the service container.          |
| `postgres-password`     | `ci`               | Password for that user.                 |
| `rabbitmq-image`        | *(empty)*          | RabbitMQ image; empty runs none.        |
| `redis-image`           | *(empty)*          | Redis image; empty runs none.           |
| `s3-image`              | *(empty)*          | S3-compatible image; empty runs none.   |
| `pre-test-command`      | *(empty)*          | Command to run before the tests.        |

The lint step installs golangci-lint from its own install script, so the
version input is also the version in the URL. A repository with a
`.golangci.yml` keeps using it; the config is v2 in every repository here.

### Go version

With `go-version` empty, the workflow reads `go.mod` in the working directory
and takes the minor of its `toolchain` directive, or of its `go` directive
when there is none: `go 1.25.4` sets up the latest 1.25 patch. Only the minor,
because pinning CI to the exact patch in `go.mod` would test on a release
without the latest security fixes, while the builder image does get them.
Setting `go-version` overrides `go.mod`, for trying a new minor before
`go.mod` moves.

golangci-lint refuses a module on a newer Go minor than the one it was built
with: `v2.12.2` is built with Go 1.26 and fails on a Go 1.27 module, `v2.15.0`
is built with Go 1.27. A repository that pins `golangci-lint-version` raises
it before it moves `go.mod` to a new minor.

### sqlc

With `sqlc: true`, the job installs the pinned `sqlc-version` and runs
`sqlc diff` in the working directory, after `go vet` and before the tests. It
fails when the committed generated code differs from what `sqlc generate`
would write, which is also how a query that no longer matches the schema
shows up. The sqlc config (`sqlc.yaml`, `sqlc.yml` or `sqlc.json`) has to sit
next to `go.mod`. sqlc does not need a database for this: it reads the schema
from the files the config points at.

### Caches

`setup-go` caches the module cache and the build cache, keyed on the runner
OS, the exact Go version and `go.sum`. On `ulcloud-ci` the cache lives
on the cache server in the cluster, so a run with an unchanged `go.sum`
restores both in seconds and reports unchanged packages as `(cached)` in
`go test`. A hit on that key is not saved again, so the build cache is as old
as the last change to `go.sum` or the Go patch release, and gets fresh then.

### Tests against a real Postgres

A module whose tests need a database passes an image. Nothing else changes:
the job and its check stay `quality`, with or without a database (see
[Branch protection](#branch-protection) under `node-quality.yml`).

```yaml
  bot:
    uses: ultimatelemon/shared-actions/.github/workflows/go-quality.yml@v2
    with:
      working-directory: apps/bot
      postgres-image: postgres:18.6-trixie
      pre-test-command: go run ./cmd/migrate
```

Pin the image to an exact version and distro. Another glibc means other
collations, and a test that asserts on sort order then fails for a reason
that has nothing to do with the change.

Once Postgres answers, every later step gets both `TEST_DATABASE_URL` and
`DATABASE_URL`, pointing at the same container, so a migration tool that reads either one by convention needs
no extra wiring. The defaults `ci` / `ci` / `ci` are the credentials of that
throwaway container, not a secret.

`pre-test-command` runs after `go vet` and before the tests, in the working
directory, and is the place for applying migrations or seeding. The value is
a command and is deliberately executed, but it reaches the shell through
`env` rather than `${{ }}` interpolation in the script body, so it cannot
also rewrite the step around it. Leaving it empty runs nothing, with or
without a database.

The job works as described under
[One job, one set of steps](#one-job-one-set-of-steps) for `node-quality.yml`,
with its steps in `.github/actions/go-checks`.

### Tests against RabbitMQ, Redis and S3

Testcontainers cannot work here: the job pods have no Docker daemon. Instead,
each of these services starts as a service container when its image input is
set, next to Postgres or without it. An empty image starts nothing: the runner
drops a service whose image is empty before it creates any container, on
Docker and in Kubernetes mode alike. So every combination runs in the same
`quality` job.

```yaml
  quality:
    uses: ultimatelemon/shared-actions/.github/workflows/go-quality.yml@v2
    permissions:
      contents: read
    with:
      postgres-image: postgres:18.6-trixie
      rabbitmq-image: rabbitmq:4.3.7
      redis-image: redis:8.10.2-alpine
      s3-image: rustfs/rustfs:1.0.4
```

Before the checks, a `wait for services` step waits up to two minutes for
each service that was asked for, since Kubernetes mode ignores health checks.
The job container has no client for any of them, so the step speaks the
protocol itself: the AMQP header for RabbitMQ, `PING` for Redis, and for S3 it
creates the bucket, which only succeeds once the store accepts requests. It
then hands the tests these variables; a service that is off sets none of its
own, so a test can skip when its variable is empty.

| Variable                    | Value                                |
| --------------------------- | ------------------------------------ |
| `TEST_RABBITMQ_URL`         | `amqp://ci:ci@localhost:5672/ci`     |
| `TEST_REDIS_URL`            | `redis://localhost:6379/0`           |
| `TEST_S3_ENDPOINT`          | `http://localhost:9000`              |
| `TEST_S3_REGION`            | `us-east-1`                          |
| `TEST_S3_BUCKET`            | `ci-bucket`, created by the workflow |
| `TEST_S3_ACCESS_KEY_ID`     | `ci-access-key`                      |
| `TEST_S3_SECRET_ACCESS_KEY` | `ci-secret-key`                      |

Like the Postgres defaults, these are the credentials of throwaway containers,
not secrets, and they are fixed rather than inputs.

- **RabbitMQ** gets user `ci` on vhost `ci`. As the image's default user it is
  an administrator with full rights on that vhost, so the tests can declare
  exchanges and quorum queues and use publisher confirms. A single node is
  enough for a quorum queue.
- **Redis** runs without a password.
- **S3** needs an image that serves the S3 API on port 9000 with its default
  command, because a service container cannot be given a command. RustFS does;
  the MinIO images do not, they need `server /data`. The workflow sets both
  `RUSTFS_ACCESS_KEY`/`RUSTFS_SECRET_KEY` and
  `MINIO_ROOT_USER`/`MINIO_ROOT_PASSWORD`, so an image built on either one
  picks up the credentials. Use path-style addressing (`UsePathStyle: true` in
  `aws-sdk-go-v2`): a bucket name in the host does not resolve. A test that
  needs more buckets creates them with the same credentials.

On Docker (`runs-on: ubuntu-latest`) with the job container, the variables
point at the service names (`postgres`, `rabbitmq`, `redis`, `s3`) instead of
`localhost`, which is how the self-test in this repository runs them.

### Why frameline keeps its own job

`frameline` needs Postgres *and* Redis, applies SQL migrations as a superuser
before the tests and builds two modules in one job, so it keeps its own Go
job. The Redis input covers its second service now, but not the rest.

## `docker-publish.yml`

Builds one image and pushes it to GHCR: buildx, login, tag and label rules and
a scoped build cache.

```yaml
jobs:
  publish:
    uses: ultimatelemon/shared-actions/.github/workflows/docker-publish.yml@v2
    permissions:
      contents: read
      packages: write
    with:
      image: ghcr.io/ultimatelemon/yptuinen
      build-args: |
        NEXT_PUBLIC_COC=${{ vars.NEXT_PUBLIC_COC }}
    secrets:
      build-secrets: |
        FONTAWESOME_NPM_AUTH_TOKEN=${{ secrets.FONTAWESOME_NPM_AUTH_TOKEN }}
```

### Inputs

| Input        | Default         | Purpose                                    |
| ------------ | --------------- | ------------------------------------------ |
| `image`      | *(required)*    | Image name without a tag.                  |
| `context`    | `.`             | Build context.                             |
| `dockerfile` | `Dockerfile`    | Path relative to the context.              |
| `target`     | *(empty)*       | Stage to build; empty builds the last one. |
| `platforms`  | `linux/amd64`   | Target platforms.                          |
| `build-args` | *(empty)*       | Newline-separated `KEY=value`.             |
| `infisical-identity-id` | *(empty)* | Machine identity with GitHub OIDC auth; empty reads nothing from Infisical. |
| `infisical-project-id` | *(empty)* | Infisical project to read from.       |
| `infisical-environment` | `prod` | Infisical environment slug.               |
| `infisical-path` | `/`         | Infisical folder to read from.             |
| `infisical-build-args` | *(empty)* | Newline-separated names in that folder to pass as build args. |
| `buildkit-endpoint` | `tcp://buildkitd-<owner>.buildkit:1234` | BuildKit daemon to build on, one per organisation. Empty: build on the runner. |
| `runs-on`    | `ulcloud-ci` | Runner label.                           |
| `container-image` | `ci-base:latest` | Job container (see below).            |

### `build-args` versus `build-secrets`

A build arg ends up in the image and in the build log. A credential belongs in
`build-secrets`, which BuildKit exposes only to the step that mounts it:

```dockerfile
RUN --mount=type=secret,id=MY_TOKEN,env=MY_TOKEN,required=true npm ci
```

### Build args from Infisical

Build-time values such as `NEXT_PUBLIC_*` can come straight from Infisical
instead of from Actions variables. The job signs in to
`secrets.ulcloud.dev` with the run's GitHub OIDC token, reads the folder once
and passes only the listed names as build args, after any `build-args`. A
listed name that is not in the folder fails the publish.

```yaml
  publish:
    uses: ultimatelemon/shared-actions/.github/workflows/docker-publish.yml@v2
    permissions:
      contents: read
      packages: write
      id-token: write
    with:
      image: ghcr.io/ultimatelemon/lemonnotes-website
      infisical-identity-id: <identity id>
      infisical-project-id: <project id>
      infisical-path: /web
      infisical-build-args: |
        NEXT_PUBLIC_SITE_URL
        NEXT_PUBLIC_APP_URL
```

The job has no `permissions` block of its own and takes the caller's grant,
so only a caller that reads from Infisical grants `id-token: write`.

In Infisical, give the product a machine identity with OIDC auth:

| Field          | Value                                                  |
| -------------- | ------------------------------------------------------ |
| Discovery URL  | `https://token.actions.githubusercontent.com`          |
| Issuer         | `https://token.actions.githubusercontent.com`          |
| Subject        | `<sub_claim_prefix>:ref:refs/heads/main`               |
| Audiences      | `https://secrets.ulcloud.dev`                          |

and add it to the project with a role that can only read. Take
`sub_claim_prefix` from
`gh api repos/ultimatelemon/<repo>/actions/oidc/customization/sub`: with
immutable subjects it holds the organisation and repository IDs
(`repo:ultimatelemon@50301596/lemonnotes@1478401719`), so a renamed or
recreated repository does not inherit access. The subject ties the identity to
builds of `main` in that one repository. The values are build args
like any other: they end up in the image and the build log, so never list a
credential.

### Tags published

`latest` on the default branch, the branch name, the short SHA, and on a `v*`
git tag both `1.2.3` and `1.2`.

### Multi-stage images

A Dockerfile whose stages run as separate services calls this workflow once
per stage, each as its own job with its own `target` and `image`. The cache is
scoped per image and target so the builds do not evict each other. Layer blobs
are not scoped, though: parallel builds that share layers race to store the same
blob, which the in-cluster cache server refuses. The cache export therefore runs
with `ignore-error=true`; a lost race costs a cache miss, not the publish.

### Deploying

Not part of this workflow: publishing a tag does not make a running container
re-pull it. Pair it with `dokploy-deploy.yml`.

## `dokploy-deploy.yml`

Tells Dokploy to pull and roll out what `docker-publish.yml` just pushed, and
records the result under a GitHub environment.

```yaml
  deploy:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: publish
    uses: ultimatelemon/shared-actions/.github/workflows/dokploy-deploy.yml@v2
    with:
      url: https://yptuinen.nl
    secrets:
      webhook-url: ${{ secrets.DOKPLOY_DEPLOY_URL }}
```

### Inputs

| Input         | Default         | Purpose                             |
| ------------- | --------------- | ----------------------------------- |
| `url`         | *(empty)*       | Public URL, shown in Deployments.   |
| `environment` | `production`    | GitHub environment to record under. |
| `runs-on`     | `ulcloud-ci` | Runner label.                    |
| `container-image` | `ci-base:latest` | Job container (see below).     |

`webhook-url` is required and comes from the application's Deployments tab in
Dokploy.

`cf-access-client-id` and `cf-access-client-secret` are optional. When both
are non-empty, the deploy step sends them as the `CF-Access-Client-Id` and
`CF-Access-Client-Secret` headers on the webhook call, which is how
Cloudflare Access service-token authentication is normally presented to a
protected origin. Adding them is additive and backward compatible: leaving
either one unset or empty keeps the webhook call exactly as it is today.
Note that setting them currently has no effect, because no Cloudflare
Access application has been configured yet for the Dokploy webhook path —
until one exists, these headers are simply ignored, so do not assume they
protect anything yet.

### Deployment titles

Dokploy names a deployment after `head_commit.message` from the webhook body
and falls back to "NEW COMMIT" when it is absent, so the payload carries the
first line of the commit message and the SHA. The commit message reaches the
script through `env`, never through `${{ }}` interpolation, so a crafted
message cannot run as shell.

### Why the status check

Dokploy answers a webhook it will not act on with a 3xx, and `curl -f` only
fails on 4xx and 5xx. A plain `curl -f` therefore reports a successful deploy
that never happened, so this checks for 2xx explicitly and prints the reply.

### Gating

The workflow itself does not decide when to deploy. Guard the calling job with
an `if`, so tag builds and manual runs can publish without rolling anything
out.

## Runners and the job container

`v2` runs on `ulcloud-ci`: GitHub Actions runners on the k3s cluster k8s-hel
(ARC in kubernetes mode, see the infrastructure repository). The label is the
same in every organisation, so repositories never need to set `runs-on`. Only
private repositories can use them. That mode has three
consequences for everything here:

- Every job runs in a container, `ghcr.io/ultimatelemon/ci-base:latest` by
  default (git, build tools, `psql`, the docker CLI with buildx). A repository
  that needs more passes its own image as `container-image`.
- There is no Docker daemon. `docker-publish.yml` builds on the cluster's
  rootless BuildKit for the caller's organisation through buildx's remote
  driver, so `linux/amd64` is the only platform. Organisations do not share
  one: GHCR refuses a push that mounts a layer from another organisation. A step that runs `docker run` or `docker compose`
  does not work; use `services:` instead.
- Services run in the job's pod and are reached on `localhost`. Their Docker
  `options`, health checks included, are ignored, which is why
  `node-quality.yml` and `go-quality.yml` wait for Postgres with `pg_isready` itself.

Setting `runs-on: ubuntu-latest` still works, inside the same container. On
Docker a service is reached by its name instead of on `localhost`, and the
exported URLs follow that. Without the job container (`container-image: ''`)
a service is not reachable at all, since none publishes a port.

### Public repositories

The runner groups do not admit public repositories, so a fork's pull request
can never run code on the cluster. A public repository runs on GitHub-hosted
runners without the job container:

```yaml
with:
  runs-on: ubuntu-latest
  container-image: ''
  buildkit-endpoint: '' # docker-publish.yml only
```

## Versioning

Call these workflows on a version tag, never on `@main` — a push to this
repository would otherwise change CI in every repository at once. Move a tag
forward only after the change has run green in one repository.

- `v2`: the ulcloud-ci runners and the ci-base container.
- `v1`: GitHub-hosted runners, unchanged. Public repositories stay on `v1`:
  the ulcloud-ci runners only serve private ones, and a public
  repository's pull requests must never run on our own hardware.
