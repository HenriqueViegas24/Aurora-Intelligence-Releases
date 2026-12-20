# Aurora Intelligence — Official Releases

Official public distribution repository for **Aurora Intelligence (AUR-IA-001)**.

This repository contains release metadata, release notes, and published application installers. The application source code remains in the separate private repository:

- Source code: https://github.com/HenriqueViegas24/Aurora-Intelligence

## Repository structure

```text
Aurora-Intelligence-Releases/
├── latest.json
├── releases/
│   └── vX.Y.Z/
│       ├── AuroraIntelligence-Setup.exe
│       └── release-notes.md
└── README.md
```

## Release publication rules

1. Publish only tested, approved builds.
2. Keep version metadata in `latest.json` aligned with the published installer.
3. Include release notes for every version.
4. Calculate and publish the SHA-256 hash of each installer.
5. Use HTTPS download URLs.
6. Never publish source code, credentials, API tokens, private user data, or signing secrets here.
7. Do not advertise a release as available until its installer and metadata have been verified.

## Update policy

Aurora Intelligence distinguishes between:

- **Small updates:** eligible for automatic installation, followed by a notification.
- **Large updates:** require user approval before installation.
- **Small updates requiring restart:** may be prepared automatically, but the application waits until it closes or the user authorizes a restart.

Updates must preserve user accounts, conversations, projects, and settings. Installation procedures must include integrity checks, backups, and a recovery path for failures.

## Manifest

The planned `latest.json` manifest will describe the latest stable release, including:

- Product identifier
- Version and build number
- Release channel
- Update classification (`small` or `large`)
- Restart requirement
- Release notes
- HTTPS installer URL
- SHA-256 installer hash

A manifest must not point to a placeholder or unpublished installer.

## Status

This repository is initialized. No application installer or production release manifest has been published yet.
