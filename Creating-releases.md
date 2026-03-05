## GitHub
On your GitHub repository home-page you'll find **Releases** in the right-hand side-panel: -

<img width="324" height="147" alt="Screenshot 2026-02-20 at 14 36 00" src="https://github.com/user-attachments/assets/64e4f25b-0d0a-403f-bf23-2e4aaa2976d0" />

Click on the **Create a new release** link to be taken to the **New Release** page.

From here: -

1. Provide a suitable **Tag** and the **Target** (branch) the tag should be applied to. Ideally your repository's *default branch* is the designated **trunk**, or **main**, so this will be set automatically. But you can also select a recent commit if you want to apply the tag to an early code revision. For official releases we always tag the trunk.
2. Give your release a **Release title** (e.g. `"February bug fix"`)
3. Provide further (more detailed notes) in the **Release notes** section or click **Generate release notes**, which will try and produce a summary of changes since the last release.
4. If the release is a pre-release (sadly GitHub cannot determine this from the tag you provide) click the **Set as a pre-release** checkbox.
5. Finally, hit the **Publish release** button.

### Release action
No all repositories will have a _release action_, those that are end-user applications or utilities that do not benefit from _packaging_ might not.

Repositories that automatically build and release code (based on you creating a release) will
employ a **Release** action in the repository's `.github/workflows` directory. For Python packages
this action will typically build the package and then automatically upload it to PyPI.
The action file will usually be called `release.yaml`: -

```yaml
---
name: Release

on:
  release:
    types:
    - published

[...]
```
