Die drei Werkzeuge, die nur **`admin`** hat: das Protokoll aller Aktionen, das
Webterminal und der Neustart der ganzen Maschine. Ausführlich:
[`docs/03-panel.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/03-panel.md#protokoll-protokoll)
und [`docs/08-betrieb-und-stoerungen.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/08-betrieb-und-stoerungen.md#neustart-der-maschine).

> *The three tools only admin has: the audit log, the web terminal and rebooting
> the whole machine.*

---

## Protokoll

`/protokoll` — **wer hat wann was getan**, neueste zuerst. Aufgezeichnet wird
jede schreibende Aktion: installieren, entfernen, starten, anhalten, neu starten,
aktualisieren, Schalter, Konfigurationsfelder und -dateien, Mods und Workshop,
Wiederherstellungen, Zugangsdaten, Integrationen, Benutzerverwaltung,
Wiederherstellungscodes und Passkeys, Maschinenneustart — dazu jede
**Anmeldung, auch jede gescheiterte**, denn nach einem Vorfall sucht man genau
danach. Änderungen an Kanälen, die der Dienst `kanal-abgleich` vornimmt, stehen
unter dem Benutzer **`platzwart`**.

**Was nie darin steht:** Passwörter und Dateiinhalte. Ein Feld mit einem
geheimnisartigen Namen erscheint nur mit seiner Länge, eine geschriebene Datei nur
mit Name, Zeilen- und Zeichenzahl, eine Installation nur mit Spiel und Ergebnis,
ein Schlüssel fremder Dienste nur mit den letzten vier Zeichen. Bei einer
gescheiterten Anmeldung steht der eingetippte Name, aber nicht, ob Passwort oder
zweiter Faktor falsch war.

**Ein Protokoll, das heimlich nichts mehr schreibt, ist schlimmer als keines.**
Ein Schreibfehler wird deshalb auf der Seite **angezeigt**, und eine unlesbare
Zeile erscheint als solche, statt übersprungen zu werden.

Die Datei ist `/opt/panel/daten/audit.jsonl`, eine JSON-Zeile je Ereignis; ab 4 MB
wird einmal nach `audit.jsonl.1` rotiert. Sie ist Teil der täglichen Sicherung.

> *The audit log shows who did what and when, newest first: every writing
> action — installs, removals, start/stop/restart, updates, switches, config
> fields and files, mods and Workshop, restores, credentials, integrations, user
> management, recovery codes and passkeys, reboots — plus every login including
> failed ones; channel changes by the sync service appear under the user
> `platzwart`. Never in it: passwords and file contents — secret-looking fields
> show only their length, files only name and size, installs only game and
> result, outside keys only their last four characters, and a failed login only
> the typed name, not which part was wrong. A log that silently stops writing is
> worse than none, so a write error is shown on the page and an unreadable line
> appears as such. The file is `audit.jsonl`, rotated once at 4 MB, and part of
> the daily backup.*

---

## Webterminal

`/terminal/` — eine vollwertige Shell im Browser (`ttyd`). Sie läuft als der
**Mensch** (`ADMIN_USER`), **nicht** als root; für privilegierte Befehle verlangt
`sudo` erneut das Passwort — eine zweite Hürde, falls jemand eine offene Sitzung
übernimmt.

`ttyd` selbst hat **keine Anmeldung**. Die ganze Absicherung sitzt davor: Caddy
fragt vor **jeder** Anfrage beim Panel nach (`/auth-check`), und nur eine gültige
**Admin**-Sitzung bekommt Zugang; `ttyd` lauscht nur auf `127.0.0.1`. Das Terminal
braucht JavaScript und WebSockets und hat deshalb eine eigene, lockerere
Sicherheitsrichtlinie als das Panel — und Caddy fährt nur HTTP/1.1, weil der
WebSocket-Upgrade über HTTP/2 scheiterte.

Wofür man es braucht: alles, was das Panel bewusst nicht kann — `sicherung-probe`,
`platzwart-wache --trocken`, Journale lesen, ein Passwort in `nutzer.json` ändern.

> *The web terminal is a full shell in the browser (ttyd), running as the human
> admin user, not root; sudo asks for the password again — a second hurdle if
> someone takes over an open session. ttyd has no login of its own; all
> protection sits in front: Caddy asks the panel before every request, only a
> valid admin session gets through, and ttyd listens on localhost only. It needs
> JavaScript and WebSockets and so has its own looser policy, and Caddy serves
> only HTTP/1.1 because the WebSocket upgrade failed over HTTP/2. Use it for what
> the panel deliberately cannot do — test restores, a dry run of the watchdog,
> reading journals, changing a password in `nutzer.json`.*

---

## Maschine neu starten

**Neustart** in der Navigation führt auf eine Rückfrage, die sagt, **welche Server
gerade laufen** — genau diese und keine anderen kommen danach wieder. Bestätigt
man, geschieht:

1. **Abbruch**, wenn gerade eine Sicherung läuft (`borg create`, `prune` oder
   `compact`) — ein unterbrochener Borg-Lauf hinterlässt eine Sperre, die man von
   Hand lösen müsste.
2. Die laufenden Server werden in `/var/lib/spiele-wiederanlauf` **gemerkt** (nicht
   in `/tmp` — das ist nach dem Neustart leer, also genau dann, wenn die Liste
   gebraucht wird).
3. Alle werden **sauber angehalten**, damit die Spiele ihre Stände schreiben.
4. Die Maschine startet neu; das Panel ist ein bis zwei Minuten weg.
5. Nach dem Hochfahren startet `spiele-wiederanlauf` genau die gemerkten Server
   (nach Docker) und räumt die Liste danach weg.

Warum Schritt 5 nötig ist: `docker compose stop` ist ein **ausdrückliches**
Anhalten und schaltet `restart: unless-stopped` über den Neustart hinweg ab. Ohne
die Liste kam am 2026-09-09 zweimal **kein einziger** Server zurück.

> *Rebooting the machine: the navigation's reboot entry leads to a confirmation
> listing which servers are running — exactly those come back. On confirming, it
> aborts if a backup is running (an interrupted borg run leaves a lock), records
> the running servers in `/var/lib` (not `/tmp`, which is empty after the
> reboot), stops them cleanly so games write their saves, reboots (the panel is
> gone for a minute or two), and after boot `spiele-wiederanlauf` starts exactly
> the recorded servers and removes the list. That last step is needed because an
> explicit `docker compose stop` disables `unless-stopped` across the reboot —
> without the list, twice on 2026-09-09 not a single server came back.*
