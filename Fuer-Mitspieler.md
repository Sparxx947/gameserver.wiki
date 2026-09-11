Diese Seite ist für alle, die **auf einen Server wollen** und mit der Verwaltung
nichts zu tun haben. Du brauchst dafür kein Konto im Panel.

> *This page is for everyone who wants to join a server and has nothing to do
> with running it. You need no panel account for that.*

---

## Welche Server laufen gerade?

Die **Statusseite** unter `https://<panel-adresse>/status` zeigt ohne Anmeldung:

* welche Server laufen (grün) und welche angehalten sind,
* die **Beitrittsadresse** jedes Servers (Name und Port, zum Beispiel
  `valheim.<zone>:2456`) mit einem Hinweis, wie man beitritt,
* wo das Spiel es verrät, **wie viele gerade drauf sind** (`2/10 Spieler`).

Die Seite wird jede Minute neu geschrieben. Server, deren Einrichtung noch nicht
abgeschlossen ist, stehen dort bewusst nicht — sie sind noch nicht erreichbar.

> *The status page at `/status` shows without any login which servers are
> running and which are stopped, each server's join address (name and port)
> with a hint on how to join, and — where the game reveals it — how many
> players are on. It is rebuilt every minute. Servers whose setup is not yet
> finished are deliberately left out: they are not reachable yet.*

---

## Wie trete ich bei?

1. Adresse von der Statusseite ablesen, zum Beispiel `enshrouded.<zone>`.
2. Im Spiel „Direkt verbinden", „Server hinzufügen" oder die Serverliste
   benutzen — der Hinweis auf der Statusseite sagt, was bei diesem Spiel geht.
3. Das **Beitrittspasswort** eingeben.

**Das Passwort steht nicht auf der Statusseite.** Jeder Server hat ein eigenes,
beim Installieren gewürfeltes Passwort aus 14 Zeichen ohne verwechselbare
Zeichen (kein `0`/`O`, kein `1`/`l`/`I`, keine Sonderzeichen) — frag den
Betreiber oder jemanden mit Panel-Zugang (Rolle `verwalten`); dort steht es unter
**Zugangsdaten**.

> *How to join: read the address off the status page, use the game's direct
> connect, "add server" or server browser as the hint says, and enter the join
> password. The password is not on the status page. Every server has its own,
> generated at install time: 14 characters without look-alikes and without
> special characters. Ask the operator or somebody with panel access (role
> `verwalten`); it is listed under credentials there.*

---

## Besonderheiten einzelner Spiele

| Spiel | Worauf achten |
|---|---|
| **Minecraft** | Kennt kein Passwort. Stattdessen gilt eine **Whitelist**: Dein Minecraft-Name muss eingetragen sein, sonst kommst du nicht hinein. Bitte jemanden mit `verwalten`, dich einzutragen — es wirkt sofort. |
| **TeamSpeak** | Kennt kein Beitrittspasswort des Servers im selben Sinn; der Zugang wird über das Serverpasswort im Client geregelt. Im Client genügt der Name `ts.<zone>`. |
| **Enshrouded** | Passwort **je Rolle** — je nach Passwort bist du Gast oder Mitspieler mit mehr Rechten. |
| **Palworld** | Über die Community-Serverliste unter dem Namen der Welt, oder direkt. |
| **Satisfactory** | Im Spiel über den Server-Manager „Server hinzufügen". |
| **Unturned** | Tritt über die Adresse bei — oder über den „Server Code", den der Server meldet; auch dann ist das Passwort nötig. |
| **Valheim** | Direktbeitritt, Passwort im Spiel. Mit Mods: Viele Valheim-Mods verlangen, dass **jeder Mitspieler dieselben Mods** in derselben Fassung hat. |

