To help prevent faults being submitted to revision control Git provides a large number of client-side [hooks] that can be used to run scripts (or tools) at various stages of the commit cycle. A **pre-commit** hook can be used, for example, to run series of checks on the code before the code gets to the origin. You might want to run your linter in the pre-commit hook to prevent basic problems from breaking the build.

## Pre-commit
Tools exist that help simplify the process. [Pre-commit], for example, is a framework for managing and maintaining multi-language pre-commit hooks. It's [Quick Start] guide is the perfect place to start your repository's pre-commit logic.

You can find a simple configuration file in this repository.

---

[hooks]: https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks
[pre-commit]: https://pre-commit.com
[quick start]: https://pre-commit.com/#quick-start