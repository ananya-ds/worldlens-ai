# ADR-001: Python 3.12 and uv

- Status: Accepted
- Date: 2026-12-12
- Decision owners: WorldLens AI project

## Context

WorldLens requires a reproducible Python development environment for its agent runtime, API, data processing, retrieval, evaluation, and application layers.

The project must support reliable dependency resolution, consistent local development, automated testing, and reproducible builds.

## Decision

Use:

- Python 3.12 as the project's supported Python version.
- uv as the exclusive Python project and dependency manager.
- pyproject.toml as the central project and dependency configuration.
- uv.lock as the committed dependency lockfile.
- src/ layout for the Python package.
- Ruff for linting and formatting.
- pytest for automated testing.

## Alternatives considered

### pip and requirements.txt

Not selected because the project will use a unified project and lockfile workflow through uv.

### Poetry

Not selected because uv already provides the required environment, dependency, locking, and build workflows.

### Conda

Not selected because the project does not currently require Conda-specific environment management.

### Python 3.13

Not selected as the initial baseline. Python 3.12 provides a conservative compatibility target for the planned AI ecosystem.

## Consequences

Positive:

- Reproducible dependency installation.
- Faster environment and dependency management.
- Centralised project configuration.
- Consistent developer and CI workflows.
- Clear package and build management.

Trade-offs:

- Dependencies must be checked for Python 3.12 compatibility.
- Developers must use uv rather than mixing package managers.
- Lockfile updates must be reviewed and committed.

## Engineering rules

- Use `uv add` to introduce runtime dependencies.
- Use `uv add --dev` for development dependencies.
- Use `uv remove` to remove dependencies.
- Use `uv sync` to synchronise environments.
- Use `uv run` to execute commands.
- Use `uv lock` to update dependency resolution.
- Commit pyproject.toml and uv.lock.
- Do not use pip for project dependency management.
- Do not introduce requirements.txt.

## Validation

The decision is validated when:

- Python 3.12 is active in the project environment.
- uv sync completes successfully.
- uv run can execute the WorldLens package.
- The project can be built reproducibly.
- CI can install dependencies from the lockfile.

## Revisit conditions

Reconsider the Python baseline if a critical dependency requires a newer supported version or if the Python ecosystem introduces a material compatibility or security concern.
