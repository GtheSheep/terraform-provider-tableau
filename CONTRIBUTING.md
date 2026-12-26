# Contributing

## Running tests locally

### Unit tests (no Tableau required)

```bash
make test
```

### Acceptance tests

Copy `env.vars.example` and fill in values for a Tableau Cloud site (e.g. Developer Program sandbox) or Tableau Server:

```bash
cp env.vars.example env.vars
# edit env.vars
source env.vars
```

**Tableau Cloud** (Developer Program / Online):

```bash
make test-acceptance
```

**Tableau Server** (required for site management and other Server-only APIs):

```bash
export TF_ACC_SERVER=1
make test-acceptance-server
```

Site resource acceptance tests (`tableau_site`) are skipped unless `TF_ACC_SERVER=1` is set, because creating sites is a Server capability.

### Environment variables

| Variable | Description |
|----------|-------------|
| `TABLEAU_SERVER_URL` | Full URL of Tableau Cloud or Server (e.g. `https://10ax.online.tableau.com`) |
| `TABLEAU_SERVER_VERSION` | REST API version string expected by the provider (e.g. `3.21`) |
| `TABLEAU_SITE_NAME` | Site contentUrl (subdomain / site path). Empty string for Server default site |
| `TABLEAU_PERSONAL_ACCESS_TOKEN_NAME` | PAT name |
| `TABLEAU_PERSONAL_ACCESS_TOKEN_SECRET` | PAT secret |
| `TF_ACC` | Set to `1` to enable acceptance tests |
| `TF_ACC_SERVER` | Set to `1` to enable Server-only tests (sites, etc.) |

Username/password auth is also supported via `TABLEAU_USERNAME` / `TABLEAU_PASSWORD` if you prefer not to use a PAT.

## CI secrets (GitHub Actions)

### Cloud acceptance (`Acceptance` workflow → Cloud job)

Configure these repository secrets (Settings → Secrets and variables → Actions):

| Secret | Maps to |
|--------|---------|
| `TEST_TABLEAU_HOST` | `TABLEAU_SERVER_URL` |
| `TEST_TABLEAU_SITE_NAME` | `TABLEAU_SITE_NAME` |
| `TEST_TABLEAU_SERVER_VERSION` | `TABLEAU_SERVER_VERSION` |
| `TEST_TABLEAU_PERSONAL_ACCESS_TOKEN_NAME` | `TABLEAU_PERSONAL_ACCESS_TOKEN_NAME` |
| `TEST_TABLEAU_PERSONAL_ACCESS_TOKEN_SECRET` | `TABLEAU_PERSONAL_ACCESS_TOKEN_SECRET` |

Use a dedicated CI site on your Developer Program sandbox (or another Cloud site). Create a Personal Access Token for a user with sufficient permissions on that site.

### Server acceptance (optional)

Only needed to run site / Server-only tests in CI:

| Secret | Maps to |
|--------|---------|
| `TEST_TABLEAU_SERVER_HOST` | `TABLEAU_SERVER_URL` |
| `TEST_TABLEAU_SERVER_SITE_NAME` | `TABLEAU_SITE_NAME` |
| `TEST_TABLEAU_SERVER_VERSION` | `TABLEAU_SERVER_VERSION` |
| `TEST_TABLEAU_SERVER_PERSONAL_ACCESS_TOKEN_NAME` | `TABLEAU_PERSONAL_ACCESS_TOKEN_NAME` |
| `TEST_TABLEAU_SERVER_PERSONAL_ACCESS_TOKEN_SECRET` | `TABLEAU_PERSONAL_ACCESS_TOKEN_SECRET` |

If these are unset, the Server job skips cleanly.

## Workflows

| Workflow | File | Purpose |
|----------|------|---------|
| **CI** | `.github/workflows/ci.yml` | Unit tests + docs check (no secrets) |
| **Acceptance** | `.github/workflows/acceptance.yml` | Live Cloud (and optional Server) acceptance tests |
| **Release** | `.github/workflows/release.yml` | GoReleaser on `v*` tags |
