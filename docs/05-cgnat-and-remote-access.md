# 05 - CGNAT and Port Forwarding

## What happened
The plan was to follow the reference tutorial: set up port forwarding on the router, then install WireGuard. Partway through, the router turned out to be behind **CGNAT** (carrier-grade NAT), so port forwarding cannot work on this connection.

## How it was found
- The WAN IP on the router's Status page differed from the public IP reported by the ddclient web lookup.
- The router's WAN IP fell inside a specific address range reserved for CGNAT.

## What it means
The ISP shares one public IPv4 address among many customers. Incoming connections stop at the ISP and never reach the home router, so a port forwarding rule has no effect. No rule was created.

Consequences:
- The VPN cannot be reached from outside the home network (for example over mobile data) while this setup stays in place.
- The DDNS hostname from [04](docs/04-dynamic-dns.md) points at the ISP's shared address, not at the router.
- Testing continues on the home network only.

## Possible workarounds
- Ask the ISP for a public IPv4 address
- Use IPv6, if the router and clients support it
- Relay through a VPS with a public IP
- Use a mesh VPN such as Tailscale

Soon TBD

## Lesson learned
Compare the router's WAN IP with the public IP before planning port forwarding. A mismatch indicates CGNAT.
