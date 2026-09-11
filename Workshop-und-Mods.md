Zwei Wege, einen Server zu erweitern: der **Steam-Workshop** für vier Spiele, bei
denen der Server Workshop-Inhalte selbst lädt, und das **Hochladen eigener
Mod-Dateien** für Spiele ohne Workshop. Ausführlich:
[`docs/03-panel.md` → Steam-Workshop](https://github.com/Sparxx947/gameserver/blob/main/docs/03-panel.md#steam-workshop-workshopstack-130)
und [Mods hochladen](https://github.com/Sparxx947/gameserver/blob/main/docs/03-panel.md#mods-hochladen-modsstack),
Entscheidungen E30 und E32.

> *Two ways to extend a server: the Steam Workshop for four games whose servers
> download Workshop content themselves, and uploading your own mod files for
> games without a Workshop.*

---

## Steam-Workshop

Auf der **Einstellungsseite** eines unterstützten Spiels steht ein Abschnitt
**Workshop** (ab `verwalten`): die eingetragenen Mods mit Titel, Größe und Link zu
Steam, je mit `entfernen`; ein Feld **Link, ID oder Sammlung einfügen** mit
`prüfen`; und — mit einem Steam-Web-API-Schlüssel — eine **Suche**.

**Die Server laden selbst.** Platzwart lädt keine Mods herunter; es pflegt die
Liste **an der Stelle, an der das Spiel sie erwartet**, und der Server lädt beim
nächsten Start. **Nach einer Änderung den Server neu starten.** Mods werden
**mitgesichert**.

> *On a supported game's settings page there is a Workshop section (from
> verwalten): listed mods with title, size and a Steam link, each removable; a
> field for a link, id or collection with a check button; and, with a Steam Web
> API key, a search. The servers download themselves — Platzwart maintains the
> list where the game expects it, and the server loads it at its next start, so
> restart after a change. Mods are backed up.*

### Jede ID wird bei Steam geprüft

Eine Workshop-ID ist nur eine Zahl — und die Zahl eines Mods für ein **anderes**
Spiel würde der Server herunterladen wollen. Deshalb schlägt `workshop` jede ID bei
Steam nach, bevor sie eingetragen wird:

| Prüfung | Ergebnis |
|---|---|
| gehört zu **genau diesem** Spiel (Steams App-ID des Mods = App-ID des Katalogs) | sonst „gehört zu einem anderen Spiel (App …)" |
| existiert, ist nicht gesperrt | sonst abgewiesen |
| höchstens **2 GB** | sonst abgewiesen |
| Größe bekannt | wo Steam ohne Schlüssel `0` meldet (Killing Floor 2), wird mit Schlüssel nachgefragt; bleibt sie unbekannt: abgewiesen |
| Sammlung | wird in ihre Elemente aufgelöst, jedes einzeln geprüft |

Die Prüfseite zeigt je Element „ok" oder den Grund.

> *Every id is checked at Steam before it is entered: it must belong to exactly
> this game (the mod's app id equals the catalogue's), exist and not be banned,
> be at most 2 GB, and have a known size — where Steam reports 0 without a key
> (Killing Floor 2) the key is used, and an unknown size is refused. A
> collection is expanded and each item checked. The check page shows "ok" or the
> reason per item.*

### Suchen

Die Suche im Workshop braucht einen **Steam-Web-API-Schlüssel** (ohne ihn
antwortet Steam mit 403). Ein `admin` trägt ihn unter
[Integrationen](Integrationen) ein. Ohne Schlüssel steht an seiner Stelle ein
Hinweis; Links, IDs und Sammlungen gehen trotzdem. Treffer stehen seitenweise da,
jeder mit „ok" oder dem Grund, warum er hier nicht passt, und einem Knopf zum
Eintragen.

> *Searching needs a Steam Web API key (Steam answers 403 without one), entered
> by an admin under Integrations. Without it a hint takes its place, and links,
> ids and collections still work. Results come page by page, each with "ok" or
> the reason it does not fit, and a button to add it.*

### Was je Spiel geschieht

| Spiel | Wo die Liste steht | Besonderheit |
|---|---|---|
| **Project Zomboid** | `WorkshopItems=` und `Mods=` in `servertest.ini` | Die Mod-ID steht erst in der `mod.info` im Inhalt — `workshop` lädt den Inhalt beim Eintragen mit dem steamcmd des Images **vorab** (7–11 s), damit kein zweiter Neustart nötig ist. Von Hand eingetragene Mods bleiben stehen. |
| **Unturned** | `File_IDs` in `Servers/Default/WorkshopDownloadConfig.json` | Der Server lädt beim Start jede ID selbst. Karten lädt er auch; spielen muss man sie über `Map` in `Config.txt`. |
| **Don't Starve Together** | `ServerModSetup("<id>")` in `dedicated_server_mods_setup.lua` **und** `["workshop-<id>"]={ enabled=true }` in `modoverrides.lua` | Lua-Code: Es werden nur fehlende Einträge ergänzt und beim Austragen genau der eigene Block entfernt; Mod-Einstellungen, Kommentare und Sammlungszeilen bleiben. Nur der Shard `Master` (die Höhlen sind aus). |
| **Killing Floor 2** | `ServerSubscribedWorkshopItems=<id>` in `LinuxServer-KFEngine.ini` | Der Workshop-Downloadmanager kommt an die **erste** Stelle, damit Spieler Karten laden; `KFGame/Cache` wird angelegt — ohne ihn lädt ein Linux-Server **nichts und sagt es nicht**. Karten in den Kartenzyklus, Mutatoren in die Startparameter: Handarbeit. |

**Aufräumen:** Beim Speichern löscht `workshop` den Inhalt **jeder** nicht
eingetragenen ID (nur Ordner mit reinem Zahlennamen, keine Symlinks) — Mods werden
mitgesichert, und die Sicherung soll nicht mit Totem wachsen.

> *What happens per game: Project Zomboid needs both INI lines and pre-fetches
> the content, because the mod id is only in `mod.info`; Unturned's server
> downloads every listed id itself (maps too, which must then be selected in
> `Config.txt`); Don't Starve Together needs the setup line and an enabled entry
> in Lua code, where only missing entries are added and only our own block is
> removed, Master shard only; Killing Floor 2 uses a repeated INI key, puts the
> Workshop download manager first and creates `KFGame/Cache`, without which a
> Linux server downloads nothing silently. Saving deletes the content of every
> id not listed.*

---

## Eigene Mod-Dateien hochladen

Für Spiele **ohne** Workshop-Anbindung bringt der Betreiber die Datei selbst mit:
**Einstellungen → Mods** (`/mods/<name>`), **nur für `admin`** — ein Mod ist
fremder Code, der im Spielserver läuft.

Die Seite zeigt, **wohin** ein Mod bei diesem Spiel gehört, ob dieses Verzeichnis
**gesichert** wird, die vorhandenen Mods mit Größe und `entfernen`, und ein Feld
zum Hochladen. Danach den Server neu starten.

| Spiel | Mod-Verzeichnis | Hinweis |
|---|---|---|
| **FOUNDRY** | `server/Mods` | liegt im Sicherungsausschluss — ein Mod dort überlebt keine Neuinstallation; das Panel sagt es vor dem Hochladen |
| **Valheim** | `serverfiles/BepInEx/plugins` | braucht **BepInEx**: unter *Konfiguration* `ENABLE_BEPINEX` auf `true`, neu starten; fehlt `BepInEx/core`, weist der Upload ab und nennt den Schalter. Viele Mods verlangen dieselbe Fassung bei jedem Mitspieler |

Steht ein Spiel **nicht** in dieser Liste, weist das Panel den Upload **ab und sagt
warum** — ein Mod im falschen Verzeichnis erzeugt keinen Fehler, der Server
startet, das Spiel läuft, der Mod fehlt, und niemand sucht danach.

> *Uploading your own mod files, for games without a Workshop binding: settings
> → mods, admin only, since a mod is third-party code running in the game
> server. The page shows where a mod goes for this game, whether that directory
> is backed up, the existing mods with size and remove, and an upload field;
> restart the server afterwards. FOUNDRY's mod directory lies in the backup
> exclusion (said before upload); Valheim needs BepInEx, switched on via
> `ENABLE_BEPINEX` — without `BepInEx/core` the upload is refused naming the
> switch. A game not in the list is refused with the reason: a mod in the wrong
> directory produces no error at all.*

### Die Schranken

| Schranke | Warum |
|---|---|
| Endungen `.zip .dll .jar .pak .json .cfg .txt .lua` | alles andere hat in einem Mod-Verzeichnis nichts zu suchen |
| höchstens 512 MB | real vorkommende Größen (ARKs Workshop-Elemente: 319 MB) |
| mindestens 10 GB frei | auf einer vollen Platte scheitert zuerst die Sicherung |
| Dateiname ohne Pfadanteile | abgewiesen, nicht zurechtgebogen |
| **Zip Slip** | jeder Archiveintrag wird **vor** dem Entpacken am aufgelösten Ziel geprüft; Archive mit Symlinks werden gar nicht angefasst; entpackt wird in ein Zwischenverzeichnis |
| Eigentümer | vom Zielverzeichnis übernommen — FOUNDRY läuft als uid 1000, die anderen als 4711; ein falscher Eigentümer ist ein Mod, der still nicht lädt |
| Übertragung | die Datei geht über stdin an das Werkzeug; das Panel selbst packt nie etwas aus |

> *The barriers: eight extensions, 512 MB maximum, 10 GB must stay free, file
> names without path parts (refused, not bent into shape), Zip Slip protection
> (every entry checked against the resolved target before extraction, symlink
> archives refused, staging directory), ownership taken from the target
> directory, and the file travels on stdin — the panel never unpacks anything
> itself.*

### Valheim und BepInEx

Das Valheim-Image von ich777 bringt BepInEx selbst mit: Mit `ENABLE_BEPINEX=true`
holt es **bei jedem Start** die neueste Fassung von `denikson/BepInExPack_Valheim`
von Thunderstore. Das ist bewusst **ungepinnt** (Entscheidung E32): fremder Code
ohne feste Version und Prüfsumme — dafür bleibt BepInEx von selbst passend zu
Valheim-Updates, die ein fest gepinntes BepInEx regelmäßig brechen.

> *Valheim and BepInEx: ich777's Valheim image brings BepInEx itself; with
> `ENABLE_BEPINEX=true` it fetches the latest pack from Thunderstore on every
> start. That is deliberately unpinned (decision E32) — third-party code without a
> fixed version or checksum, in exchange for staying compatible with Valheim
> updates, which regularly break a pinned BepInEx.*
