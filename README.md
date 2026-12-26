# Home Server Guide

A practical guide to building a quiet, local-only home server for self-hosted photos, cloud storage, and media streaming.

---

## What You'll Get

By the end of this guide, you'll have your own private cloud and media hub running locally:

- **[Immich](https://immich.app/)** — Store, back up, and browse all your photos and videos, just like Google Photos.
- **[Nextcloud](https://nextcloud.com/)** — Store, sync, and share all your files, just like Google Drive.
- **\*arr Stack** ( with **[Moonfin](https://moonfin.io/)** as prefered client) — Browse, request, download, and watch movies and TV series.
- **100% Local & Private** — Nothing is exposed to the public internet; everything is accessible only from your local network or remotely via **WireGuard VPN**.
- **Clean HTTPS Domains** — All services are available on HTTPS domains (e.g. `immich.yourdomain.com`), but those domains resolve to your private IP (e.g. `192.168.0.123`), so no one outside your network can reach them.
---

## Hardware

| Component | Used in This Build | Notes & Recommendations |
| :--- | :--- | :--- |
| **Case** | [Jonsbo N2](https://www.jonsbo.com/en/products/N2Black.html) | Compact NAS-friendly Mini-ITX case. |
| **CPU** | [Intel Core i3-12100](https://www.intel.com/content/www/us/en/products/sku/134584/intel-core-i312100-processor-12m-cache-up-to-4-30-ghz/specifications.html) | Chosen for **Intel Quick Sync Video** hardware transcoding.<br>_If rebuilding today:_ I'd go for an **[Intel Core Ultra 5 245K](https://www.intel.com/content/www/us/en/products/sku/241067/intel-core-ultra-5-processor-245k-24m-cache-up-to-5-20-ghz/specifications.html)**—a bit overkill for a home media server, but much better price-to-performance. |
| **GPU** | None (integrated) | The CPU's integrated graphics are more than enough for media transcoding—and _(foreshadowing)_ we need the Mini-ITX board's single PCIe slot for a dual M.2 adapter. |
| **Motherboard** | [GIGABYTE H610I DDR4](https://www.gigabyte.com/Motherboard/H610I-DDR4-rev-10) | Works fine for this build, though if going with a newer CPU (like the 245K) you'll want a newer, better motherboard to match. |
| **RAM** | 32 GB DDR4 | 16 GB is plenty, but I found a good deal on 32 GB. |
| **PSU** | [FSP Fortron DAGGER PRO 650W](https://www.fsplifestyle.com/en/product/DAGGERPRO650W.html) | Any **SFX** power supply with at least **100W** is more than enough. |
| **SSDs** | 3× 256 GB M.2 NVMe | **1×** for the boot drive, **2×** for apps _(explained later in this guide)_. |
| **HDDs** | 3× 9 TB HDD | For the quietest possible setup, look for **5400 RPM helium-filled [WD Red Plus](https://www.westerndigital.com/products/internal-drives/wd-red-plus-sata-hdd)** drives. |
| **PCIe Adapter** | [AXAGON PCEM2-ND](https://www.axagon.eu/produkty/pcem2-nd) | Dual internal M.2 NVMe PCIe controller card (supports RAID). Needed because Mini-ITX boards lack extra x4 slots and usually don't support **PCIe bifurcation**—this card handles lane splitting on its own so both M.2 drives work in a single PCIe slot. |

---

## TrueNAS Apps

| Group | Name | Domain | Port | Description |
| :--- | :--- | :--- | :--- | :--- |
| Cloud | **Nextcloud** (`nextcloud`) | `nextcloud.nanohadi.com` | `30027` | File storage. |
| Cloud | **Collabora** (`collabora`) | `collabora.nanohadi.com` | `30980` | Online office suite that makes opening and editing documents in Nextcloud work. |
| Media (\*arr stack) | **Seerr** (`seerr`) | `seerr.nanohadi.com` | `30357` | Browse and request movies and TV shows to download. |
| Media (\*arr stack) | **Radarr** (`radarr`) | `radarr.nanohadi.com` | `30025` | Searches for, downloads, and organizes movies. |
| Media (\*arr stack) | **Sonarr** (`sonarr`) | `sonarr.nanohadi.com` | `30113` | Searches for, downloads, and organizes TV series. |
| Media (\*arr stack) | **Lidarr** (`lidarr`) | `lidarr.nanohadi.com` | `30071` | Searches for, downloads, and organizes music. |
| Media (\*arr stack) | **Bazarr** (`bazarr`) | `bazarr.nanohadi.com` | `30046` | Automatically downloads subtitles for movies and TV shows from Radarr and Sonarr. |
| Media (\*arr stack) | **Prowlarr** (`prowlarr`) | `prowlarr.nanohadi.com` | `30050` | Manages the indexers that find where the movies, TV shows, and music are available to download. |
| Media (\*arr stack) | **SABnzbd** (`sabnzbd`) | `sabnzbd.nanohadi.com` | `30055` | Downloads content from Usenet. |
| Media (\*arr stack) | **Jellyfin** (`jellyfin`) | `jellyfin.nanohadi.com` | HTTP: `30013`, HTTPS: `30014` | Media server for watching movies and TV shows. |
| Media (\*arr stack) | **Navidrome** (`navidrome`) | `navidrome.nanohadi.com` | `30043` | Music player. |
| Networking | **Nginx Proxy Manager** (`nginx-proxy-manager`) | `nginx.nanohadi.com` | Web UI: `30020`, Proxy: `80` (HTTP), `443` (HTTPS) | Reverse proxy that routes each domain to its app's port and provides the HTTPS certificates. |
| Networking | **AdGuard Home** (`adguard-home`) | `adguard.nanohadi.com` | Web UI: `30004`, DNS: `53` (TCP/UDP) | Local DNS server that lets apps reach each other over HTTPS via their `*.nanohadi.com` domains (see note below). |
| Networking | **WireGuard** (`wg-easy`) | `wireguard.nanohadi.com` | Web UI: `51821`, VPN: `51820` (UDP) | VPN for connecting to the home network from the internet. |
| Authentication | **Authentik** (`authentik`) | `authentik.nanohadi.com` | HTTP: `30140`, HTTPS: `30141` | Single sign-on (SSO) for apps; currently set up for only a few of them. |
| Photos | **Immich** (`immich`) | `immich.nanohadi.com` | `30041` | Personal photos and videos. |

> [!NOTE]
> **Why AdGuard Home is needed:** Apps talk to each other through their HTTPS domains (e.g. Nextcloud ↔ Collabora, Seerr → Jellyfin), because the SSL certificate is only valid for `*.nanohadi.com`, not for `192.168.0.246:<port>`. For that to work, the domains must resolve to `192.168.0.246` from inside the apps' containers. The most likely reason it breaks without AdGuard is **DNS rebinding protection**: many routers and public DNS resolvers drop answers where a public domain points to a private IP (`192.168.x.x`). The domain then doesn't resolve, and the HTTPS connection fails. AdGuard Home answers these queries locally, so apps always find each other.

### How Users Download a Movie or Show

Users only ever open **[Moonfin](https://moonfin.io/)**. It has Seerr built in, so searching, requesting, and watching all happen in one app. Everything else runs in the background, out of sight.

```mermaid
flowchart TD
    A["Open Moonfin"] --> B["Search for a movie or show"]
    B --> C["Find it"]
    C --> D["Request it"]
    D --> E["Check the download progress"]
    E --> F["Play it"]

    D -. "hidden from the user" .-> H["Behind the scenes: Seerr, Radarr / Sonarr, Prowlarr, SABnzbd, Jellyfin"]
    H -.-> E
```

### How Downloading a Movie or Show Works

```mermaid
flowchart TD
    A["Browse movies and shows in Seerr"] --> B["Request a movie or show in Seerr"]
    B --> C["Seerr sends the request to Radarr (movies) or Sonarr (TV shows)"]
    C --> D["Radarr / Sonarr search for it using Prowlarr's indexers"]
    D --> E["Radarr / Sonarr send the best release to SABnzbd"]
    E --> F["SABnzbd downloads it"]
    F --> G["Radarr / Sonarr rename it and move it into the media library"]
    G --> H["Jellyfin scans the library and adds it"]
    H --> I["Seerr checks Jellyfin regularly and marks the request as Available"]
    I --> J["Watch it in Moonfin / Jellyfin"]
```

Music works the same way, but you add it in **Lidarr** instead of Seerr, and you listen to it in **Navidrome**.

---

## Setup Tutorial

### Step 1: Install TrueNAS

Install **TrueNAS SCALE (Community Edition)** on your server by following the [official TrueNAS installation guide](https://www.truenas.com/docs/scale/gettingstarted/install/) (use one of your 256 GB M.2 NVMe SSDs as the boot drive). Follow the instructions until you can log in and see the TrueNAS dashboard like this:

![TrueNAS Dashboard](photos/dashboard.png)

### Step 2: Create the Storage Pools

Create two ZFS storage pools in TrueNAS (**Storage → Create Pool**):

| Pool Name | Layout | Drives | Usable Space | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `apps` | `1 × MIRROR \| 2 wide` | 2× 256 GB M.2 NVMe SSD | ~240 GiB | Containerized apps and fast app data. |
| `data` | `1 × RAIDZ1 \| 3 wide` | 3× 9 TB HDD | ~18 TiB | Media, photos, and Nextcloud files. |

> When creating the pools, **ignore `Log`, `Spare`, `Cache`, `Metadata`, and `Dedup`**—you don't need any of those vdev types for this setup.

After setting up the pools, your **Storage** tab should look like this:

![TrueNAS Storage Dashboard](photos/storage-dashboard.png)

