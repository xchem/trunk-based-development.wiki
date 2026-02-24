It's perfectly reasonable that applications we create will, at some point, rely on code (packages, libraries) that are not authored or owned by us. It's also important to recognise that it's impossible to ask those who who do not work for us to comply with any process we define here.

Continuing to rely on code written by *some-one else* comes with considerable risk. Ideally, if we are using *external* repository we use a **tag** (like `"2.0.7"`) so that we can obtain a consistent copy of the code over time. Other forms of reference include a **hash** (like `"0c708f"`) or a **branch** (like `"main"`). Branches are not a good way to refer to source code.

Regardless, none of these forms of reference are safe: -

- Tags can be deleted (and moved)
- Repository content can be re-written (rendering pre-existing hashes to become invalid)
- Branch content can change
- Repositories can de deleted

Nevertheless there is a simple mechanism we can use to manage external (non-xchem) repositories - *forking*. Forking a repository is essentially creating a new repository that is a copy of another.

All public git repositories can be forked.

## A working relationship
Creating a restrictive process can stifle creativity. But there's no point in being creative if you cannot rely on running the experiment you ran today tomorrow. By all means use whatever code you feel comfortable with to obtain your first results. If you need constant updates from the developer then relying on a **branch** rather than a **tag** will be sufficient. But, if you want reproducibility you must take control of the code. We do that via a simple : -

1. [Forking] the external repository into `xchem`, copying all branches, not just the default.
2. Switch to using the forked repository, which we tag if one is already available.
3. If we need to use changes in the original (*upstream*) repository we ask the author to tag that change and then [synchronise] our fork with theirs.

---

[forking]: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo#forking-a-repository
[synchronise]: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork
