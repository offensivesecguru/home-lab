# home-lab

A self-hosted, legal pentest/OSCP practice lab: deliberately vulnerable targets
on a Synology NAS, attacked from a Kali VM over the LAN. No paid platforms.

> Only ever attack targets you own or are explicitly authorized to test.

## Network

The lab runs on an all-UniFi segmented home network (UDM-Pro, Pro Max 24 PoE, U7 Pro, 4 VLANs). Build docs, firewall policy and segmentation tests: **[home-network/](home-network/README.md)**

## Components

| Target | How it runs | Purpose |
|--------|-------------|---------|
| Juice Shop, DVWA, WebGoat, Mutillidae | Synology **Container Manager** (`docker-compose.yml`) | Web-app vulns (SQLi, XSS, access control) |
| Full-host boxes (VulnHub) | Synology **Virtual Machine Manager** | Full scan -> shell -> privesc chains |
| Kali | VM (Parallels/UTM/VMM) | Attacker |

## Web-app lab (Container Manager)

1. Package Center -> install **Container Manager**.
2. Project -> Create -> name `vuln-lab`, pick a path, **Source: Create docker-compose.yml**, paste `docker-compose.yml` from this repo.
3. Skip the Web Station prompt. Build. All four containers go green.
4. From Kali: `nmap -sV -p 3000,8080,8081,8082 <NAS-IP>` then browse the ports.

Reach the apps at:
- `http://<NAS-IP>:3000` — Juice Shop
- `http://<NAS-IP>:8080` — DVWA (`admin` / `password`, then *Create/Reset DB*)
- `http://<NAS-IP>:8081/WebGoat` — WebGoat (register a user)
- `http://<NAS-IP>:8082` — Mutillidae

### Gotcha: do not use `internal: true`
On Synology, marking the compose network `internal: true` blocks the published
ports from being exposed on the NAS (containers become unreachable). Use the
default bridge (as in `docker-compose.yml`) and isolate egress at the router.

## Full-host boxes (VMM)

1. VMM -> **Storage -> Create** a storage resource first (Btrfs volume).
2. Download a VulnHub box that ships as **`.ova`** *via the browser* (direct curl
   often returns an HTML redirect). Verify: `tar tf box.ova` lists `.ovf` + `.vmdk`.
3. VMM -> **Create v -> Import -> Import from OVA files -> Upload from PC**.
4. General specs: **Machine type PC** (i440fx), **Firmware Legacy BIOS**, **Autostart No**.
5. Power on, find it from Kali (`sudo nmap -sn <LAN>/24`), attack.

### Gotchas
- VMM's create wizard **cannot import a raw `.vmdk`** (only blank disks) — use OVA import.
- VMM's OVF parser is picky; if a valid OVA fails to parse, repackage it
  (extract, drop the `.mf`, re-tar with the `.ovf` first).

## Isolation

- **VM targets:** static IP + router rule blocking that IP from WAN and from the
  rest of the LAN (allow only the attacker). The no-gateway trick only works if
  the target shares the attacker's subnet.
- **Containers:** egress is awkward to block at the router (they SNAT to the NAS
  IP). Keep them unprivileged, never port-forward them, and never expose via
  QuickConnect.

## License / credit

Target images belong to their respective projects (OWASP, VulnHub authors, etc.).
This repo only contains the orchestration + notes.

## Practice boxes (VulnHub)

Import flow: download the `.ova` via the browser, `tar tf` to verify it lists
`.ovf` + `.vmdk`, then VMM -> Create > Import > from OVA (Machine type PC,
Legacy BIOS, Autostart No). Power on, find it from the attacker with
`sudo nmap -sn <LAN>/24`, and go.

| Box | Focus | Link |
|-----|-------|------|
| Basic Pentesting: 1 | Web -> shell -> privesc (beginner) | https://www.vulnhub.com/entry/basic-pentesting-1,216/ |
| Mr-Robot: 1 | WordPress -> shell -> SUID nmap | https://www.vulnhub.com/entry/mr-robot-1,151/ |
| Stapler: 1 | Many foothold paths, enumeration | https://www.vulnhub.com/entry/stapler-1,150/ |
| SickOs: 1.2 | Web upload -> cron privesc | https://www.vulnhub.com/entry/sickos-12,144/ |
| DC-1 | Drupal -> exploit -> SUID find | https://www.vulnhub.com/entry/dc-1,292/ |
| DC-2 | WP + rbash escape + git privesc | https://www.vulnhub.com/entry/dc-2,311/ |
| DC-3..DC-9 | One distinct technique each | https://www.vulnhub.com/?q=DC |

> Always `tar tf` the download first — some boxes ship as `.rar`/`.zip`, and a bad
> curl URL silently saves an HTML page.

## Writeups

Per-box writeups live in [`writeups/`](writeups/). Copy `writeups/TEMPLATE.md`
to `writeups/<box-name>.md` and fill it in as you go.
