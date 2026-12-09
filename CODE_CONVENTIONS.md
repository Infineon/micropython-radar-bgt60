# Code conventions

CI checks linting and formatting with [Ruff](https://docs.astral.sh/ruff/) (see [ruff.toml](ruff.toml)) and spelling with `codespell`. Run `ruff check` and `ruff format` locally before opening a pull request.

- Use four spaces for indentation in new Python code. Avoid unrelated formatting changes to existing code.
- Use `snake_case` for functions and variables, `CapWords` for classes, and `UPPER_SNAKE_CASE` for constants. Preserve existing public API names for compatibility; name new APIs with `snake_case`.
- Keep code compatible with MicroPython and avoid unnecessary dependencies or memory-heavy approaches.
- Add or update docstrings for public functionality; use comments to explain non-obvious behavior or hardware workarounds.
- Include a practical test or example when adding or changing behavior.
