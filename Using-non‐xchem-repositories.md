It's perfectly reasonable that applications we create will, at some point, rely on code (packages, libraries) that are not authored or owned by us. It's also important to recognise that it's impossible to ask those who who do not work for us to comply with any process we define here.

Continuing to rely on code written by *some-one else* comes with considerable risk. Ideally, if we are using *external* repository we use a **tag** (like `2.0.7`) so that we can obtain a consistent copy of the code over time. Other forms of reference include a **hash** (like `0c708f`) or a **branch** (like `main`). Branches are not a good way to refer to source code. Regardless, none of these forms of reference are safe: -

- Tags can be deleted (and moved)
- Repository content can be re-written (rendering pre-existing hashes to become invalid)
- Branch content can change
- Repositories can de deleted

Nevertheless there is a simple mechanism we can use to manage external (non-xchem) repositories - *forking*. Forking a repository is essentially creating a new repository that is a copy of another.

All public git repositories can be forked.