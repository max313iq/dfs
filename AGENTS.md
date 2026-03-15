# AGENTS.md

## Cursor Cloud specific instructions

### Repository overview

This repository (`dfs`) contains only two files:

- `README.md` — stub readme ("# dfs")
- `ai.sh` — a bash script (cryptocurrency mining script using Docker + GPU). **Do NOT execute this script.**

There is no application code, no package manager, no build system, no test framework, and no dependency files.

### Linting

The only lintable artifact is `ai.sh`. Use `shellcheck ai.sh` to lint it (shellcheck must be installed: `apt-get install -y shellcheck`).

### Testing

There are no automated tests in this repository.

### Running

There is no application to run. `ai.sh` is a cryptocurrency mining script and should NOT be executed in development or CI environments.