> *Game specifics: Minecraft has no password but a whitelist — your Minecraft
> name must be entered by someone with `verwalten`, effective immediately.
> TeamSpeak uses the server password in the client, and the name `ts.<zone>`
> suffices. Enshrouded has a password per role. Palworld is found in the
> community list under the world's name or joined directly. Satisfactory is
> added in the game's server manager. Unturned can be joined by address or by
> the server code it reports, always with the password. Valheim is a direct
> join with the password in-game; with mods, many require every player to have
> the same mods in the same version.*

---

## Der Server ist aus, obwohl er eben noch lief

Das kann **Absicht** sein. Ist beim Server der **Leerlauf** eingeschaltet, legt er
sich schlafen, wenn eine Weile niemand drauf war — 30 Minuten ohne Spieler, bei
Spielen ohne Spielerzahl drei Stunden ohne nennenswerten Verkehr.

**So weckst du ihn:** Einfach verbinden. Das erste Paket weckt den Server; es geht
dabei verloren, der Client versucht es aber erneut. Der Server braucht dann so
lange wie ein normaler Start, bei manchen Spielen ein bis zwei Minuten — einfach
noch einmal verbinden, wenn der erste Versuch scheitert.

> *The server is off although it just ran: that may be intended. With idle
> sleep enabled, a server goes to sleep after a while without players — 30
> minutes without players, or three hours without notable traffic for games
> that report no player count. To wake it, just connect: the first packet wakes
> the server (it is lost, the client retries), and the server then takes as long
> as a normal start, one to two minutes for some games — simply connect again if
> the first attempt fails.*

---

## Wo wird über die Server geredet?

Ist die Funktion eingeschaltet, hat **jeder Server einen eigenen Kanal**:

* auf dem **TeamSpeak-Server** unter einem gemeinsamen Oberkanal,
* auf dem **Discord-Server** in einer eigenen Kategorie ein **Textkanal**
  (`#valheim`) und ein **Sprachkanal** (`🔊 Valheim`).

Die Kanäle entstehen, wenn ein Server installiert wird. Wird er entfernt,
verschwinden sie nur, wenn **niemand sie benutzt hat** — ein Kanal mit
Nachrichten, mit Leuten darin oder den jemand umbenannt hat, bleibt stehen. Deine
Unterhaltungen gehen also nicht verloren, nur weil ein Server entfernt wird.

> *Where the servers are discussed: when enabled, every server has its own
> channel — on the TeamSpeak server under a shared parent channel, and on the
> Discord server a text channel and a voice channel in a category of their own.
> They appear when a server is installed. When it is removed they disappear only
> if nobody used them — a channel with messages, people in it, or one somebody
> renamed stays. Your conversations are not lost just because a server was
> removed.*

---

## Ist mein Spielstand sicher?

Solange ein Server läuft, wird sein Spielstand **alle 15 Minuten** gesichert,
dazu einmal täglich alles. Aufbewahrt wird zwei Tage lang jeder
Viertelstundenstand, 14 Tage lang ein Stand je Tag, acht Wochen je Woche und
zwölf Monate je Monat. Geht etwas schief — ein kaputtes Update, ein versehentlich
gelöschter Bau —, kann jemand mit `verwalten` einen früheren Stand zurückspielen.
Sag Bescheid, **wann** es zuletzt noch gut war.

> *Is my save safe? While a server runs, its save is backed up every 15
> minutes, plus everything once a day. Kept are every quarter-hour state for two
> days, one per day for 14 days, one per week for eight weeks and one per month
> for twelve months. If something goes wrong — a broken update, an accidentally
> deleted build — somebody with `verwalten` can restore an earlier state; tell
> them when it was last fine.*

Mehr dazu: [Statusseite, Spielerzahlen, Verlauf](Spielerzahlen-Verlauf-Statusseite) ·
[Leerlauf und Aufwecken](Leerlauf-und-Aufwecken) ·
[Kanäle auf TeamSpeak und Discord](Kanaele-TeamSpeak-Discord) ·
[Sicherung und Wiederherstellung](Sicherung-und-Wiederherstellung)

> *More: status page, idle sleep, channels, backup and restore.*
