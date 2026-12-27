# Purpose
Own GitHub Actions configuration for the standalone Settings Backup repository.

## Ownership
- `workflows/release.yml` creates a GitHub Release and matching package ZIP when `package.json` changes to a new version on `main`.

## Local Contracts
- Treat `package.json` as the release version source and `CHANGELOG.md` as the release-note source.
- Publish only when the manifest version changes; never replace an existing version tag.
- Grant only the GitHub permissions needed to create releases (`contents: write`).
- Keep the ZIP contents compatible with the existing standalone release package.

## Verification
- Parse workflow YAML and verify the generated ZIP file list before publishing.

## Child DOX Index
- None.
