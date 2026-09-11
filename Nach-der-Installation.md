Die Einrichtung legt bewusst **kein Geheimnis an, das von außen kommt** — keinen
Discord-Webhook, keinen Bot, keinen Steam-Schlüssel. Diese Seite führt durch
alles, was danach von Hand bleibt. Nur Schritt 1 ist Pflicht.

> *Setup deliberately creates no secret that comes from outside — no Discord
> webhook, no bot, no Steam key. This page walks through everything that remains
> manual afterwards; only step 1 is mandatory.*

---

## 1 — Erste Anmeldung (Pflicht)

1. `https://<panel>/` öffnen, Benutzer und Startpasswort aus Stufe 30 eingeben.
2. Das Panel führt auf **Zwei-Faktor einrichten** mit einem QR-Code. Mit einer
   Authenticator-App scannen (Aegis, Google Authenticator, Microsoft
   Authenticator, 1Password …), den sechsstelligen Code eingeben.
3. Danach zeigt das Panel **einmal** zehn **Wiederherstellungscodes**.
   Ausdrucken oder in den Passwortmanager — sie sind der Weg hinein, wenn das
   Telefon weg ist.
4. Optional unter **Mein Konto** einen **Passkey** anlegen (Fingerabdruck,
   Windows Hello, Sicherheitsschlüssel).

Einzelheiten: [Anmeldung und Konto](Anmeldung-und-Konto).

> *First login (mandatory): open the panel, enter the user and initial password
> from stage 30, scan the QR code with an authenticator app and enter the code,
> then store the ten recovery codes shown once — they are the way in when the
> phone is gone. Optionally add a passkey under "Mein Konto".*

---

## 2 — Weitere Benutzer

Unter **Benutzer** (nur `admin`): Name (nur Buchstaben und Ziffern, höchstens 20
Zeichen), Startpasswort (mindestens 10 Zeichen) und Rolle wählen — `bedienen`,
`verwalten` oder `admin`. Das Startpasswort gibst du selbst weiter; den zweiten
Faktor richtet jeder bei seiner ersten Anmeldung **selbst** ein, du siehst ihn
nie. Siehe [Rollen und Benutzer](Rollen-und-Benutzer).

> *Further users (admin only): name, initial password and role. You hand over
> the initial password yourself; everybody enrols their own second factor at
> their first login, and you never see it.*

---

## 3 — Meldungen nach Discord

Damit Störungen von selbst ankommen, braucht Platzwart zwei Discord-Webhooks —
einen für Störungen, einen für Mitteilungen:

1. In Discord je Kanal: *Kanal bearbeiten → Integrationen → Webhooks → Neuer
   Webhook*, URL kopieren.
2. Auf der Maschine als root:
   ```bash
   install -m 600 -o root -g root /dev/null /etc/platzwart-melden.conf
   $EDITOR /etc/platzwart-melden.conf
   ```
   ```
   WEBHOOK_STOERUNG=https://discord.com/api/webhooks/<id>/<token>
   WEBHOOK_MELDUNG=https://discord.com/api/webhooks/<id>/<token>
   ```
3. Prüfen: `platzwart-melden --test` schickt in beide Kanäle und weist nach, dass
   eine falsche URL erkennbar scheitert.

**Die URL ist das Geheimnis** — wer sie hat, kann in den Kanal schreiben. Deshalb
`0600 root`, und deshalb legt die Einrichtung die Datei nicht an. Fehlt sie,
meldet Platzwart schlicht nichts. Siehe [Meldungen nach Discord](Meldungen-nach-Discord).

> *Discord notifications: create two webhooks (faults and notices), write them
> into `/etc/platzwart-melden.conf` as root with mode 0600, and test with
> `platzwart-melden --test`, which posts to both channels and proves that a bad
> URL fails visibly. The URL is the secret — whoever has it can post — hence
> 0600 root and no automatic creation; without the file nothing is reported.*

---

## 4 — Integrationen im Panel

Unter **Integrationen** (nur `admin`):

| Was | Wozu | Woher |
|---|---|---|
| **Steam-Web-API-Schlüssel** | Workshop-Suche und Größen der Workshop-Elemente | `steamcommunity.com/dev/apikey` |
| **TeamSpeak-ServerQuery-Zugang** | ein Kanal je Server auf TeamSpeak | Benutzer `serveradmin`, Passwort aus **Zugangsdaten** (TeamSpeak) |
| **Discord-Bot** (Token, Server-ID) | Text- und Sprachkanal je Server | Discord-Entwicklerportal; der Bot braucht „Kanäle verwalten" |

Jeder Zugang wird beim Speichern beim fremden Dienst **geprüft**; ein
abgelehnter wird nicht gespeichert. Angezeigt wird nie der Wert. Danach die
Kanäle je Dienst **einschalten** und Oberkanal bzw. Kategorie und Namensmuster
wählen. Siehe [Integrationen](Integrationen) und
[Kanäle auf TeamSpeak und Discord](Kanaele-TeamSpeak-Discord).

> *Integrations (admin only): the Steam Web API key for Workshop search and
> sizes, the TeamSpeak ServerQuery login for a channel per server, and the
> Discord bot token and server id for text and voice channels (the bot needs
> "manage channels"). Every credential is verified with the outside service
> when saved and never displayed. Then switch the channels on per service and
> choose the parent channel or category and the name pattern.*

---

## 5 — Je Server einschalten, was gewünscht ist

Auf der **Einstellungsseite** jedes Servers (Rolle `verwalten`):

* **autoupdate an** — nächtliche Updates, nur wenn gesichert werden kann und
  niemand spielt ([Automatische Updates](Automatische-Updates));
* **leerlauf an** — schlafen legen, wenn leer; wecken beim Beitritt
  ([Leerlauf und Aufwecken](Leerlauf-und-Aufwecken));
* bei Minecraft und TeamSpeak: **Port freigeben** — ohne Beitrittspasswort
  bleibt ihr Port sonst zu ([Server-Einstellungen](Server-Einstellungen#freigabe)).

Alle drei sind **aus per Voreinstellung** und gelten **je Server** — eine
Automatik, die alles auf einmal betrifft, ist die, die man später nicht mehr
zuordnen kann.

> *Per server, switch on what is wanted on its settings page: nightly
> auto-update, idle sleep, and for Minecraft and TeamSpeak releasing the port,
> which otherwise stays closed without a join password. All three are off by
> default and per server — an automation affecting everything at once is the one
> nobody can attribute later.*

---

## 6 — Passphrase außer Haus

`/root/.borg-passphrase` ist der **einzige** Schlüssel zum Sicherungs-
Repositorium. Geht die Maschine verloren — genau dafür gibt es die Sicherung —,
ist ein verschlüsseltes Repositorium ohne sie wertlos. Eine Kopie in den
Passwortmanager oder auf Papier.

> *Keep the passphrase off the machine: it is the only key to the backup
> repository, and when the machine is lost — exactly what backups are for — an
> encrypted repository without it is worthless. Put a copy in a password manager
> or on paper.*
