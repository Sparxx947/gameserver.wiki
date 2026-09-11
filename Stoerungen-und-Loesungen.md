Fehlerbilder, ihre Ursachen und was zu tun ist — jedes davon ist wirklich
vorgekommen. Ausführlich:
[`docs/08-betrieb-und-stoerungen.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/08-betrieb-und-stoerungen.md).

> *Failure patterns, their causes and what to do — every one of them actually
> happened.*

---

## Das Panel antwortet nicht

```bash
systemctl status panel --no-pager
journalctl -u panel -n 100 --no-pager
curl -sI http://127.0.0.1:8099/login        # antwortet die App selbst?
systemctl status caddy --no-pager
```

Antwortet die App lokal, aber nicht über HTTPS, liegt es an Caddy — meist am
Zertifikat (`journalctl -u caddy | grep -i acme`). Im Journal des Panels:
„noch kein Benutzer" = frische Maschine, das Panel läuft; „nutzer.json ist
vorhanden, aber nicht lesbar" = echter Vorfall, Eigentümer `panel:panel` und
Modus `600` prüfen, notfalls aus der Sicherung.

> *The panel does not answer: check the service, its journal, whether the app
> answers locally, and Caddy. Local but not HTTPS means Caddy, usually the
> certificate. "No user yet" is a fresh machine with a running panel; "present
> but unreadable" is a real incident — check owner and mode or restore.*

## Die Übersicht ist leer, aber die Anmeldung geht

Fast immer die **sudo-Brücke**. Prüfen:
`sudo -u panel sudo -n /usr/local/bin/panel-aktion status` muss Ausgabe liefern.
Ursachen: eine Härtungsoption in `panel.service`, die `NoNewPrivileges` setzt
(„The 'no new privileges' flag is set" — `LockPersonality`,
`ProtectKernelTunables`, `ProtectControlGroups` tun das implizit), oder
`/etc/sudoers.d/panel` fehlt bzw. hat falsche Rechte. Diese Störung meldet sich
nicht — sie zeigt leere Listen.

> *Empty overview with a working login: almost always the sudo bridge — test it
> directly. Causes: a hardening option implying NoNewPrivileges, or a missing or
> mis-permissioned sudoers file. This fault does not announce itself; it shows
> empty lists.*

## „Gerade läuft eine Sicherung"

Die Sicherung alle 15 Minuten hält das Repositorium rund vier Minuten gesperrt.
Liste, Größe, Download und Wiederherstellung warten darauf (bis 150 s, 15 min bzw.
10 min); kommen sie trotzdem nicht durch, sagt die Meldung genau das. **Einfach
in ein paar Minuten erneut versuchen.** Eine **verwaiste** Sperre nach einem harten
Abbruch löst `borg break-lock` — nur, wenn sicher kein Borg-Prozess mehr läuft,
auf der Maschine und auf dem Sicherungsserver.

> *"A backup is running": the 15-minute backup holds the repository lock for about
> four minutes; list, size, download and restore wait for it and say so when they
> still cannot get through — retry in a few minutes. An orphaned lock after a hard
> abort is cleared with `borg break-lock`, only when certainly no borg process
> runs on either side.*

## Die Sicherung schlägt fehl

`journalctl -u spiele-sicherung -n 50` und `borg list --short "$REPO" | tail -5`
(ist ein Archiv von **heute** dabei?). Häufigste Ursache: das Tailnet ist unten
(`tailscale status`); zweithäufigste: die Sperre eines anderen Laufs. Die Meldung
„Sicherung fehlgeschlagen" kommt nach Discord, die Entwarnung beim nächsten
gelungenen Lauf.

> *Backup failing: read the unit's journal and check for today's archive. Most
> common cause: the tailnet is down; second: another run's lock. The failure goes
> to Discord, the all-clear with the next good run.*

## „Sicherung ist praktisch leer / eingebrochen / schreibt seit 24 Stunden nichts"

Die Prüfungen nach jedem Archiv haben angeschlagen. **Ernst nehmen** — so wurde
gefunden, dass FOUNDRY tagelang nur leere Verzeichnisse sicherte. Nachsehen, ob
der Server seinen Spielstand noch schreibt (manche pausieren, wenn niemand drauf
ist), und mit `sicherung-probe <spiel>` hineinschauen. Nach einer gewollten
Änderung des Ausschlusses setzt der Katalog-Abgleich die Vergleichsgröße selbst
zurück.

> *"Backup practically empty / collapsed / nothing written for 24 hours": the
> post-archive checks fired — take them seriously; that is how FOUNDRY's empty
> backups were found. Check whether the server still writes its save (some pause
> when empty) and look inside with `sicherung-probe`. An intended exclusion change
> resets the comparison size automatically.*

## Ein Server bekommt kein Passwort

Karte: *Ohne Beitrittspasswort!* bzw. im Journal „kein Passwortfeld gefunden … der
Port bleibt zu". Die Einrichtung hat sechs Stunden lang kein passendes Feld
gefunden, und der Server hat keins bestätigt — deshalb bleibt er **offline**. Von
Hand: die Konfigurationsdatei des Servers suchen ([Konfigdateien](Server-Einstellungen#konfigdateien)),
Passwort eintragen, neu starten. Findet der nächste Lauf das Feld oder meldet der
Server per A2S „Passwort nötig", öffnet die Einrichtung den Port selbst. Den Fund
im Katalog nachtragen, damit es beim nächsten Mal von selbst geht.

> *A server gets no password: after six hours without a matching field and
> without the server confirming one, it stays offline. Find the config file, set
> the password, restart; the next run that finds it, or an A2S "password
> required", opens the port. Record the finding in the catalogue.*

## „Server startet nicht"

| Bild | Ursache und Abhilfe |
|---|---|
| Schleife mit „SteamCMD not found!" | `steamcmd/` und `serverfiles/` fehlen — anlegen, `chown 4711:4711` |
| `OOMKilled: true` | Speichergrenze zu klein oder Maschine zu voll |
| Exit 1 direkt nach dem Start | meist Rechte — `chown -R 4711:4711 /srv/games/<name>` (FOUNDRY: uid 1000) |
| „port is already allocated" | ein anderer Container, ein lokal gebundener Port oder der Weckposten eines schlafenden Servers hält ihn |
| „Up", aber niemand kommt hin | keine veröffentlichten Ports: Einrichtung noch offen, oder gestartet, während ein Weckposten die Ports hielt — `docker compose up -d --force-recreate` |
| Container schläft ewig | Don't Starve Together ohne `.klei/DoNotStarveTogether` |
| Project Zomboid startet alle 45 s neu | zu wenig Speicher für `-Xmx8g` — der Katalog hat 10 GB |

Immer zuerst das **Serverprotokoll** lesen (Einstellungen → Protokoll).

> *"Server does not start": the table lists the known pictures — missing
> steamcmd folders, OOM kills, ownership, a port held by another container or a
> wake socket, a container "Up" without published ports, Don't Starve Together
> without its `.klei` folder, Project Zomboid lacking memory. Always read the
> server log first.*

## Keine Beitrittsadresse auf der Karte

Das Panel kann die `panel.json` des Servers nicht lesen — **ohne Fehlermeldung**.
`ls -l /opt/stacks/<name>/` (muss `0750 root:panel` sein). Ursache war einmal
`mkdir(mode=…)` unter einer strengen `umask`; `chmod` muss **nach** `mkdir` kommen.

> *No join address on the card: the panel cannot read the server's `panel.json`,
> silently. The directory must be 0750 root:panel; the cause was once a
> `mkdir(mode=…)` masked by the umask.*

## Kanäle entstehen nicht oder bleiben stehen

* **„TeamSpeak-Kanäle: kein Zugriff"** mit Flutschutz: drei schnelle Anmeldungen,
  rund zehn Minuten Sperre — **warten**, jeder weitere Versuch verlängert.
* **„kein Zugriff"** mit falschem Login: `serveradmin`-Passwort geändert — unter
  Integrationen neu eintragen.
* **„Kanal nicht gelöscht: umbenannt / Nachricht / belegt …"**: gewollt — ein
  Mensch hat den Kanal benutzt. Von Hand löschen, wenn er weg soll.
* **„Belegung nicht messbar"**: das Discord-Gateway war nicht erreichbar; der
  nächste Lauf fragt erneut.

`journalctl -u kanal-abgleich -n 30` und `kanal-verwalten vorschau <stack>`.

> *Channels not created or kept: a flood lock needs waiting, a failed login a
> re-entered password under Integrations, a kept channel is intended (delete by
> hand if wanted), and unmeasurable occupancy is retried on the next run. Read the
> unit's journal and use `vorschau`.*

## Ein Workshop-Mod wird nicht geladen

Nach dem Eintragen den Server **neu starten** — geladen wird beim Start. Im
Serverprotokoll nach dem Mod suchen. Killing Floor 2 lädt ohne `KFGame/Cache`
nichts (legt `workshop` an). Karten und Mutatoren müssen von Hand in Kartenzyklus
bzw. Startparameter.

> *A Workshop mod does not load: restart the server, since mods load at start,
> and look for it in the server log. Killing Floor 2 needs `KFGame/Cache`, which
> `workshop` creates; maps and mutators need manual entries.*

## Ein schlafender Server wacht nicht auf

`systemctl status platzwart-wecken-<name>.socket`, `ufw status | grep
platzwart-schlaf`. Der Weckposten muss lauschen, und ufw muss die Ports
durchlassen. Von Hand wecken: `platzwart-schlaf --wecken <name>` oder im Panel
`leerlauf aus`.

> *A sleeping server does not wake: the wake socket must listen and ufw must pass
> the ports. Wake by hand, or switch idle sleep off in the panel.*

## Anmeldung scheitert

„Anmeldung fehlgeschlagen" sagt bewusst nicht, welcher Teil falsch war. Nach fünf
Fehlversuchen ist die Adresse 15 Minuten gesperrt. Groß- und Kleinschreibung des
Namens spielt keine Rolle. Telefon weg: mit einem Wiederherstellungscode anmelden
oder einen Administrator den zweiten Faktor zurücksetzen lassen.

> *Login fails: the message deliberately does not say which part was wrong; five
> failures lock the address for 15 minutes; case does not matter for the name.
> Lost phone: use a recovery code or have an administrator reset the second
> factor.*

## Das Zertifikat läuft ab

Fast immer: Port 80 ist zu oder der Name zeigt nicht mehr auf die Maschine. Beides
fällt erst beim Ablauf auf. Wer Port 80 nicht bekommt: `ZERTIFIKAT_WEG=dns-01`.

> *Certificate expiring: almost always port 80 closed or the name no longer
> pointing here — both invisible until expiry. Without port 80, use `dns-01`.*

## Nach dem Neustart kommen die Server nicht zurück

`spiele-wiederanlauf` startet nur, was vor einem Neustart **über das Panel**
gemerkt wurde. Wurde von Hand neu gestartet, nachdem Container ausdrücklich
angehalten wurden, bleiben sie aus — `docker compose stop` schaltet
`unless-stopped` ab. Dann von Hand oder mit **zuletzt laufende starten**.

> *Servers do not return after a reboot: the restart service starts only what a
> panel reboot recorded; after a manual reboot, explicitly stopped containers stay
> off because an explicit stop disables `unless-stopped` — start them by hand or
> with the bulk button.*

## Palworld wird zweimal täglich neu gestartet

Absicht: Palworld hat ein bekanntes **Speicherleck**. `palworld-neustart.timer`
startet den Container um 05:30 und 17:30 neu; ein verpasster Neustart wird nicht
nachgeholt (er liefe sonst womöglich in eine Sitzung).

> *Palworld restarts twice a day on purpose: the game has a known memory leak,
> worked around by a timer at 05:30 and 17:30 that deliberately does not catch up
> missed runs.*

## Speicher knapp

Die Summe aller Speichergrenzen liegt **mit Absicht** über dem RAM. Wird es eng,
greift nicht die Grenze eines Containers, sondern der OOM-Killer der Maschine — und
der trifft nicht unbedingt den Schuldigen. Die Wache meldet ab 85 % belegt. Abhilfe:
Leerlauf für selten genutzte Server einschalten, oder Server anhalten.

> *Memory tight: the limits deliberately add up to more than the RAM; when it
> gets tight the host's OOM killer strikes, not necessarily at the culprit. The
> watchdog reports at 85 % used. Remedy: idle sleep for rarely used servers, or
> stopping servers.*
