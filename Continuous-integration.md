All code repositories should contain some degree of continuous building and, ideally, testing - otherwise known as **Continuous Integration (CI)**. In GitHub this is achieved by producing YAML-based descriptions of _jobs_ that need to be executed when code changes and where actions that have been run can be viewed using the repository **Actions** tab.

Even this (essentially empty) repository has a CI job that runs, mainly as an example that can be used by others. Take a look at our [lint.yaml] as an example, which has one CI **"job"** with two **"steps"** that illustrate **"checking out"**, and **"linting"** the repository code.

GitHub has some excellent [documentation] that can help you produce some powerful build and test jobs.

Your main challenge is to recognise that you not only need to allocate time to develop features, but also test them (continuously).

---

[documentation]: https://docs.github.com/en/actions
[lint.yaml]: https://github.com/xchem/trunk-based-development/blob/main/.github/workflows/lint.yaml
