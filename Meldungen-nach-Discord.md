Platzwart meldet sich selbst, wenn etwas nicht stimmt — und wenn es wieder
stimmt. Geschickt wird über zwei **Discord-Webhooks** in zwei Kanäle. Ausführlich:
[`docs/08-betrieb-und-stoerungen.md` → Was sich von selbst meldet](https://github.com/Sparxx947/gameserver/blob/main/docs/08-betrieb-und-stoerungen.md#was-sich-von-selbst-meldet).

> *Platzwart reports by itself when something is wrong — and when it is right
> again — through two Discord webhooks into two channels.*

---

## Zwei Kanäle, mit Absicht

| Kanal | Was dort landet |
|---|---|
| **Störungen** (`#platzwart-stoerung`) | Server abgestürzt · Server in der Neustartschleife · Gesundheitstest schlägt fehl · eigener Dienst fehlgeschlagen · Sicherung fehlgeschlagen · Sicherung unplausibel (zu klein, eingebrochen, seit 24 h unverändert) · Platte knapp · Arbeitsspeicher knapp · Einrichtung nicht abgeschlossen · Update fehlgeschlagen · Leerlauf-Probleme (läuft ohne Ports, ließ sich nicht wecken oder schlafen legen, wird ständig geweckt) · Kanal-Probleme (kein Zugriff, Abgleich gescheitert, Kanal nicht gelöscht) |
| **Mitteilungen** (`#platzwart-meldungen`) | Update eingespielt · Server geweckt · **Entwarnung** nach jeder Störung |

Ein Kanal, in dem täglich „Update geprüft, nichts Neues" steht, wird nach einer
Woche stummgeschaltet — und dann fällt auch die Störung nicht mehr auf. Deshalb
geht, was **Handeln verlangt**, getrennt von dem, was nur **ins Protokoll gehört**.
Die Kanalnamen sind Vorschläge; maßgeblich ist, wohin die beiden Webhooks zeigen.

> *Two channels on purpose: faults (crashes, restart loops, failing health
> checks, failed units, failed or implausible backups, low disk or memory,
> unfinished setup, failed updates, idle-sleep and channel problems) and notices
> (applied updates, wake-ups, and the all-clear after every fault). A channel
> carrying "checked, nothing new" daily gets muted within a week, and the fault
> stops being noticed with it — so what needs action goes separately from what
> merely belongs in the log. The channel names are suggestions; what counts is
> where the webhooks point.*

---

## Die drei Regeln

1. **Gemeldet werden Änderungen, nicht Zustände.** Neu dazugekommen → Störung;
   weggefallen → Entwarnung; unverändert → nichts. Ein Timer, der alle fünf
   Minuten dieselbe Störung schickt, wäre nach einem Tag 288-mal dasselbe.
2. **Die Entwarnung gehört dazu.** Ein Alarm, dessen Ende man nicht sieht, wird zum
   Dauerzustand — man weiß nie, ob das Problem noch besteht.
3. **Kein Zeitstempel im Text, und eine Ruhezeit.** Derselbe Text aus demselben
   Anlass geht innerhalb der Ruhezeit nur einmal hinaus — Vorgabe drei Stunden,
   bei Sicherungsbefunden ein Tag, bei Kanälen zwölf Stunden.

> *Three rules: changes are reported, not states — newly appeared is a fault,
> gone is an all-clear, unchanged is silence; the all-clear belongs to it, or an
> alarm becomes a permanent state; and no timestamp in the text plus a quiet
> period — the same text for the same cause goes out once within it, three hours
> by default, a day for backup findings, twelve hours for channels.*

---

## Die Wache

`platzwart-wache` sieht **alle fünf Minuten** nach und vergleicht mit dem letzten
Lauf:

| Befund | Schwelle |
|---|---|
| **Container abgestürzt** | beendet mit einem Code außer 0 (sauber) und 143 (`docker stop`); 137 ist fast immer der OOM-Killer |
| **Neustartschleife** | mindestens 3 Neustarts **und** startet gerade neu oder läuft kürzer als 10 Minuten — sonst stünde ein Container, der vor Wochen abstürzte, für immer im Kanal |
| **ungesund** | Docker meldet den eigenen Gesundheitstest als fehlgeschlagen |
| **Platte** | ab 85 % belegt |
| **Arbeitsspeicher** | ab 85 % **tatsächlich belegt** — die Summe der Grenzen steht im Text, gemessen wird aber nicht sie (sie liegt mit Absicht über dem RAM) |
| **Einrichtung nicht abgeschlossen** | ein Katalogserver ohne gesetztes Passwort — sein Port ist zu |
| **Dienst fehlgeschlagen** | jede eigene Unit (Sicherung, Einrichtung, Wache, Panel, Caddy, ttyd, Palworld-Neustart …) mit den letzten Journalzeilen |

Ein **laufender Container ist kein laufender Server**: Nur nach `exited` zu sehen
fand weder die Schleife (`Restarting`) noch den kranken Server (`Up (unhealthy)`).

> *The watchdog runs every five minutes and compares with the previous run: a
> crashed container (any exit except 0 and 143; 137 is almost always the OOM
> killer), a restart loop (at least three restarts and restarting now or up under
> ten minutes — or a container that crashed weeks ago would sit in the channel
> forever), an unhealthy container, disk at 85 %, memory at 85 % actually used
> (the sum of limits goes into the text but is not what is measured), an
> unfinished setup (port closed), and every failed unit of this project with its
> last journal lines. A running container is not a running server: looking only
> for `exited` found neither the loop nor the unhealthy server.*

---

## Einrichten und prüfen

1. Zwei Webhooks in Discord anlegen (*Kanal bearbeiten → Integrationen →
   Webhooks*).
2. Auf der Maschine als root `/etc/platzwart-melden.conf` mit `0600` anlegen:
   ```
   WEBHOOK_STOERUNG=https://discord.com/api/webhooks/<id>/<token>
   WEBHOOK_MELDUNG=https://discord.com/api/webhooks/<id>/<token>
   ```
3. Prüfen:
   ```bash
   platzwart-melden --test        # schickt in beide Kanäle, eine falsche URL scheitert erkennbar
   platzwart-wache --trocken      # zeigt die Lage, ohne zu melden
   platzwart-wache --selbsttest   # Entscheidungen mit erfundenen Zahlen
   ```

Fehlt die Datei, tut der Melder **nichts** und meldet Erfolg — aus per
Voreinstellung. Ein Melder lässt seinen Aufrufer nie scheitern: Ein Update, das
wegen einer nicht zustellbaren Nachricht unterbliebe, wäre aus einer Meldung ein
zweiter Ausfall.

> *Setting up and checking: create two webhooks, write them into
> `/etc/platzwart-melden.conf` as root with 0600, then test with `--test` (posts
> to both channels, a bad URL fails visibly), look at the situation with
> `platzwart-wache --trocken`, and run the self-test. Without the file the
> notifier does nothing and reports success — off by default — and it never
> makes its caller fail, or a message would become a second outage.*

---

## Was nie hinausgeht

**Die Webhook-URL ist das Geheimnis** — Discord prüft keine Unterschrift; wer sie
hat, kann in den Kanal schreiben. Deshalb `0600 root`. Und bevor etwas gesendet
wird, filtert `platzwart-melden` alles, was wie ein **Passwort, Token oder eine
Webhook-URL** aussieht: Meldungen entstehen oft aus Fehlerausgaben, und in
Fehlerausgaben stehen Passwörter. Discord ist ein fremder Dienst; was einmal dort
steht, steht da.

**Zum Nachprüfen nicht den Bot fragen:** Ein Bot ohne Message-Content-Intent sieht
bei fremden Nachrichten leeren Inhalt — das sieht aus wie ein Zustellfehler. Der
Melder ruft Discord mit `?wait=true` auf und bekommt die angelegte Nachricht
zurück.

> *What never goes out: the webhook URL is the secret — Discord verifies no
> signature — hence 0600 root; and before sending, everything that looks like a
> password, token or webhook URL is filtered, because messages often come from
> error output, which contains passwords, and what lands on a third-party
> service stays there. Do not verify through the bot: without the message
> content intent it sees empty content on others' messages, which looks like a
> delivery failure; the notifier uses `?wait=true` and gets the created message
> back.*
