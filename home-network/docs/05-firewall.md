# 05: Firewall Policy

## Intent

- **IoT** can reach the internet and nothing internal.
- **Trusted** can reach everything, including Management, so I can administer the gear.
- **Guest** is internet only, with clients isolated from each other.
- **Management** is reachable only from Trusted.

## Inter-VLAN matrix

Rows are the source and columns are the destination.

| From → To | Mgmt | Trusted | IoT | Guest | Internet |
|---|---|---|---|---|---|
| **Mgmt** | ✅ | ✅* | ✅* | ❌ | ✅ |
| **Trusted** | ✅ | ✅ | ✅ | ❌ | ✅ |
| **IoT** | ❌ | ❌ (return only) | ✅ | ❌ | ✅ |
| **Guest** | ❌ | ❌ | ❌ | ❌ (isolated) | ✅ |

<sub>* Mgmt-initiated traffic is limited to what the UniFi devices need. "Return only" means replies are allowed for connections that Trusted started.</sub>

## Rule set (UniFi zone-based firewall / custom policies)

Order matters: allow established and related traffic first, then the blocks.

| # | Action | Source | Destination | Protocol / ports | Purpose |
|---|---|---|---|---|---|
| 1 | Allow | Any | Any | Established / Related | Let replies back through |
| 2 | Drop | Any | Any | Invalid state | Drop malformed traffic |
| 3 | Allow | Trusted | Mgmt | Any | Admin access |
| 4 | Allow | Trusted | IoT | Any | Control IoT from the phone or laptop |
| 5 | Allow | IoT | Gateway | UDP 53, UDP 67-68 | DNS and DHCP only |
| 6 | Block | IoT | Mgmt, Trusted, Guest | Any | IoT isolation |
| 7 | Block | IoT | Gateway | TCP 22, 80, 443 | IoT can't reach the UDM admin pages |
| 8 | Block | Guest | RFC1918 | Any | Guest is internet only |

> ⚠️ **TODO(verify):** This table describes what the rules are meant to do. Export or screenshot the actual policies from UniFi Network and confirm they match. Then prove it with [09-validation.md](09-validation.md).
