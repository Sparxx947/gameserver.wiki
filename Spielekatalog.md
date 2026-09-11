179 Spiele, die sich über die Seite **Spiele** (`/spiele`, ab `verwalten`) mit
einem Klick installieren und wieder entfernen lassen. Ausführlich:
[`docs/04-spielekatalog.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/04-spielekatalog.md),
dort auch die vollständige Liste aller Spiele.

> *179 games installable and removable with one click on the games page (from
> verwalten). Full detail and the complete game list in the catalogue chapter.*

---

## Die Seite Spiele

| Element | Was es tut |
|---|---|
| **Textsuche** | über Name, Schlüssel und Kurzbeschreibung; mehrere Wörter müssen **alle** vorkommen (`koop survival`) |
| **Kategorien** | Aufbau & Simulation (9), Survival & Koop (49), Sandbox & Rollenspiel (13), Shooter (78), Arena & Klassiker (24), Rennen & Fahren (5), Dienste (1), Sonstiges — mit Trefferzahl, die die Suche mitzählt |
| **Buchstabenleiste** | `alle · 0-9 · A … Z`; Buchstaben ohne Treffer bleiben grau stehen, damit die Leiste nicht springt |
| **Kacheln** | Titelbild, Name, Kurzbeschreibung, Speicher- und Plattenbedarf, installiert oder frei, Knopf **installieren** bzw. **entfernen** |

Alles läuft **ohne JavaScript** über die Adresse (`/spiele?q=…&kat=…&b=…`) — die
Zurück-Taste funktioniert, und jede Auswahl lässt sich als Lesezeichen ablegen.
Die Seite ist breiter als der Rest (bis 2400 px), damit auf Full HD sieben
Spalten statt drei stehen. Die Kategorien sind **von Hand** vergeben, nicht von
Steam übernommen — Steams Genres sagen nichts darüber, ob ein Spiel zu zweit an
einem Abend Spaß macht.

> *The games page: a text search over name, key and blurb where every word must
> match; categories with counts that respect the search; a letter bar whose empty
> letters stay grey so it does not jump; and tiles with artwork, blurb, memory
> and disk needs, installed state and the install or remove button. Everything
> works without JavaScript through the URL, so the back button works and every
> selection can be bookmarked. The page is wider than the rest so Full HD shows
> seven columns. Categories are assigned by hand, not taken from Steam.*

---

## Was im Katalog steckt

Drei **Bauarten**:

| Bauart | Einträge | Image |
|---|---|---|
| ich777 | 82 | `ghcr.io/ich777/steamcmd:<spiel>` (64) und 18 eigene ich777-Images |
| LinuxGSM | 85 | `gameservermanagers/gameserver:<kürzel>` |
| eigenes Image | 12 | Minecraft Java in acht Varianten und Bedrock, Factorio, Vintage Story, TeamSpeak |

Ein Eintrag beschreibt alles, was für den Server nötig ist: Image, Speicher- und
Plattenbedarf, Ports (Verwaltungsports **nur** auf `127.0.0.1`), Volumes,
Umgebung, **wie** das Passwort gesetzt wird, den Port der Beitrittsadresse, die
Spielerzahl, einen Hinweis und was von der Sicherung ausgenommen wird. Die
Oberfläche kann den Katalog **nur lesen** und übergibt beim Installieren **nur den
Schlüssel** — wer Image, Ports oder Volumes setzen könnte, könnte `/:/host`
mounten und wäre root.

> *What the catalogue holds: three build styles — 82 from ich777, 85 from
> LinuxGSM and 12 with images of their own. An entry describes everything the
> server needs: image, memory and disk, ports (management ports localhost only),
> volumes, environment, how the password is set, the join port, player count, a
> note and backup exclusions. The panel can only read it and passes only the key
> at install time — whoever could set image, ports or volumes could mount
> `/:/host` and be root.*

---

## Was beim Installieren geschieht

1. **Nachschlagen** — unbekannt oder schon installiert: Abbruch.
2. **Platz** — Plattenbedarf plus 10 GB Reserve müssen frei sein.
3. **Ports** — gegen die **tatsächlich belegten** Ports geprüft, lokale
   eingeschlossen; eine Kollision bricht ab. Seit #163 vergibt der Katalog keinen
   Hostport doppelt.
4. **Passwörter** — Beitritt und Admin, je 14 Zeichen ohne verwechselbare Zeichen.
5. **Verzeichnisse** — Stack-Verzeichnis `0750 root:panel`, Datenverzeichnis als
   UID 4711 (bei ich777-Images auch `steamcmd/`, `serverfiles/` und was das Image
   sonst voraussetzt).
6. **Dateien** — `compose.yaml` (`0600 root`) **ohne** die öffentlichen
   Spielports, `panel.json` mit Passwörtern und Einrichtungsstand,
   Zugangsdaten, Sicherungsausschluss, Titelbild.
7. **Befehlsdatei vorab** — nur bei Spielen wie Unturned, deren Passwort in einer
   Datei mit einem Befehl je Zeile steht und die über Steams Relay auch **ohne**
   offenen Port erreichbar sind: Die Datei wird geschrieben, **bevor** der Server
   je läuft; scheitert das, startet nichts.
8. **Starten** — nur, wenn der freie Arbeitsspeicher die Speichergrenze plus
   2 GB deckt; sonst angelegt, aber nicht gestartet (die Seite sagt es).
9. **Nach außen** — DNS-Name `<spiel>.<zone>` und Kanal-Abgleich (TeamSpeak,
   Discord), beides im Hintergrund.

Die Seite meldet danach, ob der Server gestartet wurde, und verweist auf die
**Zugangsdaten**. Im Protokoll stehen nur Spiel und Ergebnis, nie die Passwörter.

> *What installing does: look up the key (unknown or installed aborts); check
> disk space plus 10 GB; check ports against really bound ones, local ones
> included; generate two passwords; create the directories; write the compose
> file without the public game ports, `panel.json`, credentials, backup
> exclusion and artwork; for games like Unturned — password in a
> one-command-per-line file, reachable via Steam's relay without any open port —
> write that file before the server ever runs; start only if free memory covers
> the limit plus 2 GB; and in the background create the DNS name and sync the
> channels. The page reports whether the server started and points to the
> credentials; the audit log holds only game and result.*

---

## Die Passwort-Einrichtung

Die meisten Server legen ihre Konfigurationsdatei **erst beim ersten Start** an,
oft nach einem Download von Gigabytes. Deshalb prüft ein Zeitgeber
(`spiel-einrichtung`) **alle zwei Minuten**, ob die Datei da ist, und trägt
**Beitrittspasswort, Adminpasswort und Spielerzahl** ein. Wie, sagt der
Katalogeintrag:

| Passwortart | Vorgehen |
|---|---|
| `env` | steht schon in der compose-Datei — sofort fertig |
| `datei` | die Einrichtung sucht die Felder in `.ini`, `.json`, `.xml`, `.cfg` über **Feldnamenmuster** (nicht geraten, nicht von Hand je Spiel) |
| `params` | Passwort als Startparameter — fertig erst, wenn der **laufende Server** per A2S „Passwort nötig" meldet |
| `befehle` | Datei mit einem Befehl je Zeile (Unturned `Commands.dat`) — vorab geschrieben, bestätigt per A2S |
| `keins` | Minecraft, TeamSpeak — der Port bleibt zu bis zur [Freigabe von Hand](Server-Einstellungen#freigabe) |

Die Muster sind vorsichtig: kein RCON-, Steam-, Datenbank- oder Web-Passwort,
keine Kommentarfelder, keine **Schalter** wie `bNoPassword=False` oder
`UsePassword`, und in JSON wird nur Gleiches durch Gleiches ersetzt (eine Zahl
durch eine Zahl). Ein übersprungenes Feld wird **genannt**, nicht verschwiegen.

Findet die Einrichtung nach **sechs Stunden** nichts und bestätigt der Server kein
Passwort, meldet sie das sichtbar — und der Port **bleibt zu**. Vorher prüft sie,
ob der Container überhaupt läuft: „SERVER STARTET NICHT" ist eine andere Aussage
als „kein Passwortfeld".

> *The password setup: most servers create their config only on first start,
> often after gigabytes of download, so a timer checks every two minutes and
> writes join password, admin password and player count as the catalogue entry
> says — env (already done), file (fields found by name pattern across
> ini/json/xml/cfg), start parameter (done only once the running server reports
> "password required" via A2S), command file (written beforehand, confirmed via
> A2S), or none (port stays closed until released by hand). The patterns are
> careful: no RCON, Steam, database or web passwords, no comment fields, no
> switches like `bNoPassword`, like replaces like in JSON, and a skipped field is
> named. After six hours without success the setup reports visibly and the port
> stays closed; it first checks whether the container runs at all.*

---

## Der Port kommt zuletzt

Das Eintragen des Spielports in die compose-Datei ist **der Schritt, der den
Server nach außen öffnet**. Er steht deshalb am **Ende**: `port-ermitteln` trägt
die zurückgehaltenen Ports erst ein, wenn die Einrichtung entschieden ist, und
startet den Server neu. Es gibt genau **einen** Weg, der Ports veröffentlicht —
auch der Knopf im Panel läuft über ihn.

**17 Spiele nennen ihren Port gar nicht im Katalog**, sondern erst in der Datei,
die ihr erster Start schreibt (die Regel ist von LinuxGSM übernommen). Bei ihnen
liest `port-ermitteln` den Port aus der Datei; kollidiert er, weicht der Hostport
auf 30500–30999 aus. Bis dahin steht auf der Karte „Noch keine Beitrittsadresse".

> *The port comes last: writing the game port into the compose file is the step
> that exposes the server, so it happens at the end — `port-ermitteln` adds the
> held-back ports only once setup has settled and restarts the server, and it is
> the only path that publishes ports, the panel button included. 17 games name
> their port only in the file their first start writes; the port is read from
> there, a colliding host port moves into 30500–30999, and until then the card
> says "no join address yet".*

---

## Entfernen

Auf der Seite **Spiele** **entfernen** → Rückfrage mit der Größe und dem, was mit
den Kanälen geschieht → bestätigen:

1. **Endsicherung** (bis 30 Minuten); scheitert sie, wird **nichts** gelöscht.
2. **Leerlauf vergessen** — Weckposten und ufw-Regeln weg, ohne den Server zu
   starten.
3. `docker compose down`.
4. Datenverzeichnis, Stack-Verzeichnis, Sicherungsausschluss, Titelbild,
   Zugangsdaten, Auto-Update-Eintrag weg.
5. **Danach** DNS-Name und — wenn unberührt — Kanäle weg.

Die Archive im Borg-Repositorium bleiben; ein Neuinstallieren und Zurückspielen
holt den Stand zurück. Nur Server mit `panel.json` lassen sich hier entfernen —
die von Hand gebauten sind so vor einem Fehlklick geschützt und haben einen
eigenen Weg für `admin` ([Server-Einstellungen](Server-Einstellungen#entfernen)).

> *Removing: on the games page, remove → a confirmation with size and what
> happens to the channels → confirm. A final backup first (up to 30 minutes; if
> it fails nothing is deleted), then idle sleep is cleared without starting the
> server, compose down, data, stack, exclusion, artwork, credentials and
> auto-update entry are removed, and only afterwards the DNS name and — if
> untouched — the channels. The Borg archives remain. Only servers with a
> `panel.json` can be removed here; the hand-built ones are protected and have
> their own admin path.*

---

## Den Katalog erweitern

Für Mitentwickler: neuen Eintrag in `etc/spiele-katalog.json` (von Hand oder mit
den Generatoren `werkzeuge/katalog-ergaenzen.py`, `katalog-lgsm.py`,
`katalog-varianten.py`), dann Kategorie (`katalog-kategorien.py`), Beschreibung,
Titelbild, und **ohne Download** prüfen: `katalog-vorpruefung` (Pflichtfelder,
Ports, echte compose-Datei durch `docker compose config`, Image-Manifest).
`werkzeuge/vollstaendigkeit.sh` prüft Ports, Kategorie, Bild und die Doku.
Siehe [Werkzeuge](Werkzeuge#katalog) und [Mitwirken](Mitwirken).

> *Extending the catalogue, for contributors: add the entry by hand or with the
> generators, then category, description and artwork, and check it without any
> download using `katalog-vorpruefung`; the completeness check verifies ports,
> category, artwork and the docs.*
