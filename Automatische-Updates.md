Spielserver-Images bekommen laufend neue Fassungen. Platzwart holt sie auf
Knopfdruck oder nachts von selbst — **aber nie ohne Sicherung davor und nie,
während jemand spielt**. Ausführlich:
[`docs/03-panel.md` → Automatisch aktualisieren](https://github.com/Sparxx947/gameserver/blob/main/docs/03-panel.md#automatisch-aktualisieren).

> *Game server images get new versions constantly. Platzwart fetches them on
> demand or at night — but never without a backup first and never while someone
> is playing.*

---

## Von Hand aktualisieren

**Einstellungen → Betrieb → jetzt aktualisieren** (ab `verwalten`):

1. **Sicherung als Bedingung, nicht als Schritt.** Erst läuft eine Sicherung
   dieses Servers. Scheitert sie — oder ist die Sicherung ganz abgeschaltet —,
   **unterbleibt das Update**. Ein Update kann einen Spielstand unbrauchbar machen;
   genau dann muss „dann spiele ich eben zurück" funktionieren. Erzwungen wird das
   im Werkzeug, nicht in der Oberfläche.
2. `docker compose pull` holt die neue Fassung.
3. **Zwei verschiedene Antworten:** „schon aktuell" oder „aktualisiert" —
   verglichen wird die **Image-ID** (die JSON-Ausgabe trägt einen Zeitstempel, der
   sich bei jedem `pull` ändert; ein Knopf, der immer „aktualisiert" sagt, wird
   nicht mehr gelesen) — und zwar die des Images **hinter dem Tag**, nicht die der
   laufenden Container: Die ändert ein `pull` nie, bis September 2026 hieß die
   Antwort deshalb immer „schon aktuell". Läuft ein Container auf einem älteren
   Image als sein Tag, gilt der Server ebenfalls als veraltet.
4. Lief der Server, startet er mit der neuen Fassung neu. **Ein gestoppter Server
   bleibt gestoppt** — die Fassung greift beim nächsten Start (ihn kurz zu starten
   und wieder anzuhalten endete einmal mit einem harten Abbruch).

> *Updating by hand: settings → operation → update now (from verwalten). A backup
> of this server first — a precondition, not a step: if it fails, or backups are
> off entirely, the update does not happen, enforced in the tool. Then compose
> pull; two distinct answers, "already current" or "updated", decided by the id
> of the image behind the tag (the JSON output carries a timestamp that changes on
> every pull, and the containers' image never changes on a pull — until September
> 2026 the answer was therefore always "already current"); a container running an
> older image than its tag also counts as outdated. A running
> server restarts on the new version; a stopped one stays stopped and picks the
> version up at its next start.*

---

## Nachts automatisch

**Einstellungen → Betrieb → autoupdate an** — aus per Voreinstellung, **je
Server**, kein globaler Schalter. Jede Nacht um **05:15** (±30 min) geht
`spiele-autoupdate` die freigeschalteten Server durch und prüft **vier
Bedingungen einzeln**:

| Bedingung | Prüfung |
|---|---|
| **freigeschaltet** | der Server steht in `/var/lib/spiele-autoupdate.liste` |
| **sicherbar** | die Sicherung davor muss gelingen (wie oben) |
| **ruhig** | unter 4 kB/s Netzverkehr, gemessen über 20 s — ein Update mitten im Spielabend ist schlimmer als eines eine Nacht später; ein **fallender** Zähler heißt Neustart, nicht Ruhe, und der Server wird übersprungen |
| **wirklich neu** | das Werkzeug meldet selbst, ob etwas geholt wurde |

Ein **gestoppter** Server wird ohne Verkehrsprüfung aktualisiert — niemand ist
drauf, kein Spielstand bewegt sich. Ein eingespieltes Update geht als Mitteilung
nach Discord, ein gescheitertes als Störung. Der Zeitgeber holt einen verpassten
Lauf **nicht** nach: Nach dem Hochfahren mitten am Tag liefe er womöglich in eine
Sitzung.

**Wird ein Server entfernt, fällt er aus der Liste.** Sonst würde ein späterer
Server gleichen Namens sich ab der ersten Nacht selbst aktualisieren, ohne dass
jemand den Schalter angefasst hätte.

> *Nightly: settings → operation → auto-update on, off by default, per server, no
> global switch. Every night at 05:15 (±30 min) the tool checks four conditions
> per enabled server — listed, backup possible, quiet (under 4 kB/s over 20 s; a
> falling counter means a restart and skips the server) and actually new. A
> stopped server is updated without the traffic check. Applied updates go to the
> notices channel, failures to the faults channel. Missed runs are deliberately
> not caught up. A removed server drops out of the list, or a later server of the
> same name would update itself from its first night.*

---

## Das Fehlerbild, gegen das gebaut wurde

Ein Update, das **still einen Spielstand bricht** und erst Tage später auffällt —
dann ist die Sicherung von davor längst durch die Rotation gefallen. Deshalb die
Sicherung als Bedingung, das Warten auf Ruhe und die Meldung nach Discord.

Von Hand, auf der Maschine:

```bash
spiele-autoupdate --trocken   # zeigt nur, was geschähe
spiele-autoupdate --jetzt     # ohne die 20 s Messpause
journalctl -t autoupdate -n 20
```

> *The failure mode designed against: an update that silently breaks a save and
> surfaces days later, when the backup from before has rotated out — hence the
> backup as a precondition, the wait for quiet, and the notification. By hand:
> a dry run, an immediate run without the measurement pause, and the journal.*
