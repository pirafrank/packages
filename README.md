# pirafrank's APT/YUM/APK package repository

A solution to automate updates and asset publishing to your APT, YUM/DNF, and APK repositories.

## How it works

3 workflows run on the `new_release` `repository_dispatch` event or can be
started manually with an app name and release tag.

They read the app's metadata and platform matrix, then create one packaging job
per matrix entry. Each job downloads the matching release archive, verifies its
GitHub SHA-256 digest, extracts the executable, and builds the package:

- APT builds `.deb` packages for the configured Debian architectures.
- APK builds `.apk` packages for each configured Alpine version and
  architecture, then indexes and signs the repositories.
- YUM builds `.rpm` packages for the configured architectures and publishes
  the supported distribution repositories.

Additionally:

- the app version is the release tag without its leading `v`.
- upstream releases must provide archives named `<app>-<version>-<target>.tar.gz`.
- each archive must contain an executable named `<app>`. You should add only
targets that actually exist in the app's release.
- the APT and YUM workflows also reject GNU/Linux binaries whose GLIBC requirement exceeds the matrix's `glibc_max` ceiling.

## Available packages

Packages managed by this repository are available via [pkg.fpira.com](https://pkg.fpira.com).

Check [REPOSITORY.md](./REPOSITORY.md) for a list of available packages, their supported platforms, and the commands to install them.

## Adding a new tool

To make a tool available through all three package repositories, add these
four files. Use the same app name in every filename and in the upstream
archive names:

1. `configurations/<app>.jsonc` — package metadata: `source_repo` (GitHub
   `owner/repo`), `maintainer`, `description`, `url`, `category`, and `license`.
2. `matrices/apt/<app>.matrix.jsonc` — include one entry per GNU/Linux target
   to package. Each entry has `arch`, `target`, and `glibc_max`.
3. `matrices/apk/<app>.matrix.jsonc` — include one entry per supported musl
   target and Alpine version. Each entry has `apk_arch`, `target`, and
   `alpine_version`.
4. `matrices/yum/<app>.matrix.jsonc` — include one entry per GNU/Linux target
   to package. Each entry has `rpm_arch`, `target`, and `glibc_max`.

Copy the structure of an existing app's files, and make sure every matrix
`target` has a matching release archive. For example, an x86-64 GNU/Linux
entry uses the target `x86_64-unknown-linux-gnu`, which requires the release
archive `<app>-<version>-x86_64-unknown-linux-gnu.tar.gz`. Use musl targets
(e.g. `x86_64-unknown-linux-musl`) for APK packages. Set `glibc_max` to the
highest GLIBC requirement allowed for the binary; the APT/YUM workflow fails
if the binary needs a newer GLIBC.

No workflow changes are needed for a tool that follows these metadata, matrix,
and release-archive conventions.

## Sibling projects

- [🍺 pirafrank's Homebrew Tap](https://github.com/pirafrank/homebrew-tap), Formulae for my CLI tools
- [💫 AURA - Arch User Repository Automation](https://github.com/pirafrank/aura), AUR repositories for my CLI tools

## License

MIT
