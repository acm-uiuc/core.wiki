This guide walks you through setting up the Core Platform for local development.

## Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| **Node.js** | >=24.0.0 <25.0.0 | Use [nvm](https://github.com/nvm-sh/nvm) or [fnm](https://github.com/Schniz/fnm) to manage versions |
| **Yarn** | 1.22.x | Included via `corepack enable` with Node.js 24 |
| **Docker** | Latest | Required for `make build` (production builds only) |
| **AWS CLI** | v2 | Required for getting credentials to access AWS |
| **Terraform** | Latest | Required for deployment only |
| **Git** | Latest | |

## Recommended Setup

**Native macOS/Linux or WSL on Windows** is the recommended development environment.

> A VS Code dev container (`.devcontainer/`) exists in the repo as an alternative, but native or WSL is preferred for performance and reliability.

### Windows Users

Install [WSL 2](https://learn.microsoft.com/en-us/windows/wsl/install) and work from within the WSL filesystem. All commands below assume a Unix shell.

## Clone & Install

```bash
git clone https://github.com/acm-uiuc/core.git
cd core
make install
```

`make install` runs `yarn`, which installs dependencies for all workspaces (`src/api`, `src/ui`, `src/archival`, `src/linkryEdgeFunction`).

## Environment Setup

Copy the sample environment file:

```bash
cp .env.sample .env
```

The `.env` file contains the following variables:

| Variable | Description | Default |
|----------|-------------|---------|
| `RunEnvironment` | API runtime environment (`dev`, `prod`). Use `dev` for local development. | `"dev"` |
| `VITE_RUN_ENVIRONMENT` | Frontend environment flag. `local-dev` bypasses auth and points to the local API. | `"local-dev"` |
| `AWS_REGION` | AWS region for SDK calls. | `us-east-2` |

For most local development, the defaults from `.env.sample` work as-is — just set `JwtSigningKey` to any random string.

## Running Locally

```bash
make local
```

This starts both the API and UI dev servers concurrently:

- **UI**: http://localhost:5173/
- **API**: http://localhost:8080/

The UI hot-reloads on file changes. The API restarts automatically on changes.

### Running UI Against the QA API

If you only need to work on the frontend and want to use the deployed QA backend instead of running the API locally:

```bash
yarn workspace infra-core-ui run dev:aws
```

This starts the UI pointed at the QA API (`core.aws.qa.acmuiuc.org`). You will need to authenticate with your Microsoft account.

## AWS Authentication

For deploying or running live integration tests, you need AWS credentials:

```bash
aws configure sso
```

When prompted:

- **SSO URL**: `https://acmillinois.awsapps.com/start/#`
- **SSO Region**: `us-east-1`
- Select the appropriate account (`acmqa` for QA, `acmprod` for production)

Then export the profile:

```bash
export AWS_PROFILE=<profile-name-returned-by-aws-cli>
```

Verify authentication:

```bash
aws sts get-caller-identity
```

## Running Tests

### Unit Tests

```bash
make test_unit
```

Runs linting, Prettier checks, Terraform validation, and unit tests for both API and UI.

### End-to-End Tests

```bash
make test_e2e
```

Runs Playwright browser tests. This will install Playwright browsers on first run. Requires AWS authentication (see above).

### Live Integration Tests

```bash
make test_live_integration
```

Runs tests against the deployed QA environment. Requires AWS authentication (see above).

## Building for Production

```bash
make build
```

This builds all workspaces and packages Lambda functions in a Docker container targeting `linux/arm64`. The output goes to `dist/` (API) and `dist_ui/` (frontend). Docker must be running.

## Common Issues

### `make install` fails with engine check errors
Ensure you're running Node.js >=24.0.0 <25.0.0. Check with `node --version`.

### Port 5173 or 8080 already in use
Another process is using the port. Kill it or change the port. Check with `lsof -i :5173` or `lsof -i :8080`.

### `make build` fails with Docker errors
Ensure Docker is running. The build uses `--platform linux/arm64/v8`, which requires Docker with ARM emulation on x86 machines. If needed, run: `docker run --rm --privileged multiarch/qemu-user-static --reset -p yes`

### Terraform errors during `make test_unit`
Unit tests validate Terraform files. Run `make init_terraform` first if you haven't initialized Terraform locally.

### Live integration tests fail with auth errors
Ensure you have an active AWS SSO session. Re-run `aws sso login --profile <your-profile>` if your session expired.
