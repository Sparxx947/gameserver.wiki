Nicht „was ist eingeschaltet", sondern **wo die Grenzen verlaufen und warum**.
Ausführlich:
[`docs/07-sicherheitsentwurf.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/07-sicherheitsentwurf.md).

> *Not "what is enabled" but where the boundaries run and why.*

---

## Die fünf Grenzen, die nicht verhandelbar sind

1. **Die Weboberfläche bekommt nie Zugriff auf `docker.sock`**, und niemand kommt
   in die Gruppe `docker` — wer mit dem Socket reden darf, ist root
   (`docker run -v /:/host`). Neue Fähigkeiten gehen **immer** über `panel-aktion`.
2. **`panel-aktion` prüft jeden Parameter gegen eine Positivliste.** Kein `eval`,
   keine Shell-Expansion. Eine neue Aktion bekommt eine **eigene** Prüfung, nie eine
   gelockerte bestehende.
3. **Bearbeitet werden einzelne Felder, nie die compose-Datei als Ganzes** — wer
   dort ein Volume `/:/host` eintragen kann, ist root.
4. **Verwaltungsports binden auf `127.0.0.1`** — RCON, Webkonsolen, ServerQuery,
   Telnet, APIs. Eine Prüfung (`katalog-ports.py`) wacht über den ganzen Katalog;
   bis sie kam, stand die Serverkonsole von FiveM ohne Anmeldung offen.
5. **Ein Spielport wird erst veröffentlicht, wenn das Beitrittspasswort steht** —
   am **Ende** der Einrichtung, auf genau **einem** Weg, bei Startparametern erst
   nach Bestätigung durch den laufenden Server, und nie „nach Ablauf trotzdem".
   *„Ein Server ohne Passwort darf nicht automatisch ans Netz gehen."*

> *The five non-negotiable boundaries: the panel never gets the Docker socket
> and nobody joins the docker group — socket access is root; `panel-aktion`
> checks every parameter against an allow-list, and a new action gets its own
> check, never a loosened one; only single fields are edited, never the whole
> compose file; management ports bind to localhost, guarded across the catalogue
> by a check (before it, FiveM's server console was open without login); and a
> game port is published only once the join password is in place — at the end of
> setup, on exactly one path, confirmed by the running server for start
> parameters, and never "anyway after a timeout".*

---

## Die eine Frage des Entwurfs

*Was passiert, wenn jemand die Kontrolle über den Prozess `panel` bekommt?* —
**Er kann genau das, was `panel-aktion` erlaubt, und nichts sonst.** Der Benutzer
`panel` hat keinen Docker-Socket, keine Shell, kein Schreibrecht auf den eigenen
Code und keinen Zugriff auf `/root`. Seine einzige Erweiterung ist eine
sudo-Zeile für ein Skript, in dem jede der über 40 Aktionen ein fest verdrahteter
Zweig mit eigener Prüfung ist.

> *The design's one question: what happens if someone takes over the `panel`
> process? They can do exactly what `panel-aktion` permits and nothing else. The
> user has no Docker socket, no shell, no write access to its own code and no
> access to `/root`; its only escalation is one sudo line for a script in which
> each of its 40-plus actions is a hard-wired branch with its own check.*

---

## Anmeldung

| | |
|---|---|
| Faktor 1 | Passwort, Argon2id |
| Faktor 2 | TOTP, Passkey oder Wiederherstellungscode — abschaltbar ist keiner |
| Sitzung | 8 h, signiert, `HttpOnly`, `Secure`, `SameSite=strict` |
| CSRF | eigenes Token je Sitzung, bei jedem Schreibzugriff |
| Sperre | 5 Fehlversuche je Adresse → 15 min |
| Rolle | bei jeder Anfrage aus der Datei, nicht aus dem Cookie |
| TOTP-Geheimnis, Codes | sieht nur der Benutzer selbst, nie der Administrator |
| Zurücksetzen | entwertet TOTP, Codes und Passkeys |

**Keine E-Mail-Codes:** NIST verbietet E-Mail als zweiten Faktor ausdrücklich —
abfangbar, umleitbar, und oft mit demselben Passwort erreichbar. **Passkeys** sind
der stärkste Faktor (ohne geteiltes Geheimnis, an die Domain gebunden) und kosten
die einzige Lockerung: JavaScript auf drei Pfaden, `script-src 'self'`, ohne
`unsafe-inline`.

> *Login: password (Argon2id) plus TOTP, passkey or recovery code, none
> switchable off; an eight-hour signed strict cookie; a per-session CSRF token;
> five failures lock an address for 15 minutes; the role is read from the file on
> every request; secrets and codes are seen only by the user; a reset revokes
> TOTP, codes and passkeys. No email codes — NIST explicitly forbids email as a
> second factor. Passkeys are the strongest factor and cost the only relaxation:
> JavaScript on three paths, `script-src 'self'`, no unsafe-inline.*

---

## Die Richtlinien im Browser

| Wo | Richtlinie |
|---|---|
| Panel | `default-src 'none'` — kein JavaScript, keine fremden Quellen, alles serverseitig gerendert, `no-store` |
| Passkey-Seiten | dazu `script-src 'self'` |
| Terminal | gelockert für ttyd (Skripte, WebSocket) — und nur mit Admin-Sitzung erreichbar |
| Statusseite | noch strenger: auch keine Bilder, keine Formulare |

Überall HSTS, `nosniff`, `X-Frame-Options: DENY`, kein Referrer.

> *Browser policies: the panel runs `default-src 'none'` with server-side
> rendering and no caching; passkey pages add `script-src 'self'`; the terminal is
> relaxed for ttyd and reachable only with an admin session; the status page is
> stricter still. HSTS, nosniff, frame denial and no referrer everywhere.*

---

## Jede neue Fähigkeit, eine eigene Schranke

| Fähigkeit | Schranke |
|---|---|
| Konfigdateien | Pfad erst auflösen, dann prüfen — sonst wird ein Symlink `z: -> /` zum Schreibzugang aufs ganze System |
| Mod-Upload | jeder Archiveintrag vor dem Entpacken geprüft (Zip Slip), Symlink-Archive abgewiesen, nur `admin` |
| Workshop | jede ID bei Steam geprüft: muss zu genau diesem Spiel gehören |
| Zugänge fremder Dienste | nur zum Schreiben, beim Speichern geprüft, über stdin, `0600` |
| Meldungen nach Discord | Passwort-, Token- und Webhook-Muster werden vor dem Senden entfernt |
| Protokoll | ohne Passwörter und Dateiinhalte |
| Statusseite | eigene Datei, erreicht das Panel nie, ohne Server mit offener Einrichtung |
| Leerlauf | ufw-Regeln nur während des Schlafs, Verwaltungsports nie |
| Kanäle | gelöscht wird nur Unberührtes, nie im Seitenaufruf |
| Whitelist | Name streng geprüft, als eigenes Argument, nie durch eine Shell |
| Standortdaten | eine Prüfung sucht die Werte der eigenen Konfiguration in jeder Datei des öffentlichen Repositoriums |

> *Every new capability, its own barrier: config files resolve paths before
> checking; mod uploads check every archive entry before extraction and are
> admin-only; Workshop ids are verified at Steam; outside credentials are
> write-only, verified, passed via stdin and 0600; notifications strip
> secret-shaped text; the audit log holds no passwords or contents; the status
> page never reaches the panel; idle sleep opens ufw only while asleep and never
> for management ports; channels are deleted only when untouched; whitelist names
> are strict and never pass a shell; and a check searches the public repository
> for the site's own configuration values.*

---

## Ehrlichkeitshalber: was dieser Aufbau nicht leistet

* **Keine Ausbruchssicherheit der Container** — eine Lücke im Spielserver, die aus
  dem Container ausbricht, trifft die Maschine.
* **Keine Prüfung der Images** — sie gelten als vertrauenswürdig, geprüft ist es
  nicht; Valheims BepInEx lädt sogar bei jedem Start ungepinnt nach.
* **Kein Schutz gegen den Administrator** — Panel-Konto plus Terminal ist die
  Maschine.
* **Keine Laufzeitüberwachung veröffentlichter Ports** — die Katalogprüfung sieht
  nur den Katalog.
* **Keine Zwei-Personen-Regel** — Löschen, Wiederherstellen und Neustart hängen an
  einer Rückfrage.

> *Stated honestly, what this design does not provide: no container escape
> hardening, no image verification (Valheim's BepInEx even loads unpinned on every
> start), no protection against the administrator, no runtime monitoring of
> published ports, and no four-eyes rule.*
