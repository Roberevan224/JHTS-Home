# JHTS Home v1.0

A no-Linux, browser-first smart-home dashboard. The Chromebook is an administrator client, not the server.

## Working in v1.0
- Responsive dashboard for phones, tablets, Chromebooks and computers.
- Local device/room registry: add, edit, delete, search and filter.
- Favorites, demo state toggles, named scene shortcuts.
- JSON backup export/import.
- Installable PWA with offline app-shell caching.
- Optional cloud API health, local bridge health and GitHub release notifications.

## Honest feature boundary
This is a working dashboard and registry. It does not yet control physical Alexa, Roku, Fire TV, Matter or light devices. Real device control needs vendor integrations or a compatible authenticated local bridge. Cloudflare Workers cannot directly reach private LAN IPs. Shared cloud accounts, cross-device database sync, secure bridge relay and vendor adapters are future work.

## Run without Linux
Download the repository ZIP, extract it, and open web/index.html. For PWA installation/offline caching, publish web/ to an HTTPS static host.

## Cloudflare Pages
Connect this GitHub repository to Cloudflare Pages. Use no build command and set output directory to web.

## Optional Worker
Deploy cloudflare/worker.js as a Worker, then set apiBase in web/config.js. The Worker provides health and release metadata endpoints only.

## GitHub update notices
web/config.js points to Roberevan224/JHTS-Home. Publish a GitHub Release to make it discoverable. Updates are notifications only, never auto-installed.

See docs/BRIDGE.md for bridge requirements. Never expose a local bridge directly to the public internet.