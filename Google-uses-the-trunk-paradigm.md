Google has one repository, thier [monorepo].

> A monorepo is a specific Trunk-Based Development implementation where the organization in question puts its source for all applications/services/libraries/frameworks into one trunk and forces developers to commit together in that trunk - atomically.

Trunk-based development not only works, but it *can* handle significant needs. Here are some stats for Google's repository: -

- Custom revision control system
- One billion files (86TB)
- 2 billion lines of code in 9 million source files
- 25,000 developers making 16,000 commits on a working day
- In 2014 15 million lines of code in 250,000 files were changed every week

---

[monorepo]: https://cacm.acm.org/research/why-google-stores-billions-of-lines-of-code-in-a-single-repository/