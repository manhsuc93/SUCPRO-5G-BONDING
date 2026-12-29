# SUCPRO 5G BONDING — Server foundation v0.1.0

This package prepares the **server-side foundation** for SUCPRO 5G BONDING using the supplied Captando/RatoNet source as the upstream reference.

## What is included
- `server/`: the RatoNet source tree copied from the ZIP supplied for this project. Its original LICENSE and notices are preserved.
- Docker Compose deployment files and the upstream dashboard/API.
- `docs/`: SUCPRO deployment and integration notes.

## Important status — not a complete phone bonding product
This is a server foundation, not a finished SUCPRO Android/iOS client. The upstream RatoNet Field Agent is a Python/Linux-oriented agent. Its SRTLA integration launches external `srtla_send` and `srtla_rec` executables. The supplied source archive does not bundle those executables. Android native integration, simultaneous Wi-Fi + cellular path validation, iOS Network Extension entitlements, and real-device failover tests remain to be implemented.

Do not advertise this package as proven dual-SIM bonding or production-ready until those tests pass.

## Deploy server (VPS)
See `docs/DEPLOY-VI.md`. Use Ubuntu 24.04 with Docker Engine + Compose, a public IPv4 address, and UDP ports 9000–9099 open. HTTPS dashboard deployment needs a domain pointed at the VPS.

## Licensing
RatoNet source retains its upstream `LICENSE` and notices. Review `server/THIRD_PARTY_NOTICES.md` and each dependency's license before redistribution. Do not remove upstream copyright notices or imply Captando endorses SUCPRO.

## Planned data path
Android SUCPRO client -> SRTLA sender (multi-path) -> SUCPRO/RatoNet SRTLA receiver on VPS -> FFmpeg RTMP relay -> YouTube/Facebook.

The existing SUCPRO Live RTMP publisher should not be replaced until the Android client transport is implemented and tested. A gateway relay is required for the SRTLA route.
