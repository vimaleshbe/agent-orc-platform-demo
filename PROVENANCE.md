# Release provenance and authenticity

This file explains how to verify that a copy of AgentOrch really came from this
project, and what the maintainers do to make that possible.

## Why it matters

Public code can be cloned, renamed, and re-uploaded. Provenance does not stop
that, but it makes the origin **demonstrable** — which is what you need for a
takedown, a trademark claim, or a procurement conversation.

## What we publish with each release

For every tagged release `vX.Y.Z`:

1. **An annotated, signed git tag** on the release commit.
2. **A source archive** (`agentorch-X.Y.Z-src.tar.gz`) built from that tag.
3. **`SHA256SUMS`** covering the archive and the release artifacts.
4. **An OpenTimestamps proof** (`SHA256SUMS.ots`) anchoring the hashes to
   Bitcoin.
5. **A build provenance attestation** for container images (SLSA / Sigstore),
   when CI is enabled.

## Verifying a release

```bash
# 1. Verify the tag signature
git fetch --tags
git tag -v v1.0.0

# 2. Verify the archive hash
sha256sum -c SHA256SUMS

# 3. Verify the timestamp proof (optional, needs the `ots` client)
ots verify SHA256SUMS.ots
```

If the tag is not signed by a maintainer key listed in this repository, or the
hashes do not match, treat the copy as unofficial.

## Maintainer setup (one-time)

```bash
git config --global commit.gpgsign true
git config --global tag.gpgsign true
git config --global user.signingkey <YOUR_KEY_ID>

# Create a signed release tag
git tag -s v1.0.0 -m "AgentOrch v1.0.0"

# Build and hash the source archive
git archive --format=tar.gz --prefix=agentorch-1.0.0/ -o agentorch-1.0.0-src.tar.gz v1.0.0
sha256sum agentorch-1.0.0-src.tar.gz > SHA256SUMS

# Anchor the hashes (Bitcoin-backed timestamp)
ots stamp SHA256SUMS
```

Commit `SHA256SUMS.ots` alongside the release notes. Publish the maintainer
public keys in `docs/keys/` or on a keyserver.

## Copyright registration (recommended)

Copyright exists automatically, but **registration** unlocks statutory damages
and attorney's fees in many jurisdictions and creates a public record of
authorship. Before the first public release, register the v1.0.0 snapshot with
the relevant copyright office and keep the certificate with the release
artifacts.

## What is not covered

- Unsigned forks and repackaged tarballs.
- Nightly or `main` snapshots — only tagged releases are guaranteed.
- Third-party dependencies, which have their own provenance.
