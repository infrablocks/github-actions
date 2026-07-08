# github-actions

Shared composite GitHub Actions for InfraBlocks CI. Each action lives in its own
root-level directory so it can be referenced directly by path.

## Available actions

- `asdf_install` — installs tools with [asdf](https://asdf-vm.com/) and caches
  the asdf directory, Ruby gems and the Poetry virtualenv.
- `git_crypt_unlock` — decrypts the CI GPG private key with a passphrase,
  imports it and runs `git-crypt unlock` to reveal git-crypt-encrypted files.
- `slack_notify` — posts a build outcome to Slack in bot-token mode, owning
  channel routing centrally (cancelled/skipped runs stay silent; release
  on-hold pings go to `release`; dependabot runs go to `builds-dependabot`;
  human runs go to `team-dev` on failure or `builds` on success).

## Using an action

Reference an action by its directory path and the `v1` tag from a consumer
workflow:

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: infrablocks/github-actions/asdf_install@v1
```

## Releases

`v1` is a **moving tag**. There is no per-release version bump for consumers:
they always track `v1` and pick up the latest fix on their next workflow run,
with no changes needed in their own repositories.

To ship a fix:

1. Merge the change to `main`.
2. Re-point `v1` at the new commit and force-push the tag:

   ```sh
   git tag -f v1
   git push -f origin v1
   ```

## Supply-chain policy

Third-party actions used **inside** these composite actions must be pinned to a
full commit SHA (with a trailing comment noting the human-readable version).
This keeps the trust boundary for external code in this one auditable repo:
consumers trust InfraBlocks, and InfraBlocks vets exactly which upstream commit
runs. Do not use floating tags (`@v4`, `@main`) for third-party actions here.
