# Build Log

## 2026-12
- **Dec 3:** UDM-Pro and Switch Pro Max 24 PoE racked and online. UDM-Pro replaces the Netgear router. SFP+ DAC uplink between gateway and switch.
- Received the U7 Pro and placed it on top of the rack, powered by PoE.
- Created VLANs: Management (1), Trusted (2), IoT (3), Guest (4), with matching SSIDs and port profiles.
- MacBook and Synology NAS wired to Trusted ports. Dwelo receiver wired to an IoT port.
- Firewall intent: IoT isolated from Trusted. Trusted can manage the Management network.
- Retired the Pi-hole (Raspberry Pi 5).
- UNAS Pro 4 pushed to ~Jan 2027.

## 2026-11
- Chose the UniFi Toolless Mini Rack 6U.
- Bought: Toolless Mini Rack 6U, Power Distribution Pro, keystone inserts, Switch Flex Mini 2.5G.
- Started the Cat6 run from behind the living-room TV stand to the desk.
- Deferred the UNAS Pro 4 (keeping the Synology for now) and the Protect drive (no cameras until the house).
- Dropped the UPS 2U because UPS 2U + PDU Pro 2U don't fit in 6U.

## Before
- Netgear router + Netgear switch on one flat network, plus a Pi-hole on a Raspberry Pi 5. Tailscale for remote access.
