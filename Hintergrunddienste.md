Alles, was **von selbst** läuft. Kein Seitenaufruf wartet auf einen fremden Dienst
oder einen Spielserver — die Übersicht liest nur, was diese Dienste geschrieben
haben. Ausführlich:
[`docs/09-referenz.md` → systemd](https://github.com/Sparxx947/gameserver/blob/main/docs/09-referenz.md#systemd).

> *Everything that runs by itself. No page request waits for an outside service
> or a game server — the overview only reads what these services wrote.*

---

## Die Zeitgeber

| Dienst | Takt | Aufgabe | Mehr |
|---|---|---|---|
| `spiele-sicherung` | alle 15 min | Archiv je laufendem Server, drei Prüfungen | [Sicherung](Sicherung-und-Wiederherstellung) |
| `spiele-sicherung-voll` | täglich 04:00 | alle Spiele, compose-Dateien, `/etc`, Panel-Daten | [Sicherung](Sicherung-und-Wiederherstellung#was-gesichert-wird) |
| `spiel-einrichtung` | alle 2 min | Passwörter frischer Server setzen, danach Ports öffnen | [Spielekatalog](Spielekatalog#die-passwort-einrichtung) |
| `spieler-zaehlen` | jede Minute | Spielerzahlen per A2S | [Spielerzahlen](Spielerzahlen-Verlauf-Statusseite#spielerzahlen) |
| `platzwart-status` | jede Minute | öffentliche Statusseite schreiben | [Statusseite](Spielerzahlen-Verlauf-Statusseite#die-statusseite) |
| `platzwart-verlauf` | alle 5 min | Speicher, CPU, Spieler in den Wochenpuffer | [Verlauf](Spielerzahlen-Verlauf-Statusseite#der-verlauf) |
| `platzwart-wache` | alle 5 min | Lage prüfen, Änderungen nach Discord melden | [Meldungen](Meldungen-nach-Discord#die-wache) |
| `kanal-abgleich` | alle 5 min + nach Installation/Entfernung | TeamSpeak- und Discord-Kanäle angleichen | [Kanäle](Kanaele-TeamSpeak-Discord) |
| `platzwart-schlaf` | alle 10 min | leere Server schlafen legen | [Leerlauf](Leerlauf-und-Aufwecken) |
| `spiele-autoupdate` | täglich 05:15 (±30 min) | freigeschaltete Server aktualisieren | [Automatische Updates](Automatische-Updates) |
| `palworld-neustart` | 05:30 und 17:30 | Palworld gegen sein Speicherleck neu starten | [Störungen](Stoerungen-und-Loesungen#palworld-wird-zweimal-täglich-neu-gestartet) |
| `dns-ziel` | alle 5 min | nur bei `SERVER_IPV4=dynamic`: öffentliche IPv4 in den A-Eintrag | [Netz, DNS](Netz-DNS-Firewall#wechselnde-adresse) |

> *The timers: backups every 15 minutes and a daily full run; password setup
> every 2 minutes; player counts and the status page every minute; history,
> watchdog and channel sync every 5 minutes; idle sleep every 10 minutes;
> auto-update nightly at 05:15; the Palworld restart at 05:30 and 17:30; and the
> dynamic DNS record every 5 minutes when enabled.*

---

## Ereignisgesteuert

| Dienst | Auslöser | Aufgabe |
|---|---|---|
| `spiele-wiederanlauf` | Hochfahren, nur wenn die Liste existiert | die vor einem Neustart laufenden Server wieder starten |
| `platzwart-wecken@<server>` | erstes Paket an einen schlafenden Server | Weckposten beenden, Server starten |
| `kanal-abgleich` | nach jeder Installation und Entfernung | Kanäle anlegen bzw. prüfen |
| `panel` | dauerhaft | die Weboberfläche auf `127.0.0.1:8099` |
| `ttyd` | dauerhaft | das Webterminal auf `127.0.0.1:7681` |

> *Event-driven: the post-reboot restart (only when its list exists), the wake
> unit on a sleeping server's first packet, the channel sync after installs and
> removals, and the two permanent services — the panel and the terminal, both on
> localhost.*

---

## Nach einem Neustart

Die Zeitgeber beginnen gestaffelt: Spielerzählung nach 90 s, Statusseite und DNS
nach 2 min, Einrichtung und Wache nach 3 min, Verlauf und Kanäle nach 4 min,
Leerlauf nach 10 min. `spiele-wiederanlauf` startet die Server, die ein Neustart
über das Panel angehalten hat.

**Was verpasst wurde, wird nachgeholt — oder bewusst nicht:**

| `Persistent=true` (holt nach) | `Persistent=false` (holt nicht nach) |
|---|---|
| Sicherung, Vollsicherung, Einrichtung | Auto-Update und Palworld-Neustart — liefen sonst womöglich mitten in einer Spielsitzung |
| | Verlauf — ein nachgeholter Wert trüge eine falsche Zeit und schüttete genau die Lücke zu, die man sehen soll |
| | Wache, Spieler, Statusseite, Leerlauf — sie beschreiben „jetzt" |

> *After a reboot the timers start staggered (players at 90 s, status and DNS at
> 2 minutes, setup and watchdog at 3, history and channels at 4, idle sleep at
> 10), and the post-reboot service restarts the servers a panel reboot stopped.
> Backups and setup catch up missed runs; auto-update and the Palworld restart
> deliberately do not (they could fire mid-session), nor does the history (a
> caught-up sample would carry a wrong time and fill the very gap one should
> see), nor do the watchdog, player count, status page and idle sleep, which
> describe "now".*

---

## Selbsttests

Fast jedes Werkzeug prüft seine eigenen Entscheidungen mit erfundenen Daten — je
Fall einen, der still bleiben muss, und einen, der anschlagen **muss**:

```bash
spiele-sicherung --selbsttest     platzwart-wache --selbsttest
platzwart-schlaf --selbsttest     platzwart-verlauf --selbsttest
spieler-zaehlen --selbsttest      sicherung-probe --selbsttest
mod-verwalten --selbsttest        workshop --selbsttest
kanal-verwalten --selbsttest      platzwart-melden --test
```

`spiele-sicherung` prüft zusätzlich **bei jedem Lauf**, dass seine Hilfsfunktionen
an der Stelle definiert sind, an der die Schleife sie ruft — sonst meldete ein
Lauf Erfolg und täte nichts (zweimal an einem Tag passiert).

> *Self-tests: nearly every tool checks its own decisions on made-up data — one
> case that must stay silent and one that must fire. The backup tool also checks
> on every run that its helpers are defined where the loop calls them, or a run
> would report success and do nothing (it happened twice in one day).*
