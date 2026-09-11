Von einem leeren Debian 12 zum laufenden Panel. Die Einrichtung läuft in
**Stufen**; jede ist einzeln aufrufbar und darf mehrfach laufen. Ausführlich mit
allen Gründen: [`docs/02-installation.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/02-installation.md).

> *From a bare Debian 12 to a running panel. Setup runs in stages; each can be
> called on its own and re-run safely. Full detail with all the reasons is in
> `docs/02-installation.md`.*

**Geführt geht es einfacher:** `sudo install/assistent.sh` fragt jeden Wert ab,
prüft DNS-Token, Sicherungsziel und SSH-Schlüssel und ruft dann genau die Stufen
dieser Seite auf — Schritt für Schritt von der leeren Maschine an beschrieben
unter [Neueinrichtung](Neueinrichtung). Diese Seite ist der Weg von Hand.

> *Guided is easier: `sudo install/assistent.sh` asks for every value, checks the
> DNS token, backup target and SSH key and then calls exactly the stages on this
> page — described step by step from an empty machine on the Neueinrichtung page.
> This page is the manual path.*

---

## Was du brauchst

| Voraussetzung | Wozu | Prüfen |
|---|---|---|
| Debian 12 (bookworm), root | die Maschine | `. /etc/os-release; echo $VERSION_CODENAME` |
| öffentliche IPv4 **oder** `dns-01` | Spieler müssen hinkommen; Zertifikat | `curl -s https://api.ipify.org` |
| eine DNS-Zone bei Cloudflare | Namen für Panel und Spiele | Token mit *Zone / DNS / Bearbeiten*, nur die eigene Zone |
| ein Borg-Ziel, am besten über Tailscale | Sicherung | `ssh borg@<ziel> true` — oder `BORG_REPO=aus` |
| 50 GB frei, besser 100 | Spiele sind groß | `df -h /` |

Als Anhalt: 6 vCPU, 23,5 GiB RAM, 200 GB SSD tragen sieben Server gleichzeitig.

> *What you need: Debian 12 with root; a public IPv4 or the `dns-01`
> certificate path; a Cloudflare zone with a token limited to DNS editing in that
> zone; a Borg target, ideally over Tailscale, or `BORG_REPO=aus`; and 50 GB free,
> better 100. For scale: 6 vCPU, 23.5 GiB RAM and a 200 GB SSD carry seven
> servers at once.*

---

## Schritt 1 — Konfiguration ausfüllen

```bash
git clone https://github.com/Sparxx947/gameserver.git && cd gameserver
cp konfiguration.env.beispiel konfiguration.env
chmod 600 konfiguration.env
$EDITOR konfiguration.env
```

`konfiguration.env` ist die **einzige** Datei mit Standortdaten. Alle Skripte,
Units und Konfigurationsdateien im Repositorium tragen `@@PLATZHALTER@@`, die beim
Einbau aus dieser Datei gefüllt werden. Jeder Wert ist in der Vorlage erklärt;
alle sind Pflicht. Die Bedeutung jeder Variablen: [Konfiguration](Konfiguration).

**Bleibt ein Platzhalter übrig oder ist ein Wert leer oder unzulässig, bricht die
Einrichtung ab** — mit Absicht: Ein unersetztes `@@NAME@@` fiele sonst erst im
Betrieb auf, meist als leerer Wert an einer Stelle, an der ihn niemand sucht.

> *Step 1, fill in the configuration: clone, copy the template to
> `konfiguration.env`, restrict it to 0600 and edit it. It is the only file
> holding site data; every script, unit and config in the repository carries
> placeholders filled from it at install time. Every value is explained in the
> template and all are mandatory (see "Konfiguration"). A left-over placeholder,
> an empty or an invalid value aborts setup on purpose — otherwise it would
> surface only at runtime, as an empty value nobody thinks to look for.*

---

## Schritt 2 — DNS-Token hinlegen (empfohlen)

```bash
sudo sh -c "printf 'ANBIETER=cloudflare\nTOKEN=%s\n' '<token>' > /etc/dns-gameserver.conf"
sudo chmod 600 /etc/dns-gameserver.conf
```

Liegt der Token bereit, legt Stufe 25 den A-Eintrag `DNS_ZIEL` und den Namen des
Panels selbst an, **bevor** Stufe 40 das Zertifikat holt. Ohne Token muss der
Panel-Name vorher von Hand auf die Maschine zeigen — sonst scheitert das
Zertifikat, und Let's Encrypt sperrt Wiederholungen für Stunden.

> *Step 2, place the DNS token (recommended): with it, stage 25 creates the
> `DNS_ZIEL` A record and the panel name itself before stage 40 fetches the
> certificate. Without it, the panel name must point at the machine by hand
> beforehand, or the certificate fails and Let's Encrypt blocks retries for
> hours.*

---

## Schritt 3 — Einrichten

```bash
sudo install/einrichten.sh              # Stufen 10 bis 50 der Reihe nach
sudo install/einrichten.sh 30-panel     # oder eine einzelne Stufe
```

| Stufe | Was sie tut |
|---|---|
| **10 — Grundsystem** | Pakete, die Benutzer (`<admin>`, `panel`, `spiele` mit UID 4711), SSH-Härtung (Schlüssel, `MaxAuthTries 3`, von `sshd -t` geprüft), ufw (22 nur aus dem Admin-Netz, 80, 443, Tailnet), fail2ban, automatische Sicherheitsupdates |
| **20 — Docker** | Docker CE mit `compose`-Plugin aus dem Hersteller-Repositorium; **niemand** kommt in die Gruppe `docker` |
| **25 — DNS-Grundgerüst** | nur mit Token: legt `DNS_ZIEL` und den Panel-Namen an, **wenn sie fehlen**, und ändert nie einen vorhandenen Eintrag; setzt den `dns-ziel`-Zeitgeber |
| **30 — Panel** | Python-Umgebung, `app.py`, alle Werkzeuge, Katalog (mit anschließendem Katalog-Abgleich), Adress-, Mod- und Workshop-Dateien, sudo-Regel (vorher `visudo -c`), alle Units und Zeitgeber, der erste Benutzer, Titelbilder |
| **40 — Caddy und Terminal** | Caddy (bei `dns-01` ein eigener Bau mit DNS-Modul), ttyd 1.7.7; die Caddyfile wird vor dem Laden mit `caddy validate` geprüft |
| **50 — Sicherung** | Borg, Passphrase, Ausschlussliste, beide Sicherungs-Timer und ein **echter Probelauf**, der angesehen wird — scheitert er, bricht die Stufe ab; bei `BORG_REPO=aus` nur Ausschlussliste und abgeschaltete Units |

Jede Stufe sichert eine vorhandene Zieldatei vor dem Überschreiben nach
`<datei>.vor-<datum>`. Am Ende von Stufe 30 erscheint **einmal** die
Erstanmeldung:

```
   Erstanmeldung / initial login
     https://<panel>/
     Benutzer / user:  <admin>
     Passwort / pass:  <16 Zeichen, hier einmalig sichtbar>
```

Notieren — gespeichert wird nur der Argon2id-Hash. Das TOTP-Geheimnis wird
**nicht** ausgegeben; es wird beim ersten Anmelden im Browser eingerichtet.

> *Step 3, set up: run all stages or a single one. Stage 10 sets up packages,
> users (the admin, `panel`, `spiele` with UID 4711), SSH hardening checked by
> `sshd -t`, ufw, fail2ban and unattended security updates; stage 20 installs
> Docker CE and puts nobody in the docker group; stage 25 (only with the token)
> creates the missing DNS records and never changes existing ones; stage 30
> installs the panel, every tool, the catalogue followed by the catalogue sync,
> the address, mod and Workshop files, the sudo rule after `visudo -c`, all units
> and timers, the first user and the artwork; stage 40 installs Caddy (a custom
> build for `dns-01`) and ttyd, validating the Caddyfile first; stage 50 sets up
> Borg with a real test run that aborts the stage on failure. Every stage backs
> up an existing target to `<file>.vor-<date>`. The initial login is printed once
> at the end of stage 30 — note it, only the hash is stored; the TOTP secret is
> never printed and is enrolled in the browser on first login.*

---

## Schritt 4 — Die handgepflegten Server (optional)

```bash
sudo install/60-spiele.sh                          # zeigt die Liste
sudo install/60-spiele.sh teamspeak enshrouded palworld
```

Verfügbar: `enshrouded`, `foundry`, `palworld`, `satisfactory`, `teamspeak`,
`windrose`. Je Stack werden frische Passwörter gewürfelt, die compose-Datei
geschrieben (`0600 root`) und das Datenverzeichnis angelegt. Ein schon
eingerichteter Stack wird übersprungen — sonst wären alle Passwörter neu.
Palworld bekommt dabei seinen Neustart-Zeitgeber gegen das Speicherleck. Alle
anderen Spiele kommen später mit einem Klick aus dem [Spielekatalog](Spielekatalog).

> *Step 4, the hand-maintained servers (optional): six stacks are available.
> Each gets fresh passwords, a 0600 compose file and its data directory; an
> existing stack is skipped, or every password would change. Palworld also gets
> its restart timer against the memory leak. Every other game comes later with
> one click from the catalogue.*

---

## Schritt 5 — DNS-Namen je Spiel (optional)

```bash
sudo install/70-dns.sh
```

Legt für jeden vorhandenen Stack einen CNAME `<name>.<zone>` auf `DNS_ZIEL` an
und prüft, dass keiner hinter Cloudflares Proxy steht (der kann nur HTTP, ein
Spielport dahinter wäre tot). Katalogspiele bekommen ihren Namen später beim
Installieren von selbst.

> *Step 5, DNS names per game (optional): creates a CNAME per existing stack
> pointing at `DNS_ZIEL` and verifies none is proxied — Cloudflare's proxy only
> speaks HTTP, so a game port behind it would be dead. Catalogue games get their
> name automatically at install time.*

---

## Schritt 6 — Nachprüfen

```bash
cat /etc/gameserver-version
systemctl is-active panel caddy ttyd docker fail2ban
systemctl list-timers --no-pager | grep -E 'sicherung|einrichtung|platzwart|spieler|kanal|autoupdate'
curl -sI https://<panel>/ | head -3            # 200 oder 303
curl -sI https://<panel>/status | head -1      # 200, ohne Anmeldung
spiele-sicherung --selbsttest && platzwart-wache --selbsttest
```

Vom Arbeitsrechner aus: `werkzeuge/abgleich.sh <ziel>` muss ohne Abweichung
durchlaufen. Weiter geht es mit [Nach der Installation](Nach-der-Installation).
Eine vollständige Prüfliste für einen Neuaufbau ist
[`ABNAHME.md`](https://github.com/Sparxx947/gameserver/blob/main/ABNAHME.md).

> *Step 6, verify: version stamp, services active, every timer scheduled, panel
> and status page answering over HTTPS, the self-tests green, and from the
> workstation `werkzeuge/abgleich.sh <target>` without deviation. Continue with
> "Nach der Installation"; the full acceptance list for a rebuild is
> `ABNAHME.md`.*

---

## Rückweg

Einzelne Dateien: die `.vor-<datum>`-Kopie zurückkopieren. Alles:
`werkzeuge/rueckbau.sh <ziel>` — ohne `--wirklich` nur ein Plan, mit
`--wirklich` fragt es nach dem Namen des Ziels. Borg-Repositorium und Passphrase
fasst es nie an. Siehe [Betrieb und Wartung](Betrieb-und-Wartung#rückbau).

> *The way back: single files via their `.vor-<date>` copy; everything with
> `werkzeuge/rueckbau.sh`, which only plans without `--wirklich` and then asks
> for the target's name. It never touches the Borg repository or passphrase.*
