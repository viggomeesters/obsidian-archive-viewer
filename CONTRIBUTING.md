# Contributing

Thanks for helping improve Archive Viewer.

## Local setup

```bash
npm ci
./scripts/check.sh
```

`./scripts/check.sh` is the one local check: manifest and version rules, a clean `npm ci`, build, tests, Obsidian lint, bundle and privacy scans, the type check and the fixture QA. It needs Node with npm and `jq`, and checks the working tree, so commit or stash first. Enable the pre-push hook once per clone:

```bash
git config core.hooksPath .githooks
```

After publishing a release, `./scripts/check.sh --release` (needs `gh`) verifies it: tag without `v`, not a draft, the assets and the manifest version.

For manual testing, copy the built runtime files into `.obsidian/plugins/archive-viewer/` in a test vault, reload the app, and open `.zip` files.

## Pull requests

- Keep the plugin read-only.
- Do not add archive extraction, decompression, restore, backup, export, delete, rename, or write-back behavior.
- Do not add runtime network APIs, subprocess APIs, dynamic code evaluation, or clipboard access.
- Preserve parser coverage for simple ZIPs, nested folders, path traversal entries, many-file archives, large-size metadata, and malformed input.
- Run `./scripts/check.sh` before opening a PR.

## Release assets

Community releases must include:

- `main.js`
- `manifest.json`
- `styles.css`
