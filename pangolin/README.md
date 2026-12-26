# Pangolin Remote Access Guide (with Split-Horizon Authentik)

This folder runs **Pangolin** (`pangolin` + `gerbil` + `traefik`) locally for testing, and is structured to move cleanly to a cloud VPS later.

## Architecture Overview

To keep a single consistent OIDC Issuer URL (`https://authentik.nanohadi.com`) for both **Immich** and **Nextcloud**, Authentik uses **split-horizon DNS**:

- **On LAN / WireGuard (`192.168.0.x`) & TrueNAS containers:**
  - AdGuard Home resolves `authentik.nanohadi.com` → `192.168.0.246` (Nginx Proxy Manager → Authentik `:30140`).
  - Internal apps (`*.nanohadi.com`) continue using Nginx Proxy Manager locally as before.
- **External (via Pangolin on VPS):**
  - Cloudflare DNS points `authentik.nanohadi.com` and the 4 `*.external.nanohadi.com` domains → `<VPS_PUBLIC_IP>`.
  - Traffic flows: `Client → VPS (Traefik/Pangolin) → WireGuard tunnel (Gerbil ↔ Newt) → TrueNAS 192.168.0.246:<app-port>`.
  - External traffic bypasses Nginx Proxy Manager completely.

---

## 1. Pangolin Resources (Expose Only These 5 Services)

Pangolin exposes **nothing by default**—only explicitly configured Resources are reachable.
`config/config.yml` includes both `external.nanohadi.com` (`domain1`) and `nanohadi.com` (`domain2`, solely so you can attach `authentik.nanohadi.com`).

Create these **5 Resources** in the Pangolin UI (`http://localhost:8080` during local testing):

| External Hostname | Target (`192.168.0.246`) | Pangolin Platform Auth (SSO) | Notes |
| :--- | :--- | :--- | :--- |
| `immich.external.nanohadi.com` | `http://192.168.0.246:30041` | **OFF** (Public) | Mobile app & Authentik handle auth |
| `nextcloud.external.nanohadi.com` | `http://192.168.0.246:30027` | **OFF** (Public) | Sync/mobile clients & Authentik handle auth |
| `jellyfin.external.nanohadi.com` | `http://192.168.0.246:30013` | **OFF** (Public) | TV/mobile apps need direct API access |
| `seerro.external.nanohadi.com` | `http://192.168.0.246:30357` | Optional (OFF or ON) | Web-only; verify `seerro` vs `seerr` spelling |
| `authentik.nanohadi.com` | `http://192.168.0.246:30140` | **OFF** (Public) | **Must be OFF** so OIDC login redirects work |

> **Site setup:**
> - For quick local testing right now: use a **Local** site.
> - To test the real VPS tunnel model (and in production on a VPS): create a **Newt Tunnel** site in Pangolin and deploy `fosrl/newt` on TrueNAS (`192.168.0.246`). Newt dials out over WireGuard (`51820/udp`) with **zero inbound ports opened on your router**.

---

## 2. AdGuard Home (`http://192.168.0.246:30004` / `adguard.nanohadi.com`)

Go to **Filters → DNS rewrites** and add:

| Domain | Answer | When to Keep |
| :--- | :--- | :--- |
| `authentik.nanohadi.com` | `192.168.0.246` | **Permanent** — keeps LAN browsers & TrueNAS containers (Immich/Nextcloud OIDC backchannel) hitting Authentik locally even after Cloudflare points it to the VPS. |

### Optional (only while testing Pangolin locally on this PC `192.168.0.165`)
Because `*.external.nanohadi.com` currently points to `192.168.0.246` in Cloudflare, to test routing through this local Docker stack you can either:
- Add temporary `/etc/hosts` entries on this PC pointing the 4 `*.external.nanohadi.com` domains to `127.0.0.1` and visit `http://<service>.external.nanohadi.com:8080`, **or**
- Add temporary DNS rewrites in AdGuard pointing them to `192.168.0.165` (remove these once you switch Cloudflare to your VPS IP).

---

## 3. Nginx Proxy Manager (`http://192.168.0.246:30020` / `nginx.nanohadi.com`)

