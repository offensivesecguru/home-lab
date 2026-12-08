# 03: Physical Build

## Rack layout

The order, from top to bottom, was chosen so short jumpers run straight down. The patch panel sits directly above the switch, and the gateway sits directly below the switch so the DAC run is short.

```
 ┌──────────────────────────────┐
 │        U7 Pro (on top)       │
 ├──────────────────────────────┤
6│  24-port Cat6 patch panel    │
5│  Switch Pro Max 24 PoE       │
4│  UDM-Pro                     │
3│  [ open: UNAS Pro 4 ]        │
2│  Power Distribution Pro      │
1│  (2U)                        │
 └──────────────────────────────┘
        casters (mobile)
```

## Steps

1. **Assembled the toolless rack** and fitted it with casters so it can roll out for rear access.
2. **Mounted the PDU Pro** at the bottom (U1–U2). Heaviest power cabling stays low and short.
3. **Racked the UDM-Pro (U4) and Pro Max 24 PoE (U5).**
4. **Connected the UDM-Pro to the switch over an SFP+ DAC.** This is a 10G link between them, so inter-VLAN routing isn't limited by a 1G copper port.
5. **Installed the keystone patch panel (U6)** and patched every port down to the switch with short white jumpers. Ports are 1:1 (panel port N → switch port N).
6. **Ran Cat6** from behind the living-room TV stand to the desk, routed to stay mostly out of sight.
7. **Moved the WAN** from the Netgear to the UDM-Pro (Dec 3, 2026) and confirmed internet.
8. **Placed the U7 Pro** on top of the rack, powered by PoE from the switch.

## Lessons learned

- **Plan the rack U by U before buying.** A 2U UPS and a 2U PDU together consume a third of a 6U rack.
- **1:1 patching is easy to troubleshoot.** Port 7 on the panel is port 7 on the switch.
- TODO: Label patch-panel ports with what they connect to, and add a port map table here.

## Port map (fill in)

| Switch port | Patch panel | Device | Port profile / VLAN |
|---|---|---|---|
| SFP+ 1 | — | UDM-Pro (DAC) | Trunk |
| ? | ? | U7 Pro | Trunk (Mgmt native) |
| ? | ? | MacBook | Trusted |
| ? | ? | Synology NAS | Trusted |
| ? | ? | Dwelo receiver | IoT |
