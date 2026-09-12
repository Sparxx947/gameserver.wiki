*Der Platzwart bespielt den Platz nicht — er hält ihn instand.*

> *The groundskeeper does not play on the pitch — he keeps it in shape.*

**Platzwart** ist ein selbst gehosteter Spieleserver mit Weboberfläche: Er
installiert Spielserver mit einem Klick aus einem Katalog von 179 Spielen, setzt
ihre Passwörter, öffnet ihre Ports erst, wenn das Passwort steht, sichert ihre
Spielstände alle 15 Minuten, meldet Störungen nach Discord, legt leere Server
schlafen und weckt sie beim Beitritt, pflegt einen Kanal je Server auf
TeamSpeak und Discord und zeigt auf einer öffentlichen Seite, was gerade läuft.

> ***Platzwart** is a self-hosted game server with a web panel: it installs game
> servers with one click from a catalogue of 179 games, sets their passwords,
> opens their ports only once the password is in place, backs up their saves
> every 15 minutes, reports faults to Discord, puts empty servers to sleep and
> wakes them when someone joins, maintains a channel per server on TeamSpeak and
> Discord, and shows on a public page what is running.*

Dieses Wiki erklärt **jede Funktion** — was sie tut, wie man sie bedient und was
im Hintergrund geschieht. Maßgeblich bleibt die Dokumentation im Repositorium
([`docs/`](https://github.com/Sparxx947/gameserver/tree/main/docs)); dort steht
zu jedem Detail auch, **warum** es so gebaut ist. Jede Seite hier verweist auf das
passende Kapitel.

> *This wiki explains every function — what it does, how to use it, and what
> happens behind the scenes. The documentation in the repository (`docs/`)
> remains authoritative and also explains **why** each detail is built the way
> it is; every page here links to the matching chapter.*

---

## Wo anfangen?

| Wer du bist | Lies zuerst |
|---|---|
| **Mitspieler** — du willst auf einen Server | [Für Mitspieler](Fuer-Mitspieler) |
| **Betreiber** — du richtest die Maschine ein | [Neueinrichtung](Neueinrichtung) (geführt, von nichts an) oder [Installation](Installation) (von Hand), dann [Nach der Installation](Nach-der-Installation) |
| **Bediener im Panel** — du startest, installierst, sicherst | [Funktionen](Funktionen), [Übersicht](Uebersicht), [Server-Einstellungen](Server-Einstellungen) |
| **Administrator** — Benutzer, Integrationen, Terminal | [Rollen und Benutzer](Rollen-und-Benutzer), [Integrationen](Integrationen) |
| **Mitentwickler** — du änderst den Code | [Mitwirken](Mitwirken), [Architektur](Architektur), [Sicherheit](Sicherheit) |
| Etwas geht nicht | [Störungen und Lösungen](Stoerungen-und-Loesungen) |

> *Where to start: players who want to join a server read "Für Mitspieler";
> operators setting up the machine read "Installation" and "Nach der
> Installation"; panel users who start, install and back up servers read
> "Funktionen", "Übersicht" and "Server-Einstellungen"; administrators read
> "Rollen und Benutzer" and "Integrationen"; contributors read "Mitwirken",
> "Architektur" and "Sicherheit"; and when something breaks, "Störungen und
> Lösungen".*

---

## Die Grundsätze in fünf Sätzen

1. **Kein Server ohne Beitrittspasswort am Netz.** Der Spielport öffnet sich erst,
   wenn das Passwort gesetzt und — wo es geht — vom laufenden Server bestätigt
   ist; Spiele ohne Passwort gibt ein Mensch von Hand frei.
2. **Die Weboberfläche hat keine Rechte.** Alles mit Wirkung geht über ein
   einziges geprüftes Skript; einen Zugang zu Docker bekommt sie nie.
3. **Eine Sicherung ist erst etwas wert, wenn sie geprüft ist.** Jedes Archiv wird
   auf Größe, Einbruch und Stillstand geprüft, und es lässt sich probeweise
   zurückspielen, ohne den Server anzufassen.
4. **Gemeldet werden Änderungen, nicht Zustände.** Eine Störung kommt einmal,
   ihre Entwarnung auch — kein Dauerfeuer, das man stummschaltet.
5. **Das Repositorium beschreibt die laufende Maschine.** Ein Werkzeug vergleicht
   beide Datei für Datei; weicht etwas ab, ist die Doku schlimmer als keine.

> *The principles in five sentences: no server goes online without a join
> password — the game port opens only once the password is set and, where
> possible, confirmed by the running server, and games without a password are
> released by a person; the web panel holds no privileges — everything with an
> effect goes through a single checked script, and it never gets Docker access;
> a backup is worth something only once it is checked — every archive is checked
> for size, collapse and silence, and can be test-restored without touching the
> server; changes are reported, not states — a fault comes once, and so does its
> all-clear; and the repository describes the running machine — a tool compares
> both file by file, because drifted docs are worse than none.*

---

## Alle Seiten

**Mitspielen:** [Für Mitspieler](Fuer-Mitspieler) ·
[Statusseite, Spielerzahlen, Verlauf](Spielerzahlen-Verlauf-Statusseite)

**Statistik:** [Module & Statistik](Module-und-Statistik)

**Einrichten:** [Neueinrichtung](Neueinrichtung) · [Installation](Installation) ·
[Nach der Installation](Nach-der-Installation) · [Konfiguration](Konfiguration)

**Bedienen:** [Funktionen](Funktionen) · [Anmeldung und Konto](Anmeldung-und-Konto) ·
[Rollen und Benutzer](Rollen-und-Benutzer) · [Übersicht](Uebersicht) ·
[Server-Einstellungen](Server-Einstellungen) · [Spielekatalog](Spielekatalog) ·
[Workshop und Mods](Workshop-und-Mods) ·
[Sicherung und Wiederherstellung](Sicherung-und-Wiederherstellung) ·
[Integrationen](Integrationen) · [Kanäle auf TeamSpeak und Discord](Kanaele-TeamSpeak-Discord) ·
[Protokoll, Terminal, Neustart](Protokoll-Terminal-Neustart)

**Automatik:** [Hintergrunddienste](Hintergrunddienste) ·
[Meldungen nach Discord](Meldungen-nach-Discord) ·
[Leerlauf und Aufwecken](Leerlauf-und-Aufwecken) ·
[Automatische Updates](Automatische-Updates)

**Betreiben:** [Betrieb und Wartung](Betrieb-und-Wartung) ·
[Störungen und Lösungen](Stoerungen-und-Loesungen)

**Technik:** [Architektur](Architektur) · [Sicherheit](Sicherheit) ·
[Netz, DNS, Firewall](Netz-DNS-Firewall) · [Werkzeuge](Werkzeuge) ·
[Entscheidungen](Entscheidungen) · [Mitwirken](Mitwirken) · [Glossar](Glossar)

> *All pages, grouped: playing (for players; status page, player counts and
> history), setting up (installation, after the installation, configuration),
> using the panel (functions, login and account, roles and users, overview,
> server settings, catalogue, Workshop and mods, backup and restore,
> integrations, TeamSpeak and Discord channels, audit log, terminal and reboot),
> automation (background services, Discord notifications, idle sleep and wake,
> automatic updates), operating (operation and maintenance, faults and fixes),
> and technology (architecture, security, network/DNS/firewall, tools,
> decisions, contributing, glossary).*
