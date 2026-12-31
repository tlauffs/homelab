# Game servers

Valheim, Minecraft and Subnautica (Nitrox) run on a Hetzner VPS, not in the
homelab.

- `valheim.tlauffs.com`
- `minecraft.tlauffs.com`

## Deploy

```bash
ansible-playbook -i ansible/inventory/hosts.ini ansible/playbook.yml \
  --ask-vault-pass -l gameserver_vps
```

## Profiles

The VPS is small, so only one server runs at a time. Each service is behind a
Docker profile: `mc`, `valheim` or `nitrox`.

```bash
cd /docker
docker compose --profile mc up -d
```

Set `gameserver_profile` in the inventory to match. Stop the running one before
starting another.

## Subnautica (Nitrox)

The container runs Nitrox `1.8.1.0`. Ansible only deploys the compose file; the
Subnautica game files have to be copied once from a PC that owns the game,
because SteamCMD can't download them anonymously.

```bash
# from your local PC, replace the Steam path if your library lives elsewhere
rsync -av --progress ~/.steam/steam/steamapps/common/Subnautica/ \
  tim@37.27.221.180:/data/servers/subnautica/
```

Then set `gameserver_profile=nitrox` in the inventory and run the playbook, or
start it directly on the VPS:

```bash
cd /docker
docker compose --profile nitrox up -d
```

- Players connect to `37.27.221.180:11000`. Nitrox uses **UDP 11000**; Docker
  publishes it past UFW, so only the Hetzner cloud firewall needs the rule.
- Server saves and logs live in `/data/servers/nitrox`. The join and admin
  passwords are in `/data/servers/nitrox/saves/<world>/server.cfg` (default
  world is `My World`). `ServerPassword` defaults to empty, so a fresh server
  is open to anyone with the IP; `AdminPassword` is randomly generated on first
  start and stored there in plain text. The file only exists after the server
  has started once.
- Every player must run Nitrox **1.8.1.0** against the same Subnautica build as
  the copied game files. Mixing Nitrox versions fails at connect time.
- The server owns the world; the in-game save button is disabled. It autosaves
  every 2 minutes while someone is connected, and each save also writes a zip
  backup to `/data/servers/nitrox/saves/My World/Backups` (last 10 kept).
  Stopping the container triggers a final save, which is why the compose file
  gives it a 2 minute stop grace period. `/save` in admin chat forces one.

## Backups

Enable backups in the Hetzner console, and turn on the images' own world
backups as well (Hetzner's are whole-disk snapshots, not world-consistent).
