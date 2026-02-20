> If you're feeling particularly diligent and adventurous consider using an automated tool to create a software release.

## GitHub
On your repository home-page you'll find **Releases** in the right-hand side-panel: -

<img width="324" height="147" alt="Screenshot 2026-02-20 at 14 36 00" src="https://github.com/user-attachments/assets/64e4f25b-0d0a-403f-bf23-2e4aaa2976d0" />

Click on the **Create a new release** link to be taken to the **New Release** page. From here you simply have to provide a suitable tag and the target **branch** the tag should be applied to. Ideally your repository's *default branch* is the designated **trunk**, so this will be set automatically. But you can also select a recent commit if you want to apply the tag to an early code revision.

Give your release a title (e.g. **"February bug fix"**) and then provide a more detailed set of **Release notes**.

If the release should be interpreted as a pre-release (sadly GitHub cannot determine this from the tag you provide) click the **Set as a pre-release** checkbox before hitting the **Publish release** button.

### Release action
If you want to run a CI workflow when you make a release you can add the following to your GitHub workflow file: -

```yaml
on:
  release:
    types:
    - published
```
