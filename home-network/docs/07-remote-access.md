# 07: Remote Access

## Approach: Tailscale, no port forwards

Remote access uses **Tailscale** (a WireGuard-based mesh VPN). There are **no inbound port forwards** on the UDM-Pro, so the WAN exposes nothing to scan or exploit.

## Why not port forwarding

- Every forwarded port is attack surface that anyone on the internet can reach.
- Tailscale authenticates through an identity provider, supports MFA, and has device approval and ACLs.

## Hardening Tailscale

- [ ] MFA on the identity provider account
- [ ] Device approval enabled
- [ ] Key expiry left **on** for laptops and phones. Disable it only for always-on nodes such as a subnet router
- [ ] ACLs set so only my devices can reach the NAS and admin UIs
- [ ] If a subnet router is used, advertise **only** the Trusted subnet, never IoT or Guest

## Verify

```bash
# From outside the network (phone hotspot), confirm nothing is open on the WAN
nmap -Pn -p- <public-ip>
```
Expect all ports to be filtered or closed.
