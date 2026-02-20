**Continuous Integration (CI)** is typically understood by many to mean a daemon process that is watching the source-control repository for changes and verifying that they are correct. Essentially every change to a repository that uses CI should result in the execution of a series of tests (authored by the developers) to ensure the code is always behaving according to its design.

All code repositories should contain some degree of CI and you will need tests to re-assure you that the trunk is not _"broken"_. Remember that trunk-based development requires that the main branch should always have the ability to "go live".

Your main challenge is recognising that CI is not free. It requires significant effort to develop, and maintain. But, if you do manage to create a rich set of tests that can be run automatically they will help you detect any new defects quickly.

## GitHub CI
In GitHub CI is achieved by producing YAML-based descriptions of _jobs_. These are executed, typically when code changes (via a **Push**).

Even this (essentially empty) repository has a CI process, mainly as an example that can be used by others. Take a look at our [lint.yaml], which has one CI **"job"** that has two **"steps"** that **"check-out the code"**, and **"lint"** it.

GitHub has some excellent [documentation] that can help you produce some powerful CI jobs.

---

[documentation]: https://docs.github.com/en/actions
[lint.yaml]: https://github.com/xchem/trunk-based-development/blob/main/.github/workflows/lint.yaml
