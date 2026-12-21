# Aeterna Config guidelines

## Package-specific rules

In `src/aeterna/config/`, `core.py` owns providers, merging, snapshots, and binding;
`errors.py` defines public configuration errors; `__init__.py` exports the API.

- Apply `ConfigurationLimits` during provider merging and direct snapshot construction.
  Reject unsupported value types instead of retaining mutable application objects.
- Require non-empty string mapping keys without `:`. An empty read path refers to the
  current view. Preserve fully qualified paths in diagnostics and section provenance;
  keep rejected values and raw conversion errors out of error messages.

## Documentation and focused verification

References (repository root): `docs/configuration.rst`, `docs/api/configuration.rst`,
and `docs/api/errors.rst` for public errors.

Run `uv run pytest tests/test_config.py` from the repository root.
