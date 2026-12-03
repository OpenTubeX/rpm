# OpenTubeX RPM repository

Signed OpenTubeX packages for Fedora, Enterprise Linux, and openSUSE on
`x86_64` and `aarch64`, served from
[rpm.opentubex.org](https://rpm.opentubex.org). Releases are also built in the
[d3sox/opentubex](https://copr.fedorainfracloud.org/coprs/d3sox/opentubex/)
Fedora COPR.

## Install

[rpm.opentubex.org](https://rpm.opentubex.org) has the setup commands for DNF,
Zypper, and COPR, including how to switch to nightly builds.

## Channels

| Repository file          | Path        | Contents                                                 |
| ------------------------ | ----------- | -------------------------------------------------------- |
| `opentubex.repo`         | `/`         | The latest release                                       |
| `opentubex-nightly.repo` | `/nightly/` | The latest nightly, or the latest release if it is newer |

COPR only builds releases. Every distribution uses the same packages, whose
dependencies resolve on Fedora, Enterprise Linux, and openSUSE. The
`/opensuse/` and `/opensuse/nightly/` paths serve the same packages for older
openSUSE installations, so keep them.

## Publishing

When a release or nightly in
[OpenTubeX/OpenTubeX](https://github.com/OpenTubeX/OpenTubeX) has uploaded its
packages, it sends this repository an `opentubex-release` or `opentubex-nightly`
dispatch with the tag. The **Publish RPM repository** workflow then:

1. finds the latest release and the latest nightly;
2. repackages their `x86_64` and `aarch64` RPMs with distribution-neutral
   dependencies, or reuses the published packages if the release, packaging,
   and signing key have not changed;
3. signs the packages and the repository metadata;
4. deploys them with the landing page to GitHub Pages;
5. for releases, calls the COPR webhook. COPR runs
   `scripts/copr-webhook-source.sh` to build a source package from the release
   RPMs, then builds and signs packages for its Fedora and EPEL chroots.

You can also run the workflow manually. Without a `releaseTag` it publishes the
latest release and nightly and triggers a COPR build. Give a nightly tag to skip
COPR.

## Landing page

The landing page is in `static/`. `style.css`, `site.js`, `mark.svg`, and
`fonts/` are the same in every OpenTubeX package repository, so copy changes to
them to the others.

## Maintainer setup

- The `RPM_GPG_PRIVATE_KEY` and `RPM_GPG_PASSPHRASE` secrets hold the
  repository signing key (`info@opentubex.org`), which expires on 2028-07-20.
  Installations import the key from `opentubex-repo-key.asc` once, so announce a
  new key before signing with it.
- The `COPR_WEBHOOK_URL` secret holds the custom webhook URL of the `opentubex`
  package in COPR, which uses `scripts/copr-webhook-source.sh` as its custom
  source script.
- GitHub Pages uses GitHub Actions as its source, with `rpm.opentubex.org` as
  the custom domain. Its DNS `CNAME` record points to `opentubex.github.io`.
- The `PUSH_TOKEN` secret in OpenTubeX/OpenTubeX needs write access to this
  repository to send the dispatches.
- The weekly **Token expiry** workflow opens an issue in OpenTubeX/OpenTubeX
  when the signing key expires within 30 days or stops working.
