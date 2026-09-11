Die Seite **Integrationen** (`/integrationen`, nur `admin`) verwaltet die Zugänge
zu **fremden Diensten**: den Steam-Web-API-Schlüssel, den TeamSpeak-ServerQuery-
Zugang und den Discord-Bot, dazu die Einstellungen der Kanäle je Spielserver.
Ausführlich:
[`docs/03-panel.md` → Integrationen](https://github.com/Sparxx947/gameserver/blob/main/docs/03-panel.md#integrationen-integrationen-nur-admin).

> *The integrations page (admin only) manages credentials for outside services —
> the Steam Web API key, the TeamSpeak ServerQuery login and the Discord bot —
> plus the per-server channel settings.*

---

## Für alle Zugänge gilt

* **Nur zum Schreiben.** Angezeigt wird nie der Wert — beim Steam-Schlüssel nur,
  ob einer gesetzt ist, und seine letzten vier Zeichen; beim TeamSpeak-Zugang nur
  der Benutzer; beim Bot nur, dass einer hinterlegt ist.
* **Beim Speichern geprüft.** Jeder Zugang wird beim fremden Dienst ausprobiert;
  ein abgelehnter wird **nicht** gespeichert, die Seite nennt den Grund.
* **Über stdin, nie als Argument.** Das Panel reicht Zugangsdaten über
  `panel-aktion` an die Prüfwerkzeuge weiter, und zwar über die Standardeingabe —
  Argumente stünden für jeden Benutzer in der Prozessliste.
* **`0600 panel` unter `/opt/panel/daten/`** und damit Teil der täglichen
  Sicherung (`panel-*`).
* **Im Protokoll** steht Setzen und Entfernen — beim Steam-Schlüssel mit den
  letzten vier Zeichen, sonst ohne Wert.
* Jeder Zugang lässt sich mit einem eigenen Knopf wieder **entfernen**.

> *For every credential: write-only (the Steam key shows only whether one is set
> and its last four characters, the TeamSpeak login only its user, the bot only
> that one exists); verified with the outside service on save, a refused one not
> stored; passed on via stdin, never as an argument; stored 0600 under
> `/opt/panel/daten`, hence in the daily backup; setting and removing audited
> without the value; and each removable with its own button.*

---

## Steam-Web-API-Schlüssel

Wozu: die **Suche** im Steam-Workshop und die **Größe** von Workshop-Elementen, die
Steam ohne Schlüssel mit `0` meldet. Links, IDs und Sammlungen gehen auch ohne.

So kommt man daran: mit einem Steam-Konto unter `steamcommunity.com/dev/apikey`
einen Schlüssel anlegen, hier in **neuen Schlüssel einfügen** eintragen,
**speichern**. Ohne Schlüssel steht auf der Workshop-Seite eines Servers ein
Hinweis statt des Suchfelds.

Gespeichert in `/opt/panel/daten/steam-api.conf`.

> *The Steam Web API key enables the Workshop search and the size lookup for
> items Steam reports as 0 without a key; links, ids and collections work
> without it. Create one with a Steam account at steamcommunity.com/dev/apikey,
> paste it and save. Stored in `steam-api.conf`.*

---

## TeamSpeak: ein Kanal je Spielserver

| Element | Bedeutung |
|---|---|
| **Zugang** | ServerQuery-Benutzer (in der Regel `serveradmin`) und -Passwort — beides steht unter **Zugangsdaten** beim TeamSpeak-Server. **prüfen und speichern** meldet sich einmal an; **Zugang entfernen** löscht ihn |
| **Kanäle automatisch anlegen und entfernen** | der Schalter — aus, bis er hier gesetzt wird; vorher verbindet sich der Dienst nicht einmal |
| **Oberkanal** | unter diesem Kanal entstehen die Kanäle der Spielserver (Vorgabe „Spieleserver"); fehlt er, wird er angelegt |
| **Name** | Namensmuster, `{name}` steht für den Namen des Servers (höchstens 40 Zeichen, die Grenze von TeamSpeak) |
| **Tabelle** | welcher Server welchen Kanal hat, dazu stehen gelassene Kanäle entfernter Server |

**Vorsicht beim Ausprobieren:** TeamSpeak sperrt eine Adresse nach drei schnellen
Anmeldungen für rund zehn Minuten (Flutschutz) — und die Anfragen der Maschine
kommen über das Docker-Netz, nicht über die Ausnahmeliste für `127.0.0.1`. Nach
einem abgelehnten Versuch also nicht dreimal hintereinander speichern, sondern
**warten**.

> *TeamSpeak: the ServerQuery login (usually `serveradmin`, listed under
> credentials) verified with one login on save and removable; the switch "create
> and remove channels automatically", off until set — before that the service
> does not even connect; the parent channel under which the channels appear
> (default "Spieleserver", created if missing); the name pattern with `{name}` for
> the server's name (at most 40 characters, TeamSpeak's limit); and a table of
> which server has which channel, including kept channels of removed servers.
> Careful when trying things: TeamSpeak locks an address for about ten minutes
> after three quick logins, and the machine's requests come through the Docker
> network rather than the localhost exception — after a refused attempt, wait
> instead of saving three times in a row.*

---

## Discord: ein Kanal je Spielserver

| Element | Bedeutung |
|---|---|
| **Bot** | **Bot-Token** und **Server-ID** des Discord-Servers. **prüfen und speichern** fragt bei Discord nach, ob der Bot Mitglied ist und Kanäle verwalten darf; **Bot entfernen** löscht ihn |
| **Kanäle automatisch anlegen und entfernen** | der Schalter |
| **Kategorie** | in dieser Kategorie entstehen die Kanäle (Vorgabe „Spieleserver"); die Kanäle erben ihre Rechte |
| **Name** | Namensmuster, `{name}` = Name des Servers |
| **Tabelle** | Text- und Sprachkanal je Server |

**Einen Bot anlegen:** im Discord-Entwicklerportal eine Anwendung mit Bot
anlegen, Token kopieren, den Bot mit dem Recht **Kanäle verwalten** auf den
Server einladen; die Server-ID bekommt man im Entwicklermodus per Rechtsklick auf
den Server. Auf der laufenden Maschine ist ein Bot mit **Administratorrechten**
hinterlegt (Entscheidung E33) — wer das einengen will, legt einen zweiten Bot mit
nur „Kanäle verwalten" in der einen Kategorie an und trägt dessen Token hier ein.

Gespeichert in `/opt/panel/daten/discord.conf`; die Einstellungen beider Dienste
in `kanaele.json`, die Zuordnung Server → Kanal in `kanaele-zuordnung.json`.

Wie die Kanäle entstehen, heißen und wieder verschwinden:
[Kanäle auf TeamSpeak und Discord](Kanaele-TeamSpeak-Discord).

> *Discord: the bot token and the Discord server id, verified on save (member of
> the server, allowed to manage channels) and removable; the switch; the
> category the channels appear in (default "Spieleserver", whose permissions the
> channels inherit); the name pattern; and a table of text and voice channel per
> server. To create a bot: an application with a bot in the Discord developer
> portal, copy the token, invite it with "manage channels", and get the server id
> via right-click in developer mode. The live machine uses a bot with
> administrator rights (decision E33); to narrow it, create a second bot with
> only "manage channels" in that category and enter its token here. Stored in
> `discord.conf`; settings in `kanaele.json`, the mapping in
> `kanaele-zuordnung.json`.*

---

## Was hier nicht steht

Die **Discord-Webhooks für Meldungen** (Störungen, Mitteilungen) sind etwas
anderes als der Bot für die Kanäle und stehen **nicht** im Panel, sondern in
`/etc/platzwart-melden.conf` auf der Maschine (`0600 root`) — siehe
[Meldungen nach Discord](Meldungen-nach-Discord). Der **DNS-Token** steht in
`/etc/dns-gameserver.conf` — siehe [Netz, DNS, Firewall](Netz-DNS-Firewall).
Beide gehören root, weil nur root-Werkzeuge sie brauchen; das Panel darf nach
`/etc` gar nicht schreiben.

> *Not on this page: the Discord webhooks for notifications, which are separate
> from the channel bot and live in `/etc/platzwart-melden.conf` (0600 root), and
> the DNS token in `/etc/dns-gameserver.conf`. Both belong to root because only
> root tools need them, and the panel may not write to `/etc` at all.*
