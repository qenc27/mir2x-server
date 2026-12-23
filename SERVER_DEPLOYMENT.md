# Server deployment status and plan

Last checked: 2026-12-23

## What this repository is

This repository is a deployment/operations companion for the upstream [etorth/mir2x](https://github.com/etorth/mir2x) project. It is **not yet a complete game server checkout**. The upstream project contains the actual client, server, tools, and build system.

## Current upstream facts

- Upstream publishes rolling binaries at [the latest release](https://github.com/etorth/mir2x/releases/tag/latest).
- The Linux release contains the server install tree and is the relevant package for hosting a public server.
- The upstream README describes starting the Linux server with `./server --auto-launch` from the installed server directory.
- The upstream README explicitly says the Android APK currently builds but **the client does not run on a phone yet**. Do not treat the APK as a working Android game.
- The iOS package is also marked work in progress and untested on a device.
- The upstream project is based on classic Mir2 v1.45 and is described as experimental.

## What is still required for a public server

1. Create a Linux VM with enough disk space for the large upstream package and its extracted resources.
2. Download and verify the Linux package from the upstream latest release.
3. Install runtime dependencies, configure a dedicated non-root service account, and run the server under systemd.
4. Confirm the actual listening ports from the current build/configuration before changing any cloud firewall rules.
5. Restrict inbound access to only the required game ports. Never copy the old wiki's "allow all protocols/all ports" firewall example to a public server.
6. Test a client connection and replace all test credentials before allowing public access.

The upstream Oracle Cloud wiki is useful historical background, but it was last edited in 2022 and includes broad firewall rules. Treat it as outdated guidance, not a secure copy/paste recipe:
https://github.com/etorth/mir2x/wiki/Host-your-monoserver-on-Oracle-Cloud

## Current blocker

No cloud VM or cloud-provider account has been provisioned from this repository. GitHub access does not grant access to an Oracle Cloud account, and this repository cannot create a VM without the owner's cloud account and explicit authorization. Also, the current upstream Android client limitation means a working phone-only player setup is not presently confirmed.

## Next safe milestone

Provision a Linux VM in the owner's cloud account, then deploy the official Linux server package with a locked-down firewall. Separately, wait for upstream to report that the Android client runs on-device, or use a supported desktop client to test the server.
