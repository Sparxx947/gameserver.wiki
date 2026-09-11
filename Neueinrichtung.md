Von **nichts** — kein Server, keine Domain, keine Sicherung — bis zum laufenden
Platzwart. Die Arbeit auf der Maschine übernimmt der **Assistent**
`install/assistent.sh`: Er fragt alles ab, prüft Zugänge und Voraussetzungen,
zeigt eine Zusammenfassung und richtet erst nach der Bestätigung ein. Die
vollständige Anleitung mit allen Gründen:
[`docs/11-neueinrichtung.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/11-neueinrichtung.md).
Wer lieber jeden Schritt einzeln geht: [Installation](Installation).

> *From **nothing** — no server, no domain, no backup — to a running Platzwart.
> The work on the machine is done by the **assistant** `install/assistent.sh`: it
> asks for everything, checks access and prerequisites, shows a summary and sets
> up only after confirmation. The complete guide with all the reasons is
> `docs/11-neueinrichtung.md`; the step-by-step manual path is on the
> Installation page.*

---

## Der Weg in acht Schritten

| # | Schritt | Wo | Pflicht? |
|---|---|---|---|
| 1 | Maschine besorgen: **Debian 12**, echte VM (KVM) oder Hardware, öffentliche IPv4 | Anbieter | ja |
| 2 | **Domain** mit eigener Zone; **DNS-Token** (Cloudflare, Vorlage „Edit zone DNS", nur die eigene Zone) | DNS-Anbieter | Domain ja, Token empfohlen |
| 3 | **Sicherungsziel**: zweiter Rechner mit Borg 1.x, eigenem Benutzer, am besten im selben Tailnet | zweiter Rechner | empfohlen |
| 4 | zwei **Discord-Webhooks** (Störungen, Mitteilungen) in privaten Kanälen | Discord | nein |
| 5 | **SSH-Schlüssel** auf dem eigenen Rechner (`ssh-keygen -t ed25519`) | eigener Rechner | ja |
| 6 | Repositorium holen, **tmux** starten | Maschine | ja |
| 7 | `sudo install/assistent.sh` | Maschine | ja |
| 8 | Erstanmeldung, zweiter Faktor, Passphrase außer Haus, Abnahme | Panel, Arbeitsrechner | ja |

> *Eight steps: a Debian 12 machine (real VM or hardware, public IPv4); a domain
> with its own zone and a DNS token (Cloudflare template "Edit zone DNS", your
> zone only); a backup target — a second machine with Borg 1.x, its own user,
> ideally in the same tailnet; two Discord webhooks in private channels
> (optional); an SSH key on your own computer; fetch the repository and start
> tmux; run the assistant; then first login, second factor, passphrase off-site
> and acceptance.*

---

## Die Maschine

| Mittel | Untergrenze | Empfehlung |
|---|---|---|
| Betriebssystem | Debian 12 „bookworm", frisch | minimal, ohne Panel des Anbieters |
| Arbeitsspeicher | 8 GB | 16–32 GB — jedes Spiel nennt seinen Bedarf, gestartet wird nur mit 2 GB Rest |
| Platte | 50 GB frei (unter 30 GB bricht der Assistent ab) | 100 GB und mehr, SSD |
| Prozessor | 4 Kerne | 6 und mehr, hoher Takt |
| Adresse | eine öffentliche IPv4, fest oder wechselnd | fest |

Als Anhalt: 6 vCPU, 23,5 GiB, 200 GB SSD tragen sieben Server gleichzeitig.
**Kein Container** (LXC/OpenVZ) — Docker braucht einen eigenen Kernel. **Hinter
CGNAT** sind Spielserver von außen nicht erreichbar. Filtert der Anbieter vor der
Maschine, müssen dort 22, 80, 443/tcp und die Spielports offen sein. Die
**Notfallkonsole** des Anbieters einmal finden — sie ist der Rückweg, wenn man
sich per SSH aussperrt.

> *The machine: fresh Debian 12; RAM from 8 GB, 16–32 recommended (each game
> states its need, and it only starts with 2 GB to spare); disk from 50 GB free
> (below 30 GB the assistant aborts), 100+ recommended; 4+ cores, 6+ recommended,
> high clock; one public IPv4, fixed or changing. For scale: 6 vCPU, 23.5 GiB and
> a 200 GB SSD carry seven servers. No container — Docker needs its own kernel;
> behind CGNAT game servers are unreachable; a provider firewall needs 22, 80,
> 443/tcp and the game ports open. Find the provider's emergency console once —
> it is the way back if SSH locks you out.*

---

## Auf der Maschine

```bash
apt-get update && apt-get install -y git tmux
git clone https://github.com/Sparxx947/gameserver.git /root/platzwart
cd /root/platzwart
tmux new -s einrichtung        # reißt SSH ab, läuft es weiter: tmux attach -t einrichtung
sudo install/assistent.sh
```

| Aufruf | Wirkung |
|---|---|
| `sudo install/assistent.sh` | fragt, prüft, fasst zusammen, richtet nach Bestätigung ein |
| `install/assistent.sh --nur-konfiguration` | schreibt nur `konfiguration.env` (als root auch die Zugangsdateien) — auch ohne root, etwa zum Vorbereiten |
| `install/assistent.sh --selbsttest` | prüft die Regeln des Assistenten mit festen Beispielen |

**Bedienung:** Eckige Klammern zeigen die Vorgabe, Eingabe übernimmt sie;
Auswahl per Nummer, Ja/Nein mit `j`/`n`; Geheimnisse **ohne Echo**. Jede Eingabe
wird geprüft und bei Fehlern neu gefragt. Eine vorhandene `konfiguration.env`
liefert die Vorgaben. Strg+C bricht ab — vor der Bestätigung ist nichts
eingerichtet.

> *On the machine: install git and tmux, clone to `/root/platzwart`, start tmux
> (if SSH drops the run continues; `tmux attach` brings it back), run the
> assistant. `--nur-konfiguration` writes only the configuration (as root also
> the credential files), also without root; `--selbsttest` checks its rules.
> Square brackets show the default, Enter accepts it; choices by number, yes/no
> with `j`/`n`; secrets without echo; every input is validated and re-asked on
> error; an existing configuration supplies the defaults; Ctrl+C aborts, and
> nothing is set up before confirmation.*

---

## Die drei Wege

| Wahl | Wann | Am Ende |
|---|---|---|
| **1 Neueinrichtung** | leere Maschine | Stufen 10–50, handgepflegte Server, DNS-Namen, gewählte Katalogspiele |
| **2 Wiederaufbau** | alte Maschine verloren, Sicherung nicht | Stufen 10–40, Zurückspielen, Stufe 50 — siehe unten |
| **3 nur Konfiguration** | vorbereiten | nur `konfiguration.env` und Zugangsdateien |

> *Three paths: new install (stages 10–50, hand-maintained servers, DNS names,
> chosen catalogue games); rebuild when the machine is lost but the backup is not
> (stages 10–40, restore, stage 50); configuration only.*

---

## Was er fragt und prüft

| Abschnitt | Fragen | Prüfung |
|---|---|---|
| Vorab | — | Debian 12, Speicher, Platte, schon eingerichtet?, fehlende Werkzeuge (Angebot zur Installation), SSH ohne tmux?, Internet |
| Namen | Zone, `gs.<zone>`, `panel.<zone>`, Weltname | Form, in der Zone, Weltname ohne Leerzeichen |
| Adresse | gemessen / andere feste / `dynamic` | IPv4; Abweichung von der gemessenen wird angesagt |
| DNS | Cloudflare, Hetzner oder keiner; Token **unsichtbar**; Wildcard? | Token sieht die Zone beim Anbieter; ohne Token: zeigen die Namen hierher? |
| Zertifikat | `http-01` oder `dns-01` | `dns-01` nur mit Cloudflare-Token |
| Zugang | Admin-Benutzer; SSH von dieser Adresse / einer Adresse oder einem Netz / überall; Passwort- und root-Anmeldung | **Warnung, wenn die eigene Verbindung danach nicht mehr passt** |
| Aussperrschutz | öffentlicher Schlüssel, Passwort für `sudo` | **Schlüssel ist Pflicht, wenn es sonst keinen Weg hinein gäbe**; nur öffentliche Schlüssel |
| Sicherung | Borg-Ziel oder aus | Tailscale (Angebot zur Installation), root-Schlüssel wird angelegt und **gezeigt**, dann Verbindung, **Host-Schlüssel** und Zustand des Repositoriums |
| Meldungen | zwei Webhooks | Form; auf Wunsch Testnachricht |
| Server | handgepflegte Server, Katalogspiele (`?wort` sucht), DNS-Namen | Nummern, Schlüssel im Katalog |

**SSH-Zugang** — `ADMIN_IP` ist die ufw-Regel, `ADMIN_NETZ` allein die
Ausnahmeliste von fail2ban:

| Wahl | `ADMIN_IP` | `ADMIN_NETZ` |
|---|---|---|
| nur diese Adresse | die Adresse der laufenden Verbindung | dieselbe `/32` |
| Adresse oder Netz | die eingegebene | dieselbe |
| überall | `0.0.0.0/0` | `127.0.0.1/32` — **nie** `0.0.0.0/0`, sonst sperrt fail2ban niemanden |

**Warum der Host-Schlüssel:** Stufe 50 spricht den Sicherungsserver im
`BatchMode` an; auf einer frischen Maschine ist sein Host-Schlüssel unbekannt,
und `borg init` scheiterte genau daran. Der Assistent bestätigt ihn vorher.

> *What it asks and checks: pre-checks; names (form, inside the zone, world name
> without spaces); address (IPv4, deviation from the measured one announced);
> DNS provider and invisible token (checked against the zone; without a token,
> whether the names point here); certificate (`dns-01` only with Cloudflare);
> access — admin user, SSH from this address / an address or network /
> everywhere, password and root login, with a warning if your current connection
> would no longer fit; lockout guard — a public key is mandatory if there would
> otherwise be no way in, plus a sudo password; backup — Tailscale, a root key
> created and shown, then connection, host key and repository state; webhooks
> with optional test; servers and catalogue games. SSH access: ADMIN_IP is the
> ufw rule, ADMIN_NETZ only fail2ban's exception list — with "everywhere"
> ADMIN_IP is `0.0.0.0/0` and ADMIN_NETZ `127.0.0.1/32`, never `0.0.0.0/0`. The
> host key matters because stage 50 uses BatchMode and `borg init` failed on the
> unknown key on a fresh machine.*

---

## Nach der Bestätigung

1. `konfiguration.env` aus der Vorlage — Erklärungen bleiben, nur die Werte
   ändern sich, vorher gesichert, `0600`, mit Gegenprobe.
2. `/etc/dns-gameserver.conf`, `/etc/platzwart-melden.conf` (`0600 root`).
3. Admin-Benutzer wie in Stufe 10, dazu Schlüssel und Passwort (`chpasswd` über
   stdin).
4. `install/einrichten.sh --ja` — Stufen 10–50.
5. Stufe 60, auf Wunsch Start; Stufe 70; Katalogspiele über
   `panel-aktion installieren` (Passwörter bleiben im Panel).
6. Schlussseite: **Erstanmeldung noch einmal**, Adressen, was noch zu tun ist,
   auf Wunsch einmal die Borg-Passphrase.

Protokoll: `/root/platzwart-einrichtung-<zeit>.log` (`0600`), **Passwörter schon
beim Schreiben geschwärzt**. Scheitert eine Stufe: Ursache beheben, Assistent neu
starten — die Antworten sind Vorgaben, die Stufen wiederholbar.

**Schon vor der Bestätigung** geschieht nur, was die Prüfungen brauchen: auf
Nachfrage Werkzeuge und Tailscale installieren; ohne Nachfrage einen
root-Schlüssel anlegen (wenn keiner da ist) und den Host-Schlüssel des
Sicherungsservers merken.

> *After confirmation: the configuration from the template (explanations kept,
> backed up, 0600, cross-checked); the two credential files; the admin user as
> stage 10 would create it, with key and password via chpasswd on stdin;
> stages 10–50; stage 60 with optional start, stage 70, catalogue games through
> `panel-aktion installieren`; a final page repeating the initial login, the
> addresses, what is left and optionally the passphrase. The log under /root is
> 0600 and redacted as it is written. If a stage fails, fix and rerun. Before
> confirmation only what the checks need happens: tools and Tailscale on request,
> a root key and the backup server's host key without asking.*

---

## Wiederaufbau aus der Sicherung

Braucht: Adresse des Repositoriums, **Passphrase**, Zugang zum Sicherungsserver
für den **neuen** root-Schlüssel (der Assistent zeigt ihn), und dieselbe
`PANEL_DOMAIN`, wenn Passkeys weiter gelten sollen.

| Kommt zurück | aus |
|---|---|
| alle compose-Dateien mit Passwörtern, `panel.json` der Katalogserver | `config-…` |
| Benutzer, zweite Faktoren, Passkeys, Wiederherstellungscodes, Protokoll, Integrationen, Zugangsdaten | `panel-…` |
| jeder Spielstand | `<server>-…` |
| auf Rückfrage DNS-Token und Webhooks | `etc-…` |

**Nicht** zurück: Auto-Update- und Leerlauf-Listen (`/var/lib`, in keinem Archiv)
und `konfiguration.env` (wird neu gefragt). Spielstände sind höchstens 15
Minuten alt, Konfiguration und Panel-Daten vom Vollauf um 4 Uhr.

Gewählt wird je Präfix das **neueste Archiv vor dem Start** des Assistenten.
Reihenfolge: Stufen 10–40 → Zurückspielen (von `/`) → `katalog-abgleich` →
Stufe 60 für handgepflegte Server → **Stufe 50 erst jetzt** (sonst sicherte ihr
Probelauf eine leere Maschine) → Start → Stufe 70.

> *Rebuild needs the repository address, the passphrase, access to the backup
> server for the new root key, and the same PANEL_DOMAIN for passkeys to keep
> working. Coming back: compose files and catalogue metadata (`config-…`), users
> with second factors, passkeys, recovery codes, audit log, integrations and
> credentials (`panel-…`), every save, and on request DNS token and webhooks
> (`etc-…`). Not coming back: the auto-update and idle lists and the
> configuration file. Saves are at most 15 minutes old, configuration and panel
> data from the 4 a.m. full run. Per prefix the newest archive before the
> assistant's start is taken. Order: stages 10–40, restore from `/`,
> catalogue sync, stage 60 for hand-maintained servers, stage 50 only now (its
> test run would otherwise back up an empty machine), start, stage 70.*

---

## Danach

* Anmelden, **zweiten Faktor** einrichten, **zehn Wiederherstellungscodes**
  aufheben — [Anmeldung & Konto](Anmeldung-und-Konto).
* **`/root/.borg-passphrase` außer Haus** — ohne sie ist jede Sicherung wertlos.
* Integrationen, Auto-Update, Leerlauf, Freigaben — [Nach der Installation](Nach-der-Installation).
* Arbeitsrechner: eigener Klon, `konfiguration.env` kopieren (nie einchecken),
  `werkzeuge/abgleich.sh <ziel>` → 0 Abweichungen.
* Abnahme nach [`ABNAHME.md`](https://github.com/Sparxx947/gameserver/blob/main/ABNAHME.md).

**Ehrlich festgehalten:** Fragen, Prüfregeln, Konfiguration, Benutzer/Schlüssel/
Passwort, Protokoll und der ganze Wiederaufbau bis zum Zurückspielen sind in
einem frischen Debian-12-Container durchgelaufen, die Stufen dort als Attrappe.
Ein vollständiger Lauf auf einer echten, frischen Maschine steht noch aus.

> *Afterwards: log in, enrol the second factor, keep the ten recovery codes; put
> the Borg passphrase off-site; integrations, auto-update, idle, releases (see
> "Nach der Installation"); a workstation clone with a copy of the configuration
> and a clean comparison; acceptance per ABNAHME.md. Stated plainly: questions,
> rules, configuration, user/key/password, log and the whole rebuild up to the
> restore ran in a fresh Debian 12 container with the stages stubbed; a complete
> run on a real fresh machine is still outstanding.*
