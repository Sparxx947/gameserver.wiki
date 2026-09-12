Jedes Werkzeug mit seinem Aufruf. Die meisten laufen von selbst oder über das
Panel; von Hand braucht man sie zum Nachsehen und für Sonderfälle. Vollständig mit
allen Einzelheiten:
[`docs/09-referenz.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/09-referenz.md).

> *Every tool with its invocation. Most run by themselves or through the panel;
> by hand they are for checking and special cases. Full detail in the reference
> chapter.*

---

## Auf der Maschine (`/usr/local/bin`, als root)

### Die Brücke

| Werkzeug | Aufruf | Zweck |
|---|---|---|
| `panel-aktion` | `panel-aktion <aktion> [parameter]` | die **einzige** Brücke zwischen Panel und System, über 40 Aktionen, jede mit eigener Prüfung — das Panel ruft sie per sudo, ein Mensch braucht sie selten |

> *The bridge: `panel-aktion`, the only link between panel and system, with over
> 40 actions, each with its own check — called by the panel via sudo, rarely by a
> human.*

### Server und Katalog

| Werkzeug | Aufruf | Zweck |
|---|---|---|
| `spiel-verwalten` | `katalog` · `installieren <schlüssel>` · `deinstallieren <stack>` · `fremd-entfernen <stack>` · `groesse <stack>` · `ausschluesse` · `katalog-abgleich` | installieren, entfernen, installierte Server an einen neuen Katalog angleichen |
| `spiel-einrichtung` | ohne Parameter (Timer) · `<stack>` · `--vorab <stack>` · `--freigeben <stack>` | Passwörter setzen, Befehlsdatei vorab schreiben, Port ohne Passwort freigeben |
| `port-ermitteln` | `<stack> [--zeigen]` | Spielports eintragen — der eine Weg, der Ports veröffentlicht; `--zeigen` ändert nichts |
| `compose-feld` | `lesen <stack>` · `setzen <stack> <name>` (Wert über stdin) | Umgebungsvariablen lesen und setzen, mit Gerüstvergleich |
| `konfig-datei` | `liste <stack>` · `lesen <stack> <pfad>` · `schreiben <stack> <pfad>` (stdin) | Konfigurationsdateien der Spiele — Pfad erst auflösen, dann prüfen |
| `katalog-vorpruefung` | ohne Parameter | alle Katalogeinträge ohne Download prüfen |
| `katalogbilder-holen` | `[--alle] [--pruefen]` | Titelbilder der Katalogseite holen |

> *Servers and catalogue: the installer and remover with catalogue sync; the
> password setup with its pre-write and release modes; the one port-publishing
> tool; environment variables with a structural check; game config files with
> resolve-then-check; the download-free catalogue check; and the catalogue
> artwork fetcher.*

### Sicherung

| Werkzeug | Aufruf | Zweck |
|---|---|---|
| `spiele-sicherung` | ohne · `--alle` · `--nur <name>` · `--selbsttest` | Borg-Archive je Spiel, drei Prüfungen, Meldungen |
| `sicherung-probe` | `<stack> [--archiv NAME]` · `--selbsttest` | probeweise zurückspielen, ohne den Server anzufassen |

> *Backup: the backup tool (running servers, all, one, self-test) and the test
> restore that never touches the server.*

### Automatik

| Werkzeug | Aufruf | Zweck |
|---|---|---|
| `spiele-autoupdate` | `[--trocken] [--jetzt]` | nächtliche Updates freigeschalteter Server |
| `spiele-wiederanlauf` | ohne (beim Hochfahren) | vor dem Neustart laufende Server wieder starten |
| `platzwart-schlaf` | `--pruefen` · `--wecken <s>` · `--schlafen <s>` · `--vergessen <s>` · `--liste` · `--selbsttest` | Leerlauf: schlafen legen und wecken |
| `spieler-zaehlen` | `[--einmal] [--zeigen] [--selbsttest]` | Spielerzahlen per A2S |
| `platzwart-verlauf` | `[--zeigen] [--selbsttest]` | Wochenpuffer für Speicher, CPU, Spieler |
| `platzwart-status` | `[--zeigen] [--ziel VERZ]` | öffentliche Statusseite schreiben |
| `platzwart-metriken` | `[--zeigen] [--selbsttest]` | Zahlen für Prometheus schreiben (nur mit dem Modul Statistik) |
| `modul-verwalten` | `katalog \| status \| installieren \| entfernen \| schalter \| einstellung \| anwenden` | Zusatzmodule — eigener Weg neben dem Spielweg |
| `platzwart-wache` | `[--trocken] [--selbsttest]` | Lage prüfen, Änderungen melden |
| `platzwart-melden` | `stoerung\|meldung "Titel" ["Text"]` · `--test` · `--streng` | Meldung nach Discord |

> *Automation: nightly updates, the post-reboot restart, idle sleep, player
> counts, the history buffer, the status page, the watchdog and the Discord
> notifier.*

### Mods, Kanäle, DNS

| Werkzeug | Aufruf | Zweck |
|---|---|---|
| `workshop` | `kann\|liste <stack>` · `pruefen <stack> <eingabe>` · `suche <stack> <text> [seite]` · `hinzu\|weg <stack> <id>` · `--selbsttest` | Steam-Workshop-Liste pflegen, jede ID bei Steam geprüft |
| `mod-verwalten` | `liste\|ziel <stack>` · `annehmen <stack> <name>` (stdin) · `entfernen <stack> <name>` · `--selbsttest` | Mod-Upload mit Zip-Slip-Schutz |
| `kanal-verwalten` | `abgleich` · `vorschau <stack>` · `pruefen` · `pruefen-discord` (Zugang über stdin) · `--selbsttest` | TeamSpeak- und Discord-Kanäle |
| `dns-pflegen` | `setzen\|entfernen <name>` · `liste` · `pruefen` · `ziel-zeigen` · `ziel-setzen` · `grundgeruest` · `anbieter` | DNS-Namen beim Anbieter |

> *Mods, channels, DNS: the Workshop list tool, the mod upload tool, the channel
> tool and the DNS tool with its sub-commands.*

---

## Auf dem Arbeitsrechner (`werkzeuge/`)

### Prüfen und ausrollen

| Werkzeug | Zweck |
|---|---|
| `abgleich.sh <ziel>` | Repositorium gegen Maschine, jede Datei byte-genau — ändert nichts |
| `ausrollen.sh <ziel> <datei> …` | Dateien mit eingesetzten Platzhaltern ausrollen, Dienste prüfen lassen, Katalog-Abgleich |
| `rueckbau.sh <ziel> [--wirklich]` | alles zurückbauen, ohne Borg-Repositorium und Passphrase |
| `aufraeumen.sh <ziel> [--wirklich]` | alte `.vor-`Kopien wegräumen |
| `vollstaendigkeit.sh` | vor jedem Commit: fehlt etwas, steckt ein Geheimnis drin, stimmt die Doku? |
| `katalog-ports.py` | Portregeln des Katalogs |
| `doku-englisch.py` | hat jeder Doku-Abschnitt seinen englischen Absatz? |
| `dns-abnahme.sh` | Abnahme eines DNS-Anbieters gegen eine echte Zone, als ein Befehl |
| `ziel.sh` | gemeinsamer Teil: root-Login oder passwortloses sudo |
| `git-hooks/pre-commit` | ruft `vollstaendigkeit.sh` vor jedem Commit |

> *Checking and rolling out, on the workstation: compare, roll out, tear down,
> clean up, the completeness check, the catalogue port rules, the bilingual-docs
> check, the DNS provider acceptance run, the shared root-access helper and the
> pre-commit hook.*

## Katalog

| Werkzeug | Zweck |
|---|---|
| `katalog-ergaenzen.py` | Einträge aus den ich777-Vorlagen erzeugen |
| `katalog-lgsm.py` | Einträge aus LinuxGSM erzeugen |
| `katalog-varianten.py` | Varianten eines Images (Minecraft) |
| `katalog-kategorien.py` | Kategorien von Hand zuordnen; `--pruefen` im Gate |
| `katalog-beschreibungen.py` | Kurzbeschreibungen, selbst formuliert |
| `steam-appid.py` | Spiel-App-IDs für die Titelbilder, nur exakte Treffer |
| `titelbild.py`, `eigene-bilder.py` | eigene Titelbilder für Spiele ohne Steam-Eintrag |
| `logo.py` | das Platzwart-Zeichen in allen Größen aus einer Beschreibung |
| `katalog-doku.py` | Zahlen und Spieleliste der Doku aus dem Katalog |

Alle Generatoren fassen vorhandene Einträge nie an und berichten ohne
`--schreiben` nur.

> *Catalogue tools: the three generators (ich777, LinuxGSM, variants), the
> category mapping with its gate mode, self-written descriptions, game app ids
> with exact matches only, self-drawn artwork, the logo generator and the doc
> generator. The generators never touch existing entries and only report without
> `--schreiben`.*
