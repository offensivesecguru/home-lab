# 02: Hardware & Bill of Materials

## Installed

| Item | Model | Role | Rack U |
|---|---|---|---|
| Gateway | UniFi Dream Machine Pro (UDM-Pro) | Router, firewall, UniFi Network controller | 4 |
| Switch | UniFi Switch Pro Max 24 PoE | Core switching, PoE | 5 |
| Access point | UniFi U7 Pro | Wi-Fi 7 | On top |
| PDU | UniFi Power Distribution Pro | Rack power | 1–2 |
| Rack | UniFi Toolless Mini Rack 6U (`U-Rack-6U-TL`) | Enclosure, on casters | — |
| Patch panel | 24-port keystone panel, Cat6 keystones | Cable termination and cleanup | 6 |
| Spare switch | UniFi Switch Flex Mini 2.5G | Available for a remote or desk drop | — |
| Uplink | SFP+ DAC cable | UDM-Pro ↔ Pro Max (10G) | — |
| Patch cables | Short white Cat6 jumpers | Patch panel → switch | — |
| Storage | Synology 4-bay NAS | File storage, on the Trusted VLAN | Off-rack |

## Deferred / planned

| Item | Status | Reason |
|---|---|---|
| UNAS Pro 4 | Pushed to ~Jan 2027 | Spread out the cost. Will use the open 1U and a DAC to the switch |
| UPS 2U | Dropped for now | UPS 2U + PDU Pro 2U don't fit in 6U with everything else |
| UDM-Pro Protect HDD | Deferred | No cameras until the house |
| Second stacked rack | Future | Room for the UPS |

## Retired

| Item | Replaced by |
|---|---|
| Netgear router | UDM-Pro |
| Netgear switch | Switch Pro Max 24 PoE |
| Pi-hole on Raspberry Pi 5 | Removed (Dec 2026). DNS filtering is now TODO (see the [hardening checklist](08-hardening-checklist.md)) |
