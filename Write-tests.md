I get it, not many developers regard testing as something glamorous or rewarding. After all - testing doesn't add any new features that the end-user will notice. The benefits are often hidden, mainly resulting in improved *quality*, and the reduction of long-term development costs. But do not underestimate the time it takes to produce (and maintain) a useful suite of software tests.

> **Quality is free, but only to those who are willing to pay heavily for it.** *~T. DeMarco and T. Lister*

1. **Write some tests**
   - [pytest] is good for python
   - [junit] might be a good choice for Java
2. **Use a coverage tool** to identify the areas of code that are not tested
   - [coverage] is good for Python
   - [JaCoCo] might be a good tool for Java
2. **Run them all the time** by adding them to your [continuous integration](./Continuous-integration) process so they run every time anything is changed

Finally, for some inspirational thoughts on testing, take a look at our [thoughts on testing](./Thoughts-on-testing) page.

---

[coverage]: https://coverage.readthedocs.io
[jacoco]: https://github.com/jacoco/jacoco
[junit]: https://junit.org
[pytest]: https://docs.pytest.org/en/stable/getting-started.html
