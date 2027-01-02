# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [1.3.63] - 2027-01-02

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:784d732c21ec…` to `sha256:20cb8ad09963…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.62] - 2026-12-31

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:4f89881b79a9…` to `sha256:784d732c21ec…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.61] - 2026-12-26

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:0958b55bc730…` to `sha256:4f89881b79a9…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.60] - 2026-12-24

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:1065421b1339…` to `sha256:0958b55bc730…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.59] - 2026-12-24

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:b70d9c8250b8…` to `sha256:1065421b1339…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.58] - 2026-12-23

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:449633450b38…` to `sha256:b70d9c8250b8…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.57] - 2026-12-22

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:6651b0bf2874…` to `sha256:449633450b38…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.56] - 2026-12-22

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:02421f88a331…` to `sha256:6651b0bf2874…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.55] - 2026-12-19

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:045e9d2cf555…` to `sha256:02421f88a331…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.54] - 2026-12-16

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:9bbee43a27ee…` to `sha256:045e9d2cf555…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.53] - 2026-12-15

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:024db339c635…` to `sha256:9bbee43a27ee…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.52] - 2026-12-14

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:f9553fde1405…` to `sha256:024db339c635…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.51] - 2026-12-13

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:6225a48a0a84…` to `sha256:f9553fde1405…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.50] - 2026-12-12

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:5942d0405e80…` to `sha256:6225a48a0a84…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.49] - 2026-12-10

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:b660e538bf8b…` to `sha256:5942d0405e80…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.48] - 2026-12-08

### Fixed

- **CI no longer fails on a ShellCheck rule that arrived with `:stable`.** ShellCheck's SC2337 flags a `grep -q` at the end of a pipe under `pipefail`, where the exit code is a race. The relay isolation test had one; it now reads the answer first and looks in it. Until this, the lint job was red on every push, which made the pin-refresh check read the new image as broken and revert it each night, so the pin never held. The lint job now runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:34d096decd5a…` to `sha256:b660e538bf8b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:d924139adbd5…` to `sha256:34d096decd5a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.47] - 2026-12-02

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:71c2d69d0f9d…` to `sha256:d924139adbd5…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.46] - 2026-12-01

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:f4375fbbc3e5…` to `sha256:71c2d69d0f9d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.45] - 2026-11-28

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:11a4faa1439b…` to `sha256:f4375fbbc3e5…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.44] - 2026-11-28

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:fc3cd4bcd345…` to `sha256:11a4faa1439b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.43] - 2026-11-27

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:dc15f0542306…` to `sha256:fc3cd4bcd345…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.42] - 2026-11-21

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:eb30f3c5b8b5…` to `sha256:dc15f0542306…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.41] - 2026-11-20

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:b04cb0e67173…` to `sha256:eb30f3c5b8b5…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.40] - 2026-11-19

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:91a9906d91d2…` to `sha256:b04cb0e67173…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.39] - 2026-11-18

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:a2facf9a98e5…` to `sha256:91a9906d91d2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.38] - 2026-11-18

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:e528e38848e1…` to `sha256:a2facf9a98e5…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.37] - 2026-11-16

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:3b2a8e7e59ba…` to `sha256:e528e38848e1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.36] - 2026-11-15

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:7d4a888284c2…` to `sha256:3b2a8e7e59ba…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.35] - 2026-11-13

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:27cc11207340…` to `sha256:7d4a888284c2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.34] - 2026-11-12

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:d3415f085e10…` to `sha256:27cc11207340…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.33] - 2026-11-10

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:4f855c470f6b…` to `sha256:d3415f085e10…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Changed

- **The relay isolation test hands `SERVERURL` and `PEERDNS` to the stand-in VPS by name.** Neither is a secret, but fleet conformance now flags any value expanded into `-e NAME=`. Test only.

