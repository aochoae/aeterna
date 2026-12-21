# Repository Guidelines

## Project purpose and package boundaries

Aeterna is a Python 3.12+ async-first framework for layered configuration,
explicit dependency injection (DI), and predictable application lifecycle management.
Configuration and DI work independently of the runtime; integrations belong in
application code or separate adapters (e.g., FastAPI, gRPC, secret stores, schedulers).

The repository is a `uv` workspace. The root is an aggregate development project
(`tool.uv.package = false`), and `packages/` contains five installable distributions:

| Distribution | Purpose | Runtime dependencies |
| --- | --- | --- |
| `aeterna-config` | Layered, immutable configuration and typed binding | Standard library only |
| `aeterna-di` | Explicit async DI, scopes, lifetimes, and cleanup | Standard library only |
| `aeterna-config-yaml` | Optional YAML configuration provider | `aeterna-config`, PyYAML |
| `aeterna-runtime` | Composition, lifecycle, and hosting | `aeterna-config`, `aeterna-di` |
| `aeterna` | Metadata-only convenience distribution | All four component packages |

Enforce this dependency direction in both imports and package metadata. The core
packages must not import other Aeterna packages or acquire third-party runtime
dependencies. Within Aeterna, the YAML adapter may import only `aeterna.config`;
the runtime may import only `aeterna.config` and `aeterna.di`. Keep PyYAML isolated
in the YAML adapter. The meta-package contributes no Python modules.
All distributions use Hatchling and include a `py.typed` marker
in the shared namespace. Keep versions synchronized across the root and all package
manifests, and keep `uv.lock` synchronized with dependency metadata.

## Repository structure

- `packages/*/src/aeterna/`: implementation; each component exports its public API
  from `__init__.py` and keeps implementation details in focused modules.
- `packages/*/AGENTS.md`: package-specific contracts, source layout, and focused checks.
- `README.md`, `packages/*/README.md`, and `pyproject.toml` manifests: distribution
  descriptions, installation, and dependencies.
- `tests/`: pytest coverage for component contracts, package boundaries, and metadata.
- `docs/`: Sphinx guides and API reference; use the guides as the behavior reference.
- `tools/benchmark.py`: informational `pyperf` benchmarks, not a performance gate.
- `.github/workflows/quality-assurance.yml` and `.github/workflows/publish.yml`:
  CI and PyPI release validation. `.readthedocs.yaml` and `sonar-project.properties`: documentation
  and SonarQube configuration.

Do not manually edit or commit generated/local files: `dist/`, `build/` (including
package-level directories), `docs/_build/`, virtual environments, caches, coverage
reports, bytecode, or IDE files. Never commit credentials, `.env` files, or secrets.

## Core contracts

### Configuration

- Load providers with a stable `name` and async `load()` in registration order
  during `ConfigurationBuilder.build()`. Later mappings merge recursively; later
  scalars, lists, tuples, and `None` replace earlier values.
- Keep snapshots, section views, and `as_mapping()` immutable. Reads never reload
  providers. Preserve colon-delimited paths and provenance through `source()`.
- `get(path, default=None)` returns the default for absent paths or traversal through
  a scalar; `require()` raises for absent paths. Both raise for malformed paths.
  `contains()` returns `False` for absent or malformed paths. Explicit `None` is a
  present value, including in section views.
- Keep environment parsing explicit (`__` nesting by default, prefix and case controls,
  strings until binding); reject empty segments and normalized key collisions.
- Keep `Configuration.bind()` strict: support only documented annotation targets;
  reject unknown dataclass fields and unsupported annotations.
- Enforce configuration depth and node limits. Never expose configuration values,
  secrets, or raw conversion exceptions in provider or binding errors. Unexpected
  provider failures become sanitized `ProviderError`; safe invalid data errors may
  be reported as `MergeError`.
- The YAML adapter uses `asyncio.to_thread`; accept one mapping document or an empty
  document, reject invalid roots, multiple documents, duplicate keys, and limit
  violations, and preserve the configuration error boundary.

### Dependency injection

- Compose explicitly: mutate `ServiceCollection`, then build an immutable
  `ServiceProvider`. Keys are types; resolution is async and annotation-driven.
  `try_get` is optional resolution; `get` reports missing keys.
- `SINGLETON` is provider-wide, `SCOPED` requires an explicit `ServiceScope`, and
  `TRANSIENT` creates a new value per resolution.
- Validate duplicates, constructor annotations, missing dependencies, cycles, and
  singleton-to-scoped captive dependencies at build time. Declared factory
  dependencies validate the graph but are not factory arguments; factories resolve
  through `ServiceResolver`. Undeclared factory dependencies are allowed and fail
  on resolution if unavailable.
- Ownership is opt-in (`owns_instance=True`). Only owned singleton and scoped
  instances are cleaned up by their provider or scope, in reverse acquisition order.
  Support sync/async context managers and `aclose()`/`close()`; reject owned transients
  at build time.
- Closing a provider or scope rejects new resolutions, waits for in-flight activations,
  releases caches, and is idempotent. Cleanup survives caller cancellation; cancellation
  during cleanup is a framework error in the resulting exception group.
- Preserve single-instance concurrent singleton activation and diagnose cross-task
  dependency cycles instead of deadlocking. Do not introduce implicit container behavior.

