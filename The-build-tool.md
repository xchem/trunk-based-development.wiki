# Approved build tool
Across our repositories we should use [uv] as the official build tool.

1. If it's a new repository start using it from day 1.
2. If you are not using `uv` there is a migration command `uvx migrate-to-uv`

`uv`: -

- Builds Python projects (`uv build`)
- Can create environments (`uv env`)
- Can run your project commands without worrying about the environment (`uv run mycommand`)
- Can install Python (into the environment) with a `.python-version` file
- Is _fast_
- Is widely adopted

## Installation
[uv] is available on PyPI but it can also be installed directly (it is written in Rust not Python anyway): -

```
curl -LsSf https://astral.sh/uv/install.sh | sh
```

- See https://docs.astral.sh/uv/getting-started/installation/

---

[uv]: https://docs.astral.sh/uv/