## [1.3.32] - 2026-11-06

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:29d72be20e52…` to `sha256:4f855c470f6b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.31] - 2026-11-06

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:e2fabc536673…` to `sha256:29d72be20e52…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.30] - 2026-11-03

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:f7f222251281…` to `sha256:e2fabc536673…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.29] - 2026-10-30

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:2bdb73827c0d…` to `sha256:f7f222251281…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.28] - 2026-10-29

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:70ebeefec1a7…` to `sha256:2bdb73827c0d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.27] - 2026-10-28

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:0501cb260992…` to `sha256:70ebeefec1a7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.26] - 2026-10-26

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:bbc3f4d06517…` to `sha256:0501cb260992…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.25] - 2026-10-26

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:6fd6f9bb6998…` to `sha256:bbc3f4d06517…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.24] - 2026-10-25

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:3168dfa30c35…` to `sha256:6fd6f9bb6998…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.23] - 2026-10-22

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:0f3d1571b7d7…` to `sha256:3168dfa30c35…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.22] - 2026-10-20

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:526b5da004f4…` to `sha256:0f3d1571b7d7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.21] - 2026-10-20

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:e02138323fb1…` to `sha256:526b5da004f4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.20] - 2026-10-19

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:ed3fac82a0d0…` to `sha256:e02138323fb1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.19] - 2026-10-18

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:06afe09b3357…` to `sha256:ed3fac82a0d0…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.18] - 2026-10-17

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:5cf064b103ea…` to `sha256:06afe09b3357…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.17] - 2026-10-15

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:7462fe34a566…` to `sha256:5cf064b103ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.16] - 2026-10-14

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:8ec5d016dd3e…` to `sha256:7462fe34a566…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.15] - 2026-10-13

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:e94acca02886…` to `sha256:8ec5d016dd3e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.14] - 2026-10-11

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:2a7f76eb43b4…` to `sha256:e94acca02886…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.13] - 2026-10-10

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:46cfd0bcbd9b…` to `sha256:2a7f76eb43b4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.12] - 2026-10-09

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:7b728e72b26b…` to `sha256:46cfd0bcbd9b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.11] - 2026-10-06

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:951c21928ffc…` to `sha256:7b728e72b26b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.3.10] - 2026-10-04

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:0621a2aa4b3e…` to `sha256:951c21928ffc…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.9] - 2026-10-02

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:afce674a911d…` to `sha256:0621a2aa4b3e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.8] - 2026-10-01

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:783d2712019a…` to `sha256:afce674a911d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.7] - 2026-09-28

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:8d0500eb1df7…` to `sha256:783d2712019a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.6] - 2026-09-25

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:c8ace6eaf0e9…` to `sha256:8d0500eb1df7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.5] - 2026-09-23

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:77280d10744f…` to `sha256:c8ace6eaf0e9…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.4] - 2026-09-20

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:dc7913a69c87…` to `sha256:77280d10744f…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.3] - 2026-09-18

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:46919d151d39…` to `sha256:dc7913a69c87…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.2] - 2026-09-16

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:769a826c3405…` to `sha256:46919d151d39…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.1] - 2026-09-14

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:c1a267d9ed6d…` to `sha256:769a826c3405…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.0] - 2026-09-11

### Added

- **`verify-tunnel.sh`, and an update that will not call itself finished
  without it.** `docker compose up -d` returning 0 says a request was accepted.
  It says nothing about whether the tunnel carries traffic, and this sidecar is
  the game's only network: it can come back as a running, healthy looking
  container with no tunnel at all. A key the relay no longer knows, a
  configuration the new image reads differently, a peer that never answers.
  On one host, eight `PostUp` lines sitting in the wrong block of a `wg0.conf`
  produced exactly that, the zero exit code hid it, and it stayed hidden for
  thirteen days with the server unreachable from the internet the whole time.

  The script reads state in the order a packet needs it. The container is
  running, judged by its state and never by an exit code. `wg0` carries an
  address, so the interface was configured rather than read and rejected. The
  peer handshaked inside `HANDSHAKE_MAX`, three minutes by default, which
  `PersistentKeepalive` at 25 seconds makes generous. And the game port answers
  on the relay's public address, because everything above can pass while the
  relay is simply not forwarding it, which is a firewall rule on somebody else's
  machine and the single most common thing left undone.

  A UDP game is reported as untested rather than passed: an open UDP port and a
  dropped one look the same from here, and a check that cannot fail is worse
  than no check.

  `update.sh` now waits for it after `up -d`, and on failure prints the exact
  command that puts the previous release back, because somebody who has just
  lost their server should not have to go and look up what they were running an
  hour ago.

- A scenario in the isolation suite for the case this is all about: with the
  relay taken away, the sidecar is still running and still looks fine to
  anything watching the process, and `verify-tunnel.sh` refuses it.

## [1.2.2] - 2026-09-10

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:d686c51f034d…` to `sha256:c1a267d9ed6d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.1] - 2026-09-08

### Security

