Die Startseite des Panels (`/`) — für jede Rolle. Sie beantwortet in einem Blick:
*Was läuft, wie voll ist die Maschine, stimmt irgendwo etwas nicht, und ist
gerade jemand drauf?* Ausführlich:
[`docs/03-panel.md` → Übersicht](https://github.com/Sparxx947/gameserver/blob/main/docs/03-panel.md#übersicht-).

> *The panel's start page, for every role. It answers at a glance: what runs,
> how full is the machine, is anything wrong anywhere, and is somebody on right
> now?*

---

## Kopfleiste

Oben das Platzwart-Zeichen und die Navigation — sie zeigt nur, was deine Rolle
darf: **Übersicht** und **Mein Konto** für alle; **Spiele** und **Zugangsdaten**
ab `verwalten`; **Benutzer**, **Protokoll**, **Integrationen**, **Terminal** und
**Neustart** für `admin`. Rechts dein Name, deine Rolle und `abmelden`.

> *Header: the Platzwart mark and the navigation, showing only what your role
> may use — overview and account for everyone, games and credentials from
> verwalten, users, audit log, integrations, terminal and reboot for admin — and
> on the right your name, role and "abmelden".*

---

## Die Maschine

Vier Kennzahlen mit Balken:

| Kennzahl | Bedeutung |
|---|---|
| Arbeitsspeicher | belegt von gesamt, in GB |
| CPU-Last | Last im Verhältnis zu den Kernen |
| Platte | belegt von gesamt |
| Auslagerung | benutzter Swap |

Alle Werte kommen aus **einem** Aufruf: `panel-aktion status` holt Maschinenwerte
und ein einziges `docker stats` für alle Container zusammen — einzeln abgefragt
dauerte das 13 Sekunden, gesammelt zwei.

> *The machine: four metrics with bars — memory used of total, CPU load relative
> to the cores, disk used of total, and swap used. All come from one call that
> gathers machine values and a single `docker stats` for all containers — per
> container it took 13 seconds, batched two.*

---

## Sammelsteuerung

Für `verwalten` und `admin` zwei Knöpfe über den Karten:

* **alle laufenden anhalten** — merkt sich in einer Liste, **welche** liefen, und
  hält sie an;
* **zuletzt laufende starten** — startet genau diese wieder und löscht die Liste.
  Gibt es keine Liste, sagt der Knopf das, statt zu raten.

Dieselbe Liste benutzt der Neustart der Maschine — es gibt keinen zweiten
Zustand, der auseinanderlaufen kann.

> *Bulk controls, for verwalten and admin: "stop all running" records which
> servers ran and stops them; "start the last running" starts exactly those and
> clears the list, saying so if there is none. The machine reboot uses the same
> list, so there is no second state to drift apart.*

---

## Die Karten

Je Server eine Karte:

* **Titelbild** (Steam-Kopfgrafik oder selbst gezeichnet; ohne Bild zwei
  Buchstaben), **Name** und Zustand **läuft** / **gestoppt**;
* **Beitrittsadresse** mit Hinweis, wie man beitritt;
* bei einem laufenden Server **Speicher** (belegt gegen die Grenze) und **CPU**
  als Balken, darunter die **Spielerzahl** (`0/10 Spieler`) — oder, wo der Server
  keine Auskunft gibt, der **Netzverkehr** (`ruhig`, `Verkehr 45 kB/s`) — und
  eine kleine Linie: der **Speicherverlauf der letzten 24 Stunden**, mit Lücken,
  wo nicht gemessen wurde;
* bei einem gestoppten Server ein Platzhalter „nicht aktiv" in derselben Höhe.

> *The cards, one per server: artwork (Steam header, self-drawn, or two
> letters), name and state; the join address with a hint; for a running server
> memory against its limit and CPU as bars, then the player count — or, where the
> server gives no answer, network traffic — and a small line with the last 24
> hours of memory, gaps included; for a stopped server a "not active"
> placeholder of the same height.*

### Warnungen auf der Karte

| Warnung | Bedeutung | Was tun |
|---|---|---|
| **Noch keine Beitrittsadresse** | Das Spiel nennt seinen Port erst in der Datei, die sein erster Start schreibt | warten — die Einrichtung trägt ihn selbst nach und startet neu |
| **Einrichtung läuft: …** | Passwort noch nicht gesetzt; der Port ist **zu** | warten; der Text sagt den Stand |
| **Server startet nicht: …** | der Container läuft nicht oder startet immer wieder neu | [Serverprotokoll](Server-Einstellungen#protokoll-des-servers) lesen |
| **Ohne Beitrittspasswort!** | nach sechs Stunden kein Passwortfeld gefunden; der Port bleibt zu | Passwort von Hand in den [Konfigdateien](Server-Einstellungen#konfigdateien) setzen |
| **Spielerzahl nicht gesetzt** | das Passwort steht, die Spielerzahl nicht | Konfigdatei prüfen |
| *Port … wurde am … übernommen* | Hinweis, aus welcher Datei der Port ermittelt wurde | nichts |

Ohne diese Warnungen liefe ein Server im schlimmsten Fall ohne Passwort, und
niemand merkte es — oder man suchte einen offenen Port, den es gar nicht gibt.

> *Warnings on the card: no join address yet (the port comes from the first
> start's config — wait, setup adds it and restarts); setup running (no password
> yet, port closed — wait); server does not start (read the server log); without
> a join password (none found after six hours, port stays closed — set it by hand
> in the config files); player limit not set; and a note where a discovered port
> came from. Without them a server could run without a password unnoticed, or
> one would hunt an open port that does not exist.*

## Die drei Knöpfe

Jede Karte trägt genau drei Knöpfe: **anhalten**, **neu starten** und
**Einstellungen** — bei einem gestoppten Server **starten** und
**Einstellungen**. `Einstellungen` erscheint nur, wenn die Seite für deine Rolle
etwas zeigt. Alles andere steht auf der [Einstellungsseite](Server-Einstellungen);
früher trug eine Karte bis zu elf Knöpfe, und die zwei, die man täglich braucht,
gingen darin unter.

* **anhalten** = `docker compose stop` — der Server schreibt seinen Stand und
  endet.
* **neu starten** = anhalten und `docker compose up -d` — so wird auch eine
  geänderte Konfiguration übernommen.
* **starten** = `docker compose up -d`.

> *The three buttons: stop, restart and settings — start and settings for a
> stopped server; settings appears only if that page shows your role anything.
> Everything else lives on the settings page; a card once carried up to eleven
> buttons, and the two used daily got lost among them. Stop is `docker compose
> stop`, restart is stop plus `up -d` (so a changed config is picked up), start
> is `up -d`.*

---

## Unten auf der Seite

Ein Satz zur Sicherung: *Sicherungen laufen alle 15 Minuten für jeden laufenden
Server* mit der Aufbewahrung — oder, wenn die Sicherung abgeschaltet ist
(`BORG_REPO=aus`), ein **deutlicher Warnkasten**: Dann liegt jeder Spielstand nur
auf dieser einen Platte. Der gefährliche Zustand ist nicht „abgeschaltet",
sondern „abgeschaltet, und keiner weiß es".

Die Übersicht ist so **breit wie die Katalogseite**; die Karten behalten ihre
Größe und stehen auf breiten Bildschirmen zu mehreren nebeneinander.

> *At the bottom a line on backups — every 15 minutes for every running server,
> with the retention — or, with backups switched off, a clear warning box: every
> save then lives on this one disk only; the dangerous state is not "off" but
> "off and nobody knows". The overview is as wide as the catalogue page; cards
> keep their size and sit several abreast on wide screens.*
