# GitHub Actions CI

The Forgejo workflows in `.forgejo/workflows/` are mirrored here. GitHub reads
only `.github/workflows/`, so both sets currently exist; disable the Forgejo
copies after the GitHub pipeline has been verified.

## Runners

Workflows use the self-hosted labels `tiny` and `epsilon`. The `epsilon` runner
needs enough disk/CPU for Firefox builds. The `tiny` runner (host, no container)
also needs Docker for `build-images.yml` and write access to:

```
/opt/librewolf-cache
```

Container jobs mount that path as `/cache`. The cache holds:

- `/cache/ff-source/<version>` — Firefox source tarball + signature
- `/cache/l10n/<version>-<YYYY-Www>` — locale mirror
- `/cache/sccache/<target>/<toolchain-hash>` — compiler/Rust cache
- `/cache/buildx/<target>` — Docker BuildKit cache

`cache-cleanup.yml` prunes entries older than 30 days on the first day of each
month.

## Secrets and variables

Secrets:

- `SIGNING_KEY` — required for source releases
- `S3_KEY`, `S3_SECRET`

Variables:

- `S3_ENDPOINT`, `S3_BUCKET`, `S3_PUBLIC_URL`
- `PUBKEY` — public key used to verify the source tarball in Dockerfiles
- `DOCKER_GPG_KEY`, `OSSIGN_ASC_KEY`
- `SOURCE_REPO` (optional) — repository that owns the release; defaults to the current repo
- `SIGNMAR_URL` (optional) — override the mirrored `signmar` URL

`GITHUB_TOKEN` is provided automatically. It is used to create GitHub Releases
and to push images to GHCR.

## Workflow order

1. `ubo-assets.yml` — validates and publishes `assets/uBOAssets.json`.
2. `mirror-signmar.yml` — mirrors and verifies `signmar` into S3.
3. `source-release.yml` — builds, signs and publishes the source tarball to S3
   and GitHub Releases. Publishing only runs on `main`.
4. `build-images.yml` — runs after a successful source release (or manually)
   and pushes `ghcr.io/<owner>/buildenv:<target>`.
5. `source-target-test.yml` — build test for Linux, Windows and macOS
   (cross-compiled to `aarch64-apple-darwin`).
6. `build-macos-intel.yml` — manual, GitHub-hosted native x86_64 macOS build.
   It runs on `macos-26-intel` (Xcode with the macOS 26.5 SDK required by
   Firefox 161), installs GNU `sed` for `scripts/patch.sh`, frees runner disk
   space and uploads an unsigned test `.dmg` artifact.

## Notes

- `assets/mozconfig.new` enables `sccache`; all build images install it.
- The cached Firefox tarball is still verified with GPG before every build.
- `scripts/patch.sh` populates the locale cache on the first fetch and reuses it
  afterwards.
- Dockerfile source URLs default to the old Forgejo registry, so Forgejo CI
  keeps working; GitHub passes `SOURCE_BASE_URL` from `S3_PUBLIC_URL`.
