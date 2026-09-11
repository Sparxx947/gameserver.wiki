Ports, Firewall, SSH, Zertifikat und DNS-Namen. Ausführlich:
[`docs/06-netz-dns-firewall.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/06-netz-dns-firewall.md).

> *Ports, firewall, SSH, certificate and DNS names.*

---

## Docker geht an ufw vorbei

`ufw status` zeigt nur vier Regeln — 22, 80, 443 und das Tailnet —, und trotzdem
sind Spielports erreichbar. Das ist **die Bauweise von Docker**: Es trägt seine
Portfreigaben als DNAT-Regeln ein, die **vor** den ufw-Ketten greifen.

* Spielports stehen deshalb **bewusst nicht** in ufw — eine Regel, die nichts
  bewirkt, täuscht.
* Ports gehen **mit dem Container** auf und zu.
* Einen Port schließt man in der **compose-Datei**, nicht in ufw.
* Nur lokal erreichbar: dreiteilige Angabe `127.0.0.1:8080:8080/tcp`.
* Katalogspiele bekommen ihre öffentlichen Ports erst **nach dem Passwort**.
* Einzige Ausnahme: der **Leerlauf** — während ein Server schläft, lauscht systemd
  auf dem Wirt, und dafür gibt es für die Dauer des Schlafs eigene ufw-Regeln.

> *Docker bypasses ufw: ufw shows only four rules, yet game ports are reachable,
> because Docker's DNAT rules apply before ufw's chains. Game ports are
> deliberately absent from ufw, open and close with the container, are closed in
> the compose file, can be bound locally with the three-part form, and for
> catalogue games are published only after the password. The one exception is
> idle sleep, which adds ufw rules while systemd holds the ports.*

---

## Ports der Maschine

| Port | Wo | Dienst |
|---|---|---|
| 22 | öffentlich, ufw nur aus `ADMIN_IP` | SSH, Schlüssel (Vorgabe) |
| 80 | öffentlich | Caddy, Zertifikat (`http-01`) |
| 443 | öffentlich | Panel, Terminal, Statusseite |
| 8099, 7681 | `127.0.0.1` | Panel, ttyd |
| 10011 | `127.0.0.1` | TeamSpeak-ServerQuery |
| Spielports | öffentlich, von Docker | je Server |
| Verwaltungsports | `127.0.0.1` | RCON, Webkonsolen — bei Bedarf per SSH-Tunnel (`ssh -L 10011:127.0.0.1:10011 <maschine>`) |

> *Machine ports: SSH from the admin address, 80 for the certificate, 443 for
> panel, terminal and status page, the panel, ttyd and TeamSpeak's ServerQuery on
> localhost, game ports published by Docker, and management ports on localhost,
> reachable through an SSH tunnel when needed.*

---

## SSH und fail2ban

`/etc/ssh/sshd_config.d/99-gameserver.conf` aus dem Repositorium: Passwortanmeldung
(`PasswordAuthentication` **und** `KbdInteractiveAuthentication` gemeinsam) und
root-Login aus `konfiguration.env`, Vorgabe **nur Schlüssel**, dazu
`MaxAuthTries 3`. Eine Datei, die `sshd -t` ablehnt, wird zurückgenommen.
**fail2ban:** drei Fehlversuche in einer Stunde → 48 Stunden gesperrt, das
Admin-Netz und der Tailscale-Bereich nie. Der Rückweg, wenn man sich aussperrt:
das **Tailnet**.

> *SSH hardening from the repository: password auth (both directives together)
> and root login from the configuration, key-only by default, `MaxAuthTries 3`,
> rolled back if `sshd -t` refuses it. fail2ban bans for 48 hours after three
> failures in an hour, never the admin network or the Tailscale range. The way
> back after a lockout is the tailnet.*

---

## Das Zertifikat

| | `http-01` (Vorgabe) | `dns-01` |
|---|---|---|
| Wer ruft wen | Let's Encrypt die Maschine auf Port 80 | Caddy die DNS-API |
| eingehender Port | 80 | **keiner** |
| Caddy | aus dem Paket | eigener Bau mit DNS-Modul unter `/usr/local/bin` |

`dns-01` braucht keinen eingehenden Port — für Maschinen hinter CGNAT oder ohne
eigene Portweiterleitung. Der Token bleibt in `/etc/dns-gameserver.conf` und kommt
nicht ins Journal (der Debian-Schalter `--environ` wird entfernt). Bisher nur
gegen Cloudflare geprüft.

> *The certificate: `http-01` (default) has Let's Encrypt call the machine on port
> 80; `dns-01` has Caddy call the DNS API and needs no inbound port at all — for
> machines behind CGNAT — with a custom Caddy build. The token stays in its file
> and out of the journal. Only tested against Cloudflare so far.*

---

## DNS-Namen

Ein **CNAME je Spiel** auf **einen einzigen A-Eintrag**:

```
valheim.<zone>   CNAME  gs.<zone>   (dns-only)
palworld.<zone>  CNAME  gs.<zone>   (dns-only)
gs.<zone>        A      <öffentliche IPv4>
```

Zieht der Server um, ist genau **ein** Eintrag zu ändern. Katalogspiele bekommen
ihren Namen beim Installieren, handgepflegte über Stufe 70; beim Entfernen wird er
auf beiden Wegen gelöscht (nach dem Entfernen, damit ein abgebrochenes Entfernen
den Server nicht ohne Namen zurücklässt). Kein Spielname darf hinter Cloudflares
**Proxy** stehen — der kann nur HTTP, ein Spielport dahinter ist tot;
`dns-pflegen pruefen` meldet solche Einträge.

**Nie per `dig` prüfen, ob ein Eintrag existiert** — ein Wildcard in der Zone
beantwortet jeden erfundenen Namen. `dns-pflegen` fragt nur die API und löscht nur
Einträge, die wirklich auf `DNS_ZIEL` zeigen.

> *DNS names: one CNAME per game onto a single A record, so moving the server
> changes one record. Catalogue games get their name at install time,
> hand-maintained ones via stage 70; removal deletes it on both paths, after the
> removal itself. No game name may sit behind Cloudflare's proxy, which only
> speaks HTTP; `dns-pflegen pruefen` reports such records. Never check existence
> with `dig` — a wildcard answers every made-up name; the tool asks only the API
> and deletes only records that really point at `DNS_ZIEL`.*

---

## Wechselnde Adresse

Mit `SERVER_IPV4=dynamic` misst die Maschine **alle fünf Minuten** ihre öffentliche
IPv4 (`dns-ziel.timer`) und schreibt sie in den A-Eintrag — die Spiel-CNAMEs
folgen von selbst, keiner wird angefasst. Die Adresse kommt **nie aus einer
Quelle**: drei unabhängige Stellen werden gefragt, zwei müssen übereinstimmen;
Adressen aus `100.64.0.0/10` (Provider-NAT oder Tailscale) werden verworfen, und
die Messung läuft erzwungen über IPv4. Der A-Eintrag hat TTL 60, damit die Welt
schnell folgt.

Mit einer **festen** Adresse bleibt der A-Eintrag Handarbeit — er ist dann der
einzige Ort mit der Adresse und gehört einem Menschen. Ein DNS-Name in
`SERVER_IPV4` bricht die Einrichtung ab: Aus diesem Wert entsteht kein Eintrag.

> *Changing address: with `SERVER_IPV4=dynamic` the machine measures its public
> IPv4 every five minutes and writes it into the A record; the game CNAMEs follow
> by themselves. The address never comes from one source — three services are
> asked and two must agree, carrier-NAT/Tailscale addresses are discarded, and
> the measurement is forced over IPv4; the record has TTL 60. With a fixed address
> the A record stays manual. A hostname in `SERVER_IPV4` aborts setup, since no
> record is derived from it.*

---

## Weitere DNS-Anbieter

Umgesetzt: **Cloudflare** (im Betrieb) und **Hetzner** (nach Dokumentation, noch
nicht gegen eine echte Zone gelaufen). Ein weiterer Anbieter ist eine Klasse mit
fünf Methoden und ein Eintrag — die Regeln, wann angelegt, geändert oder in Ruhe
gelassen wird, stehen einmal für alle. Die Abnahme gegen eine echte Zone ist
**ein** Befehl: `werkzeuge/dns-abnahme.sh`.

> *Further DNS providers: Cloudflare in production, Hetzner written from the docs
> but not yet run against a real zone. Another provider is one class with five
> methods and one entry — the rules for creating, changing or leaving records are
> written once for all. Acceptance against a real zone is one command.*
