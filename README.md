# dshregistry

Shared CI helper that keeps Altairpaca's DSH plugin entries in [dshworks/awesome-dsh-plugins](https://github.com/dshworks/awesome-dsh-plugins) in sync with each plugin repo.

The registry is a data repo: the source of truth is `data/plugins.json`, and every listed entry must prove a real install path. For our plugins that proof is `package.json#dsh.bundle`, plus a published npm package where one exists. A stale `verifiedAgainst` (e.g. a plugin that now requires DSH 0.3.x but still claims 0.2.x) fails the registry prover, so we refresh it automatically at release time.

## What the sync action does

1. Reads the calling repo's `package.json` and refuses to run if there is no `dsh.bundle` manifest or no `engines.dsh` range.
2. Derives `verifiedAgainst` from the release tag version (falling back to the lower bound of `engines.dsh`).
3. Clones `Altairpaca/awesome-dsh-plugins`, upserts exactly one entry by `repo`, then runs the registry's own `node scripts/validate.mjs` and `node scripts/render.mjs`.
4. Pushes a branch and opens (or updates) one PR against `dshworks/awesome-dsh-plugins`. Nothing is merged automatically — a human maintainer reviews, by the registry's design.

The action needs a `sync-token` input: a classic PAT with `repo` scope owned by Altairpaca, stored in each plugin repo as the `REGISTRY_SYNC_TOKEN` secret. The calling repos own `github.token` cannot push to a different repos fork. Enable **Settings → Actions → General → Allow GitHub Actions to create and approve pull requests** on the fork, or PR creation will be blocked.

## Use it from a plugin repo

```yaml
- uses: Altairpaca/dshregistry/action@main
  with:
    plugin-repo: Altairpaca/<repo>
    entry-name: <unique-registry-name>
    entry-description: <one honest sentence>
    entry-tags: agents,models
    entry-npm: <optional-npm-name>
    tag-version: ${{ github.ref_name }}
    sync-token: ${{ secrets.REGISTRY_SYNC_TOKEN }}
```

`dry-run: "1"` runs validate/render locally and skips push/PR — useful for testing workflow changes without touching the registry.

## Publishing to npm

Antigravity additionally publishes to npm on a `v*` tag. That job needs an `NPM_TOKEN` repository secret (npm classic automation token with publish rights to the scope); if it is missing, the publish job fails loudly while the registry-sync job still runs. The Windows plugin is distributed as a git-installed bundle and has no npm package, so it only syncs the registry entry.