# Aeterna DI guidelines

## Package-specific rules

In `src/aeterna/di/`, `container.py` owns registration, resolution, and cleanup;
`errors.py` defines public DI errors; `__init__.py` exports the API.

- Freeze `ServiceCollection` after successful `build_provider()`. `try_get()` must not
  hide activation failures for registered services. Preserve resolution paths in cycle errors.
- Factory resolvers are valid only during activation; track child resolutions started before
  the factory returns so cleanup waits for them.
- Drain live scopes before closing provider-owned singletons; continue singleton cleanup
  even if a scope fails. A `close(timeout=...)` timeout leaves one observable cleanup operation;
  retrying close must not start another. Keep detached cleanup failure logs free of secrets.

## Documentation and focused verification

References (repository root): `docs/dependency-injection.rst`, `docs/api/di.rst`,
and `docs/api/errors.rst` for public errors.

Run `uv run pytest tests/test_di.py` from the repository root.
