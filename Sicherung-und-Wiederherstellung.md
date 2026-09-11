Borg über Tailscale auf einen Sicherungsserver: ein Archiv **je Spiel**, alle 15
Minuten für laufende Server, täglich vollständig, jedes Archiv geprüft.
Ausführlich:
[`docs/05-sicherung.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/05-sicherung.md).

> *Borg over Tailscale to a backup host: one archive per game, every 15 minutes
> for running servers, a daily full run, every archive checked.*

---

## Was gesichert wird

| Lauf | Wann | Was |
|---|---|---|
| Viertelstundenlauf | alle 15 min | jeder **laufende** Spielserver und Dienst — ein Archiv `<spiel>-JJJJMMTT-HHMMSS` |
| Volllauf | täglich 04:00 | **alle** Spiele (auch gestoppte), dazu `config-*` (`/opt/stacks` mit allen compose-Dateien), `etc-*` (`/etc`) und `panel-*` (`/opt/panel/daten`: Benutzer, zweite Faktoren, Passkeys, Zugangsdaten, Protokoll, Schlüssel und Zugänge der Integrationen) |

**Nicht** gesichert wird die **Spielinstallation** — SteamCMD lädt sie jederzeit
neu (Enshrouded allein 8,9 GB, die sich nie ändern). Was ausgenommen ist, steht je
Spiel in `/etc/borg-ausschluss.txt`; Katalogspiele bekommen ihren Block aus dem
Katalog. **Ohne Messung bleibt alles drin** — lieber zu viel sichern als einen
Spielstand verfehlen.

Gestoppte Spiele lässt der Viertelstundenlauf aus: Sie ändern sich nicht, und
Kopien desselben Standes würden die Aufbewahrung verwässern.

> *What is backed up: every 15 minutes each running game server and service gets
> an archive; daily at 04:00 all games, including stopped ones, plus the compose
> files, `/etc` and the panel data (users, second factors, passkeys,
> credentials, audit log, integration keys and logins). The game installation is
> not backed up — SteamCMD fetches it again anytime; exclusions are listed per
> game, catalogue games get theirs from the catalogue, and without a measurement
> everything stays in. The quarter-hourly run skips stopped games, which do not
> change.*

---

## Aufbewahrung

| Stufe | Regel | Reichweite |
|---|---|---|
| Sohn | jeder Stand | 2 Tage |
| Vater | ein Stand je Tag | 14 Tage |
| Großvater | ein Stand je Woche | 8 Wochen |
| | ein Stand je Monat | 12 Monate |

Aufgeräumt wird **je Spiel** (`prune --glob-archives "<spiel>-*"`) — sonst
verdrängte das häufig gesicherte Spiel die Stände des seltenen.

> *Retention: every state for 2 days, one per day for 14 days, one per week for
> 8 weeks, one per month for 12 months — pruned per game, or the frequently saved
> game would crowd out the rare one.*

---

## Drei Prüfungen nach jedem Archiv

Ein Lauf, der „Erfolg" meldet, beweist nichts: FOUNDRY wurde vier Tage lang
gesichert, und jedes Archiv enthielt zwei leere Verzeichnisse. Deshalb prüft
`spiele-sicherung` jedes Spielarchiv:

| Prüfung | schlägt an bei | findet |
|---|---|---|
| **Untergrenze** | unter 50 kB | ein Archiv, das von Anfang an leer ist |
| **Einbruch** | unter 25 % des letzten Laufs | etwas, das Inhalt hatte und ihn verliert |
| **Stillstand** | seit 24 h nichts Neues, obwohl der Container so lange läuft | einen Spielstand, der aufgehört hat, geschrieben zu werden |

Gemessen wird die **Größe** (aus `borg create --stats`), nicht die Dateizahl — vier
`.sav`-Dateien können der vollständige Stand sein. Für den Stillstand zählt, was
Borg als **neu** meldet; rund 640 Byte sind Borgs eigene Verwaltung. TeamSpeak ist
vom Stillstand ausgenommen (seine Daten ändern sich tagelang nicht). Die Funde
gehen mit **einem Tag** Ruhezeit nach Discord; eine **fehlgeschlagene** Sicherung
mit drei Stunden — die ist dringend —, und der nächste gelungene Lauf meldet die
Entwarnung.

> *Three checks after every archive, because a run reporting success proves
> nothing — FOUNDRY was backed up for four days with two empty directories in
> every archive. The floor (under 50 kB) finds an archive empty from the start,
> the collapse (under 25 % of the previous run) finds content being lost, and the
> silence check (nothing new for 24 hours while the container has been up that
> long) finds a save that stopped being written. Size is measured rather than
> file count, "new" is what borg reports as new, and TeamSpeak is exempt from the
> silence check. Findings go to Discord with a one-day quiet period; a failed
> backup with three hours, followed by an all-clear on the next good run.*

---

## Im Panel

**Einstellungen → Sicherungen** (`/archive/<name>`) listet die Archive des
Servers, jüngste zuerst, mit Zeitpunkt. Für `verwalten` und `admin` je Archiv
**zurückspielen** und **herunterladen**; für `bedienen` eine reine Liste. Ist die
Sicherung abgeschaltet, fehlt der Punkt ganz, und die Übersicht warnt.

**Während einer Sicherung wird gewartet.** Der Viertelstundenlauf hält das
Repositorium rund vier Minuten gesperrt. Liste und Größe warten bis 150 s,
Auspacken bis 10 min, Download bis 15 min; scheitern sie trotzdem daran, sagt die
Meldung **„Gerade läuft eine Sicherung"** statt „nicht erreichbar".

> *In the panel, settings → backups lists the server's archives newest first,
> with restore and download for verwalten and admin and a plain list for
> bedienen; with backups off the entry is gone and the overview warns. During a
> backup the actions wait for the lock (list and size 150 s, extraction 10
> minutes, download 15 minutes) and, if they still fail on it, say "a backup is
> running" rather than "unreachable".*

## Zurückspielen

**zurückspielen** → Rückfrage → „Ja, diesen Stand einspielen". Dann, in dieser
Reihenfolge:

1. Das Archiv wird **zuerst ausgepackt**, während der Server noch läuft — scheitert
   das, hat sich nichts geändert.
2. Enthält es das Datenverzeichnis nicht: Abbruch, ohne Änderung.
3. Der Server wird **angehalten**.
4. Der **Ist-Stand** wird kopiert nach `/srv/games/<name>.vor-restore-<zeit>`.
5. Die **Spielinstallation** (alles, was von der Sicherung ausgenommen ist) wird
   beiseitegelegt — scheitert das, wird nichts gelöscht.
6. Das Datenverzeichnis wird geleert, der Stand eingespielt, die Installation an
   **denselben Ort** zurückgelegt.
7. Der **Eigentümer** kommt vom Ist-Stand (FOUNDRY läuft als uid 1000, nicht 4711).
8. Der Server startet wieder — **nur, wenn er vorher lief**.

Die Meldung nennt den Ort der Kopie aus Schritt 4. **Nach der Prüfung löschen**
(`werkzeuge/aufraeumen.sh --mit-restore-kopien`), sonst sichert der nächste
Volllauf die Gigabytes mit.

> *Restoring: restore → confirmation → confirm. The archive is extracted first
> while the server still runs (a failure changes nothing); an archive without
> the data directory aborts; then the server stops, the current state is copied
> to `<dir>.vor-restore-<time>`, the game installation is moved aside (a failure
> deletes nothing), the directory is emptied, the state restored and the
> installation put back at the same place, ownership is taken from the previous
> state, and the server restarts only if it was running. The message names the
> copy's location — delete it after checking, or the next full run archives it
> too.*

## Herunterladen

**herunterladen** führt erst auf eine Zwischenseite mit der **Größe** — ein
Verweis, der sich als 2 GB herausstellt, ist auf einer getakteten Verbindung eine
böse Überraschung. Dann kommt das Archiv als **tar**, direkt aus Borg gestreamt
(`borg export-tar`), ohne Zwischendatei und **ohne Zeitlimit** — ein abgeschnittenes
tar sähe aus wie eine Sicherung und wäre keine. Bricht der Browser ab, endet auch
Borg, und keine Sperre bleibt zurück. Nur `verwalten` und `admin`: Das Archiv
enthält die Konfiguration und damit das Beitrittspasswort.

> *Downloading first shows the size on an intermediate page, then streams the
> archive as tar straight from borg, without a temporary file and without a time
> limit — a cut-off tar would look like a backup and not be one. If the browser
> aborts, borg ends too and no lock remains. verwalten and admin only: the
> archive holds the config and with it the join password.*

## Probe

Probeweise zurückspielen, **ohne den Server anzufassen**, als root auf der
Maschine:

```bash
sicherung-probe <spiel>              # neuestes Archiv
sicherung-probe <spiel> --archiv X   # ein bestimmtes
```

Packt in ein Wegwerfverzeichnis aus, meldet, ob es geht, was herauskommt
(Dateien, Größe, jüngste Datei) und wie das zum Stand auf der Platte passt — mit
denselben Ausschlüssen herausgerechnet — und wirft alles weg. Schreibt **nie** nach
`/srv/games`, bricht ab, wenn danach weniger als 10 GB frei wären, wartet bis 15
Minuten auf eine laufende Sicherung und läuft bewusst auf **keinem** Zeitgeber.
*Eine Sicherung, die nie zurückgespielt wurde, ist eine Behauptung.*

> *Test restore without touching the server, as root: extract into a scratch
> directory, report whether it works, what comes out and how that compares with
> the data on disk (exclusions subtracted), and throw everything away. It never
> writes to `/srv/games`, refuses when less than 10 GB would remain free, waits up
> to 15 minutes for a running backup and deliberately runs on no timer. A backup
> never restored is a claim.*

---

## Sicherung abschalten

`BORG_REPO=aus` in `konfiguration.env` schaltet alles ab: kein Borg, keine
Passphrase, keine Timer, keine Archive im Panel — und beim Entfernen eines Servers
**keine** Endsicherung. Die Übersicht trägt dann einen Warnkasten, und die
Rückfragen sagen **vor** dem Klick, dass der Stand danach weg ist. Einschalten
später: den Wert setzen und `install/50-sicherung.sh` erneut laufen lassen.

> *Switching backups off: `BORG_REPO=aus` disables everything — no borg, no
> passphrase, no timers, no archives in the panel, and no final backup when a
> server is removed. The overview then shows a warning box and confirmations say
> beforehand that the state will be gone. Switching on later: set the value and
> re-run stage 50.*

---

## Ganzer Server verloren

**Geführt:** `sudo install/assistent.sh`, Weg 2 „Wiederaufbau" — Schritt für
Schritt unter [Neueinrichtung](Neueinrichtung#wiederaufbau-aus-der-sicherung). Er
wählt je Präfix das neueste Archiv vor seinem Start, spielt zurück, bevor Stufe 50
ihren ersten Sicherungslauf macht, und übernimmt DNS-Token und Webhooks auf
Rückfrage. Von Hand:

> *Guided: `sudo install/assistent.sh`, path 2 "rebuild" — see Neueinrichtung. It
> picks per prefix the newest archive before its start, restores before stage 50
> makes its first backup run, and takes DNS token and webhooks on request. By
> hand:*

1. Neue Maschine nach [Installation](Installation), Stufen 10 bis 50.
2. **Passphrase** von ihrem zweiten Ort nach `/root/.borg-passphrase` (`0600`).
3. `cd / && borg extract "$REPO::config-<zeit>"` — die compose-Dateien.
4. Je Spiel den letzten Stand auspacken (immer von `/` aus — die Archive tragen
   absolute Pfade) und mit `--numeric-ids`: Sonst stellt Borg Eigentümer nach
   Namen her, und ein gleichnamiger Benutzer mit anderer UID übernähme die Welt —
   ein Container mit fester UID könnte nicht mehr schreiben.
5. `cd / && borg extract "$REPO::panel-<zeit>"`, `systemctl restart panel` — alle
   Anmeldungen, zweiten Faktoren, Passkeys, Zugänge sind zurück.
6. Aus `etc-*` nur gezielt holen, was fehlt (DNS-Token, Webhooks,
   Ausschlussliste).
7. Container starten, DNS-Namen neu setzen, Auto-Update und Leerlauf je Server
   wieder einschalten — diese Schalter sind in keinem Archiv.

> *Total loss: rebuild stages 10–50, restore the passphrase from its second
> place, extract `config-*` for the compose files, each game's last state (always
> from `/`, the archives carry absolute paths, and with `--numeric-ids` — by name
> a same-named user with another uid would take over the world), and `panel-*` with a panel
> restart; take only missing files from `etc-*`; start the containers, recreate
> the DNS names and switch auto-update and idle sleep on again per server — those
> switches are in no archive.*
