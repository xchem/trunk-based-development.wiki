Tags (applied to the trunk) should follow one of two styles.

- **Semantic**
- **Calendar**

## Semantic (2.0.0) tags
These tags consist of three numbers referred to as **MAJOR**, **MINOR**, and **PATCH**. The style also describes pre-release version styles and is well documented at [semver.org].

**Examples**

- `1.0.0`
- `1.0.1-alpha.1`

**Why would you use this style?**

1. When the resultant software is a _utility_ or _package_ that is expected to be used by other tools or applications
2. When your software produces distinct features that, importantly, support backwards compatibility with each new release but, where this cannot be guaranteed such _breaking changes_ can be signalled by incrementing the MAJOR value
3. If do not know which style to use

## Calendar tags
These tags (typically) consist of a year, month, and a revision or patch number to distinguish different software releases in the same month, and we recommend an ISO 8601 style for the year and month.

**Examples**

- `2026.01.1`

**Why would you use this style?**

1. When every change could be a breaking change
2. When your software is an _application_, as opposed to a utility or tool, i.e. something that is not typically used by other software tools or applications e.g. and end-user application. Operating systems and applications (like Microsoft Word) use this style

---

[semver.org]: https://semver.org