- **Do NOT add** `*.external.nanohadi.com` proxy hosts in NPM — Pangolin (Traefik) handles external proxying and TLS directly.
- **Keep `authentik.nanohadi.com` in NPM as-is:**
  - LAN clients and TrueNAS containers resolve `authentik.nanohadi.com` → `192.168.0.246` via AdGuard and hit NPM.
  - Ensure **Websockets Support** is enabled on the `authentik.nanohadi.com` proxy host.
  - Because NPM uses **Cloudflare DNS-01** validation for Let's Encrypt, pointing `authentik.nanohadi.com` to your VPS IP in Cloudflare will **not** break NPM's local SSL certificate renewals.

---

## 4. Cloudflare DNS (`nanohadi.com`)

Keep all records set to **DNS only (grey cloud / unproxied)** so Traefik terminates TLS and large media streams/uploads (Jellyfin, Immich) don't hit Cloudflare's proxy limits.

When you move Pangolin to your VPS, update **only these records** to `<VPS_PUBLIC_IP>`:
- `pangolin.external.nanohadi.com` → `<VPS_PUBLIC_IP>` *(Pangolin dashboard)*
- `immich.external.nanohadi.com` → `<VPS_PUBLIC_IP>`
- `nextcloud.external.nanohadi.com` → `<VPS_PUBLIC_IP>`
- `jellyfin.external.nanohadi.com` → `<VPS_PUBLIC_IP>`
- `seerro.external.nanohadi.com` → `<VPS_PUBLIC_IP>`
- `authentik.nanohadi.com` → `<VPS_PUBLIC_IP>` *(overridden locally to `192.168.0.246` by AdGuard)*

Leave all other `*.nanohadi.com` records (`truenas`, `adguard`, `nginx`, `immich.nanohadi.com`, `nextcloud.nanohadi.com`, `*arr`, etc.) pointing to `192.168.0.246`.

---

## 5. Authentik, Immich, and Nextcloud Config

### Authentik (`https://authentik.nanohadi.com`)
Keep your existing internal Redirect URIs and **append** the external ones:

- **Immich OAuth2/OIDC Provider → Redirect URIs:**
  - `https://immich.external.nanohadi.com/auth/login`
  - `https://immich.external.nanohadi.com/user-settings`
  - `app.immich:///oauth-callback` *(if using the mobile app)*
- **Nextcloud OAuth2/OIDC Provider → Redirect URIs:**
  - `https://nextcloud.external.nanohadi.com/apps/user_oidc/code` *(if using `user_oidc`)*
- **Security hardening (important since Authentik will be publicly reachable on the VPS):**
  - Enforce **MFA (TOTP / Passkey / WebAuthn)** on all accounts, especially `akadmin`/superusers.
  - Keep public self-enrollment/registration **disabled**.

### Nextcloud (`config.php`)
- Add `'nextcloud.external.nanohadi.com'` to `trusted_domains`.
- Add the host/container IP running Newt (and `192.168.0.165` during local testing) to `trusted_proxies`.
- Keep `'overwriteprotocol' => 'https'` (for VPS HTTPS) and **do not hardcode** `overwritehost` so both `nextcloud.nanohadi.com` and `nextcloud.external.nanohadi.com` work at the same time.

### Immich
- No issuer URL change needed—Immich builds redirect URLs dynamically from the incoming host header.
- In the **Immich mobile app**, you can enable **Automatic URL Switching**: local Wi-Fi → `https://immich.nanohadi.com`, cellular/external → `https://immich.external.nanohadi.com`.

---

## 6. Checklist When Moving from Local Testing to a VPS

1. In `docker-compose.yml`, change Gerbil's HTTP/HTTPS port mappings from `8080:80` / `8443:443` back to `80:80` / `443:443`.
2. In `config/config.yml`:
   - Set `gerbil.base_endpoint` to your VPS IP or `pangolin.external.nanohadi.com`.
   - Set `app.dashboard_url` and `server.cors.origins` to `https://pangolin.external.nanohadi.com`.
   - Add `cert_resolver: "letsencrypt"` under both `domain1` and `domain2`.
3. In `config/traefik/traefik_config.yml`, uncomment `certificatesResolvers.letsencrypt` with your email.
4. In `config/traefik/dynamic_config.yml`, update `Host(\`localhost\`)` to `Host(\`pangolin.external.nanohadi.com\`)` on `websecure` with `tls.certResolver: letsencrypt` (and an HTTP→HTTPS redirect on `web`).
5. *(Defense-in-depth on TrueNAS)* Optionally restrict the Newt container's outbound firewall rules on TrueNAS so it can only reach `192.168.0.246` TCP ports `30041`, `30027`, `30013`, `30357`, and `30140` (plus outbound UDP `51820`/`21820` and TCP `443` to the VPS).
