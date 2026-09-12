Platzwart kann **Module** nachinstallieren — optionale Dienste, die keine Spiele
sind. Das erste ist die **Statistik**: Prometheus sammelt, Grafana zeigt, und
alles läuft hinter der Anmeldung des Panels. Vollständig mit allen Gründen:
[`docs/12-module-und-statistik.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/12-module-und-statistik.md).

> *Platzwart can install **modules** — optional services that are not games. The
> first is **statistics**: Prometheus collects, Grafana displays, and everything
> sits behind the panel's login. Full detail with all the reasons is in
> `docs/12-module-und-statistik.md`.*

---

## In einem Satz

Im Panel unter **Module** (nur `admin`) auf *installieren* klicken; danach steht
in der Kopfleiste **Statistik**, und wer `verwalten` oder `admin` ist, sieht
Kurven über Wochen statt einer Momentaufnahme.

> *Click install under Modules (admin only); afterwards the header carries a
> Statistics entry, and anyone with the verwalten or admin role sees weeks of
> curves instead of a snapshot.*

---

## Was man sieht

| Dashboard | Tafeln |
|---|---|
| **Maschine** | Last, Prozessorauslastung, Arbeitsspeicher, Platte **mit Hochrechnung auf 14 Tage**, Netz- und Plattendurchsatz, Wartezeit auf Ein-/Ausgabe, Laufzeit |
| **Spielserver** | Spieler je Server (gestapelt), Speicher, Prozessorzeit, **Platte je Server**, Größe und **Alter** der Sicherungen, Netz, schlafende Server |

Die Fragen, die das beantwortet: Welches Spiel frisst den Platz? Wann ist die
Platte voll? Wann wird gespielt? Sichert jeder Server noch? Lief der Speicher
schon vor dem Update so hoch?

> *The machine dashboard shows load, CPU, memory, disk with a 14-day projection,
> throughput and iowait; the server dashboard shows players stacked, memory, CPU,
> disk per server, backup size and age, network and sleeping servers — answering
> which game eats the disk, when it runs out, when people play, whether every
> server still backs up, and whether memory was already high before the update.*

---

## Alles ist ein Schalter

| Schalter | Vorgabe | Was er bringt | Preis |
|---|---|---|---|
| Platzwart-Zahlen | **an** | Server, Spieler, Sicherungen, Platte je Spiel | nichts Neues |
| Caddy-Zugriffe | aus | Anfragen, Antwortzeiten, Zertifikate | nichts |
| Tailscale | aus | Verbindungen, Durchsatz | nichts |
| cAdvisor | aus | I/O je Container, OOM-Ereignisse | **Docker-Socket im Container** — eigene Rückfrage |
| Erreichbarkeitsprobe | aus | prüft Ports regelmäßig | misst **von dieser Maschine aus** — über den Weg von außen sagt das nichts |
| Alarme nach Discord | aus | „Platte in 14 Tagen voll", „Speicher knapp", „Sicherung zu alt" | kann doppelt melden, was die Wache meldet |

Einstellbar sind außerdem **Aufbewahrung** (30/90/365 Tage), die **Plattengrenze**
(1–10 GB, sie greift zuerst) und der **Messabstand** des Sammlers (30s/1min/5min).

> *Everything is a switch: the Platzwart numbers (on), Caddy metrics, Tailscale,
> cAdvisor (needs the Docker socket, own confirmation), the reachability probe
> (measures from this machine, so it says nothing about the way in from outside)
> and Discord alerts. Retention (30/90/365 days), a disk cap (1–10 GB, which wins)
> and the collector's interval are settings.*

---

## Zugang: keine zweite Anmeldung

Caddy fragt vor jedem Aufruf beim Panel nach, ob die Sitzung gilt, und reicht
Benutzernamen und Rolle an Grafana weiter. Grafanas eigenes Anmeldeformular ist
**aus** — es wäre ein zweiter Weg hinein. `admin` wird in Grafana zu `Admin`,
`verwalten` zu `Viewer` (sehen ja, ändern nein).

Kein Port zeigt nach außen: Grafana lauscht auf `127.0.0.1`, Prometheus und die
Exporter nur im Docker-Netz.

> *Access without a second login: Caddy asks the panel before every request and
> passes user and role to Grafana, whose own login form is off — it would be a
> second way in. admin becomes Grafana Admin, verwalten becomes Viewer. No port
> faces outward.*

---

## Was es kostet

Rund 0,5 GB Arbeitsspeicher und 1–2 GB Platte bei der Vorgabe. Die
Messwertdatenbank wird **nicht** gesichert (sie wäre das größte Archiv und am
wenigsten wert), Grafanas Einstellungen schon. Entfernen ist ein Knopf; die
gesammelten Messwerte bleiben liegen, wenn man sie nicht ausdrücklich
mitlöscht, Spielstände und Sicherungen bleiben unberührt.

> *Costs: about 0.5 GB of memory and 1–2 GB of disk at the default. The
> time-series database is not backed up (it would be the largest archive and the
> least valuable), Grafana's settings are. Removal is one button; collected
> metrics stay unless explicitly deleted, and saves and backups are untouched.*

---

## Warum kein cAdvisor ab Werk

Das übliche Rezept für Container-Zahlen ist cAdvisor — und cAdvisor will den
**Docker-Socket**. Wer den hat, kann einen Container mit dem ganzen
Dateisystem starten und ist damit faktisch root; die Oberfläche bekommt ihn
deshalb nie ([Sicherheit](Sicherheit)). Stattdessen misst ein Sammler **auf der
Maschine** und legt Textdateien ab, die node_exporter mitliest. Er liefert
außerdem, was cAdvisor gar nicht weiß: Spielerzahlen, Sicherungsgrößen, Platte je
Spiel. Wer die Tiefenwerte trotzdem braucht, legt den Schalter um — nach einer
Rückfrage, die den Preis nennt.

> *Why no cAdvisor by default: it wants the Docker socket, and whoever holds it is
> effectively root — the panel never gets it. A collector on the machine writes
> text files node_exporter reads, and it also knows what cAdvisor cannot: players,
> backup sizes, disk per game. The switch is there for anyone who needs the deeper
> numbers, behind a question naming the price.*

---

## Geprüft und ungeprüft

Geprüft mit echten Images: erzeugte Prometheus-Konfiguration gültig, Werte des
Sammlers kommen an, Grafana nimmt Datenquelle, Dashboards und Alarmregeln,
Kontaktpunkt entsteht und verschwindet mit dem Schalter, Anmeldung über die
Kopfzeile legt den Benutzer an, ohne Kopfzeile antwortet Grafana 401, ein Viewer
darf sehen und nicht ändern, die erzeugte Caddy-Route hält der Prüfung stand.

**Ungeprüft:** der Lauf auf der Maschine selbst — Installation über das Panel und
das Verhalten unter Last.

> *Verified with the real images: valid Prometheus config, collector values
> arriving, Grafana accepting datasource, dashboards and alert rules, the contact
> point appearing and disappearing with the switch, header login creating the
> user, 401 without the header, a viewer able to look but not change, and the
> generated Caddy route passing validation. Not verified: the run on the machine
> itself — installation through the panel and behaviour under load.*
