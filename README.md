# RUBIK Pi VPN Gateway

Self-hosted VPN gateway on a Thundercomm RUBIK Pi 3, managed headless over SSH. Documentation of design decisions, setup steps, and problems encountered along the way.

> **Status:** Early stage. Content is added as the project progresses.

---

## Use cases

Targeted capabilities for the VPN:

- Reaching a home network securely from any location
- Staying protected on open or public Wi-Fi
- Limiting what a local network operator can observe
- Viewing content restricted to specific regions
- Getting around censorship and blocked websites

## Scope

A server at home covers the first two use cases directly. Traffic from the third passes through the home ISP, so trust shifts rather than disappears. The last two require an exit point in another country (a VPS abroad, a trusted device at a remote location, or a commercial VPN), because home-originated traffic keeps a local IP and stays on the same national network.

| Use case | Home server alone |
|---|---|
| Secure remote access | Yes |
| Public Wi-Fi protection | Yes |
| Limiting local network visibility | Partly |
| Region-restricted content | No, needs an external exit point |
| Censorship circumvention | No, needs an external exit point |

Anonymity is a non-goal. Laws on circumventing censorship differ by country and deserve a check before reliance.

## Hardware and software

| Component | Details |
|---|---|
| Board | Thundercomm RUBIK Pi 3 |
| OS | Ubuntu Server 24.04 |
| Access | Headless, SSH |
| VPN software | TBD |

## Design

Decisions and reasoning are recorded here as they are made.

| Decision | Choice | Rationale |
|---|---|---|
| VPN software | TBD | TBD |
| Exposed ports | TBD | TBD |
| Client addressing | TBD | TBD |
| Client access rules | TBD | TBD |

Roadmap
- [x] Hardware and prerequisites
- [x] OS flashing and first boot
- [ ] SSH access and hardening
- [ ] VPN installation and configuration
- [ ] Client setup and testing
- [ ] Maintenance and security review

## Security note

No private keys, client configs, passwords, or public IP addresses are committed to the repository. Sanitized examples only.
