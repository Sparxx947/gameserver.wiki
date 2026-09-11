Wer am Code mitarbeitet, liest zuerst
[`CLAUDE.md`](https://github.com/Sparxx947/gameserver/blob/main/CLAUDE.md) — sie
gilt für Menschen wie für Claude Code. Hier das Wichtigste daraus.

> *Anyone working on the code reads `CLAUDE.md` first — it applies to humans and
> Claude Code alike. The essentials here.*

---

## Der Grundsatz

**Das Repositorium beschreibt eine konkrete, laufende Maschine** und enthält alles,
um sie neu aufzubauen. Es ist eine Beschreibung des Ist-Zustands, keine
Wunschliste. Weichen Repositorium und Maschine voneinander ab, ist die
Dokumentation schlimmer als keine — denn man handelt danach.

> *The principle: the repository describes one concrete, running machine and holds
> everything to rebuild it — what is, not what should be. Drift makes the docs
> worse than none, because people act on them.*

---

## Ablauf jeder Änderung

1. **GitHub-Issue** (englisch), das das Problem beschreibt — nicht die Lösung.
2. **Zweig** davon, zum Beispiel `fix/<kurzname>`.
3. Arbeiten, **Dokumentation mitliefern**.
4. `werkzeuge/vollstaendigkeit.sh` muss grün sein.
5. **Pull Request** (englisch) mit `Fixes #<nr>`.
6. Mergen, Zweig löschen, auf der Maschine ausrollen, abgleichen.

**Niemals direkt auf `main` pushen.** Commit-Nachrichten auf Deutsch, **ohne
Werkzeug-Attribution** (`Co-Authored-By: …`, „Generated with …") — GitHub baut
daraus seine Contributor-Liste.

> *Every change: an English issue describing the problem, a branch, work with
> documentation, a green completeness check, an English pull request with
> `Fixes #n`, merge, delete the branch, roll out and compare. Never push to main;
> German commit messages without tool attribution.*

---

## Sprache

| Was | Sprache |
|---|---|
| Antworten, Commit-Nachrichten, Kommentare im Code | Deutsch |
| Issues, Pull Requests | Englisch |
| Dokumentation | **zweisprachig**: deutscher Abschnitt, danach ein englischer Absatz in Kursiv mit **demselben Inhalt**, nicht einer Zusammenfassung |
| Skripte und Dateien auf dem Server | Umlaute umschrieben (`ae`, `oe`, `ue`, `ss`) |

Kommentiert wird im Code **nicht, was er tut, sondern warum er so ist** — welcher
Fehlschlag ihn erzwungen hat und was man naheliegenderweise stattdessen täte.

> *Language: German for answers, commits and code comments; English for issues
> and pull requests; bilingual docs with the same content in the English
> paragraph; transliterated umlauts in files deployed to the server. Code
> comments explain why, not what.*

---

## Die fünf Grenzen

Kein Docker-Socket für die Oberfläche · jede Aktion mit eigener Positivliste ·
nur einzelne Felder, nie die ganze compose-Datei · Verwaltungsports auf
`127.0.0.1` · der Spielport erst nach dem Passwort, auf einem Weg. Wer eine davon
aufweicht, macht aus einem abgesicherten System ein offenes — siehe
[Sicherheit](Sicherheit).

> *The five boundaries: no Docker socket, an allow-list per action, single fields
> only, management ports on localhost, the game port only after the password on
> one path. Loosening one opens the system.*

---

## Die Bremse vor jedem Commit

```bash
ln -sf ../../werkzeuge/git-hooks/pre-commit .git/hooks/pre-commit
```

`werkzeuge/vollstaendigkeit.sh` prüft dann vor jedem Commit:

* jede von `install/` referenzierte Datei existiert **und** ist von git verfolgt;
* alle Skripte sind syntaktisch heil;
* kein Geheimnis, keine echte IP-Adresse, **kein Wert der eigenen
  `konfiguration.env`** und kein Wort aus der lokalen `.standortdaten` steht in einer
  verfolgten Datei — das Repositorium ist **öffentlich**;
* jeder Platzhalter ist in der Vorlage erklärt;
* die Katalogports halten die Sicherheitsregeln ein, jedes Spiel hat Kategorie und
  Titelbild;
* Doku und Katalog, Doku und Routen stimmen überein;
* jede ausgerollte Datei steht in der Vergleichsliste, jedes Werkzeug wird
  eingesetzt;
* typische Fehler in `app.py` (Sitzung vor der Prüfung benutzt, überschriebene
  HTML-Schnipsel, ausgewertete Klammern);
* **jeder Doku-Abschnitt hat seinen englischen Absatz.**

Bewusst als Symlink, **nicht** über `git config core.hooksPath` — das ersetzt das
ganze Hook-Verzeichnis und schaltet vorhandene Haken ab. Notausgang:
`GAMESERVER_KEIN_GATE=1 git commit …`.

> *The brake before every commit: the completeness check verifies that every
> referenced file exists and is tracked, scripts parse, no secret, real IP, own
> configuration value or locally listed word is in a tracked file (the repository
> is public), placeholders are documented, catalogue ports follow the rules and
> every game has a category and artwork, docs match catalogue and routes, every
> deployed file is compared and every tool installed, typical `app.py` mistakes
> are absent, and every doc section has its English paragraph. Wire it in as a
> symlink, never via `core.hooksPath`; bypass with `GAMESERVER_KEIN_GATE=1`.*

---

## Testen

* **Ein Trockenlauf beweist nichts** — er lässt genau die riskanten Schritte aus.
* **Am regulären Einstiegspunkt reproduzieren** — eine Installation mit
  `panel-aktion installieren`, nicht mit einem selbst gebauten `docker compose up`.
* **Der OK-Fall beweist nichts** — zu jeder Prüfung gehört der Nachweis, dass sie
  anschlägt: Fehler erzeugen, Meldung zeigen, zurücknehmen, wieder grün.
* **Kontrollwert mitmessen** — wer prüft, ob ein Port offen ist, misst einen, der
  offen sein muss, und einen, der zu sein muss.
* **Von außen messen**, was von außen erreichbar sein soll.

> *Testing: a dry run proves nothing; reproduce through the regular entry point;
> the OK case proves nothing — show every check firing; measure a control value;
> measure from outside what should be reachable from outside.*

---

## Was nie ins Repositorium gehört

Geheimnisse jeder Art · Standortdaten (Domains, Adressen, Netze, Benutzernamen —
dafür gibt es Platzhalter) · Bilder aus Steam · Spielstände. Und **Geheimnisse gehen
nie als Kommandozeilenargument** durch ein Werkzeug, sondern über stdin oder eine
`0600`-Datei.

> *Never in the repository: secrets, site data, Steam artwork, save games. And
> secrets never travel as a command-line argument, but on stdin or from a 0600
> file.*

---

## Das Wiki

Dieses Wiki beschreibt jede Funktion für Betreiber und Mitspieler; maßgeblich
bleibt `docs/`. Wer eine Funktion ändert, die hier beschrieben ist, passt die
Wiki-Seite im selben Zug an (Repositorium `gameserver.wiki`).

> *This wiki describes every function for operators and players; `docs/` stays
> authoritative. Whoever changes a function described here updates the wiki page
> in the same go.*
