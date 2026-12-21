# Aeterna Runtime guidelines

## Package-specific rules

In `src/aeterna/runtime/`, `application.py` owns async lifecycle and supervision,
`hosting.py` owns the synchronous entry point, and `errors.py` defines public runtime
errors. `__init__.py` exports the API.

- Keep the async `Application.run()` distinct from the module-level `run()` that owns the loop.
- A concurrent stop during startup must prevent transition to `RUNNING` with a closed
  provider. Hosted-service failure must cancel an active async main callback.
- Preserve ordered cleanup after a timeout; never close the provider concurrently with
  unfinished hosted tasks or component cleanup.
- Omit callback exception text from normal logs; raw tracebacks require explicit opt-in
  through `ApplicationBuilder.use_diagnostic_tracebacks(True)` for trusted diagnostics.

## Documentation and focused verification

References (repository root): `docs/lifecycle.rst`, `docs/hosting.rst`, `docs/embedding.rst`,
`docs/api/runtime.rst`, and `docs/api/errors.rst` for public errors.

Run `uv run pytest tests/test_runtime.py tests/test_hosting.py` from the repository root.
