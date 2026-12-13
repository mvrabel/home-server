# Home Server Guide

A practical guide to building a quiet, local-only home server for self-hosted photos, cloud storage, and media streaming.

---

## What You'll Get

By the end of this guide, you'll have your own private cloud and media hub running locally:

- **[Immich](https://immich.app/)** — Store, back up, and browse all your photos and videos, just like Google Photos.
- **[Nextcloud](https://nextcloud.com/)** — Store, sync, and share all your files, just like Google Drive.
- **\*arr Stack** (paired with **[Moonfin](https://moonfin.io/)** & **[Seerr](https://seerr.dev/)**) — Browse, request, download, and watch movies and TV series.
- **100% Local & Private** — Nothing is exposed to the public internet; everything is accessible only from your local network or remotely via **WireGuard VPN**.
- **Clean HTTPS Domains** — All services are available on nice HTTPS domains (e.g. `immich.yourdomain.com`), but those domains resolve to your private IP, so no one outside your network can reach them.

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
