# Debian 13 deployment

This checkout builds the full server from source: a Node 22 / Fastify API, SQLite storage,
and a React web player. Android devices retrieve the shared login using TV access codes;
browser and IPTV playback use the streaming proxy. A Jio login is still required.

## Start and update

Run these commands from this `server` directory:

```sh
docker compose --env-file .env.debian -f compose.debian.yml up -d --build
docker compose --env-file .env.debian -f compose.debian.yml ps
docker compose --env-file .env.debian -f compose.debian.yml logs --tail=50
```

The deployment binds to `JTV_BIND_IP` from the ignored `.env.debian` file. With no
environment file it binds to localhost, allowing first-run password setup before LAN access.
Set `JTV_BIND_IP` to the server's LAN IPv4 address after completing setup. Update that value
if the server's address changes; a DHCP reservation is useful.

HTTP and Android discovery use port **29180**. HTTPS uses **29181** both inside and outside
the container, so the dashboard reports the correct port. This avoids the existing Tailscale
listener on 8443. The HTTPS certificate is self-signed; browser DRM playback also requires
Widevine support and a secure context accepted by the browser.

The dashboard password generated during this installation is stored locally in
`.env.debian.admin-password` (mode 0600, gitignored). It is a password record, not a Compose
environment file. The application stores its password hash in the data volume. Change the
password in the dashboard and update or remove the local password record afterward.

Sign in to the dashboard, open **Account**, and complete Jio mobile-number / OTP login.
Use **TV access codes** to connect the Android app to `http://<LAN-IP>:29180`.
The Account page also builds M3U playlist URLs for IPTV players.

The `jtv-debian_jtv-data` Docker volume contains SQLite credentials, settings and certificates.
It survives rebuilds and `docker compose down`. Do not use `down -v` unless you intend to
delete this data. Back up the volume with the service stopped for a consistent SQLite copy.
The container restarts automatically unless explicitly stopped. Docker itself must be enabled
at boot. Logs rotate at three files of 10 MB each.

For source updates, fetch and review upstream changes, merge them into your fork, then rebuild
with the command above. The checkout is shallow and sparse (the `server` directory and root
files); `git sparse-checkout add android lite` retrieves those components when needed.

This configuration is for direct LAN access. It disables forwarded-header trust and does not
configure an internet-facing reverse proxy or router port forwarding.

## Validation and limitations

The initial build used upstream commit `eb2e2e085767d5548a390b66d597a5dd0b11d21f`.
The server typecheck, all 26 upstream unit tests, and production API/UI builds passed.
HTTP/HTTPS health, discovery, dashboard password login, and unauthenticated access rejection
were checked. Setup persisted across container recreation.
Its dependency audit reports 8 server production findings (4 moderate, 3 high, 1 critical)
and 9 web build dependency findings (3 moderate, 6 high). These are audit findings, not a
verification that each issue is reachable in this application. Resolving all findings requires
dependency upgrades, including major versions; this deployment retains upstream's lockfiles.
Review and address them before considering public hosting. Playback and Jio token refresh
still need validation with your own authenticated account.
