# AGENTS.md

Guidance for AI coding agents working in this repository.

## Repository status

This repository currently contains only an MIT `LICENSE` file (initial commit). There is no application source code, package manifests, Docker configuration, CI workflows, or README yet.

## Cursor Cloud specific instructions

### Services

No services are defined. There is nothing to start, stop, or health-check until application code and infrastructure config are added.

### Dependency refresh

The VM update script is a no-op (`true`) because there are no project dependencies to install. When manifests are added (e.g. `package.json`, `requirements.txt`, `go.mod`), update the update script in `.cursor/environment.json` or via the SetupVmEnvironment flow to run the appropriate install command.

### Lint / test / build / run

No lint, test, build, or run commands exist yet. After adding a stack, document the standard commands here and in `README.md`. Typical locations to check:

- **Node.js**: `package.json` scripts (`npm run lint`, `npm test`, `npm run dev`)
- **Python**: `pyproject.toml`, `Makefile`, or `tox.ini`
- **Go**: `Makefile`, `go test ./...`
- **Docker**: `docker-compose.yml` for multi-service local dev

### Git

- Default branch: `main`
- Remote: `origin` → `github.com/silaenhaxx/cursor`
- Feature branches for agent work should use the `cursor/<descriptive-name>-39e4` naming pattern.

### VM toolchain (available without repo-specific setup)

The cloud VM provides common development tools out of the box (Node.js, pnpm, Python, Go, Rust). Docker is not installed in the default VM image. Re-scan this section after the first real application commit.