- **`itzg/minecraft-server:java25` was rebuilt upstream**; the pin moved from `sha256:8672e335dbef…` to `sha256:d686c51f034d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.0] - 2026-09-07

### Added

- **`update.sh`: move between release tags on purpose.** It updates to the latest release (a combination this repository's CI has booted and smoke-tested), refuses to cross a major version unattended, refuses to run over local changes, and names any new required variable before anything has moved. `--dry-run` says what would happen.

not be started on a runner, because the sidecar needs a peer on a
  relay that is not there, but the file can be resolved and read: it parses
  with the shipped defaults, the game still has `network_mode:
  service:relay-wg` and therefore no network of its own, every published port
  carries a `host_ip` that is the LAN address rather than every interface, and
  swap is still off on the game container.
- The port check reads the resolved structure rather than grepping near it.
  Compose writes the binding as a `host_ip` key several lines from
  `published`, so a proximity grep answers about the wrong thing — and an
  absent `host_ip`, which is exactly what publishing on every interface looks
  like once resolved, would have passed it.

## [1.0.0] - 2026-09-04

### Added

- **A game server that cannot be reached around its relay.** The game
  container runs in the WireGuard sidecar's network namespace and has no
  interface of its own, so a tunnel that goes down makes the server
  unreachable rather than reachable by a path that exposes the home address.
- **A local door bound to one LAN address.** Without it, players in the same
  building reach their own server by way of the relay and back, measured at
  90 ms where the LAN answers in under one.
- **`tests/e2e-relay-isolation.sh`**, run by CI on every push. It builds a
  WireGuard server, a client sidecar and a probe on one machine and asserts
  the four properties that matter: the game carries no network of its own, its
  packets leave with the tunnel address, the local door is bound to a single
  address, and the server stops answering when the relay stops.
- **The relay side in four commands** (`vps/README.md`), including the two
  rules that turn a rented instance into a route into your house if you get
  them wrong: a narrow `AllowedIPs`, and the masquerade that makes replies
  reach the player who asked.
- Notes in the compose file on the query port that must carry the same number
  inside and outside, on host networking hanging Source engine servers, and on
  why every container has a memory ceiling.

[Unreleased]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.63...HEAD
[1.3.63]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.62...v1.3.63
[1.3.62]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.61...v1.3.62
[1.3.61]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.60...v1.3.61
[1.3.60]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.59...v1.3.60
[1.3.59]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.58...v1.3.59
[1.3.58]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.57...v1.3.58
[1.3.57]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.56...v1.3.57
[1.3.56]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.55...v1.3.56
[1.3.55]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.54...v1.3.55
[1.3.54]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.53...v1.3.54
[1.3.53]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.52...v1.3.53
[1.3.52]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.51...v1.3.52
[1.3.51]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.50...v1.3.51
[1.3.50]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.49...v1.3.50
[1.3.49]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.48...v1.3.49
[1.3.48]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.47...v1.3.48
[1.3.47]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.46...v1.3.47
[1.3.46]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.45...v1.3.46
[1.3.45]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.44...v1.3.45
[1.3.44]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.43...v1.3.44
[1.3.43]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.42...v1.3.43
[1.3.42]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.41...v1.3.42
[1.3.41]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.40...v1.3.41
[1.3.40]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.39...v1.3.40
[1.3.39]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.38...v1.3.39
[1.3.38]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.37...v1.3.38
[1.3.37]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.36...v1.3.37
[1.3.36]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.35...v1.3.36
[1.3.35]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.34...v1.3.35
[1.3.34]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.33...v1.3.34
[1.3.33]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.32...v1.3.33
[1.3.32]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.31...v1.3.32
[1.3.31]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.30...v1.3.31
[1.3.30]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.29...v1.3.30
[1.3.29]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.28...v1.3.29
[1.3.28]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.27...v1.3.28
[1.3.27]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.26...v1.3.27
[1.3.26]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.25...v1.3.26
[1.3.25]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.24...v1.3.25
[1.3.24]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.23...v1.3.24
[1.3.23]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.22...v1.3.23
[1.3.22]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.21...v1.3.22
[1.3.21]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.20...v1.3.21
[1.3.20]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.19...v1.3.20
[1.3.19]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.18...v1.3.19
[1.3.18]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.17...v1.3.18
[1.3.17]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.16...v1.3.17
[1.3.16]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.15...v1.3.16
[1.3.15]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.14...v1.3.15
[1.3.14]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.13...v1.3.14
[1.3.13]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.12...v1.3.13
[1.3.12]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.11...v1.3.12
[1.3.11]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.10...v1.3.11
[1.3.10]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.9...v1.3.10
[1.3.9]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.8...v1.3.9
[1.3.8]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.7...v1.3.8
[1.3.7]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.6...v1.3.7
[1.3.6]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.5...v1.3.6
[1.3.5]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.4...v1.3.5
[1.3.4]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.3...v1.3.4
[1.3.3]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/releases/tag/v1.3.0
[1.2.2]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/game-server-wireguard-relay-docker-compose/releases/tag/v1.0.0
