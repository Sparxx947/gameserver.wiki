Der Alltag des Betreibers: nachsehen, ob alles läuft, Änderungen ausrollen,
Repositorium und Maschine deckungsgleich halten, aufräumen, zurückbauen.
Ausführlich:
[`docs/08-betrieb-und-stoerungen.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/08-betrieb-und-stoerungen.md)
und [`docs/09-referenz.md` → Prüfwerkzeuge](https://github.com/Sparxx947/gameserver/blob/main/docs/09-referenz.md#prüfwerkzeuge-werkzeuge).

> *The operator's routine: checking that everything runs, rolling out changes,
> keeping repository and machine identical, cleaning up and tearing down.*

---

## Der Alltag in wenigen Befehlen

Meist ist nichts zu tun — Störungen melden sich von selbst in Discord. Wenn doch:

```bash
systemctl is-active panel caddy ttyd docker fail2ban tailscaled
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
systemctl list-timers --no-pager | grep -E 'sicherung|einrichtung|platzwart|spieler|kanal|autoupdate'
platzwart-wache --trocken          # was stimmt gerade nicht, ohne zu melden
systemctl --failed
df -h / && free -h
```

Dazu im Panel die Seite **Protokoll**.

> *Everyday: mostly nothing to do, since faults report themselves on Discord.
> When needed: services active, containers up, timers scheduled, a dry run of
> the watchdog, failed units, disk and memory, and the panel's audit log.*

---

## Abgleich

```bash
werkzeuge/abgleich.sh <ziel>
```

Vom Arbeitsrechner aus: Setzt die Platzhalter aus `konfiguration.env` ein und
vergleicht **jede Datei, die die Einrichtung ausrollt**, byte-genau mit der
laufenden Maschine — dazu die Python-Umgebung des Panels, die ttyd-Fassung, die
Symbole und Titelbilder, ob die Sicherungs-Timer **laufen**, den Fassungsstempel
und die erzeugten Zertifikatsdateien. Ergebnis: `deckungsgleich: N abweichend: 0
fehlend: 0`. Exit 0 = gleich, 1 = Abweichung (mit Diff), 2 = nicht erreichbar.
Ändert nichts. Die Blöcke, die installierte Katalogspiele an die Ausschlussliste
hängen, blendet es aus — sie beschreiben die Maschine, nicht den Bauplan.

**Weicht etwas ab, zuerst klären, welche Seite recht hat** — nicht blind in eine
Richtung angleichen. Eine Doku, die vom System abweicht, ist schlimmer als keine.

> *The comparison substitutes the placeholders and compares every file the
> installer deploys byte for byte with the running machine, plus the panel's
> Python environment, the ttyd version, icons and artwork, whether the backup
> timers actually run, the version stamp and the generated certificate files.
> It reports identical, deviating and missing counts, exits 0, 1 or 2, changes
> nothing, and ignores the per-game blocks in the exclusion list. On a
> deviation, first work out which side is right rather than syncing blindly.*

---

## Ausrollen

```bash
werkzeuge/ausrollen.sh <ziel> bin/panel-aktion panel/app.py
```

Bringt einzelne Dateien auf die Maschine: Platzhalter einsetzen, Zieldatei nach
`.vor-<datum>` sichern, atomar ersetzen. Bricht ab, wenn ein Platzhalter übrig
bleibt. **Nie `scp`** — die Platzhalter gingen mit (zweimal an einem Tag passiert).

* Caddyfile, sshd-Härtung und sudoers-Regel werden danach vom **jeweiligen Dienst
  geprüft** (`caddy validate`, `sshd -t`, `visudo -c`) und bei Ablehnung
  **zurückgerollt** — eine kaputte Datei schlägt sonst beim nächsten Neustart zu.
* Nach dem **Katalog oder der Ausschlussliste** läuft der **Katalog-Abgleich**:
  Installierte Spiele bekommen neue Sicherungsausschlüsse und fehlende
  Umgebungsvariablen, und die Ausschlussblöcke der Katalogspiele werden wieder
  angehängt.
* Nach `app.py` das Panel neu starten: `systemctl restart panel`.
* Danach `werkzeuge/abgleich.sh` — muss wieder deckungsgleich sein.

Auf dem Ziel braucht es root — per Schlüssel-Login oder über einen Benutzer mit
passwortlosem `sudo`.

> *Rolling out single files: substitute placeholders, back up the target, replace
> atomically, abort on a left-over placeholder — never scp. Caddyfile, sshd
> hardening and sudoers are validated by their service afterwards and rolled back
> if refused; after the catalogue or the exclusion list the catalogue sync runs;
> restart the panel after `app.py`; then compare again. Root is needed on the
> target, via key login or a user with passwordless sudo.*

---

## Welcher Stand läuft?

```bash
cat /etc/gameserver-version
```

Fassung (`VERSION`), Commit, Datum der Einrichtung und `STAND` — ob seither
einzelne Dateien nachgerollt wurden (das ist der normale Arbeitsweg und keine
Abweichung). Die erste Stelle der Fassung steigt, wenn eine der fünf
Sicherheitsgrenzen sich ändert oder eine Einrichtung nicht mehr ohne Handarbeit
weiterläuft; die zweite bei neuen Fähigkeiten; die dritte bei Fehlerbehebungen
und Doku.

> *Which state runs: the version stamp holds release, commit, date and whether
> single files were rolled out since — the normal workflow, not a deviation. The
> first digit moves when a security boundary changes or an installation cannot
> continue without manual work, the second for new capabilities, the third for
> fixes and docs.*

---

## Alte Kopien wegräumen

```bash
werkzeuge/aufraeumen.sh <ziel>                                 # Plan
werkzeuge/aufraeumen.sh <ziel> --wirklich                      # Dateikopien
werkzeuge/aufraeumen.sh <ziel> --mit-restore-kopien --wirklich # auch Restore-Kopien
```

Jedes Überschreiben hinterlässt eine Kopie — `.vor-<datum>` (Einrichtung,
Ausrollen), `.vor-panel-<datum>` (Änderungen im Panel), `.vor-restore-<datum>`
(ganze Verzeichnisse vor einem Zurückspielen, Gigabytes). Behalten werden je Datei
die **drei jüngsten**, gelöscht nur, was **älter als 14 Tage** ist. Entschieden
wird nach dem **Zeitstempel im Namen**, nie nach dem Änderungsdatum der Datei —
Kopien übernehmen das Datum der Quelle, und man würde ausgerechnet den frischesten
Rückweg zuerst wegwerfen. Bewusst **kein** Zeitgeber: Diese Kopien sind der
Rückweg.

> *Removing old copies: every overwrite leaves one — setup and rollout copies,
> panel-change copies and whole-directory copies before a restore. The tool keeps
> the three newest per file and deletes only what is older than 14 days, deciding
> by the timestamp in the name, never the file's mtime (copies carry the source's
> date, so the freshest way back would go first). Deliberately not a timer: the
> copies are the way back.*

---

## Rückbau

```bash
werkzeuge/rueckbau.sh <ziel>                     # nur der Plan
werkzeuge/rueckbau.sh <ziel> --wirklich          # Dienste und Programme
werkzeuge/rueckbau.sh <ziel> --mit-spielstaenden --mit-benutzern --mit-dns --wirklich
```

Das Gegenstück zur Einrichtung. Ohne `--wirklich` ändert es nichts; mit fragt es
nach dem **Namen des Ziels** — nicht nach „ja", das tippt man auch an der falschen
Maschine. Die Listen der Units und Werkzeuge entstehen aus dem Repositorium. Nie
angefasst werden das **Borg-Repositorium und seine Passphrase**, die ufw-Regeln,
die SSH-Einstellungen, die Pakete und der Admin-Zugang. Danach eine Gegenprobe mit
**Kontrollwert** — sonst wäre „nichts mehr gefunden" nicht von „die Maschine
antwortet nicht" zu unterscheiden.

> *Teardown is the installer's counterpart: without `--wirklich` it changes
> nothing, with it it asks for the target's name rather than "yes". Unit and tool
> lists come from the repository. Never touched: the Borg repository and its
> passphrase, the ufw rules, the SSH settings, the packages and the admin login.
> Afterwards a cross-check with a control value, so "nothing found" cannot be
> confused with "the machine stopped answering".*

---

## Aktualisieren des Systems

Sicherheitsupdates spielt Debian **automatisch** ein (`unattended-upgrades`).
Spielserver-Images aktualisiert das Panel ([Automatische Updates](Automatische-Updates)).
Vor einem Image-Wechsel von Hand eine Sicherung ziehen:
`spiele-sicherung --nur <name>` — Images ändern gelegentlich das Format der
Spielstände, und der Rückweg ist dann das Archiv, nicht das alte Image.

> *System updates: Debian applies security updates automatically; game images are
> updated through the panel. Before switching an image by hand, take a backup —
> images occasionally change the save format, and the way back is the archive,
> not the old image.*