### Runtime and hosting

- `ApplicationBuilder.build()` loads configuration, invokes service configurators,
  registers `Configuration` and `CancellationToken`, validates DI, and returns an
  `Application` with an immutable provider, context, hooks, and hosted-service registrations.
- Preserve runtime-owned state transitions: `CREATED` → `STARTING` → `RUNNING` →
  `STOPPING` → `STOPPED`, or `FAILED` on failure. `context.state` is read-only to
  application code.
- Start lifecycle hooks in registration order, then singleton hosted services in
  registration order. Supervise hosted `run()` tasks through `run()` or `wait()`;
  unexpected return raises `HostedServiceError`.
- Shutdown requests cancellation, stops hosted services and then hooks in reverse
  order, waits for running tasks, and closes the provider. Use one shutdown deadline
  (30 seconds by default, configurable via `use_shutdown_timeout()`); identify stalled
  components and preserve cleanup failures in exception groups.
- Startup failure or cancellation cleans up only started components. `run()` and
  direct `stop()` complete graceful cleanup before reporting caller cancellation,
  subject to the shutdown deadline. On timeout, preserve the single ordered cleanup
  operation, observable through `wait_for_cleanup()` or a later `stop()`. `stop()` is
  idempotent.
- `aeterna.runtime.run()` owns the event loop (`asyncio.run`) and supported SIGINT/SIGTERM
  handling. Embedded hosts own their loop, signals, and server lifecycle. They await
  `build()`, `start()`, `wait()` while hosted services run, and `stop()` during shutdown.
  `exit_code()` is only a mapping helper; `run()` does not call it.
- Keep library logging quiet by default (`aeterna.runtime` logger with `NullHandler`);
  applications configure logging.

## Coding and change rules

- Use Python 3.12-compatible syntax, type annotations, four-space indentation, UTF-8,
  LF newlines, direct English docstrings, and lines of at most 100 columns. Follow
  Ruff rules `E`, `F`, `I`, `UP`, `B`, and `ASYNC`.
- Use `PascalCase` for classes, `snake_case` for functions/methods/variables, and
  `UPPER_CASE` for constants. Prefer standard-library types and non-blocking async APIs.
- Use public imports across package boundaries (`aeterna.config`, `aeterna.di`,
  `aeterna.config_yaml`, `aeterna.runtime`). Export intentional public additions in
  the relevant `__init__.py`.
- Do not introduce global state. Preserve public contracts unless the requested change
  explicitly revises them.
  Update affected tests, Sphinx guides and API reference, relevant README examples,
  package metadata if necessary, and `uv.lock` for dependency changes.

## Testing and verification

Use pytest (`asyncio_mode = "auto"`) with `tests/test_*.py` files and
`test_<behavior>` names. Cover affected contracts, including error paths, concurrency,
cleanup, cancellation, and package boundaries where relevant. Do not weaken
architecture-boundary or secret-safety tests.

Run focused tests first (see each package's `AGENTS.md`), then use the locked workspace
from the repository root for full implementation verification:

```bash
uv sync --locked
uv run pytest
uv run pytest --cov=aeterna --cov-report=term-missing --cov-report=xml --cov-fail-under=95
uv run ruff check .
uv run ruff format --check .
uv run mypy
uv sync --locked --group docs
uv run python -m sphinx -W --keep-going -b html docs docs/_build/html
```

`uv run mypy` checks production packages in strict mode, not `tests/`. Format with
`uv run ruff format .` (or limit it to the changed files). Run informational benchmarks
with `uv run python tools/benchmark.py`.

CI tests Python 3.12, 3.13, and 3.14 on Ubuntu, macOS, and Windows, enforces 95%
coverage with branch measurement enabled, audits dependencies, and builds all five
distributions. Dependency audit command:

```bash
uv tool run --from "pip-audit==2.10.0" pip-audit --strict
```

Build checks use `uv run python -m build --sdist --wheel packages/<package>` for each
workspace member. CI smoke-tests both wheels and sdists independently in fresh
virtual environments, constraining sibling dependencies to the built artifacts.
For release validation, install each wheel and sdist in a separate fresh environment;
verify versions, public imports, component `py.typed` markers,
and meta-package dependency installation. The release workflow validates artifacts
before publishing components, then the meta-package. Keep built artifacts out of
version control.

Read the Docs builds with warnings treated as errors on Python 3.12; SonarQube
consumes `coverage.xml`. `pyproject.toml` and the CI workflows define the exact
tool configuration and checks.

## Instructions for AI coding agents

1. Before editing, read the relevant package `AGENTS.md`, guide, and source. Check
   `git status` when Git commands are permitted by the task. Preserve unrelated
   user changes and respect any task-specific restrictions.
2. Keep modifications within the requested scope; choose the smallest appropriate
   package and follow the contracts and change rules above.
3. Run verification proportionate to the change. For implementation changes, run
   the full test, coverage, lint, formatting, type, documentation, and package-build
   checks before handoff. Audit dependency changes. For documentation-only changes,
   use relevant checks without unnecessary builds.
4. Report changes, verification commands and results, and any checks that could not
   run. Never use destructive repository commands or modify generated artifacts to
   make checks pass.
