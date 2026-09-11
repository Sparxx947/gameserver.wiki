Alles zu einem Server, was nicht Starten, Anhalten oder Neustarten ist, steht
auf seiner **Einstellungsseite** (`/server/<name>`, über den Knopf
**Einstellungen** auf der Karte). Welche Abschnitte erscheinen, hängt von der
Rolle und vom Spiel ab. Dazu auf dieser Wiki-Seite: die **Zugangsdaten**, die
eine eigene Seite im Panel haben. Ausführlich:
[`docs/03-panel.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/03-panel.md#einstellungen-eines-servers-serverstack).

> *Everything about a server other than start, stop and restart lives on its
> settings page, reached via the settings button on the card; which sections
> appear depends on role and game. This wiki page also covers the credentials
> page, which is separate in the panel.*

---

## Die Abschnitte im Überblick

| Abschnitt | Inhalt | Rolle | Wann sichtbar |
|---|---|---|---|
| **Freigabe** | `Port freigeben …` | verwalten | Spiel ohne Beitrittspasswort, noch nicht freigegeben — ganz oben |
| **Whitelist** | eingetragene Namen, eintragen, entfernen | verwalten | Minecraft (Java) |
| **Workshop** | eingetragene Mods, Suche, Link/ID/Sammlung | verwalten | Spiel mit Workshop-Anbindung |
| **Betrieb** | `autoupdate an/aus`, `leerlauf an/aus`, `jetzt aktualisieren` | verwalten | immer |
| **Einstellen** | `Konfiguration`, `Konfigdateien (n)`; `Mods` | verwalten; Mods admin | immer |
| **Daten** | `Sicherungen`; `Protokoll` | Sicherungen alle (wenn an); Protokoll verwalten | immer |
| **Entfernen** | `Server entfernen …`, rot abgesetzt | admin | nur von Hand gebaute Server |

**Nach einem Klick bleibt man auf der Seite.** Die Knöpfe schicken ein festes
Rückziel mit — entweder genau diese Einstellungsseite oder die Übersicht, nie eine
frei wählbare Adresse (das wäre eine offene Weiterleitung). „zurück" auf jeder
Unterseite führt hierher, nicht zwei Ebenen hoch.

> *The sections at a glance: release (games without a join password, at the
> top), whitelist (Minecraft Java), Workshop (games with a binding), operation
> (auto-update, idle sleep, update now), settings (configuration, config files
> with their count, mods for admins), data (backups for everyone when enabled,
> server log for verwalten) and removal (hand-built servers, admin, set apart in
> red). After a click you stay on the page via a fixed return target — never a
> free address, which would be an open redirect — and "back" on every sub-page
> leads here.*

---

## Freigabe

**Minecraft** und **TeamSpeak** kennen kein Beitrittspasswort. Nach der Regel
*„Ein Server ohne Passwort darf nicht automatisch ans Netz gehen"* bleibt ihr Port
nach der Installation **zu**, bis jemand mit `verwalten` ihn hier freigibt.

Der Knopf **Port freigeben …** führt auf eine Rückfrage, die **vor** dem Klick
sagt, was den Server stattdessen schützt: bei Minecraft die Whitelist, bei
TeamSpeak das Serverpasswort im Client. Nach der Bestätigung trägt der eine Weg,
der Ports veröffentlicht, den Port ein und startet den Server neu. Die Freigabe
steht im Protokoll. Für jede andere Passwortart ist die Freigabe **nicht
möglich** — das prüft das Werkzeug selbst, nicht nur das Panel.

> *Release: Minecraft and TeamSpeak have no join password, so under the rule "a
> server without a password must not go online automatically" their port stays
> closed after installation until someone with verwalten releases it here. The
> button leads to a confirmation that says beforehand what protects the server
> instead — the whitelist for Minecraft, the server password in the client for
> TeamSpeak. After confirming, the single port-publishing path adds the port and
> restarts the server; the release is audited. For any other password kind it is
> impossible — the tool itself checks, not only the panel.*

---

## Whitelist

Bei **Minecraft (Java)**: die eingetragenen Spielernamen, je mit `entfernen`, und
ein Feld **eintragen**. Wirkt **sofort, ohne Neustart** — das Panel spricht dazu
`rcon-cli` im Container an, der Server schreibt `whitelist.json` selbst und prüft
den Namen bei Mojang („That player does not exist"). Namen: 3 bis 16 Zeichen aus
Buchstaben, Ziffern und `_`. Nur bei **laufendem** Server; Bedrock hat eine andere
Liste und ist nicht angebunden.

> *Whitelist, for Minecraft Java: the entered player names, each with remove,
> and a field to add one. It takes effect immediately without a restart — the
> panel talks to `rcon-cli` inside the container, the server writes
> `whitelist.json` itself and checks the name with Mojang. Names are 3 to 16
> letters, digits or underscores. Only while the server runs; Bedrock has a
> different list and is not connected.*

---

## Betrieb

* **autoupdate an / aus** — nächtliche Updates für diesen Server
  ([Automatische Updates](Automatische-Updates)).
* **leerlauf an / aus** — schlafen legen, wenn leer
  ([Leerlauf und Aufwecken](Leerlauf-und-Aufwecken)). `leerlauf aus` weckt einen
  schlafenden Server sofort.
* **jetzt aktualisieren** — neues Image holen, **nur mit Sicherung davor**.

Beide Schalter schalten eine **Automatik**, nicht den Server: „leerlauf aus" hält
ihn nicht an. Ein eingeschalteter Schalter ist gelb.

> *Operation: auto-update on/off, idle sleep on/off (switching it off wakes a
> sleeping server at once), and update now, only with a backup first. Both
> switches control an automation, not the server — "leerlauf aus" does not stop
> it. An active switch is shown yellow.*

---

## Konfiguration

`/konfig/<name>` zeigt **alle Umgebungsvariablen** des Servers, jede mit eigenem
Feld und `speichern`. Geändert wird immer **ein** Feld, nie die compose-Datei als
Ganzes — wer dort ein Volume `/:/host` eintragen könnte, wäre root auf der
Maschine.

**Fest** (angezeigt, aber nicht änderbar):

| Variable | Warum fest |
|---|---|
| `UID`, `GID`, `PUID`, `PGID` | Ändern bricht die Rechte an den Spielständen |
| `GAME_ID`, `APPID` | das wäre ein anderes Spiel |
| `EULA`, `TS3SERVER_LICENSE` | eine Zustimmung, kein Schalter |
| `PATH`, `LD_PRELOAD`, … | Ausführungsumgebung des Containers |

Darunter die **Sonderfälle**: die **Speichergrenze** (`mem_limit` und
`memswap_limit` gemeinsam, Form `8g`) und bei **Palworld** die wirksamen Werte aus
`PalWorldSettings.ini` (Servername, Passwörter, Spielerzahl) — der Container führt
sie dort, eine Umgebungsvariable würde nichts bewirken.

**Der eigentliche Schutz ist ein Vergleich:** Nach jeder Änderung lässt das
Werkzeug Docker die fertige Konfiguration erzeugen und vergleicht sie mit der
vorherigen. Weichen Volumes, Ports, Image, `user`, `privileged` oder `cap_add` auch
nur um ein Zeichen ab, wird zurückgerollt. Vor jeder Änderung entsteht eine Kopie
`compose.yaml.vor-panel-<zeit>`. **Wirksam wird eine Änderung beim nächsten
Neustart** des Servers.

> *Configuration shows every environment variable of the server with its own
> field and save button; always one field, never the compose file as a whole,
> since a `/:/host` volume would mean root. Locked but shown: file-ownership
> ids, the game id (another game), licence consents and the container's
> execution environment. Below: the memory limit (memory and swap together) and
> for Palworld the effective values in its INI file. The real safeguard is a
> comparison — after every change Docker renders the final config, and any
> difference in volumes, ports, image, user, privileged or cap_add rolls it back.
> Every change leaves a `.vor-panel-<time>` copy and takes effect at the next
> restart.*

---

## Konfigdateien

`/dateien/<name>` listet die **Konfigurationsdateien des Spiels** — die Zahl steht
schon auf dem Knopf. Eine Datei öffnet sich in **zwei Ansichten**:

* **Felder** — jeder Schlüssel ein Eingabefeld, `true`/`false` als Auswahlliste.
  Gespeichert wird **zeilenweise**: Kommentare, Reihenfolge und Formatierung
  bleiben erhalten (in `server.properties` oder `PalWorldSettings.ini` steht die
  halbe Dokumentation in den Kommentaren).
* **Rohtext** — die ganze Datei in einem Textfeld, für verschachteltes JSON, XML
  und ungewöhnliche Formate.

Vor jedem Schreiben entsteht `<datei>.vor-panel-<zeit>`; JSON wird vorher auf
Gültigkeit geprüft (kaputtes JSON lässt den Server kommentarlos nicht starten).
Zugelassen sind Textendungen (`.ini`, `.cfg`, `.json`, `.txt`, `.xml`,
`.properties` …) und einzelne volle Dateinamen wie Unturneds `Commands.dat`;
Manifeste, Lizenztexte, Absturzberichte und Sicherungskopien werden ausgefiltert;
4 Byte bis 256 KB; nur vorhandene Dateien. Der Pfad wird **erst vollständig
aufgelöst, dann geprüft** — sonst wäre ein Symlink wie `z: -> /` in einem
Wine-Präfix ein Schreibzugang zum ganzen System.

**Frisch installiert ist die Liste leer** — die meisten Server laden erst
Gigabytes und schreiben ihre Konfiguration beim ersten Start; die Seite sagt,
welcher Fall vorliegt. **Viele Server schreiben ihre Datei beim Start selbst neu**
(bei Minecraft gemessen: geänderte Werte überleben, eigene Kommentare nicht) — wo
es darauf ankommt, den Server vorher anhalten.

> *Config files lists the game's configuration files (the count is on the
> button). Each opens in two views: fields (one input per key, booleans as a
> dropdown, saved line by line so comments, order and formatting survive) and
> raw text for anything else. Every save leaves a `.vor-panel-<time>` copy, and
> JSON is validated first. Allowed are text extensions and single full names
> such as Unturned's `Commands.dat`; manifests, licences, crash reports and
> backups are filtered out; 4 bytes to 256 KB; existing files only. The path is
> fully resolved before it is checked, or a `z: -> /` symlink in a Wine prefix
> would be write access to the whole system. Right after installation the list
> is empty — most servers write their config on first start, and the page says
> which case applies. Many servers rewrite their file on start; stop the server
> first where it matters.*

**Der Unterschied zur Konfiguration** ist der ganze Sicherheitsentwurf: Die
compose-Datei beschreibt den **Container** und wird von Docker als root gelesen —
schlimmster Fall root auf der Maschine; die Konfigdatei beschreibt die
**Spielregeln** und wird vom Spielprozess gelesen — schlimmster Fall startet der
Server nicht. Deshalb darf das eine frei bearbeitet werden und das andere nur
feldweise.

> *The difference from the configuration carries the whole security design: the
> compose file describes the container and is read by Docker as root (worst case
> root on the machine); a config file describes the game rules and is read by the
> game process (worst case the server does not start). Hence one may be edited
> freely and the other only field by field.*

---

## Protokoll des Servers

`/logs/<name>`: die letzten Zeilen aus `docker logs`, mit Zeitstempeln —
**auch bei gestopptem Server**, denn gerade dann will man wissen, warum.
Höchstens 2000 Zeilen (begrenzt im Werkzeug, nicht in der Oberfläche); die
Ausgabe wird maskiert, weil dort auch steht, was Spieler in den Chat geschrieben
haben. Für `verwalten` und `admin`, nicht für `bedienen`: Manche Server schreiben
beim Start ihr Beitrittspasswort ins Log.

> *Server log: the last lines of `docker logs` with timestamps, also for a
> stopped server — exactly when you want to know why. At most 2000 lines, bounded
> in the tool rather than the UI; output is escaped, since it includes whatever
> players wrote in chat. For verwalten and admin, not bedienen, because some
> servers log their join password at start.*

---

## Zugangsdaten

Die Seite **Zugangsdaten** (`/passwoerter`, ab `verwalten`) zeigt die Beitritts-
und Adminpasswörter **aller** Server, aus zwei sichtbar getrennten Quellen:

* **automatisch gelesen** — aus den compose-Dateien und den `panel.json` der
  Katalogspiele, bei Palworld zusätzlich die wirksamen Werte aus seiner INI;
  immer aktuell;
* **selbst gepflegt** — für Server, deren Passwort sich nicht auslesen lässt:
  Satisfactory (Hash in der Spielstanddatei), TeamSpeak (Hash in SQLite, dazu der
  ServerQuery-Zugang). Anlegen mit Server, Bezeichnung und Wert; einzeln löschen.
  Diese Einträge **können veralten** und sind gekennzeichnet.

Ein entfernter Server verschwindet aus beiden Quellen.

> *Credentials (from verwalten) show the join and admin passwords of all servers
> from two visibly separated sources: read automatically from compose files and
> catalogue `panel.json` (plus Palworld's effective INI values), always current;
> and kept by hand for servers whose password cannot be read back (Satisfactory,
> TeamSpeak with its ServerQuery login), added with server, label and value,
> deleted one by one, and marked because they can go stale. A removed server
> disappears from both.*

---

## Entfernen

Nur bei **von Hand gebauten** Servern (ohne Katalogeintrag) und nur für `admin`:
ein rot abgesetzter Abschnitt ganz unten, dahinter eine Rückfrage mit der
**Größe** dessen, was gelöscht wird (21 GB und 56 KB sind verschiedene
Entscheidungen). Vor dem Löschen läuft eine **Endsicherung** — scheitert sie, wird
nichts gelöscht; ist die Sicherung abgeschaltet, warnt die Seite **vorher**.
Danach werden Leerlauf, Zugangsdaten, Auto-Update, DNS-Name und (wenn unberührt)
die Kanäle abgeräumt. Die Archive im Borg-Repositorium bleiben.

Katalogspiele entfernt man auf der Seite **Spiele** — siehe
[Spielekatalog](Spielekatalog#entfernen).

> *Removal: only for hand-built servers and only for admin — a red section at
> the bottom, followed by a confirmation showing the size to be deleted. A final
> backup runs first; if it fails nothing is deleted, and with backups off the
> page warns beforehand. Idle sleep, credentials, auto-update, DNS name and
> (if untouched) channels are cleared afterwards; the Borg archives remain.
> Catalogue games are removed on the games page.*
