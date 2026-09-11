Drei Funktionen, die zeigen, **was auf den Servern los ist**: die öffentliche
Statusseite, die Spielerzahlen und der Speicherverlauf. Alle drei entstehen in
Hintergrunddiensten; das Panel liest nur. Ausführlich:
[`docs/03-panel.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/03-panel.md#die-öffentliche-statusseite-status).

> *Three functions showing what is going on on the servers: the public status
> page, player counts and the memory history. All three are produced by
> background services; the panel only reads.*

---

## Die Statusseite

`https://<panel>/status` — **ohne Anmeldung**. Sie zeigt je Server den Zustand
(läuft / gestoppt), die Beitrittsadresse mit Hinweis und, wo frisch gemessen, die
Spielerzahl. Gedacht für Mitspieler: Wer wissen will, ob ein Server läuft, soll
dafür kein Konto in einer Verwaltungsoberfläche brauchen.

**Eine Datei, keine Seite des Panels.** `platzwart-status` schreibt jede Minute
eine fertige HTML-Datei (daneben geschrieben, dann umbenannt — eine halb
geschriebene Datei wäre eine halbe Seite), und Caddy liefert sie **unmittelbar**
aus: kein Weg ins Panel, keine Sitzung. Die Seite kann nichts verraten, was sie
nicht selbst geladen hat.

| Bewusst **nicht** darauf | Warum |
|---|---|
| Server mit offener Einrichtung | genau in diesem Zustand könnte ein Port ohne Passwort offen sein — ihn anzukündigen wäre derselbe Fehler mit einem Megafon |
| Server ohne Adresse | für Mitspieler wertlos |
| Pfade, Fassungen, Protokolle, Benutzernamen, andere Ports | Verwaltungsdaten |

Die Kopfzeilen sind **strenger** als beim Panel: kein JavaScript, kein einziges
Bild (das Zeichen ist eingebettetes SVG, das Tab-Symbol eine `data:`-URI), 60
Sekunden Zwischenspeicher. Die Beitrittsadressen der von Hand gebauten Server
stehen in `/etc/spiele-adressen.json`, die Panel und Statusseite gemeinsam lesen.

> *The status page, without login, shows per server the state, the join address
> with a hint and, where freshly measured, the player count — so players need no
> account on a management surface. It is a file, not a panel page: rebuilt every
> minute (written beside and renamed) and served directly by Caddy, with no path
> into the panel and no session, so it cannot reveal what it never loaded. Left
> out on purpose: servers with unfinished setup (a port might be open without a
> password), servers without an address, and all management data. Its headers
> are stricter than the panel's — no JavaScript, no image, a 60-second cache —
> and the hand-built servers' join addresses come from a file both programs
> read.*

---

## Spielerzahlen

`spieler-zaehlen` fragt **jede Minute** alle laufenden Server per **A2S**, der
Steam-Abfrage, die viele Spielserver beantworten. Die Karte zeigt dann `2/10
Spieler`. Antwortet ein Server nicht, zeigt die Karte stattdessen den
**Netzverkehr** (`ruhig`, `Verkehr 45 kB/s`) — der beantwortet die Frage, um die es
eigentlich geht: *Kann ich neu starten, oder ist gerade jemand drauf?*

| Eigenschaft | Umsetzung |
|---|---|
| Abfrageport | **gefunden, nicht eingestellt** — die veröffentlichten UDP-Ports werden durchprobiert, der antwortende gemerkt (Valheim veröffentlicht drei, einer antwortet) |
| Challenge | seit 2020 bekommt die erste Anfrage einen Challenge (`0x41`); erst die Wiederholung liefert Daten — ohne das wirkt ein antwortender Server stumm |
| stumme Server | 30 Minuten nicht erneut gefragt — ein Spiel kann seine Abfrage nach einem Update einschalten |
| keine Antwort | **keine Null** — der Server fehlt in der Datei; eine Null wäre eine Aussage |
| alte Zahlen | über drei Minuten alt: nicht angezeigt |
| parallel | alle Server gleichzeitig, der Lauf dauert so lange wie die langsamste Antwort |

Der **Netzverkehr** kommt aus demselben `docker stats`, das die Übersicht ohnehin
abruft; er bleibt leer beim ersten Abruf, wenn der Zähler fällt (Neustart) und
wenn der letzte Abruf über 15 Minuten her ist.

> *Player counts: every minute each running server is asked via A2S, the Steam
> query many game servers answer; the card shows "2/10 Spieler", or where there
> is no answer the network traffic, which answers the real question — can I
> restart or is somebody on? The query port is discovered by probing the
> published UDP ports; the A2S challenge step is handled; silent servers are
> retried after 30 minutes; no answer means no entry rather than zero; counts
> older than three minutes are not shown; all servers are queried in parallel.
> Traffic comes from the same `docker stats` the overview fetches and stays blank
> on the first poll, on a falling counter, and after 15 minutes without a poll.*

---

## Der Verlauf

Auf der Karte eines laufenden Servers eine kleine **Linie: Speicher der letzten
24 Stunden**, der Tooltip nennt Bereich, Zeitraum und Messlücken. Sie beantwortet,
was eine Momentaufnahme nicht kann: *Ist das seit Wochen so, oder steigt es seit
drei Tagen?*

`platzwart-verlauf` schreibt **alle fünf Minuten** je Server
`[Zeit, Speicher, CPU, Spieler]` in einen **Ringpuffer**
(`/var/lib/platzwart-verlauf.json`): 2016 Werte = eine Woche, rund 60 kB — kein
Dienst, kein Port, keine Datenbank.

**Die Lücken sind der springende Punkt.** Jeder Wert trägt seine eigene Zeit; die
Linie **bricht ab**, wo der Abstand mehr als das Doppelte des Takts beträgt — eine
durchgezogene Linie behauptete Messwerte, die es nie gab, und ein Ausfall sähe aus
wie ein besonders ruhiger Verlauf. Deshalb holt der Zeitgeber verpasste Läufe auch
nicht nach. Entfernte Server verschwinden aus der Datei; ein angehaltener behält
seine Woche.

> *The history: a small line on a running server's card with the last 24 hours of
> memory, the tooltip naming range, period and gaps — answering whether a value
> has been like this for weeks or has been climbing for days. Every five minutes
> time, memory, CPU and players go into a ring buffer of 2016 samples (a week,
> about 60 kB). The gaps are the point: every sample carries its own time and the
> line breaks where the spacing exceeds twice the interval — drawn through, an
> outage would look like a calm stretch — which is also why missed runs are not
> caught up. Removed servers drop out; a stopped one keeps its week.*
