# RUBIK Pi VPN Gateway

Self-hosted VPN gateway on a Thundercomm RUBIK Pi 3, managed headless over SSH. Documentation of design decisions, setup steps, and problems encountered along the way.

> **Status:** WireGuard is installed and tested on the home network. Remote access is blocked because the ISP uses CGNAT (see [05](docs/05-cgnat-and-remote-access.md)). Content is added as the project progresses.

---

## Use cases

Targeted capabilities for the VPN:

- Reaching a home network securely from any location
- Staying protected on open or public Wi-Fi
- Limiting what a local network operator can observe

## Scope

A server at home covers the first two use cases directly. Traffic from the third passes through the home ISP, so trust shifts rather than disappears. The last two require an exit point in another country (a VPS abroad, a trusted device at a remote location, or a commercial VPN), because home-originated traffic keeps a local IP and stays on the same national network.

| Use case | Home server alone |
|---|---|
| Secure remote access | Yes, with a public IPv4 or IPv6 path |
| Public Wi-Fi protection | Yes, with a public IPv4 or IPv6 path |
| Limiting local network visibility | Partly |
| Region-restricted content | No, needs an external exit point |
| Censorship circumvention | No, needs an external exit point |

Anonymity is a non-goal. Laws on circumventing censorship differ by country and deserve a check before reliance.

## Current limitation

The home connection sits behind CGNAT, so incoming connections from the internet cannot reach the router and port forwarding cannot work. WireGuard is tested on the local network only. Options for remote access are listed in [05](docs/05-cgnat-and-remote-access.md), and none has been chosen yet.

## Hardware and software

| Component | Details |
|---|---|
| Board | Thundercomm RUBIK Pi 3 |
| OS | Ubuntu Server 24.04 |
| Access | Headless, SSH |
| Dynamic DNS | FreeDNS with ddclient |
| VPN software | WireGuard |

## Design

Decisions and reasoning are recorded here as they are made.

| Decision | Choice | Rationale |
|---|---|---|
| VPN software | WireGuard | Kernel module ships with the board's Ubuntu kernel; matches the reference tutorial |
| Exposed ports | None | CGNAT blocks inbound connections, so no port forwarding rule exists |
| Remote access route | Pending | Options (ISP public IP, IPv6, VPS relay, mesh VPN) in [05](docs/05-cgnat-and-remote-access.md) |
| Client addressing | TBD | TBD |
| Client access rules | TBD | TBD |

## Roadmap

- [x] Hardware and prerequisites
- [x] OS flashing and first boot
- [x] SSH access
- [x] Dynamic DNS
- [x] CGNAT discovery (port forwarding not possible)
- [x] WireGuard installation
- [ ] Client testing on the home network
- [ ] Remote access route (blocked by CGNAT)
- [ ] SSH hardening

## Documentation

| Step | Document |
|---|---|
| 01 | [Hardware and prerequisites](docs/01-hardware-and-prerequisites.md) |
| 02 | [Flashing the OS](docs/02-flashing-the-os.md) |
| 03 | [SSH access](docs/03-ssh-access.md) |
| 04 | [Dynamic DNS](docs/04-dynamic-dns.md) |
| 05 | [CGNAT and remote access](docs/05-cgnat-and-remote-access.md) |
| 06 | WireGuard installation (in progress) |
| 99 | [Troubleshooting](docs/99-troubleshooting.md) |

## Security note

No private keys, client configs, passwords, or public IP addresses are committed to the repository. Sanitized examples only.
