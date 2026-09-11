Alles, was sich einstellen lässt: die Standortdaten in `konfiguration.env`, die
Geheimnisdateien auf der Maschine, die Schalter im Panel und die
Umgebungsvariablen der Werkzeuge. Vollständige Tabellen:
[`docs/09-referenz.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/09-referenz.md).

> *Everything that can be configured: site data in `konfiguration.env`, the
> secret files on the machine, the switches in the panel and the tools'
> environment variables. Full tables in `docs/09-referenz.md`.*

---

## `konfiguration.env` — die Standortdaten

Liegt nur im Arbeitsverzeichnis des Repositoriums, steht in `.gitignore` und wird
**nie** eingecheckt. Alle Werte sind Pflicht.

| Variable | Beispiel | Bedeutung |
|---|---|---|
| `DNS_ZONE` | `beispiel.de` | Zone, in der die Namen der Spielserver entstehen |
| `DNS_ZIEL` | `gs.beispiel.de` | der **eine** A-Eintrag, auf den alle Spiel-CNAMEs zeigen; muss in der Zone liegen |
| `PANEL_DOMAIN` | `panel.beispiel.de` | Name des Panels; muss öffentlich auflösen (Zertifikat) — am einfachsten als CNAME auf `DNS_ZIEL` |
| `SERVER_IPV4` | `203.0.113.10` **oder** `dynamic` | feste Adresse (A-Eintrag pflegt ein Mensch) oder wechselnde (die Maschine misst und schreibt alle 5 min). **Kein** DNS-Name — der bricht die Einrichtung ab |
| `WELT_NAME` | `meinserver` | Server- und Weltname in den Spielen und im Panel |
| `ADMIN_USER` | `admin` | Login-Benutzer der Maschine; bekommt Webterminal und sudo |
| `ADMIN_NETZ` | `203.0.113.0/30` | Netz, das fail2ban nie sperrt — **nicht** der SSH-Zugang; ohne feste Heimadresse eng halten (`127.0.0.1/32`), **nie** `0.0.0.0/0` |
| `ADMIN_IP` | `203.0.113.1` | Adresse oder Netz, von dem ufw SSH annimmt; ohne feste Heimadresse `0.0.0.0/0` |
| `SSH_PASSWORT_AUTH` | `no` (Vorgabe) oder `yes` | Passwortanmeldung per SSH; setzt `PasswordAuthentication` **und** `KbdInteractiveAuthentication` |
| `SSH_ROOT_LOGIN` | `prohibit-password` (Vorgabe), `no`, `forced-commands-only`, `yes` | `PermitRootLogin`; `yes` nur zusammen mit Passwortanmeldung |
| `ZERTIFIKAT_WEG` | `http-01` (Vorgabe) oder `dns-01` | Zertifikat über Port 80 oder über einen TXT-Eintrag ganz ohne eingehenden Port |
| `BORG_REPO` | `ssh://borg@…/…` **oder** `aus` | Sicherungsziel; `aus` schaltet die Sicherung vollständig ab — und das Panel sagt es deutlich |
| `FREMD_IPV4` | `198.51.100.10` | nur für einen Kommentar (Ziel eines Wildcard-Eintrags); ohne Wildcard eine Adresse aus einem Dokumentationsnetz |

> *`konfiguration.env` holds the site data, lives only in the repository's
> working copy and is never committed; every value is mandatory. The table lists
> them: the DNS zone, the single A record all game CNAMEs point at, the panel's
> name, the public IPv4 or the word `dynamic`, the world name, the admin login,
> the network fail2ban never bans (not SSH access — keep it narrow, never
> `0.0.0.0/0`), the address or network ufw accepts SSH from (`0.0.0.0/0` without
> a static home address), SSH
> password and root login, the certificate path, the backup target or `aus`, and
> a wildcard target used only in a comment.*

---

## Geheimnisdateien auf der Maschine

Keine davon liegt im Repositorium; jede entsteht auf der Maschine.

| Datei | Rechte | Inhalt | Wer legt sie an |
|---|---|---|---|
| `/root/.borg-passphrase` | `0600 root` | Schlüssel der Sicherung | Stufe 50 |
| `/etc/dns-gameserver.conf` | `0600 root` | `ANBIETER=cloudflare`, `TOKEN=…` | von Hand |
| `/etc/platzwart-melden.conf` | `0600 root` | `WEBHOOK_STOERUNG=`, `WEBHOOK_MELDUNG=` | von Hand |
| `/opt/panel/daten/nutzer.json` | `0600 panel` | Benutzer, Passwort-Hashes, TOTP, Codes, Passkeys, Sitzungs-Secret | Stufe 30, dann das Panel |
| `/opt/panel/daten/steam-api.conf` | `0600 panel` | Steam-Web-API-Schlüssel | Panel, Integrationen |
| `/opt/panel/daten/teamspeak.conf` | `0600 panel` | ServerQuery-Zugang | Panel, Integrationen |
| `/opt/panel/daten/discord.conf` | `0600 panel` | Bot-Token, Server-ID | Panel, Integrationen |
| `/opt/stacks/<n>/compose.yaml` | `0600 root` | Spielpasswörter im Klartext (die Server verlangen es so) | Installation |

**Nichts davon geht je als Kommandozeilenargument** durch ein Werkzeug —
Argumente stehen für jeden Benutzer in der Prozessliste. Zugänge werden über
stdin geprüft.

> *Secret files: none is in the repository, each is created on the machine — the
> backup passphrase, the DNS token, the Discord webhooks, the panel's user file,
> the Steam key, the TeamSpeak login, the Discord bot, and the compose files with
> cleartext game passwords. None ever travels as a command-line argument;
> credentials are checked via stdin.*

---

## Schalter im Panel

| Schalter | Wo | Gespeichert in |
|---|---|---|
| Auto-Update je Server | Einstellungen des Servers | `/var/lib/spiele-autoupdate.liste` |
| Leerlauf je Server | Einstellungen des Servers | `/var/lib/platzwart-schlaf.liste` |
| Port freigeben (ohne Passwort) | Einstellungen des Servers | `panel.json` des Servers |
| Kanäle an/aus, Oberkanal/Kategorie, Namensmuster | Integrationen | `/opt/panel/daten/kanaele.json` |
| Umgebungsvariablen, Speichergrenze | Konfiguration des Servers | `compose.yaml` |

Die Listen unter `/var/lib` sind in **keinem** Archiv — nach einem Totalverlust
die Schalter von Hand wieder setzen.

> *Panel switches: auto-update and idle sleep per server (lists under
> `/var/lib`), port release (the server's `panel.json`), channel settings
> (`kanaele.json`) and environment variables and memory limit (the compose
> file). The lists under `/var/lib` are in no archive — set the switches again by
> hand after a total loss.*

---

## Umgebungsvariablen der Werkzeuge

Jeder Wert hat eine Vorgabe im Code; die Variable ändert ihn für einen Lauf oder
in einer Unit, ohne das Werkzeug anzufassen. Die wichtigsten:

| Variable | Vorgabe | Wirkung |
|---|---|---|
| `SICHERUNG_SPERRE_WARTEN` | 900 s | Wartezeit auf die Borg-Sperre |
| `SICHERUNG_MIN_BYTES` · `SICHERUNG_EINBRUCH_ANTEIL` | 50 kB · 25 % | Untergrenze und Einbruch eines Archivs |
| `SICHERUNG_STILL_STUNDEN` · `SICHERUNG_OHNE_ALTERSPRUEFUNG` | 24 · `teamspeak` | Stillstandsprüfung und ihre Ausnahmen |
| `WACHE_PLATTE_WARN` · `WACHE_SPEICHER_WARN` | 85 · 85 % | Warnschwellen der Wache |
| `WACHE_NEUSTART_WARN` · `WACHE_FRISCH_MIN` | 3 · 10 min | Neustartschleife |
| `PLATZWART_MELDEN_RUHE_MIN` | 180 | Ruhezeit gegen Wiederholungen |
| `SCHLAF_LEER_MIN` · `SCHLAF_LEER_MIN_VERKEHR` | 30 · 180 min | wann ein Server als leer gilt |
| `SCHLAF_RUHE_BYTES` · `SCHLAF_FLATTER` | 1500 B/s · 12 | Ruhe; Weckvorgänge je Tag bis zur Meldung |
| `AU_RUHE_BYTES` · `AU_MESSDAUER` | 4000 B/s · 20 s | „ruhig" beim Auto-Update |
| `SPIELER_TIMEOUT` · `SPIELER_STUMM_PAUSE` | 1,2 s · 30 min | Spielerabfrage |
| `MOD_MAX_BYTES` · `WORKSHOP_MAX_BYTES` | 512 MB · 2 GB | größte Mod-Datei, größtes Workshop-Element |
| `KANAL_PAUSE` | 0,6 s | Abstand zwischen TeamSpeak-Befehlen |

Die vollständige Liste mit allen Schaltern der Prüfwerkzeuge:
[`docs/09-referenz.md` → Schalter der Werkzeuge](https://github.com/Sparxx947/gameserver/blob/main/docs/09-referenz.md#schalter-der-werkzeuge).

> *Tool environment variables: every value has a default in the code, and the
> variable changes it for a run or in a unit without editing the tool. The table
> lists the most important ones — backup lock wait and plausibility thresholds,
> watchdog thresholds, the notification quiet period, idle-sleep timings,
> auto-update quietness, player-query timing, size limits for mods and Workshop
> items, and the TeamSpeak command pacing. The full list is in the reference
> chapter.*
