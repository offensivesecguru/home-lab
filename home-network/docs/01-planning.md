# 01: Planning & Requirements

## Starting point

- 1 Gbps ISP connection in a one-bedroom apartment, with two Ethernet wall jacks (bedroom and living room). The apartment does not provide a router.
- Consumer **Netgear router + unmanaged Netgear switch**, one flat network.
- Hardwired devices: Dwelo smart-home unit, TV, PlayStation, Synology NAS.
- Pi-hole on a Raspberry Pi 5 for DNS filtering (later retired, see the build log).
- Philips Hue hub owned but not yet connected.

## Goals

1. **One ecosystem.** Everything managed in UniFi, with no consumer router.
2. **Segment the network.** IoT devices (smart-home, TV) can't reach trusted devices (laptop, NAS).
3. **Keep it small.** A mini rack that fits at a desk instead of a full-size cabinet.
4. **Buy for the house, not just the apartment.** The gear should move with me and scale up (cameras, more storage) in 2027.
5. **Clean cabling.** Hardwire the desk with a Cat6 run that is barely visible.
6. **Secure remote access** without opening ports.

## Key decisions

| Decision | Chosen | Alternatives | Why |
|---|---|---|---|
| Gateway | UDM-Pro | UCG-Ultra, UDR | Rack-mount, built-in controller, SFP+ uplink, Protect drive bay for future cameras |
| Switch | Pro Max 24 PoE | Pro Max 16 PoE, Flex Mini | 24 ports and PoE budget carry over to the house (APs, cameras) |
| Rack | Toolless Mini Rack 6U | 8U, 12U, open-frame | Smallest option that holds gateway, switch, patch panel and PDU, and it has casters |
| Power | PDU Pro (2U) | UPS 2U | Both don't fit in 6U. Kept the PDU and deferred the UPS |
| Storage | Keep Synology for now | Move to UNAS Pro 4 immediately | Spread out the cost. UNAS added later, possibly with new drives for redundancy |
| Wi-Fi | Single U7 Pro | Two APs | One AP covers a one-bedroom apartment |
| Remote access | Tailscale | Port forwarding, UniFi Teleport/WireGuard | No inbound ports, works across devices, already in use |

## Constraints & trade-offs (honest assessment)

- **No UPS.** A power blip reboots the gateway, switch and AP together. This is the biggest gap in resilience. See the [roadmap](10-roadmap.md).
- **6U is already full.** Adding the UNAS uses the last 1U. A UPS means adding a second stacked rack.
- **The AP sits on top of the rack** instead of on a ceiling. That's fine for one bedroom, but it isn't how the U7 Pro is meant to be mounted. See [06-wireless.md](06-wireless.md).
