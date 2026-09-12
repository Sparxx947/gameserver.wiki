Jede Funktion von Platzwart auf einer Seite — was sie tut, wer sie benutzen darf
und wo sie genauer beschrieben ist. **Rolle** heißt: `bedienen` (b), `verwalten`
(v), `admin` (a); „—" heißt ohne Anmeldung, „auto" heißt, ein Hintergrunddienst
tut es von selbst.

> *Every Platzwart function on one page — what it does, who may use it, and
> where it is described in detail. Role means `bedienen` (b), `verwalten` (v),
> `admin` (a); "—" means without login, "auto" means a background service does
> it by itself.*

---

## Anmelden und Zugang

| Funktion | Rolle | Kurz | Seite |
|---|---|---|---|
| Anmeldung mit Passwort + TOTP | alle | Argon2id-Passwort, sechsstelliger Code aus einer Authenticator-App | [Anmeldung und Konto](Anmeldung-und-Konto) |
| Anmeldung mit Passkey | alle | Fingerabdruck, Gesichtserkennung oder Sicherheitsschlüssel statt Code | [Anmeldung und Konto](Anmeldung-und-Konto#passkeys) |
| Wiederherstellungscodes | alle | zehn Einmalcodes für den Fall, dass das Telefon weg ist | [Anmeldung und Konto](Anmeldung-und-Konto#wiederherstellungscodes) |
| Erstanmeldung mit QR-Code | alle | zweiten Faktor beim ersten Anmelden selbst einrichten | [Anmeldung und Konto](Anmeldung-und-Konto#die-erste-anmeldung) |
| Mein Konto | alle | Codes nachsehen und erneuern, Passkeys anlegen und entfernen | [Anmeldung und Konto](Anmeldung-und-Konto#mein-konto) |
| Sperre nach Fehlversuchen | auto | fünf Fehlversuche je Adresse → 15 Minuten gesperrt | [Anmeldung und Konto](Anmeldung-und-Konto#sperre-und-sitzung) |
| Benutzer anlegen, löschen | a | mit Rolle und Startpasswort | [Rollen und Benutzer](Rollen-und-Benutzer) |
| Zweiten Faktor zurücksetzen | a | TOTP neu, Codes und Passkeys ungültig | [Rollen und Benutzer](Rollen-und-Benutzer#zweiten-faktor-zurücksetzen) |
| Handy-App | alle | Panel als App auf dem Startbildschirm | [Anmeldung und Konto](Anmeldung-und-Konto#als-app-auf-dem-telefon) |

> *Login and access: password plus TOTP, passkeys, ten recovery codes, the first
> login with a QR code, the account page, a lockout after five failures, user
> management with roles, resetting a second factor, and installing the panel as
> a phone app.*

## Server betreiben

| Funktion | Rolle | Kurz | Seite |
|---|---|---|---|
| Übersicht | alle | Maschinenwerte, je Server eine Karte mit Zustand, Adresse, Last, Spielern, Verlauf | [Übersicht](Uebersicht) |
| Starten, anhalten, neu starten | alle | je Server auf der Karte | [Übersicht](Uebersicht#die-drei-knöpfe) |
| Alle laufenden anhalten / zuletzt laufende starten | v | Sammelsteuerung oben auf der Übersicht | [Übersicht](Uebersicht#sammelsteuerung) |
| Einstellungen eines Servers | alle | alles außer Starten und Anhalten, je Rolle | [Server-Einstellungen](Server-Einstellungen) |
| Umgebungsvariablen ändern | v | jede außer den gesperrten, mit Sicherheitsvergleich | [Server-Einstellungen](Server-Einstellungen#konfiguration) |
| Speichergrenze ändern | v | `mem_limit` und `memswap_limit` gemeinsam | [Server-Einstellungen](Server-Einstellungen#konfiguration) |
| Konfigurationsdateien bearbeiten | v | als Felder oder als Rohtext, mit Sicherungskopie | [Server-Einstellungen](Server-Einstellungen#konfigdateien) |
| Serverprotokoll lesen | v | letzte Zeilen aus `docker logs`, auch bei gestopptem Server | [Server-Einstellungen](Server-Einstellungen#protokoll-des-servers) |
| Jetzt aktualisieren | v | neues Image holen — nur mit Sicherung davor | [Automatische Updates](Automatische-Updates#von-hand-aktualisieren) |
| Auto-Update an/aus | v | nächtlich, nur wenn niemand spielt | [Automatische Updates](Automatische-Updates) |
| Leerlauf an/aus | v | leere Server schlafen legen, beim Beitritt wecken | [Leerlauf und Aufwecken](Leerlauf-und-Aufwecken) |
| Minecraft-Whitelist | v | Spieler eintragen und entfernen, sofort wirksam | [Server-Einstellungen](Server-Einstellungen#whitelist) |
| Port freigeben | v | Spiele ohne Beitrittspasswort bewusst ans Netz geben | [Server-Einstellungen](Server-Einstellungen#freigabe) |
| Zugangsdaten | v | alle Beitritts- und Adminpasswörter, dazu selbst gepflegte | [Server-Einstellungen](Server-Einstellungen#zugangsdaten) |
| Von Hand gebauten Server entfernen | a | mit Endsicherung und Größenangabe vorher | [Server-Einstellungen](Server-Einstellungen#entfernen) |
| Maschine neu starten | a | die Server, die liefen, kommen danach wieder | [Protokoll, Terminal, Neustart](Protokoll-Terminal-Neustart#maschine-neu-starten) |
| Webterminal | a | Shell im Browser, als Mensch, nicht als root | [Protokoll, Terminal, Neustart](Protokoll-Terminal-Neustart#webterminal) |

> *Running servers: the overview, start/stop/restart per card, bulk stop and
> start, the per-server settings page, environment variables, memory limit,
> config files as fields or raw text, the server log, update now, nightly
> auto-update, idle sleep, the Minecraft whitelist, releasing a game without a
> join password, the credentials page, removing a hand-built server, rebooting
> the machine and the web terminal.*

## Spiele installieren

| Funktion | Rolle | Kurz | Seite |
|---|---|---|---|
| Katalog mit 179 Spielen | v | Suche, acht Kategorien, Buchstabenleiste, Titelbilder | [Spielekatalog](Spielekatalog) |
| Installieren mit einem Klick | v | nur ein Schlüssel wird übergeben; Passwörter werden gewürfelt | [Spielekatalog](Spielekatalog#was-beim-installieren-geschieht) |
| Passwort-Einrichtung | auto | Timer setzt Passwort und Spielerzahl, sobald der Server seine Datei schreibt | [Spielekatalog](Spielekatalog#die-passwort-einrichtung) |
| Port erst nach dem Passwort | auto | der Spielport wird zuletzt veröffentlicht | [Spielekatalog](Spielekatalog#der-port-kommt-zuletzt) |
| Katalogspiel entfernen | v | Endsicherung, Leerlauf, DNS-Name und Kanäle werden mit abgeräumt | [Spielekatalog](Spielekatalog#entfernen) |
| DNS-Name je Server | auto | `<spiel>.<zone>` als CNAME, beim Entfernen gelöscht | [Netz, DNS, Firewall](Netz-DNS-Firewall#dns-namen) |

> *Installing games: a catalogue of 179 games with search, categories and
> artwork; one-click install passing only a key, with generated passwords; the
> automatic password setup; publishing the game port last; removal including
> the final backup, idle sleep, DNS name and channels; and a DNS name per server.*

## Mods

| Funktion | Rolle | Kurz | Seite |
|---|---|---|---|
| Steam-Workshop | v | Project Zomboid, Unturned, Don't Starve Together, Killing Floor 2 | [Workshop und Mods](Workshop-und-Mods) |
| Workshop-Suche | v | braucht einen Steam-Web-API-Schlüssel | [Workshop und Mods](Workshop-und-Mods#suchen) |
| Mod-Datei hochladen | a | FOUNDRY und Valheim (BepInEx) | [Workshop und Mods](Workshop-und-Mods#eigene-mod-dateien-hochladen) |

> *Mods: the Steam Workshop for four games, Workshop search with a Steam Web API
> key, and uploading mod files for FOUNDRY and Valheim (admins only).*

## Sichern

| Funktion | Rolle | Kurz | Seite |
|---|---|---|---|
| Sicherung alle 15 Minuten | auto | je laufendem Server ein Borg-Archiv | [Sicherung und Wiederherstellung](Sicherung-und-Wiederherstellung) |
| Tägliche Vollsicherung | auto | alle Spiele, compose-Dateien, `/etc`, Panel-Daten | [Sicherung und Wiederherstellung](Sicherung-und-Wiederherstellung#was-gesichert-wird) |
| Drei Prüfungen je Archiv | auto | zu klein, eingebrochen, seit 24 h nichts Neues | [Sicherung und Wiederherstellung](Sicherung-und-Wiederherstellung#drei-prüfungen-nach-jedem-archiv) |
| Sicherungen ansehen | alle | Archivliste je Server | [Sicherung und Wiederherstellung](Sicherung-und-Wiederherstellung#im-panel) |
| Zurückspielen | v | mit Kopie des Ist-Stands, Installation bleibt | [Sicherung und Wiederherstellung](Sicherung-und-Wiederherstellung#zurückspielen) |
| Herunterladen | v | Archiv als tar, Größe vorher | [Sicherung und Wiederherstellung](Sicherung-und-Wiederherstellung#herunterladen) |
| Probeweise zurückspielen | Terminal | ohne den Server anzufassen | [Sicherung und Wiederherstellung](Sicherung-und-Wiederherstellung#probe) |

> *Backups: a Borg archive per running server every 15 minutes, a daily full run
> including compose files, `/etc` and panel data, three plausibility checks per
> archive, the archive list, restore with a copy of the current state, download
> as tar with its size shown first, and test restores from the terminal.*

## Gemeinschaft und Außenwirkung

| Funktion | Rolle | Kurz | Seite |
|---|---|---|---|
| Statusseite `/status` | — | wer läuft, wie man beitritt, wie viele drauf sind | [Statusseite, Spielerzahlen, Verlauf](Spielerzahlen-Verlauf-Statusseite#die-statusseite) |
| Spielerzahlen | auto | per A2S, wo der Server antwortet | [Statusseite, Spielerzahlen, Verlauf](Spielerzahlen-Verlauf-Statusseite#spielerzahlen) |
| Speicherverlauf | auto | eine Woche je Server, 24 h auf der Karte | [Statusseite, Spielerzahlen, Verlauf](Spielerzahlen-Verlauf-Statusseite#der-verlauf) |
| Kanäle je Server | auto/a | TeamSpeak-Kanal, Discord-Text- und -Sprachkanal | [Kanäle](Kanaele-TeamSpeak-Discord) |
| Meldungen nach Discord | auto | Störungen und Mitteilungen in zwei Kanälen | [Meldungen nach Discord](Meldungen-nach-Discord) |
| Integrationen | a | Steam-Schlüssel, TeamSpeak-Zugang, Discord-Bot | [Integrationen](Integrationen) |

> *Community and outward effects: the public status page, player counts via
> A2S, the memory history, channels per server on TeamSpeak and Discord,
> notifications to Discord, and the integrations page for the Steam key, the
> TeamSpeak login and the Discord bot.*

## Aufsicht

| Funktion | Rolle | Kurz | Seite |
|---|---|---|---|
| Protokoll | a | wer hat wann was getan, auch gescheiterte Anmeldungen | [Protokoll, Terminal, Neustart](Protokoll-Terminal-Neustart#protokoll) |
| Wache | auto | Absturz, Schleife, Gesundheit, Platte, Speicher, Dienste | [Meldungen nach Discord](Meldungen-nach-Discord#die-wache) |
| Wiederanlauf nach Neustart | auto | vorher laufende Server kommen zurück | [Hintergrunddienste](Hintergrunddienste#nach-einem-neustart) |
| Abgleich Repo ↔ Maschine | Werkzeug | jede Datei byte-genau | [Betrieb und Wartung](Betrieb-und-Wartung#abgleich) |
| Vollständigkeitsprüfung | Werkzeug | vor jedem Commit | [Mitwirken](Mitwirken#die-bremse-vor-jedem-commit) |
| Statistik (Modul) | v · a | Wochen und Monate statt Momentaufnahme: Maschine, Spieler, Platte, Sicherungen | [Module & Statistik](Module-und-Statistik) |
| Module installieren | a | optionale Dienste nachrüsten, alles als Schalter | [Module & Statistik](Module-und-Statistik#alles-ist-ein-schalter) |

> *Oversight: the audit log, the watchdog, the post-reboot restart, the
> repository-to-machine comparison, the completeness check before every commit,
> and — as an optional module — statistics over weeks and months plus the
> machinery to install such modules, where everything beyond the basics is a
> switch.*
