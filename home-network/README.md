# 🏠 Home Network: All-UniFi 6U Mini Rack

A segmented home network for a one-bedroom apartment, built entirely on Ubiquiti UniFi gear in a 6U toolless mini rack. It replaced a consumer Netgear router and flat network with a UDM-Pro, a PoE switch, and four VLANs. The design keeps IoT devices isolated from trusted devices and is meant to move to a house (with cameras and more storage) in 2027.

<p align="center">
  <img src="images/rack-front.jpg" width="48%" alt="6U UniFi mini rack, front view">
  <img src="images/rack-night.jpg" width="48%" alt="6U UniFi mini rack, lights off">
</p>

## At a glance

| | |
|---|---|
| **Internet** | 1 Gbps |
| **Gateway / firewall** | UniFi Dream Machine Pro (UDM-Pro) |
| **Core switch** | UniFi Switch Pro Max 24 PoE |
| **Wi-Fi** | UniFi U7 Pro (Wi-Fi 7) |
| **Power** | UniFi Power Distribution Pro (2U) |
| **Rack** | UniFi Toolless Mini Rack 6U (`U-Rack-6U-TL`) |
| **Storage** | Synology 4-bay NAS (UNAS Pro 4 planned) |
| **Remote access** | Tailscale |
| **Segmentation** | 4 VLANs: Management, Trusted, IoT, Guest |

## Topology

```mermaid
flowchart TB
    ISP[ISP: 1 Gbps] -->|WAN| UDM[UDM-Pro<br/>Gateway / Firewall / Controller]
    UDM <-->|SFP+ DAC| SW[Switch Pro Max 24 PoE]
    SW -->|PoE| AP[U7 Pro AP]
    SW --- PP[24-port Cat6 keystone patch panel]

    subgraph V1[VLAN 1: Management]
        UDM
        SW
        AP
    end
    subgraph V2[VLAN 2: Trusted]
        MAC[MacBook]
        NAS[Synology NAS]
    end
    subgraph V3[VLAN 3: IoT]
        DWELO[Dwelo smart-home receiver]
        TV[TV / PlayStation*]
        HUE[Philips Hue hub*]
    end
    subgraph V4[VLAN 4: Guest]
        GUEST[Guest Wi-Fi clients]
    end

    SW --> MAC
    SW --> NAS
    SW --> DWELO
    AP -.-> V2
    AP -.-> V3
    AP -.-> V4
```
<sub>* VLAN for these devices still to be confirmed. See [docs/04-network-design.md](docs/04-network-design.md).</sub>

## Rack elevation (6U)

| U | Device | Notes |
|---|---|---|
| top | U7 Pro | Sitting on the top of the rack (not mounted) |
| 6 | 24-port Cat6 keystone patch panel | Short white jumpers down to the switch |
| 5 | Switch Pro Max 24 PoE | Core switch, PoE for the AP |
| 4 | UDM-Pro | Gateway, uplinked to the switch over SFP+ DAC |
| 3 | *Open* | Set aside for the UNAS Pro 4 |
| 1–2 | Power Distribution Pro | 2U PDU |

## Documentation

| # | Doc | What's inside |
|---|---|---|
| 01 | [Planning & requirements](docs/01-planning.md) | Goals, constraints, decisions and trade-offs |
| 02 | [Hardware & BOM](docs/02-hardware.md) | What was bought, what was deferred, and why |
| 03 | [Physical build](docs/03-physical-build.md) | Racking, patching, the Cat6 run |
| 04 | [Network design](docs/04-network-design.md) | VLANs, SSIDs, port profiles |
| 05 | [Firewall policy](docs/05-firewall.md) | Inter-VLAN rules and the intent behind them |
| 06 | [Wireless](docs/06-wireless.md) | U7 Pro placement and SSID settings |
| 07 | [Remote access](docs/07-remote-access.md) | Tailscale |
| 08 | [Hardening checklist](docs/08-hardening-checklist.md) | Security baseline to work through |
| 09 | [Validation & testing](docs/09-validation.md) | Proving the segmentation works (nmap, ping, captures) |
| 10 | [Roadmap](docs/10-roadmap.md) | UNAS, UPS, cameras, house move |
| — | [Build log](CHANGELOG.md) | Dated timeline of the build |

## Skills demonstrated

- Network segmentation with 802.1Q VLANs and matching SSIDs and switch port profiles
- Zone and inter-VLAN firewall policy design (default-deny for IoT and Guest)
- Ubiquiti UniFi administration (UDM-Pro, UniFi Network, PoE switching, Wi-Fi 7)
- Physical infrastructure: rack layout, keystone patch panel, Cat6 cabling, power distribution
- Zero-trust-style remote access with Tailscale instead of port forwarding
- Validating security controls with testing rather than assuming they work

## Sanitization

This repo is public. Public IPs, MAC addresses, serial numbers, Wi-Fi names and passwords, and Tailscale node names are left out or replaced. Subnets shown are example values. Photo metadata (GPS and device info) was removed.
