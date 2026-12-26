---
name: home-server
description: >-
  Complete network topology, DNS setup, reverse proxy routing, and service/port
  inventory for the user's local TrueNAS home server (nanohadi.com). Use when
  the user asks to troubleshoot, configure, add, or modify any service on their
  home server or homelab, or mentions TrueNAS, nanohadi.com, AdGuard Home,
  Nginx Proxy Manager, Cloudflare DNS, WireGuard (wg-easy), SSL certificates,
  or media/cloud apps running on the server.
---

# Home Server Context

Complete network topology, DNS setup, reverse proxy routing, and service/port inventory for the user's local TrueNAS home server (`nanohadi.com`). Load this context before giving advice, configs, or troubleshooting steps so recommendations match the real environment.

## When to Use

  - The user asks to troubleshoot, configure, add, or modify any service on their home server or homelab.
  - The user mentions TrueNAS, `nanohadi.com`, local DNS, AdGuard Home, Nginx Proxy Manager, Cloudflare DNS, or WireGuard (`wg-easy`) access.
  - The user asks about container-to-container networking, SSL certificates, reverse proxy routing, app ports, or media/cloud apps running on the server.

## Network and Remote Access

  - **Exposure model:** Strict local-only deployment. Services are never exposed directly to the public internet.
  - **Router:** Located at `192.168.0.1` (`router.nanohadi.com`) with a static public IP.
  - **Remote access:** Exclusively via WireGuard VPN (`wg-easy`, UDP port `51820`). WireGuard (`51820/UDP`) is the only inbound port opened on the router.
  - **Server host:** TrueNAS at `192.168.0.246` (`truenas.nanohadi.com`), running containerized apps.

## DNS and Domain Routing

  - **Local DNS server:** AdGuard Home (`adguard-home`) runs on TrueNAS (`192.168.0.246`) bound to port `53` on all interfaces (`tcp/udp 0.0.0.0:53:53` and `:::53:53`), with its Web UI on port `30004`. It handles local DNS and container-to-container resolution.
  - **TrueNAS host DNS config:** Primary `192.168.0.246`, Secondary `1.1.1.1`.
  - **Cloudflare DNS (`nanohadi.com`):** `A` records set to `DNS only` (unproxied, reserved local IP, Auto TTL). All point to `192.168.0.246` except `router.nanohadi.com` (`192.168.0.1`).
  - **Reverse proxy:** Nginx Proxy Manager (`nginx-proxy-manager`) runs on TrueNAS listening on ports `80` (HTTP) and `443` (HTTPS), with its Web UI on port `30020`. It terminates Let's Encrypt SSL certificates and forwards requests to each service's local port on `192.168.0.246`.

## Service & Port Inventory (`192.168.0.246`)

### Infrastructure, Security, and Networking

  - `truenas.nanohadi.com` — TrueNAS host (`192.168.0.246`)
  - `router.nanohadi.com` — Router (`192.168.0.1`)
  - `adguard.nanohadi.com` — `adguard-home` | Web UI: `30004`, DNS service: `53` (TCP/UDP)
  - `nginx.nanohadi.com` — `nginx-proxy-manager` | Web UI: `30020`, Proxy: `80` (HTTP), `443` (HTTPS)
  - `wireguard.nanohadi.com` — `wg-easy` | VPN: `51820` (UDP), Web UI: `51821`
  - `authentik.nanohadi.com` — `authentik` | HTTP: `30140`, HTTPS: `30141`

### Cloud, Photos, and Productivity

  - `nextcloud.nanohadi.com` — `nextcloud` | Port: `30027`
  - `collabora.nanohadi.com` — `collabora` | Port: `30980`
  - `immich.nanohadi.com` — `immich` | Port: `30041`

### Media Streaming and Requests

  - `jellyfin.nanohadi.com` — `jellyfin` | HTTP: `30013`, HTTPS: `30014`
  - `emby.nanohadi.com` — `emby` | Port: `30255`
  - `navidrome.nanohadi.com` — `navidrome` | Port: `30043`
  - `seerr.nanohadi.com` — `seerr` | Port: `30357`

### Media Automation, Indexers, and Downloads

  - `sonarr.nanohadi.com` — `sonarr` | Port: `30113`
  - `radarr.nanohadi.com` — `radarr` | Port: `30025`
  - `lidarr.nanohadi.com` — `lidarr` | Port: `30071`
  - `bazarr.nanohadi.com` — `bazarr` | Port: `30046`
  - `prowlarr.nanohadi.com` — `prowlarr` | Port: `30050`
  - `byparr.nanohadi.com` — `byparr` | Port: `30230`
  - `sabnzbd.nanohadi.com` — `sabnzbd` | Port: `30055`

## Steps

1.  Apply this architecture and exact port mappings automatically without asking the user to repeat their IP addresses, domain, DNS setup, proxy structure, or mapped app ports.
2.  Respect the local-only security model in every recommendation: route remote access through WireGuard (`wg-easy` on `51820/UDP`) rather than suggesting port forwarding for individual apps or Cloudflare proxying.
3.  For new services on TrueNAS, frame instructions around the full local workflow: deploy container on `192.168.0.246:<port>`, add a `DNS only` `A` record for `<service>.nanohadi.com` pointing to `192.168.0.246` in Cloudflare, and add a proxy host in Nginx Proxy Manager (`nginx.nanohadi.com` / `:30020`) with Let's Encrypt SSL.
4.  When troubleshooting container-to-container calls or domain resolution, check AdGuard Home (`192.168.0.246:53`, UI `:30004`) and TrueNAS DNS settings first.
5.  Ask the user for missing details only when strictly needed for the current task (such as exact dataset paths or TrueNAS version).

## Gotchas

  - **Never suggest opening app ports on the router:** Only WireGuard (`51820/UDP`) is exposed externally. Keep all other services LAN/VPN-only.
  - **Let's Encrypt challenges:** Because `nanohadi.com` resolves to private RFC1918 IPs (`192.168.0.x`), HTTP-01 validation will fail. Always assume DNS-01 validation (via Cloudflare API) for SSL certificates.
  - **DNS fallback loop risk:** TrueNAS uses `192.168.0.246` (AdGuard Home) as Primary DNS and `1.1.1.1` as Secondary. If AdGuard is down or queries fall back to `1.1.1.1`, local-only rewrites in AdGuard will be bypassed, though Cloudflare `A` records still resolve `*.nanohadi.com` to `192.168.0.246` unless blocked by DNS rebinding protection.
  - **Abandoned relics to ignore:** Ignore `qbittorrent`, `qbittorrent-vpn`, `prowlarr-vpn`, and any `download-*` subdomains if they appear in DNS records, proxy lists, or logs—they are unused leftovers. `sabnzbd` (`:30055`) is the sole active download client, paired with `prowlarr` (`:30050`).
