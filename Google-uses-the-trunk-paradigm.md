Google has one repository, their [monorepo].

> A monorepo is a specific Trunk-Based Development implementation where the organization in question puts its source for all applications/services/libraries/frameworks into one trunk and forces developers to commit together in that trunk - atomically.

Trunk-based development not only works, but it *can* handle significant needs. Here are some stats for Google's repository (2016): -

- Custom revision control system ([Piper])
- One billion files (86TB)
- 2 billion lines of code in 9 million source files
- On average 25,000 developers make 16,000 commits on a working day
- In 2014 15 million lines of code in 250,000 files were changed every week
- The vast majority of users work on the latest code
- Immediately after any commit, the new code is visible to, and usable by, all other developers
- [Feature flags] are a key design strategy
- The testing infrastructure initiates a rebuild of all affected dependencies on almost every change
- All code is reviewed before being committed to the repository

---

[feature flags]: https://trunkbaseddevelopment.com/feature-flags/
[monorepo]: https://cacm.acm.org/research/why-google-stores-billions-of-lines-of-code-in-a-single-repository/
[piper]: https://en.wikipedia.org/wiki/Piper_(source_control_system)
