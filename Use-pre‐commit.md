**pre-commit** is a utility that adds Git commit _hooks_ that can be used to run tools prior to actually committing changes to the upstream repository. This can be extremely valuable because it can be used to prevent commits form breaking the build. Often this entails running linting tools (like `ruff` or `ty` for example). You can add `pre-commit` to your `pyproject.toml` and then provide a suitable `.pre-commit-config.yaml` in your project root. This file defines what tools will run when the user commits changes.

The following `pre-commit-config.yaml` will run some really useful formatting tools that ensures trailing whitespace is stripped, line endings are consistent, amongst several other checks. It also runs `ruff` (a very fast Python linter) and `ty` (a very fast Python type checker like `mypy`).

```yaml
---
minimum_pre_commit_version: 4.5.1

repos:

# pre-commit hooks
# ----------

# Standard pre-commit rules
- repo: https://github.com/pre-commit/pre-commit-hooks
  rev: v6.0.0
  hooks:
  - id: check-case-conflict
  - id: check-docstring-first
  - id: check-executables-have-shebangs
  - id: check-shebang-scripts-are-executable
  - id: check-toml
  - id: detect-private-key
  - id: end-of-file-fixer
  - id: trailing-whitespace
    args:
    - --markdown-linebreak-ext=md

# Ruff
- repo: https://github.com/astral-sh/ruff-pre-commit
  rev: v0.15.6
  hooks:
  - id: ruff-check
    args:
    - --fix
  - id: ruff-format

# ty type checker.
# Astral's ty is still in pre-release but it's fast (and appears good).
# They don't currently support pre-commit but have suggested that
# it can run locally. The following reproduces what we see by running (ty check).
# Inspired by https://github.com/astral-sh/ty/issues/269
- repo: local
  hooks:
  - id: ty-check
    name: ty check
    entry: uv run ty check
    language: system
    pass_filenames: false
    always_run: true
```

- See https://pre-commit.com

