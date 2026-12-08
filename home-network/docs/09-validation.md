# 09: Validation & Testing

Firewall rules only count if they're tested. Each test below lists the expected result. Record the actual result and paste output or screenshots into `evidence/` (sanitized).

## Setup
- **Test box:** Kali VM or laptop. Join each VLAN in turn using its SSID or a port set to that VLAN's profile.
- Replace the example subnets (`10.0.X.0/24`) with your real ones.

## 1. IoT isolation (most important)

Connect to the **IoT** SSID:

```bash
ping -c 3 10.0.2.1          # Trusted gateway IP          → expect: no reply
ping -c 3 <nas-ip>          # Synology on Trusted          → expect: no reply
nmap -sn 10.0.2.0/24        # sweep Trusted                → expect: 0 hosts up
nmap -sn 10.0.1.0/24        # sweep Mgmt                   → expect: 0 hosts up
nmap -p 22,80,443 10.0.3.1  # UDM admin from IoT           → expect: filtered
nslookup example.com        # DNS via gateway              → expect: resolves
curl -I https://example.com # internet                     → expect: 200/301
```

## 2. Trusted can manage everything

Connect to the **Trusted** network:

```bash
nmap -sn 10.0.3.0/24        # sees IoT devices             → expect: hosts up
curl -kI https://10.0.1.1   # UniFi UI                     → expect: reachable
```

## 3. Guest is internet only

```bash
nmap -sn 10.0.0.0/16        # any internal                 → expect: nothing
# Second guest device: ping between guests                 → expect: no reply (isolation)
```

## 4. WAN exposure

From a phone hotspot (outside the network):

```bash
nmap -Pn --top-ports 1000 <public-ip>  → expect: all filtered
```

## 5. VLAN hopping sanity check

- Plug a laptop into an **IoT** access port and set a VLAN 2 tag on the NIC. Expect no connectivity, because access ports drop tagged frames for other VLANs.
- Plug into an **unused** port. Expect no DHCP lease once unused ports are disabled.

## Results log

| Date | Test | Expected | Actual | Pass? |
|---|---|---|---|---|
| | IoT → Trusted ping | Fail | | |
| | IoT → Mgmt sweep | 0 hosts | | |
| | IoT → UDM :443 | Filtered | | |
| | Trusted → IoT | Reachable | | |
| | Guest → internal | Nothing | | |
| | WAN scan | All filtered | | |
