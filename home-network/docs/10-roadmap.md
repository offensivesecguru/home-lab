# 10: Roadmap

## Near term (apartment)
- [ ] **UNAS Pro 4** (~Jan 2027) in U3, connected to the switch over a DAC. Decide whether to buy new drives (redundancy) or migrate from the Synology
- [ ] Synology's role after the UNAS: backup target for the UNAS (3-2-1)
- [ ] Connect the Philips Hue hub on IoT
- [ ] Decide TV and PlayStation placement (IoT or Media VLAN)
- [ ] Replace Pi-hole DNS filtering
- [ ] **Lab VLAN** for the vulnerable targets on the NAS (Docker apps + VulnHub VMs), firewalled to the attacker host only
- [ ] Work through the [hardening checklist](08-hardening-checklist.md) and [validation tests](09-validation.md)
- [ ] Forward syslog to the home-lab SIEM

## House move (2027)
- [ ] **Second stacked rack** with the **UPS 2U** to cover gateway, switch and NAS
- [ ] Ceiling-mount the U7 Pro, and add APs as coverage requires
- [ ] **UniFi Protect cameras**: install a Protect drive in the UDM-Pro, and create a dedicated **Cameras VLAN** with no internet egress (local recording only)
- [ ] Structured cabling to a central closet, using the full 24-port patch panel
- [ ] Use the Flex Mini 2.5G as a desk or entertainment-center switch
