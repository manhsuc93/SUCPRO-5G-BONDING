# SUCPRO 5G BONDING — Server foundation

This repository contains the SUCPRO server project based on the supplied RatoNet source. Upstream source notices and licenses are retained.

## Implemented in this revision

- Docker image builds `srtla_rec` from the SRTLA source copied from the supplied Android repository.
- Docker Compose enables SRTLA and publishes UDP 9000–9099.
- Authenticated REST endpoints start and stop a per-streamer SRT/SRTLA video session:
  - `POST /api/me/bonding/session`
  - `DELETE /api/me/bonding/session`
- The start response returns the Android SRTLA host/UDP port, local SRT listen port, SRT passphrase, and local SRT URL.
- FFmpeg receives SRT and relays to the streamer's configured RTMP/RTMPS destinations.

## Important integration boundary

The supplied Android app is a manual SRTLA sender. It accepts a server host, SRTLA UDP port, and local listen port. The server REST endpoint currently provisions the matching receiver/FFmpeg session and returns the values for manual entry. It does **not** yet add API-key login or automatic session negotiation inside the Android app.

The Android sender also needs a separate SRT-producing application/source to send packets to the returned local SRT URL. The bonding sender itself transports SRT; it is not by itself a camera encoder.

## Not yet verified

- Docker image build and deployment on a real VPS.
- Android-to-VPS SRTLA packet flow over multiple independent networks.
- FFmpeg relay to a real RTMP destination.
- Failover and bitrate stability under loss.

The upstream SRTLA README states that `srtla_rec` is unsupported/no longer under development and that SRTLA does not provide built-in authentication/encryption. Use a staging VPS, protect API keys, use HTTPS, and do not treat this as production-ready until real-device testing is complete.

## Deployment

Follow `docs/DEPLOY-VI.md`. The server requires Ubuntu/Docker on a VPS, TCP 80/443 for dashboard access, and UDP 9000–9099 for media transport.

## Licensing

Preserve the upstream `server/LICENSE` and `server/srtla/LICENSE` files and all third-party notices. Review licensing obligations before distributing modified binaries or operating a public service.
