# Aeterna Config YAML guidelines

## Package-specific rules

`YamlProvider` and its parser safeguards live in `src/aeterna/config_yaml/__init__.py`.

- Keep the duplicate-key loader based on `yaml.SafeLoader`. Read at most `max_bytes + 1`
  bytes, and enforce document, alias, depth, and parsed-node limits before constructing
  the configuration tree.
- Require positive integer `max_bytes` and `max_aliases` (not booleans); retain immutable
  `ConfigurationLimits` integration, default UTF-8 encoding, and `yaml:<path>` names.
- Use configuration package errors rather than adapter-specific public exceptions.
  Preserve the builder's sanitized parser/I/O error boundary; never expose file content.

## Documentation and focused verification

References (repository root): `docs/configuration.rst` (YAML files and configuration limits),
`docs/api/yaml.rst`, and this package's `README.md`.

Run `uv run pytest tests/test_yaml.py` from the repository root.
