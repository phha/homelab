# Homelab

Ansible playbook for running self-hosted services on Debian or Raspbian with
Docker, Traefik and Ansible Vault.

## Prerequisites

- Debian or Raspbian host with Docker installed.
- Ansible on the control machine (`pipx install ansible`) and `make`.
- Ansible Galaxy access for role dependencies.
- An [IPV64](https://www.ipv64.net) account and API key for DNS and HTTPS certificates.

## Configuration

- `make vars` opens the encrypted configuration.
- Enable services with `<name>_enabled: true`. All other options have sensible
  defaults you can override there.

## Usage

- `make` - apply all enabled services.
- `make vars` - edit the encrypted configuration.
- `make <service>[,<service>...]` - apply selected services, e.g. `make portainer,nextcloud`.
- `make <group>` - apply a group, e.g. `make media`, `make smarthome`, `make backup`.
- `make upgrade,<service>` - pull latest images and apply selected services (or `make upgrade,all`).
- `make nodeps,<service>` - skip shared Docker/Traefik setup if already present.

## Services

Service names are also `make` tags.

- `calibre`: E-book management application - [Calibre](https://calibre-ebook.com/)
- `calibre_web`: Web library for Calibre books - [Calibre-Web](https://github.com/janeczku/calibre-web)
- `chat`: Open WebUI AI chat interface - [Open WebUI](https://openwebui.com/)
- `diun`: Docker image update notifications - [Diun](https://github.com/crazy-max/diun)
- `duplicati`: Backup server - [Duplicati](https://www.duplicati.com/)
- `elk`: Elasticsearch, Logstash and Kibana log stack - [Elastic Stack](https://www.elastic.co/elastic-stack)
- `elkarbackup`: Backup management server - [Elkarbackup](https://www.elkarbackup.org/)
- `firefox`: Containerized Firefox desktop in a browser - [Firefox](https://github.com/jlesage/docker-firefox)
- `forgejo`: Git forge - [Forgejo](https://forgejo.org/)
- `gitea`: Git service - [Gitea](https://about.gitea.com/)
- `grafana`: Dashboards and visualization - [Grafana](https://grafana.com/oss/grafana/)
- `guacamole`: Remote desktop gateway - [Apache Guacamole](https://guacamole.apache.org/)
- `hermes`: Hermes AI agent - [Hermes Agent](https://github.com/NousResearch/hermes-agent)
- `homeassistant`: Home automation - [Home Assistant](https://www.home-assistant.io/)
- `immich`: Photo and video library - [Immich](https://immich.app/)
- `influxdb`: Metrics and dashboards - [InfluxDB](https://docs.influxdata.com/influxdb/v1/)
- `jellyfin`: Media server - [Jellyfin](https://jellyfin.org/)
- `joplin`: Joplin note-taking app - [Joplin](https://joplinapp.org/)
- `jupyter`: Jupyter notebook server - [Jupyter](https://jupyter.org/)
- `kasm`: Containerized desktops - [Kasm Workspaces](https://kasmweb.com/)
- `kinss`: Kindle-friendly RSS reader - [Kinss](https://github.com/xizeyoupan/kinss)
- `mail`: Internal SMTP relay - [SMTP Relay](https://hub.docker.com/r/turgon37/smtp-relay)
- `mealie`: Recipe manager - [Mealie](https://mealie.io/)
- `miniflux`: RSS feed reader - [Miniflux](https://miniflux.app/)
- `mqtt`: MQTT broker - [Mosquitto](https://mosquitto.org/)
- `musicassistant`: Music Assistant server - [Music Assistant](https://www.music-assistant.io/)
- `netdata`: System monitoring - [Netdata](https://www.netdata.cloud/)
- `nextcloud`: Content collaboration platform - [Nextcloud](https://nextcloud.com/)
- `nodered`: Flow automation - [Node-RED](https://nodered.org/)
- `owntracks`: Location recorder - [OwnTracks](https://owntracks.org/)
- `paperless`: Document management - [Paperless-ngx](https://docs.paperless-ngx.com/)
- `pihole`: DNS ad blocker - [Pi-hole](https://pi-hole.net/)
- `piknik`: Network clipboard server - [Piknik](https://github.com/jedisct1/piknik)
- `piper`: Text-to-speech service - [Piper](https://github.com/rhasspy/piper)
- `portainer`: Container management UI - [Portainer](https://www.portainer.io/)
- `restic`: Web UI for Restic backups - [Backrest](https://github.com/garethgeorge/backrest)
- `roundcube`: Webmail - [Roundcube](https://roundcube.net/)
- `samba`: File shares - [Samba](https://www.samba.org/)
- `syncthing`: File synchronization - [Syncthing](https://syncthing.net/)
- `traefik`: Reverse proxy and authentication - [Traefik](https://traefik.io/traefik/)
- `tvheadend`: TV tuner and recording server - [Tvheadend](https://tvheadend.org/)
- `wallabag`: Read-it-later server - [Wallabag](https://wallabag.org/)
- `wallabag_kindle`: Sends tagged Wallabag articles to Kindle - [Wallabag Kindle Consumer](https://github.com/natilou/wallabag-kindle-consumer)
- `webtop`: Linux desktop in a browser - [Webtop](https://docs.linuxserver.io/images/docker-webtop/)
- `whisper`: Speech-to-text service - [Whisper](https://github.com/rhasspy/wyoming-whisper)
- `wireguard`: VPN server - [WireGuard](https://www.wireguard.com/)
- `zigbee`: Zigbee2MQTT bridge - [Zigbee2MQTT](https://www.zigbee2mqtt.io/)

## License

[MIT](LICENSE)
