# 04: Network Design

## VLANs

> Subnets below are **example values** for the public repo. Replace them with your own scheme, or leave them as they are.

| VLAN ID | Name | Example subnet | Purpose | Members |
|---|---|---|---|---|
| 1 | Management | 10.0.1.0/24 | UniFi devices only | UDM-Pro, Pro Max 24, U7 Pro |
| 2 | Trusted | 10.0.2.0/24 | Personal devices | MacBook, Synology NAS |
| 3 | IoT | 10.0.3.0/24 | Smart-home and untrusted devices | Dwelo receiver (wired), Hue (planned), TV/PS? |
| 4 | Guest | 10.0.4.0/24 | Visitors, internet only | Guest Wi-Fi |

## SSIDs

Each VLAN except Management has a matching SSID.

| SSID | VLAN | Security | Notes |
|---|---|---|---|
| *(trusted)* | 2 | WPA3 / WPA2-WPA3 | Personal devices |
| *(iot)* | 3 | WPA2 | Many IoT devices can't use WPA3. Use 2.4 GHz if needed |
| *(guest)* | 4 | WPA2/WPA3 + client isolation | UniFi guest policies |

## Switch port profiles

| Profile | Native VLAN | Tagged | Used for |
|---|---|---|---|
| Trusted | 2 | none | MacBook, NAS |
| IoT | 3 | none | Dwelo receiver |
| AP trunk | 1 | 2, 3, 4 | U7 Pro |
| Uplink | 1 | all | UDM-Pro DAC |

## Design notes / open items

- **VLAN 1 as Management.** VLAN 1 is the default, so an unconfigured port lands there. A common hardening step is to move management to a non-default VLAN and set unused ports to a disabled or "blackhole" profile. Tracked in the [hardening checklist](08-hardening-checklist.md).
- **TV and PlayStation:** decide whether they go on IoT, Trusted, or their own Media VLAN. IoT is the safer default.
- **Hue hub:** connect it on IoT. If Hue needs to be discovered from the Trusted VLAN, enable mDNS for those two VLANs only, not for every network.
