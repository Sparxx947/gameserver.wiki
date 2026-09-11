Wie die Teile zusammenhängen. Ausführlich:
[`docs/01-architektur.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/01-architektur.md).

> *How the parts fit together. Full detail in the architecture chapter.*

---

## Das Bild in einem Absatz

Ein **Debian-12-Gast** trägt **Docker**. Jeder Spielserver ist ein eigener
**Compose-Stack** mit genau einem Container; seine Daten liegen als
**Bind-Mount** unter `/srv/games/<name>` (Dienste wie TeamSpeak unter
`/srv/dienste/`), damit Borg sie direkt sichern kann. Davor sitzt **Caddy** als
einziger nach außen offener Webdienst und liefert drei Dinge aus: die
**Weboberfläche** (FastAPI auf `127.0.0.1:8099`), das **Webterminal** (ttyd auf
`127.0.0.1:7681`) und die fertige **Statusseite**. Die Oberfläche selbst hat
**keine Rechte**: Für alles mit Wirkung ruft sie über `sudo` ein einziges Skript,
`panel-aktion`, das jeden Parameter gegen Positivlisten prüft. Alles Regelmäßige
erledigen **systemd-Zeitgeber** mit eigenen Werkzeugen.

> *A Debian 12 guest runs Docker. Each game server is its own compose stack with
> one container and its data bind-mounted under `/srv/games/<name>` (services
> under `/srv/dienste/`) so Borg can back it up directly. Caddy is the only
> externally reachable web service and serves the panel (FastAPI on localhost
> 8099), the web terminal (ttyd on localhost 7681) and the finished status page.
> The panel holds no privileges: for anything with an effect it calls one script
> via sudo, `panel-aktion`, which checks every parameter against allow-lists.
> systemd timers with dedicated tools do all recurring work.*

---

## Schichten

```
Internet ──► :80/:443 Caddy ──┬──► 127.0.0.1:8099  Panel (Benutzer panel, ohne Rechte)
                              │          │
                              │          └─ sudo -n panel-aktion  ◄── einzige Rechteerweiterung
                              │                   │
                              │                   ▼
                              │          root: docker · borg · spiel-verwalten · …
                              │                   │
                              ├──► 127.0.0.1:7681  ttyd (nur mit Admin-Sitzung)
                              │
                              └──► /status  fertige Datei, erreicht das Panel nie

Docker ──► Spielports direkt nach außen (an ufw vorbei) ──► /srv/games/<spiel>  UID 4711

systemd-Zeitgeber: Sicherung · Einrichtung · Wache · Spieler · Verlauf · Status · Leerlauf · Kanäle · Updates

Nach außen: Borg über Tailscale · Discord (Webhooks, Bot) · TeamSpeak-ServerQuery (lokal) · Steam-API · Cloudflare-API
```

> *Layers: the internet reaches only Caddy on 80/443, which proxies to the panel
> (no privileges; its only escalation is sudo to `panel-aktion`, which calls
> docker, borg and the installer as root), to ttyd (admin session only), and
> serves the status page as a file that never reaches the panel. Docker publishes
> game ports directly, bypassing ufw. Timers do the recurring work. Outward
> connections: Borg over Tailscale, Discord, TeamSpeak's local ServerQuery, the
> Steam API and the Cloudflare API.*

---

## Zwei Sorten Server

| | Handgepflegt | Aus dem Katalog |
|---|---|---|
| Woher | `stacks/*.yaml` im Repositorium, `install/60-spiele.sh` | `/etc/spiele-katalog.json`, ein Klick im Panel |
| Welche | Enshrouded, Palworld, Satisfactory, FOUNDRY, Windrose, TeamSpeak | 179 Spiele in drei Bauarten |
| `panel.json` | keine | ja — Adresse, Passwörter, Einrichtungsstand, zurückgehaltene Ports |
| Beitrittsadresse | `/etc/spiele-adressen.json` | aus `panel.json` |
| Passwort-Einrichtung | beim Anlegen in die compose-Datei | Timer, Port erst danach |
| Entfernen | eigener Weg, nur `admin` | Seite Spiele, ab `verwalten` |

Der Unterschied ist auch eine **Schutzgrenze**: Die Katalogdeinstallation verlangt
eine `panel.json`, die handgepflegten Server haben keine und können über diesen
Weg nicht gelöscht werden.

> *Two kinds of server: hand-maintained stacks from the repository, set up by
> stage 60, with addresses in a file and passwords written at creation, removable
> only through a separate admin path; and catalogue servers installed with one
> click, carrying a `panel.json` with address, passwords, setup state and
> held-back ports, whose password is set by a timer before the port opens. The
> difference is also a safety boundary: catalogue removal requires a
> `panel.json`, which the hand-maintained stacks lack.*

---

## Wo was liegt

| Pfad | Inhalt | Eigentümer |
|---|---|---|
| `/opt/stacks/<name>/compose.yaml` | Serverdefinition mit Klartext-Passwörtern | `root`, `0600` |
| `/opt/stacks/<name>/panel.json` | Anzeige- und Einrichtungsdaten der Katalogserver | `root:panel`, `0640` |
| `/opt/panel/app.py`, `statisch/passkey.js` | die Oberfläche und ihr einziges Skript | `root` — der Dienst kann seinen Code nicht überschreiben |
| `/opt/panel/daten/` | Benutzer, Protokoll, Zugangsdaten, Schlüssel der Integrationen, Kanalzuordnung | `panel`, `0600` |
| `/srv/games/<name>/`, `/srv/dienste/<name>/` | Spielstände und Installation | `4711:4711`, `0770` |
| `/etc/spiele-*.json` | Katalog, Adressen, Mods, Workshop | `root`, `0644` |
| `/etc/borg-ausschluss.txt` | was nicht gesichert wird | `root` |
| `/var/lib/…` | Schalter je Server und Zustand der Zeitgeber | `root` |

**Bind-Mounts statt Docker-Volumes:** Ein Volume liegt unter einem Hash-Pfad, der
sich beim Neuanlegen ändert; ein Bind-Mount hat einen Namen, den ein Mensch sagen
kann, ist ohne Docker lesbar und überlebt `docker system prune`. Der Preis: die
Rechte selbst setzen — deshalb die feste UID/GID **4711** für alle Spieldaten.

> *Where things live: compose files 0600 root with cleartext passwords, catalogue
> `panel.json` readable by the panel group, the panel's code and script owned by
> root, its data 0600 panel, game data as UID 4711, the catalogue and small
> config files under `/etc`, the backup exclusions, and per-server switches and
> timer state under `/var/lib`. Bind mounts rather than volumes because they have
> a human-readable path, are readable without Docker and survive `docker system
> prune`; the price is managing ownership, hence the fixed UID/GID 4711.*

---

## Ein Weg nach außen — und nur einer

Jede Verbindung nach außen hat ihr Geheimnis an **genau einer** Stelle, `0600`,
nie im Repositorium, nie als Kommandozeilenargument:

| Ziel | Wer | Geheimnis |
|---|---|---|
| Borg-Sicherungsserver (Tailscale) | Sicherung, Wiederherstellung | `/root/.borg-passphrase`, SSH-Schlüssel von root |
| Cloudflare-API | DNS-Namen, Zertifikat bei `dns-01` | `/etc/dns-gameserver.conf` |
| Discord-Webhooks | Meldungen | `/etc/platzwart-melden.conf` |
| Discord-API und -Gateway | Kanäle | `/opt/panel/daten/discord.conf` |
| TeamSpeak-ServerQuery (lokal) | Kanäle | `/opt/panel/daten/teamspeak.conf` |
| Steam-Web-API | Workshop | `/opt/panel/daten/steam-api.conf` |

> *One way out each: every outward connection keeps its secret in exactly one
> place, 0600, never in the repository and never as a command-line argument —
> the backup host, the Cloudflare API, Discord webhooks, Discord's API and
> Gateway, TeamSpeak's local ServerQuery and the Steam Web API.*
