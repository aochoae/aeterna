# Aeterna meta-package guidelines

## Package-specific rules

- `src/aeterna/py.typed` is the only file this distribution contributes to the namespace.
  Put any implementation or public API in the appropriate component instead.
- Keep the four component dependencies in `pyproject.toml` within the shared compatible
  major-version range; do not introduce additional direct dependencies.
- Keep `README.md` limited to installation and navigation to component public APIs.

## Focused verification

From the repository root, run `uv run pytest tests/test_architecture.py`.
When changing the manifest, run `uv run python -m build --sdist --wheel packages/aeterna`.
