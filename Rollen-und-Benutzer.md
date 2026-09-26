Drei Rollen, eine Trennlinie: **zwischen den Spielen und der Maschine**.
Ausführlich: [`docs/03-panel.md` → Rollen](https://github.com/Sparxx947/gameserver/blob/main/docs/03-panel.md#rollen).

> *Three roles, one dividing line: between the games and the machine.*

---

## Was jede Rolle darf

| | `bedienen` | `verwalten` | `admin` |
|---|---|---|---|
| Übersicht sehen, Statusseite | ja | ja | ja |
| Starten, Anhalten, Neustarten eines Servers | ja | ja | ja |
| Sicherungen eines Servers ansehen | ja | ja | ja |
| Mein Konto (Codes, Passkeys) | ja | ja | ja |
| Alle anhalten / zuletzt laufende starten | nein | ja | ja |
| Spiele installieren und entfernen (Katalog) | nein | ja | ja |
| Zugangsdaten sehen und pflegen | nein | ja | ja |
| Konfiguration und Konfigdateien ändern | nein | ja | ja |
| Serverprotokoll lesen | nein | ja | ja |
| Auto-Update, Leerlauf, jetzt aktualisieren | nein | ja | ja |
| Minecraft-Whitelist, Port freigeben | nein | ja | ja |
| Steam-Workshop | nein | ja | ja |
| Zurückspielen und Herunterladen | nein | ja | ja |
| Mod-Dateien hochladen | nein | nein | ja |
| Von Hand gebaute Server entfernen | nein | nein | ja |
| Benutzerverwaltung | nein | nein | ja |
| Protokoll aller Aktionen | nein | nein | ja |
| Integrationen (Steam, TeamSpeak, Discord) | nein | nein | ja |
| Webterminal | nein | nein | ja |
| Maschine neu starten | nein | nein | ja |

**`verwalten` darf alles, was die Spielserver betrifft; `admin` zusätzlich alles,
was die Maschine und die Menschen betrifft.** Vorher gab es nichts dazwischen: Wer
ein Spiel installieren sollte, musste Administrator werden — und bekam
Benutzerverwaltung, Terminal und Maschinenneustart gleich mit.

Warum manches nicht bei `bedienen` liegt: Zugangsdaten, Serverprotokoll und
Sicherungsarchive enthalten **Beitrittspasswörter** (manche Server schreiben sie
beim Start ins Log, jedes Archiv enthält die Konfiguration). Warum Mods nur bei
`admin` liegen: Ein Mod ist **fremder Code**, der im Spielserver läuft. Workshop-Mods
darf `verwalten`, weil dort nur hineinkommt, was Steam genau diesem Spiel zuordnet.

> *What each role may do is in the table. verwalten may do everything
> concerning the game servers; admin additionally everything concerning the
> machine and the people. Before, nothing sat in between: whoever should install
> a game had to become an administrator and got user management, terminal and
> machine reboot along with it. Credentials, server logs and backup archives are
> not for bedienen because they contain join passwords (some servers log them at
> start, every archive holds the config). Mod uploads are admin-only because a
> mod is third-party code running inside the game server; Workshop mods are
> allowed for verwalten because only what Steam assigns to exactly this game gets
> in.*

---

## Wie die Rollen durchgesetzt werden

* Die **Navigation blendet aus**, was eine Rolle nicht darf — die Prüfung sitzt
  aber in **jeder Route**, nicht in der Anzeige. Ein direkt aufgerufener Pfad
  landet auf der Übersicht.
* Die Rolle wird **bei jeder Anfrage aus der Datei** gelesen, nicht aus dem
  Cookie — eine Herabstufung wirkt sofort.
* Eine **unbekannte Rolle** in der Benutzerdatei bekommt **keine** Rechte, nicht
  die der niedrigsten Stufe.
* Die Rolle öffnet nur die Route. Was tatsächlich ausgeführt wird, entscheidet
  weiterhin die Positivliste in `panel-aktion` — eine neue Rolle darf nie durch
  Lockern einer bestehenden Prüfung entstehen.

> *How roles are enforced: the navigation hides what a role may not do, but the
> check sits in every route, and a directly called path lands on the overview;
> the role is read from the file on every request, so a demotion takes effect
> at once; an unknown role gets no rights at all rather than the lowest tier; and
> the role only opens the route — what actually runs is still decided by the
> allow-list in `panel-aktion`, and a new role must never come from loosening an
> existing check.*

---

## Benutzer verwalten

Seite **Benutzer** (`/nutzer`, nur `admin`): eine Tabelle aller Konten mit
**Rolle**, Zustand des **zweiten Faktors** („eingerichtet" oder „wartet auf erste
Anmeldung") und Vorrat an **Wiederherstellungscodes**, je Konto die Knöpfe
`2FA zurücksetzen` und `löschen`.

**Anlegen** mit drei Feldern:

| Feld | Regel |
|---|---|
| Name | nur Buchstaben und Ziffern, höchstens 20 Zeichen; wird **klein** gespeichert; ein Name, der sich nur in der Schreibweise von einem vorhandenen unterscheidet, wird abgewiesen |
| Startpasswort | mindestens 10 Zeichen; weitergeben musst du es selbst |
| Rolle | `bedienen`, `verwalten` oder `admin` |

Jede Ablehnung nennt ihren Grund und steht im Protokoll. Beim Anlegen entsteht
ein TOTP-Geheimnis, das **niemand** zu sehen bekommt; der neue Benutzer richtet es
bei seiner ersten Anmeldung selbst per QR-Code ein.

**Löschen:** Das eigene Konto lässt sich nicht löschen — sonst sperrt man sich
mit einem Klick aus, und ohne Administrator käme niemand mehr an die
Benutzerverwaltung.

> *The users page (admin only) lists every account with role, second-factor
> state and remaining recovery codes, each with "reset 2FA" and "delete". To
> create one: a name (letters and digits, at most 20, stored in lower case,
> refused if it differs from an existing one only in case), an initial password
> of at least 10 characters that you hand over yourself, and a role. Every
> refusal names its reason and is audited. A TOTP secret is created that nobody
> sees; the new user enrols it themselves by QR code at first login. Your own
> account cannot be deleted — one click would lock you out, and without an
> administrator nobody could reach user management.*

---

## Zweiten Faktor zurücksetzen

Für den Fall, dass jemand sein Telefon oder seinen Sicherheitsschlüssel verloren
hat. `2FA zurücksetzen`:

* erzeugt ein **neues TOTP-Geheimnis** — die alte App zeigt nur noch falsche Codes;
* entwertet **alle Wiederherstellungscodes**;
* entwertet **alle Passkeys** des Kontos (seit #254 — vorher blieb ein Passkey
  auf dem verlorenen Gerät gültig);
* setzt das Konto auf „wartet auf erste Anmeldung": Beim nächsten Anmelden mit
  Passwort kommt die Einrichtungsseite mit QR-Code.

Der Knopf erscheint bei Konten mit eingerichtetem zweiten Faktor — und als
`Frist erneuern` bei Konten, deren **Einrichtungsfrist (sieben Tage) abgelaufen**
ist; das gibt sie für weitere sieben Tage frei.
Im Protokoll steht, wie viele Codes und Passkeys entwertet wurden.

> *Resetting the second factor, for a lost phone or security key: it creates a
> new TOTP secret, invalidates all recovery codes and all passkeys of the
> account (since #254 — before, a passkey on the lost device stayed valid), and
> puts the account back to "waiting for first login", so the next password login
> leads to the QR enrolment page. The button appears for accounts whose second
> factor is enrolled — and as "renew deadline" for accounts whose seven-day
> setup deadline has expired, releasing them for another seven days. The audit log records how many codes and
> passkeys were revoked.*

---

## Was die Oberfläche nicht kann

* **Eine Rolle nachträglich ändern.** Heute: Konto löschen und mit der neuen Rolle
  neu anlegen (der Benutzer richtet dann auch den zweiten Faktor neu ein) — oder
  von Hand in `/opt/panel/daten/nutzer.json` auf der Maschine.
* **Ein Passwort ändern** — weder das eigene noch ein fremdes. Derselbe Weg.

> *What the panel cannot do: change a role afterwards, or change a password —
> one's own or anybody else's. Today that means deleting and re-creating the
> account (the user then enrols the second factor again) or editing
> `nutzer.json` on the machine by hand.*
