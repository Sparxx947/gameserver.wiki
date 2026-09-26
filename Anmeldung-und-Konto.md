Wie man ins Panel kommt, was dabei im Hintergrund geschieht und was man mit dem
eigenen Konto tun kann. Ausführlich mit allen Gründen:
[`docs/03-panel.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/03-panel.md#anmeldung)
und [`docs/07-sicherheitsentwurf.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/07-sicherheitsentwurf.md#anmeldung).

> *How to get into the panel, what happens behind the scenes, and what you can
> do with your own account. Full reasoning in the panel and security chapters.*

---

## Die Anmeldeseite

`https://<panel>/login` hat drei Felder und einen Knopf:

* **Benutzer** — Groß- und Kleinschreibung spielt keine Rolle (`Karla7` ist
  dasselbe Konto wie `karla7`).
* **Passwort** — gespeichert wird nur ein Argon2id-Hash.
* **Einmalcode (6 Ziffern) oder Wiederherstellungscode** — ein Feld für beides.
* **mit Passkey anmelden** — erscheint nur, wenn der Browser WebAuthn kann.

**Zwei Faktoren, immer:** Passwort **und** ein zweiter Faktor. Es gibt keinen
Schalter, der den zweiten Faktor abschaltet.

> *The login page has a user field (case-insensitive), a password field (only an
> Argon2id hash is stored), one field for either the six-digit one-time code or a
> recovery code, and a passkey button that appears only when the browser supports
> WebAuthn. Two factors, always — there is no switch to turn the second one off.*

---

## Die erste Anmeldung

1. Benutzer und Startpasswort eingeben (vom Administrator bzw. aus Stufe 30).
2. Stimmt das Passwort, ist der zweite Faktor aber noch nicht eingerichtet, gibt
   es **keine Sitzung**, sondern eine Einrichtungsseite mit **QR-Code** (gültig
   zehn Minuten, mit eigenem Schlüssel signiert — sie kann nie als Sitzung
   durchgehen).
3. QR-Code mit einer Authenticator-App scannen, den angezeigten Code eingeben.
4. Erst jetzt ist das Konto freigeschaltet — und das Panel zeigt **einmal** zehn
   **Wiederherstellungscodes**.

**Dafür hast du sieben Tage** ab dem Anlegen des Kontos. Danach lehnt die
Anmeldung ab („Frist abgelaufen"), und der Administrator muss das Konto mit
`Frist erneuern` wieder freigeben. So kann niemand ein halb eingerichtetes Konto
übernehmen, nur weil er das Startpasswort kennt.

Das TOTP-Geheimnis sieht dabei **niemand außer dir** — auch nicht der
Administrator, der das Konto angelegt hat. So wandert es nie durch einen Chat
oder eine Mail.

> *The first login: enter user and initial password; if the password is right
> but no second factor is enrolled yet, there is no session but an enrolment page
> with a QR code, valid ten minutes and signed with its own key so it can never
> pass as a session. Scan it, enter the code, and only then is the account
> active — and the panel shows ten recovery codes once. You have seven days
> from account creation to do this; afterwards login is refused and the
> administrator has to release the account with "renew deadline", so nobody can
> take over a half-set-up account just by knowing the initial password. Nobody but you sees the
> TOTP secret, not even the administrator who created the account, so it never
> travels through a chat or a mail.*

---

## Wiederherstellungscodes

Zehn Einmalcodes aus je **16 Zeichen** (in Vierergruppen angezeigt, ohne
verwechselbare Zeichen) — **93,3 Bit** Zufall je Code. Sie treten an die Stelle
der sechs Ziffern, **nicht** an die des Passworts.

| Eigenschaft | Umsetzung |
|---|---|
| Anzeige | genau **einmal** — die Liste reist in einem eigenen, 15 Minuten gültigen Cookie auf die Seite `/codes` und wird danach gelöscht; nie in der URL |
| Speicherung | nur als Argon2id-Hash |
| Einlösen | ins Code-Feld der Anmeldung tippen, mit oder ohne Bindestriche; die **Form** entscheidet: sechs Ziffern = TOTP, 16 Zeichen = Code |
| Nach dem Einlösen | der Code wird **gelöscht**, nicht nur markiert; die Einlösung steht mit der Zahl der übrigen im Protokoll |
| Vorrat | unter **Mein Konto**; ab drei übrigen eine Warnung, bei null eine deutliche |
| Neue erzeugen | unter **Mein Konto** — die alten werden dabei ungültig |
| Zurücksetzen durch Admin | entwertet alle Codes |

> *Recovery codes: ten single-use codes of 16 characters each (shown in groups
> of four, without look-alikes), 93.3 bits each, replacing the six digits — not
> the password. They are shown exactly once (via a separate 15-minute cookie,
> never the URL), stored only as Argon2id hashes, typed into the code field with
> or without dashes (the input's shape decides the path), deleted on use with an
> audit entry, counted under "Mein Konto" with warnings at three and at zero,
> regenerable there (invalidating the old ones), and invalidated by an admin
> reset.*

---

## Passkeys

Ein Passkey ersetzt die sechs Ziffern durch **Fingerabdruck, Gesichtserkennung,
Windows Hello oder einen Sicherheitsschlüssel**. Der private Schlüssel verlässt
dein Gerät nie, und er ist an die Adresse des Panels gebunden — eine
nachgebaute Anmeldeseite bekommt keine Unterschrift. Er ist ein **zusätzlicher**
zweiter Faktor: TOTP und Codes funktionieren weiter.

**Anlegen:** *Mein Konto → Passkey auf diesem Gerät anlegen*, dann fragt der Browser nach dem
Gerät. Beliebig viele, auf mehreren Geräten. **Entfernen:** in derselben Liste.

**Anmelden:** Benutzer und Passwort eintragen, dann **mit Passkey anmelden**.
Das Passwort wird **vor** der Passkey-Abfrage geprüft — sonst wäre aus zwei
Faktoren einer geworden. Scheitert etwas, gibt es für „kein Benutzer", „falsches
Passwort" und „kein Passkey hinterlegt" dieselbe Antwort, damit die Seite nicht
verrät, welche Konten es gibt.

Passkeys sind der einzige Grund, warum das Panel überhaupt JavaScript
ausliefert — auf genau drei Pfaden (`/login`, `/konto`, `/passkey.js`). Ohne
JavaScript steht dort ein Hinweis, dass Passwort, Code und Wiederherstellungscode
unverändert gehen.

> *Passkeys replace the six digits with a fingerprint, face recognition, Windows
> Hello or a security key; the private key never leaves your device and is bound
> to the panel's address, so a look-alike login page gets no signature. They are
> an additional second factor — TOTP and codes keep working. Add them under "Mein
> Konto" (as many as you like, on several devices) and remove them there. To log
> in, enter user and password, then press the passkey button; the password is
> checked before the passkey challenge, and every failure gives the same answer
> so the page reveals no accounts. Passkeys are the only reason the panel ships
> JavaScript at all — on exactly three paths; without JavaScript a note says
> password, code and recovery code work unchanged.*

---

## Mein Konto

`/konto`, für **jede** Rolle erreichbar. Zeigt Benutzername, Rolle, den Vorrat an
Wiederherstellungscodes (mit dem Knopf für neue) und die eigenen Passkeys (anlegen,
entfernen). **Nicht** möglich ist dort — und nirgends im Panel —, das eigene
Passwort zu ändern; das geht nur über einen Administrator (Konto neu anlegen)
oder von Hand auf der Maschine.

> *"Mein Konto" is reachable for every role: user name, role, remaining recovery
> codes with the button for new ones, and your passkeys (add, remove). Changing
> your own password is not possible there or anywhere in the panel; it takes an
> administrator (re-creating the account) or editing on the machine.*

---

## Sperre und Sitzung

| Merkmal | Wert |
|---|---|
| Fehlversuche | fünf je Adresse → **15 Minuten** gesperrt |
| Sitzung | **8 Stunden**, signiertes Cookie, `HttpOnly`, `Secure`, `SameSite=strict` |
| CSRF | eigenes Token je Sitzung, bei **jedem** Schreibzugriff geprüft |
| Rolle | wird bei **jeder** Anfrage frisch aus der Benutzerdatei gelesen — ein herabgestufter oder gelöschter Benutzer verliert seine Rechte sofort, nicht erst nach acht Stunden |
| Protokoll | jede Anmeldung, auch jede gescheiterte (mit dem eingetippten Namen, ohne zu sagen, welcher Teil falsch war) |
| Abmelden | `abmelden` oben rechts beendet die Sitzung |

> *Lockout and session: five failures per address lock it for 15 minutes; a
> session lasts eight hours in a signed, HttpOnly, Secure, SameSite=strict
> cookie; a per-session CSRF token is checked on every write; the role is re-read
> from the user file on every request, so a demoted or deleted user loses rights
> immediately; every login, including failed ones, is audited (with the name as
> typed, without saying which part was wrong); and "abmelden" ends the session.*

---

## Als App auf dem Telefon

Das Panel lässt sich installieren: **Android** über „Zum Startbildschirm
hinzufügen", **iOS** über *Teilen → Zum Home-Bildschirm*. Es öffnet sich dann
ohne Browserleiste, mit dem Platzwart-Zeichen als Symbol. Der eigentliche Gewinn
sind die **Passkeys**: Auf dem Telefon wird aus „App öffnen, sechs Ziffern
abtippen" ein Fingerabdruck — und das Panel ist genau das, wonach man unterwegs
greift: *Läuft der Server noch? Starte ihn neu.* Offline-Zwischenspeicher gibt es
bewusst nicht — eine Seite, deren Zweck der aktuelle Zustand ist, darf keinen
alten zeigen.

> *As a phone app: install the panel via "add to home screen" on Android or
> "Share → Add to Home Screen" on iOS; it opens without browser chrome, with the
> Platzwart mark as its icon. The real gain is passkeys — on a phone, "open the
> app, type six digits" becomes a fingerprint, and the panel is exactly what one
> reaches for on the go. There is deliberately no offline cache: a page whose
> purpose is current state must not show an old one.*
