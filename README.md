# Mir2x Server

This repository is the deployment/workspace companion for the upstream [mir2x](https://github.com/etorth/mir2x) MMORPG project. It does not redistribute upstream source or game assets; the upstream repositories remain the source of truth.

## Upstream components
- Engine, client, server and tools: https://github.com/etorth/mir2x
- Game resources/assets: https://github.com/etorth/mir2x_assets
- Rolling prebuilt releases: https://github.com/etorth/mir2x/releases/tag/latest
- Oracle Cloud server-hosting tutorial: https://github.com/etorth/mir2x/wiki/Host-your-monoserver-on-Oracle-Cloud

## Important compatibility notes
- The project is experimental and uses C++23.
- A Linux host is required to run the public server.
- The upstream README currently documents Linux builds with Ubuntu 26.04 and GCC 16.
- The Android APK can be built, but upstream explicitly says the Android client does not yet run on a phone.
- The upstream iOS build is also marked work in progress and is not device-tested.
- The upstream README describes a default test account (test / 123456) for a locally launched test server. Do not reuse this account on an internet-exposed production server.

## First-run outline (Linux)
1. Provision a Linux VM and secure SSH access.
2. Install the toolchain and dependencies listed in the upstream README.
3. Clone the engine and assets repositories.
4. Build and install using the upstream build.py instructions.
5. Configure firewall/network access and launch the server from install/server.
6. Connect a compatible desktop client and verify login, map loading and gameplay.
7. Only after a successful baseline test, evaluate mobile access and Turkish localization.

## Current workspace status
- [x] GitHub repository access verified for the linked account.
- [x] Upstream engine and assets repositories identified.
- [x] Upstream build and platform limitations documented.
- [ ] Linux build host provisioned.
- [ ] Engine and assets built.
- [ ] Server launched and gameplay smoke-tested.
- [ ] Mobile client viability tested.

## Scope and licensing
Review the upstream repository's license and all third-party asset licenses before redistributing binaries, modified assets or a hosted service. Keep credentials, private keys, database files and production secrets out of Git.

## Current status (2026-12-23)

- This repository is a deployment companion; the upstream game source is maintained at https://github.com/etorth/mir2x.
- Deployment notes and remaining blockers: [SERVER_DEPLOYMENT.md](SERVER_DEPLOYMENT.md).
- Upstream currently states that its Android APK builds but its client does not yet run on phones. A successful APK build must not be mistaken for a playable Android client.
- No cloud VM has been created yet. GitHub repository permissions do not grant access to a cloud-provider account.
