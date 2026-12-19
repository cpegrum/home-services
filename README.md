# Home Server Docker Setup
This Repo contains my home server docker setup and currently has the following services:

* Usenet Downloader via Sabnzbd with Sonarr with SWAG reverse proxy
* Tdarr setup for trancoding via CPU with SWAG reverse proxy
* Ollama and Open WebUI AI server with SWAG reverse proxy
* Plex media server with SWAG reverse proxy
* Crowdsec + Swag reverse proxy
* TP-Link Omada network controller


## General Setup
Each `docker-compose-*.yaml` file is its own stack with its own project name (`bookkeeping`, `dmz-ai`, `dmz-media`, `omada`, `plex`, `proxy-waf`), so always pass the file: `docker compose -f docker-compose-<stack>.yaml up -d`.

Every stack has its own SWAG container (`swag-<stack>`) that publishes ports `80` and `443`, so **only run one stack per host** (or merge the proxy confs into a single SWAG). The `omada` stack is the exception: it has no SWAG and can run next to any other stack.

> **Upgrading from before stacks had their own project names:** the stacks used to all share the `home-services` project. Before starting a stack with the new files, stop the old containers with `docker compose -p home-services -f docker-compose-<stack>.yaml down` (do **not** add `-v`). Data in `./temp-data` and the Akaunting volumes (`home-services_akaunting-*`, whose names are pinned) is kept.

Copy the `.env.template` file in the root of the repo and fill in the environment variables for
the location of your mounted share for media to be placed on. As well, include the URL of the domain that SWAG should serve.

### Usenet Downloader + Sonarr
This setup is done via the `docker-compose-dmz-media.yaml` file located in the root of this repo. It contains the following containers:

* Sabnzbd: Media Downloader from Usenet
* Sonarr: TV Show organizer and will download missing edpisodes via Sabnzbd
* Radarr: Movie organizer and will download missing movies via Sabnzbd
* SWAG: reverse proxy which will allow access to the Sonarr, Radarr, Sabnzbd and Tdarr web UIs via `sonarr.<your domain>`, `radarr.<your domain>`, `sabnzbd.<your domain>` and `tdarr.<your domain>` subdomains.
* Tdarr: Transcode Media with CPU
* wireguard: VPN to forward all traffic coming from Sonarr and Sabnzbd
* bind9: provides DNS for the Sabnzbd, Sonarr and Radarr containers.

To see more information on how to set this up check out the documentation [here](./docs/dmz-media-downloader.md)

### AI Server
This setup is done via the `docker-compose-dmz-ai.yaml` file located in the root of this repo. It contains the following containers:

* Ollama: This container hosts and runs the AI models.
* Open-Webui: This container hosts the Web frontend that allows for easy use of the AI models run by Ollama.
* swag: This reverse proxy provides SSL certs for the Open-Webui frontend.

### Plex
This setup is done via the `docker-compose-plex.yaml` file located in the root of this repo. It contains the following containers:

* Plex: Plex Media Server (with optional Intel hardware transcoding via `/dev/dri`).
* SWAG: reverse proxy which provides TLS for Plex via `plex.<your domain>`.

To see more information on how to set this up check out the documentation [here](./docs/plex-setup.md). Encrypted backups are covered [here](./docs/plex-backup.md).

### Bookkeeping (Akaunting)
This setup is done via the `docker-compose-bookkeeping.yaml` file located in the root of this repo. It contains the following containers:

* Akaunting: Self-hosted bookkeeping/accounting software.
* MariaDB: Database used by Akaunting.
* SWAG: reverse proxy which provides TLS for Akaunting via `akaunting.<your domain>`.

To see more information on how to set this up check out the documentation [here](./docs/bookkeeping-server-setup.md). Encrypted backups are covered [here](./docs/akaunting-backup.md).

### Omada Controller
This setup is done via the `docker-compose-omada.yaml` file located in the root of this repo. It contains the following container:

* Omada Controller: TP-Link Omada Software Controller for managing Omada access points, switches and gateways. It uses host networking so it can discover devices on the LAN, and its web UI is at `https://<server IP>:8043` (LAN only, no SWAG).

To see more information on how to set this up, including moving from the old standalone `omada-controller` repo, check out the documentation [here](./docs/omada-setup.md).

### Crowdsec + Swag
This setup is done via the `docker-compose-proxy-waf.yaml` file located in the root of this repo. it container the following containers:

* Crowdsec: WAF engine that detects and protects a Swag instance.
* Swag: A Reverse Proxy to provides SSL certification as well as asks Crowdsec if it should block access to applications.

