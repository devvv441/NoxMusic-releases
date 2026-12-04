# Security

## Reporting a vulnerability

Open a private security advisory on this repository, or contact
[@devvv441](https://github.com/devvv441) on GitHub. Please do not publish details
before a fix is available.

## Official downloads

Official builds are published only in this repository's Releases and on
https://noxmusic.pages.dev. Every release lists the SHA-256 of the installer and
the portable zip. Verify the hash before running a build.

The installers are not code-signed yet, so Windows SmartScreen may warn about an
unknown publisher. A warning is not proof of tampering, but a hash mismatch is.

## Updates

Nox Music checks this repository's latest release, downloads the matching package
and verifies it against the SHA-256 in the release notes and the GitHub asset digest.
Settings, library and downloads are kept. The check sends no account information.
