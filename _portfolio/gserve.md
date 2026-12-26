---
title: GServe
description: A laptop with a broken screen, turned into a home server that runs Debian and Docker.
thumbnail: /assets/images/gserve/jellyfin-home.webp
thumbnail_alt: The home page of the Jellyfin media server that runs on GServe
period: Since May 2024
context: Personal project
stack: [Debian 12, Docker, Nginx Proxy Manager]
links:
  - label: Setup write-up
    url: /blog/gserve/
  - label: Security write-up
    url: /blog/securing-server/
order: 5
---

GServe is my home server. It's a gifted HP Envy x360 laptop with a broken screen, running Debian 12 without a display and hosting its services in Docker.

- **Hardware:** a 12th Gen Intel i7-1255U with Iris Xe graphics and 16 GB of memory.
- **Services:** Jellyfin for media, OpenWebUI for AI models, Immich for photos, Pi-hole for DNS and ad blocking, Uptime Kuma for monitoring, and others.
- **Networking:** a static IP, a reverse proxy with SSL, split DNS, and WireGuard for access from anywhere.
