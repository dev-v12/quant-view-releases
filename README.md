# QuantView releases

Builds of QuantView for macOS (Apple Silicon), Windows and Linux. Install and update them
with V12 Launcher ([dev-v12/v12-launcher](https://github.com/dev-v12/v12-launcher)).

QuantView's code is kept elsewhere. This repository holds only the workflow that builds it
and the releases it publishes.

## Publishing a version

1. Set the version in QuantView's `Cargo.toml` (`[workspace.package]`), commit, and tag it
   in Bitbucket: `git tag v0.2.0 && git push origin v0.2.0`.
2. Here, open **Actions → Release → Run workflow**, enter `0.2.0`, and run it. Or:
   ```sh
   gh workflow run release.yml -R dev-v12/quant-view-releases -f version=0.2.0
   ```
3. About 15 minutes later the release appears under **Releases**, with
   `latest.json` signed by the launcher's key. Launchers and QuantView's update check see it
   within the hour.

To try a build without publishing it, untick **Publish** (or pass `-f publish=false`). To
build a branch instead of a tag, give `ref`, e.g. `-f ref=phase-2`.

## Secrets

| Secret | What it is |
|---|---|
| `BITBUCKET_REPO` | Where the code is: `git@ssh.bitbucket.org:<workspace>/<repo>.git` |
| `BITBUCKET_SSH_KEY` | Private half of the read-only access key on the QuantView repository in Bitbucket |
| `UPDATE_SIGNING_KEY` | The launcher's signing key, the same for every app |
