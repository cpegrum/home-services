# Intro
TP-Link Omada Software Controller, used to manage Omada access points, switches and gateways on the LAN.

# Services
## Omada Controller
### Containers
* omada-controller: the [mbentley/omada-controller](https://hub.docker.com/r/mbentley/omada-controller) image. It runs with host networking, so it has no Docker network or SWAG of its own.

### Ports
Host networking means the controller listens directly on the host:
* `8043`: web UI (HTTPS), `https://<server IP>:8043`
* `8088`: HTTP (redirects to the UI, also used by the captive portal)
* `8843`: captive portal (HTTPS)
* `29810` (UDP) and `29811`-`29817` (TCP): device discovery, adoption and management

None of these clash with SWAG's `80`/`443`, so this stack can run on the same host as another stack (e.g. Plex).

### Why host networking?
The controller finds devices with broadcast packets, which don't cross Docker bridge networks. With a bridge network, devices would have to be adopted manually (e.g. pointing them at the controller IP with the Omada Discovery Utility or DHCP option 138).

### Remote access
The web UI is meant to stay LAN-only, so it isn't put behind SWAG or published through Cloudflare. Use a VPN if you need it from outside.

### Data
Data is stored in the named volumes `omada-data`, `omada-work` and `omada-logs`. Their names are pinned so they are the same volumes the old standalone `omada-controller` repo used.

## Setup (new install)
* Start the controller:
  `docker compose -f docker-compose-omada.yaml up -d`
* The first start takes a few minutes. Follow the logs until the controller says it has started:
  `docker logs -f omada-controller`
* Open `https://<server IP>:8043` and go through the setup wizard. The certificate is self-signed, so the browser will warn about it.

## Moving from the old omada-controller repo
The volumes are reused, so no data has to be copied.

1. In the controller UI take a backup first: **Settings > Maintenance > Backup & Restore > Export**. Keep the file somewhere off the server.
2. Stop the old container from the old repo folder. Do **not** add `-v`, that would delete the volumes:
   ```bash
   cd ~/omada-controller
   docker compose down
   ```
3. Check the volumes are still there:
   ```bash
   docker volume ls | grep omada
   ```
4. Start the new stack from this repo:
   ```bash
   cd ~/home-services
   docker compose -f docker-compose-omada.yaml up -d
   ```
5. Wait for it to start (`docker logs -f omada-controller`), log in and check your devices show as connected.

Compose will print a warning like `volume "omada-data" already exists but was not created by Docker Compose` or `...was created for project "omada-controller" (expected "omada")`. This is harmless: the volume is used as is.

Once everything works, the old repo folder can be deleted.

## Moving the controller to another machine
The cleanest way is the controller's own **Migration** tool. It exports your config and also tells the adopted devices the new controller's address, so they move over without being reset. Run the **same controller version** on both machines (restoring onto an older version doesn't work).

1. **Set up the new machine:** install Docker, clone this repo and start the stack (`docker compose -f docker-compose-omada.yaml up -d`). Don't go through the setup wizard yet.
2. **Old controller, export:** **Settings > Maintenance > Migration**, choose the sites to migrate and download the backup file.
3. **New controller, import:** open `https://<new server IP>:8043`, pick **Restore from backup** in the setup wizard and upload the file. Log in with your old admin account.
4. **Old controller, migrate devices:** back on the Migration page, enter the new controller's IP address and start the device migration. Devices reconnect to the new controller.
5. **New controller, check:** all devices should show as **Connected**. Some may show **Adopting** or **Provisioning** for a minute.
6. **Old controller, finish:** confirm the migration (this forgets the devices on the old controller), then stop the old stack: `docker compose -f docker-compose-omada.yaml down`. Once you're happy, `docker volume rm omada-data omada-work omada-logs` on the **old** machine removes its data.

Give the new machine a static IP or DHCP reservation. Devices find the controller by broadcast on the same subnet. If it is on a different subnet or VLAN from the devices, point them at it with DHCP option 138 or the Omada Discovery Utility.

If a device stays **Disconnected** or the old controller is already gone, forget it on the controller, reset the device to factory defaults and adopt it again on the new controller.

## Upgrading
The image tag is pinned to an exact controller version. To upgrade:

1. Take a backup in the UI (**Settings > Maintenance > Backup & Restore > Export**).
2. Check the [TP-Link release notes](https://support.omadanetworks.com/) and the [image's README](https://github.com/mbentley/docker-omada-controller) for the supported upgrade path and any breaking changes.
3. Change the `image:` tag in `docker-compose-omada.yaml`, then:
   ```bash
   docker compose -f docker-compose-omada.yaml pull
   docker compose -f docker-compose-omada.yaml up -d
   ```

Upgrading from 5.x to 6.x is a major upgrade: take a backup first and don't skip the release notes. Downgrading is not supported, so if an upgrade goes wrong, go back to the old tag with a fresh volume and restore the backup.

## Backups
The controller can make its own scheduled backups: **Settings > Maintenance > Backup & Restore > Auto Backup**. They are written inside the `omada-data` volume (under `autobackup`). To keep a copy off the server, export a backup from the UI regularly.
