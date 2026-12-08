# 06: Wireless

## Hardware

- **U7 Pro** (Wi-Fi 7, tri-band 2.4/5/6 GHz), powered over PoE from the Pro Max 24.
- Currently **sitting on top of the rack**. Coverage is sufficient for a one-bedroom apartment.

## Placement: honest note

The U7 Pro is designed to mount on a ceiling and radiate downward. Lying on top of a waist-high rack works in a small apartment, but expect weaker coverage in far rooms and on 6 GHz. At the house it should go on the ceiling, centered in the living space, with a second AP if needed.

## Settings worth checking

| Setting | Recommendation |
|---|---|
| Channel width | 5 GHz at 80 MHz. 6 GHz at 160 MHz is fine in an apartment if clients support it |
| Transmit power | Auto or medium. High power in a small space hurts roaming and adds noise |
| Band steering | On for the Trusted SSID |
| IoT SSID | 2.4 GHz only if the devices are 2.4-only |
| Guest | Client device isolation on |
| WPA3 | Trusted SSID uses WPA3 (or WPA2/WPA3 transition) |
| PMF | Required on the Trusted SSID if all clients support it |

## TODO

- [ ] Run a WiFiman or UniFi RF scan and save a screenshot to `images/` to show coverage and neighboring channels.
