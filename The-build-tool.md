# Approved build tool
Across our repositories we should use [uv] as the official build tool.

1. If it's a new repository start using it from day 1
2. If you are not using `uv` there is a migration command `uvx migrate-to-uv`
3. The resulting `uv.lock` becomes part of your repository (add it)

`uv`: -

- Builds Python projects (`uv build`)
- Can create environments (`uv venv`)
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

## Use .python-version
Add a `.python-version` to the repository that `uv` can use to also install an appropriate Python. It's a text file that just contains a version number. With `uv` installed you should not need to install any other tools, `uv` will use the `.python-version` file to install the Python version you put in the file (e.g. `3.13`).

- See https://docs.astral.sh/uv/guides/install-python/

---

[uv]: https://docs.astral.sh/uv/
