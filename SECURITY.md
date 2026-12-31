<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->
<!-- Copyright (c) 2026 Sebastien Rousseau -->

# Security Policy

## Reporting a Vulnerability

Please report it [privately on GitHub](https://github.com/sebastienrousseau/dot-mcp/security/advisories/new), not in a public issue. Say which version (`dot-mcp --version`), which system, and how to make it happen. You get an answer within 14 days. A repair ships with the next release of the family, or sooner when it is serious.

## Supported Versions

The latest release.

## What It May Do

- It reads and writes standard input and output only, and listens on no port.
- Every tool only reads. Each is a fixed command without a shell; a client cannot add an argument that is not on its list.
- The working directory is never searched for a checkout, so a cloned repository cannot pick what is served.

## Checking a Release

[README.md](README.md#check-a-release) has the commands.
