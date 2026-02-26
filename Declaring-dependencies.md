Project dependencies must be fully qualified. If you depend on a package or library you should identify the version you need.

## Python
In Python you might use [uv] or [poetry] to declare and manage your dependencies. These are both excellent tools that also produce a "lock file" (`uv.lock` or `poetry.lock`) that represents a _snapshot_ of fully qualified dependencies at the time the lock file was created. You normally check this file into revision control along with your project's source code. The "lock file" locks the dependencies so that all future builds of the code always result in the use of the same packages. Without a lock file the build system will often take the latest package (that satisfies your declaration) and use that. Consequently, without a lock file your project behaviour can change overnight, it may even break tests (usually at the most inconvenient time).

A typical dependency declaration (in `pyproject.toml`) might look like this: -

```toml
dependencies = [
    "jsonschema>=4.23.0,<5",
]
```

In the above we declare we're happy with `jsonschema` v4.23.0 or better (as long as it's not v5 or later).

Without a lock file the build might use v4.23, or v4.24, or v4.25. Each version potentially introducing a change in behaviour. A lock file, created once by the developer, ensures that, even if there is mow a version 4.26, if v4.25 was the most recent revision when the lock file was created, all future builds will use v4.25 (until you re-create the lock file).

Locking your dependencies like this gives you the best chance that your code behaviour (and your tests) is _predicable_.

If you are not using a *lock file* any project dependencies **MUST** be absolute, i.e. you must identify a specific version, like this: -

```toml
dependencies = [
    "jsonschema==4.23.7",
]
```

---

[poetry]: https://python-poetry.org
[uv]: https://docs.astral.sh/uv/
