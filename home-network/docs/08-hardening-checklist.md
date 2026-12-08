# 08: Hardening Checklist

A working list. Check items off as they're done, and add a screenshot or note as evidence.

## Gateway / controller
- [ ] Local admin account with a strong unique password and MFA on the UI account
- [ ] SSH disabled, or key-only and restricted to Trusted
- [ ] Firmware and UniFi Network on current stable releases, with auto-update decided deliberately
- [ ] Admin UI reachable only from Trusted and Mgmt (see [firewall rule 7](05-firewall.md))
- [ ] Remote management via UniFi cloud: decide on or off. Tailscale covers remote admin
- [ ] Config backups scheduled, with one copy saved off the device (on the NAS)

## Lab isolation
- [ ] **Move the vulnerable lab off Trusted.** The NAS runs Juice Shop, DVWA, WebGoat, Mutillidae and VulnHub VMs (see the [repo root README](../../README.md)) and sits on the Trusted VLAN next to the MacBook. Create a **Lab VLAN** (e.g. VLAN 5) with no internet egress and access only from the Kali host. Vulnerable targets should never share a VLAN with personal devices

## Switching
- [ ] Unused switch ports set to a disabled or "blackhole" profile
- [ ] Move Management off VLAN 1, so default-VLAN traffic isn't trusted
- [ ] Storm control and loop protection enabled
- [ ] Port isolation considered for IoT ports

## Threat management
- [ ] IDS/IPS (CyberSecure / Threat Management) enabled. Start in IDS mode, review alerts, then move to IPS
- [ ] Region or ad blocking reviewed
- [ ] **DNS filtering replacement** for the retired Pi-hole: UniFi Ad Blocking, a filtering upstream (NextDNS / Quad9), or bring Pi-hole back on the Trusted or Mgmt VLAN
- [ ] Block IoT from using its own DNS (force port 53 to the gateway) so devices can't bypass filtering

## Logging & visibility (SOC practice)
- [ ] Send UDM-Pro syslog / SIEM integration to the home-lab Splunk or Elastic
- [ ] Build a dashboard of blocked inter-VLAN attempts from IoT, which is good practice for IR analysis
- [ ] Alert on new or unknown client joins

## Wireless
- [ ] WPA3 on Trusted, PMF required
- [ ] Guest client isolation verified
- [ ] WPS off
