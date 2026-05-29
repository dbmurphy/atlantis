# AGENTS.md

Guidance for cloud agents working in the Atlantis repository.

## Product overview

[Atlantis](https://github.com/runatlantis/atlantis) is a self-hosted Go application for Terraform pull request automation. It listens for VCS webhooks, runs `terraform plan` / `apply`, and comments on PRs. The repo also contains a VuePress docs site under `runatlantis.io/` and a separate `e2e/` Go module for GitHub integration tests.

## Cursor Cloud specific instructions

### Dependencies (automatic)

On VM startup, `go mod download` refreshes Go modules. See the update script configured via SetupVmEnvironment.

### System tools not in the update script

These are installed once per VM snapshot or manually when needed:

| Tool | Version / notes | Why |
|------|-----------------|-----|
| **Go** | 1.20+ (`go.mod`); VM may ship newer | Build and test |
| **Terraform** | 1.5.2 matches `testing/Dockerfile` | Required on `PATH` for `server/core/terraform` tests and real plan/apply |
| **golangci-lint** | v1.49.0 (see `Makefile` `check-lint`) | `make lint` — install to `/workspace/bin` and prepend to `PATH` |
| **goimports** | `go install golang.org/x/tools/cmd/goimports@latest` | `make check-fmt` |
| **Node + Yarn** | Node 18.16.1 per `.node-version`; Yarn 1.x | Docs site only (`yarn website:dev`) |

For CI-parity integration tests (`make test-all`), prefer the published image:

```bash
docker run --rm -v "$(pwd)":/atlantis -w /atlantis ghcr.io/runatlantis/testing-env:latest make test-all
```

### Build and run (primary service)

```bash
go build -o atlantis .
./atlantis version
```

Start the server locally (placeholder VCS creds are enough for `/healthz` and the UI; real GitHub webhooks need valid tokens + ngrok):

```bash
./atlantis server \
  --gh-user devuser \
  --gh-token dev-token \
  --repo-allowlist 'github.com/example/*' \
  --gh-webhook-secret devsecret \
  --data-dir /tmp/atlantis-data \
  --log-level info
```

Default port: **4141**. Useful endpoints:

- `GET /healthz` — liveness
- `GET /status` — version and in-flight operations
- `POST /events` — VCS webhook receiver

Use a tmux session for long-running `atlantis server` processes.

### Tests and lint

| Command | Scope |
|---------|--------|
| `make test` | Short unit tests (`go test -short`) |
| `make test-all` | Includes integration tests (needs Terraform + conftest on PATH, or use `testing-env` Docker) |
| `make lint` | `golangci-lint run` — can be OOM-killed on low-memory VMs; use `-j 1` or run in CI |
| `make check-fmt` | Requires `goimports` on `PATH` |

One subtest in `server/core/terraform` may fail when HashiCorp publishes a newer patch release than the test expects (e.g. `~> 1.3.0` resolving to 1.3.10 vs 1.3.9). That is upstream test drift, not a broken dev environment.

### Docs site (optional)

```bash
yarn install --frozen-lockfile
make website-dev   # http://localhost:8080
```

### Full GitHub E2E (optional, needs secrets)

Requires `GITHUB_USERNAME`, `GITHUB_PASSWORD` (PAT), ngrok, and Terraform. See `CONTRIBUTING.md` and `./scripts/e2e.sh`. Do not expect full E2E without user-provided GitHub credentials and `NGROK_AUTH` for docker-compose.

### Docker-compose local stack

`make build-service && docker-compose up` expects `atlantis.env` (gitignored) and `NGROK_AUTH`. See `CONTRIBUTING.md`.
