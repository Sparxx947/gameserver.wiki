Ein Server, auf dem niemand ist, muss nicht laufen. Mit dem **Leerlauf** legt sich
ein leerer Server schlafen und wacht beim ersten Paket eines Mitspielers wieder
auf. Ausführlich:
[`docs/03-panel.md` → Leerlauf](https://github.com/Sparxx947/gameserver/blob/main/docs/03-panel.md#leerlauf-schlafen-legen-und-beim-beitritt-wecken).

> *A server nobody is on does not need to run. With idle sleep an empty server
> goes to sleep and wakes on a player's first packet.*

---

## Einschalten

**Einstellungen → Betrieb → leerlauf an** (ab `verwalten`). Aus per
Voreinstellung, **je Server** — eine Automatik, die alles auf einmal betrifft, ist
die, die man später nicht mehr zuordnen kann. Der Schalter schaltet die
**Automatik**, nicht den Server. **leerlauf aus** weckt einen schlafenden Server
sofort — sonst bliebe er liegen, ohne dass ihn noch etwas wecken könnte.

Warum es das gibt: Sieben Server belegen im Leerlauf 12,1 GiB, und die Summe ihrer
Speichergrenzen ist doppelt so groß wie der Arbeitsspeicher der Maschine.

> *Switching it on: settings → operation → idle sleep on (from verwalten); off
> by default and per server. The switch controls the automation, not the server;
> switching it off wakes a sleeping server at once, or nothing would be left to
> wake it. Why it exists: seven idle servers take 12.1 GiB, and their limits sum
> to twice the machine's memory.*

---

## Wann ein Server als leer gilt

| Grundlage | Frist | Warum |
|---|---|---|
| echte **Spielerzahl** (A2S) | 30 Minuten null Spieler | eine Zahl ist eine Aussage |
| nur **Netzverkehr** (Spiel ohne Spielerzahl) | 180 Minuten unter 1,5 kB/s | ein Stellvertreter, deshalb die deutlich längere Frist |

**Eine fehlende Spielerzahl gilt nie als null** — sonst legte sich ein Server
schlafen, über den man nichts weiß, mitten im Spiel. Geprüft wird alle zehn
Minuten.

> *When a server counts as empty: 30 minutes at a real player count of zero, or
> where only traffic is known, 180 minutes under 1.5 kB/s — a stand-in, hence
> the longer period. A missing player count never counts as zero. The check runs
> every ten minutes.*

---

## Schlafen und Aufwecken

**Schlafenlegen:** Der Container wird angehalten. Für jeden öffentlichen Spielport
entsteht ein **Weckposten** — eine systemd-Socket-Unit
`platzwart-wecken-<server>.socket`, die auf dem Port lauscht — und eine ufw-Regel
mit dem Kommentar `platzwart-schlaf:<server>`. **Verwaltungsports auf `127.0.0.1`
bekommen nie einen Weckposten** — sonst machte der Schlaf aus einem lokalen Port
einen öffentlichen.

**Aufwecken:** Das erste Paket startet `platzwart-wecken@<server>.service`. Der
beendet den Weckposten (per `Conflicts=` in derselben systemd-Transaktion), nimmt
die ufw-Regeln wieder weg, **wartet, bis die Ports frei sind**, startet den
Container und prüft am **Ergebnis**, ob die Ports veröffentlicht sind — fehlen sie,
wird der Container einmal neu erzeugt, sonst meldet sich der Platzwart. Das erste
Paket geht dabei verloren; Spielclients versuchen es erneut.

**Kein eigenes Programm lauscht auf einem öffentlichen Port** — das tut systemd.

> *Sleeping stops the container and creates, for every public game port, a wake
> socket unit listening on it plus a ufw rule tagged with the server; management
> ports on localhost never get one, or sleep would turn a local port into a public
> one. Waking: the first packet starts the wake service, which ends the socket via
> `Conflicts=` in the same transaction, removes the ufw rules, waits for the
> ports to free up, starts the container and checks the result — missing ports
> trigger one recreate, else Platzwart reports it. The first packet is lost;
> clients retry. No hand-written program listens on a public port — systemd does.*

---

## Warum die ufw-Regeln nötig sind — nur im Schlaf

Ein **laufender** Container bekommt seinen Verkehr über Dockers DNAT, das **vor**
ufw greift — ufw sieht ihn nie, und Spielports stehen deshalb bewusst nicht in
ufw. Ein **schlafender** Server hat systemd auf dem Wirt lauschen, und derselbe
Verkehr läuft plötzlich durch `INPUT`, wo die Voreinstellung `DROP` ist. Gemessen:
Der Weckposten lauschte, und ein Paket von außen kam nie an, während eines von der
Maschine selbst sofort weckte. Deshalb Regeln für die Dauer des Schlafs — und
weg damit beim Aufwecken, denn eine Regel, die nichts tut, aber dasteht, macht
aus `ufw status` eine Liste, der man nicht mehr glaubt.

> *Why ufw rules are needed, only while asleep: a running container's traffic
> goes through Docker's DNAT ahead of ufw, so game ports are deliberately absent
> from ufw; a sleeping server has systemd listening on the host, and the same
> traffic suddenly passes INPUT, where the default is DROP — measured: the socket
> listened and a packet from outside never arrived, while one from the machine
> woke it at once. Hence rules for the duration of the sleep, removed on waking,
> since a rule that does nothing but stays makes `ufw status` untrustworthy.*

---

## Fehlwecken und Flattern

Ein **Portscan weckt den Server** — gewollt harmlos: Tritt niemand bei, ist er beim
nächsten Durchlauf wieder leer und legt sich hin. Teuer wäre nur ein **Flattern**:
Mehr als **zwölf** Weckvorgänge an einem Tag meldet der Platzwart, mit dem Befehl
zum Abschalten. Jeder Weckvorgang geht als Mitteilung nach Discord.

> *False wake-ups and flapping: a port scan wakes the server, harmless by design —
> with nobody joining it goes back to sleep on the next run. Only flapping is
> costly: more than twelve wake-ups a day are reported with the command to switch
> the feature off. Every wake-up goes to the notices channel.*

---

## Beim Entfernen

Wird ein Server entfernt, räumt `platzwart-schlaf --vergessen` Weckposten,
ufw-Regeln (auch über ihren Kommentar gefunden) und den Listeneintrag ab — **nach**
der letzten Sicherung und **ohne** den Server zu starten. Jeder Lauf nimmt eine
Sperre (`/run/platzwart-schlaf.lock`), damit Zeitgeber, Wecken und Entfernen sich
nicht gegenseitig den Zustand überschreiben.

> *On removal, `--vergessen` clears the wake sockets, the ufw rules (also found
> by their comment) and the list entry — after the final backup and without
> starting the server. Every run takes a lock so timer, waking and removal cannot
> overwrite each other's state.*

---

## Von Hand

```bash
platzwart-schlaf --liste              # wer ist freigeschaltet, wer schläft
platzwart-schlaf --schlafen <server>  # sofort schlafen legen
platzwart-schlaf --wecken <server>    # sofort wecken
systemctl status platzwart-wecken-<server>.socket
ufw status | grep platzwart-schlaf
```

> *By hand: list, put to sleep, wake, and inspect the wake socket and the ufw
> rules.*
