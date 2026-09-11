Jeder installierte Spielserver bekommt **einen Kanal auf dem TeamSpeak-Server**
und **einen Text- und einen Sprachkanal auf dem Discord-Server** — automatisch,
und die Kanäle verschwinden wieder, wenn der Server entfernt wird, **aber nur,
wenn sie niemand angefasst hat**. Einzurichten auf der Seite
[Integrationen](Integrationen). Ausführlich:
[`docs/03-panel.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/03-panel.md#teamspeak-ein-kanal-je-spielserver-137)
und Entscheidung E33.

> *Every installed game server gets a channel on the TeamSpeak server and a text
> plus a voice channel on the Discord server — automatically, and the channels
> disappear when the server is removed, but only if nobody touched them. Set up
> on the integrations page.*

---

## Wer anlegt und wann

Angelegt, umbenannt und gelöscht wird **nie** beim Klicken im Panel, sondern vom
Dienst **`kanal-abgleich`** (Werkzeug `kanal-verwalten`):

* **nach jeder Installation und Entfernung** eines Servers angestoßen,
* dazu **alle fünf Minuten** (holt nach, was ausgefallen ist).

Welche Server es gibt, sagt allein `/opt/stacks` (der TeamSpeak-Stack selbst
bekommt keinen Kanal). Gibt es nichts zu tun, verbindet sich der Dienst gar nicht
erst. So hängt das Panel nie, wenn TeamSpeak oder Discord gerade hängen.

> *Who creates channels and when: never a click in the panel but the
> `kanal-abgleich` service — triggered after every install and removal and every
> five minutes to catch up. `/opt/stacks` alone says which servers exist (the
> TeamSpeak stack itself gets no channel), and with nothing to do the service
> does not even connect, so the panel never hangs when TeamSpeak or Discord do.*

---

## Wie sie heißen

Der Kanal heißt wie sein Server: bei Katalogspielen der Name aus der Installation
(„Valheim"), sonst der Katalogname, sonst der Stackname mit großem
Anfangsbuchstaben („Enshrouded", „Palworld"). Das **Namensmuster** auf der Seite
Integrationen setzt ihn ein (`{name}`).

| Dienst | Aussehen |
|---|---|
| TeamSpeak | `Valheim` unter dem Oberkanal |
| Discord, Text | `#valheim` — Discord schreibt Textkanäle klein |
| Discord, Sprache | `🔊 Valheim` |

**Umbenennen:** Ändert sich der Soll-Name, etwa durch ein neues Namensmuster,
benennt der Abgleich Kanäle um, die Platzwart angelegt hat — **aber nur, wenn sie
noch so heißen, wie Platzwart sie genannt hat**. Hat ein Mensch einen Kanal
umbenannt, gewinnt der Mensch.

> *How they are named: like their server — the install name for catalogue games,
> otherwise the catalogue name, otherwise the capitalised stack name — through
> the name pattern. TeamSpeak shows the name under the parent channel; Discord
> writes text channels in lower case and prefixes voice channels with a speaker.
> When the target name changes, the sync renames channels Platzwart created, but
> only if they still carry the name Platzwart gave them; if a person renamed one,
> the person wins.*

---

## Wann ein Kanal gelöscht wird — und wann nicht

Wird ein Server entfernt, löscht der Abgleich seine Kanäle **nur, wenn sie
unberührt sind**:

| Bedingung | TeamSpeak | Discord |
|---|---|---|
| von Platzwart angelegt — erkannt an der **gespeicherten ID**, nicht am Namen | ✓ | ✓ |
| nicht umbenannt | ✓ | ✓ |
| nicht verschoben | ✓ | ✓ |
| keine Unterkanäle | ✓ | — |
| **niemand drin** | ✓ | ✓ (Sprachkanal) |
| Kanalrechte unverändert | — | ✓ |
| **noch nie eine Nachricht** darin | — | ✓ (Textkanal) |

Jede Abweichung heißt: Ein Mensch hat den Kanal zu seinem gemacht. Dann **bleibt er
stehen**, wandert in die Liste „verwaist", steht im Protokoll und wird nach
`#platzwart-stoerung` gemeldet (höchstens alle zwölf Stunden dieselbe Meldung).
Ein Kanal gleichen Namens, den jemand **von Hand** angelegt hat, wird übernommen,
aber als fremd markiert und **nie** gelöscht.

**Wer sitzt im Sprachkanal?** Das verrät Discords normale Schnittstelle nicht.
Soll ein Sprachkanal gelöscht werden, meldet sich `kanal-verwalten` kurz am
Discord-Gateway an (nur die nicht privilegierten Intents `GUILDS` und
`GUILD_VOICE_STATES`, gemessen 1,4 s), liest die Belegung und trennt. **Klappt das
nicht, wird nicht gelöscht**, sondern beim nächsten Lauf erneut gefragt — eine
Regel, die man nicht prüfen kann, darf nicht als erfüllt gelten.

Die Bestätigungsseite **„Server entfernen"** sagt **vor** dem Klick, was mit den
Kanälen geschehen wird.

> *When a channel is deleted: only if untouched — created by Platzwart (known by
> the stored id, not the name), not renamed, not moved, no subchannels
> (TeamSpeak), nobody inside, permissions unchanged and never a single message
> (Discord). Any deviation means a person made the channel theirs: it stays,
> moves to the "orphaned" list, is audited and reported to the faults channel (at
> most every twelve hours). A same-named channel created by hand is adopted as
> foreign and never deleted. Voice occupancy is not visible through Discord's
> normal API, so a short Gateway session (non-privileged intents, measured 1.4 s)
> reads it; if that fails, nothing is deleted and the next run asks again. The
> removal confirmation page says beforehand what will happen to the channels.*

---

## TeamSpeak-Besonderheiten

* Die Verbindung läuft über **ServerQuery** auf `127.0.0.1:10011` — der Port ist
  nur von der Maschine erreichbar. Der Dienst kommt über das Docker-Netz und
  steht damit **nicht** auf TeamSpeaks Ausnahmeliste für lokale Anfragen.
* **Flutschutz:** Drei schnelle Anmeldungen, und TeamSpeak antwortet `client is
  flooding` und nimmt rund zehn Minuten keine Verbindung an. Deshalb höchstens ein
  Befehl je 0,6 s, **eine** Verbindung je Lauf, und eine Sperre wird als solche
  gemeldet. Bei einer Sperre hilft nur Warten; jeder weitere Versuch verlängert
  sie.
* Der Oberkanal wird angelegt, wenn er fehlt; Kanalnamen höchstens 40 Zeichen.

> *TeamSpeak specifics: the connection uses ServerQuery on localhost port 10011,
> reachable only from the machine; the service comes through the Docker network
> and is therefore not on TeamSpeak's local allow-list. Flood protection: three
> quick logins and TeamSpeak answers "client is flooding" and refuses connections
> for about ten minutes — hence at most one command per 0.6 s, one connection per
> run, and a lock reported as such; only waiting helps. The parent channel is
> created if missing; names are at most 40 characters.*

## Discord-Besonderheiten

* Ein **Bot** ist nötig — ein Webhook kann keine Kanäle anlegen. Er braucht das
  Recht **Kanäle verwalten**.
* Die **Kategorie** wird angelegt, wenn sie fehlt; die Kanäle erben ihre Rechte
  (öffentlich oder privat entscheidet also die Kategorie).
* Discords Ratenbegrenzung (`429`) wartet das Werkzeug selbst ab.
* Server aus der Zeit vor den Sprachkanälen bekommen ihren Sprachkanal beim
  nächsten Abgleich nachgereicht.

> *Discord specifics: a bot is required — a webhook cannot create channels — with
> the right to manage channels. The category is created if missing, and the
> channels inherit its permissions, so the category decides public or private.
> Discord's rate limit (429) is waited out by the tool. Servers from before the
> voice channels get theirs at the next sync.*

---

## Nachsehen und eingreifen

```bash
journalctl -u kanal-abgleich -n 30 --no-pager   # letzter Lauf
kanal-verwalten vorschau <stack>                # was beim Entfernen geschähe
systemctl start kanal-abgleich                  # sofort abgleichen
kanal-verwalten --selbsttest                    # Entscheidungen mit erfundenen Daten
```

Alle Änderungen, die der Dienst vornimmt, stehen im **Protokoll** des Panels unter
dem Benutzer `platzwart`. Einen stehen gelassenen Kanal löscht man, wenn er weg
soll, von Hand im jeweiligen Client.

> *Checking and intervening: the unit's journal shows the last run, `vorschau`
> what removal would do, starting the unit syncs at once, and the self-test runs
> the decisions on made-up data. Every change the service makes is in the panel's
> audit log under the user `platzwart`. A kept channel is deleted by hand in the
> respective client if it should go.*
