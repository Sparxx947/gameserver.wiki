Zu jedem ungewöhnlichen Detail gibt es eine Entscheidung: **was naheliegend
gewesen wäre, und warum es anders gebaut ist** — meist wegen eines konkreten
Fehlschlags. Hier jede in zwei Sätzen; der volle Wortlaut steht in
[`docs/10-entscheidungen.md`](https://github.com/Sparxx947/gameserver/blob/main/docs/10-entscheidungen.md).

> *Every unusual detail has a decision behind it: what would have been obvious,
> and why it is built differently — usually because of a concrete failure. Each
> in two sentences here; the full text is in the decision log.*

---

## Rechte und Aufbau

| | Entscheidung | Warum |
|---|---|---|
| **E1** | Die Oberfläche bekommt **keinen Docker-Socket**; sie ruft eine sudo-Brücke mit fest verdrahteten, geprüften Aktionen. | Socket-Zugriff ist root (`docker run -v /:/host`). |
| **E2** | Die Oberfläche übergibt einen **Schlüssel**, keine Definition (Image, Ports, Volumes). | Wer die Felder setzen kann, mountet `/:/host`. |
| **E3** | **Bind-Mounts** statt Docker-Volumes. | benennbar, ohne Docker lesbar, überleben `prune`; Borg sichert direkt. |
| **E4** | Feste **UID 4711** für alle Spieldaten. | sonst gehören Spielstände nach einem Neuaufbau niemandem. |
| **E13** | Der Panel-Dienst ist **absichtlich schwach gehärtet**. | vier Härtungsoptionen brachen sudo oder Borg — und zeigten nur leere Listen. |
| **E15** | Die **Rolle kommt aus der Datei**, nicht aus dem Cookie. | sonst behielte ein Herabgestufter acht Stunden seine Rechte. |
| **E16** | `/srv/dienste` getrennt von `/srv/games`. | TeamSpeak hat keine Spielstände und hätte die Sicherungsprüfung dauerhaft ausgelöst. |
| **E20** | Das Repositorium enthält die Dateien **1:1 wie auf der Maschine**, nur mit Platzhaltern. | ein umgebautes Repo beschriebe eine Maschine, die es nicht gibt. |
| **E25** | Das Projekt heißt **Platzwart**. | der Platzwart spielt nicht, er hält den Platz instand — genau das tun die Werkzeuge. |

> *Rights and structure: no Docker socket for the panel (socket access is root);
> a key rather than a definition (setting image, ports or volumes means mounting
> `/:/host`); bind mounts rather than volumes; a fixed UID 4711; deliberately
> light hardening of the panel service (four options silently broke sudo or
> borg); the role read from the file; services separate from games; the
> repository byte-identical to the machine with placeholders; and the name
> Platzwart — a groundskeeper who keeps the pitch in shape.*

## Sicherung

| | Entscheidung | Warum |
|---|---|---|
| **E5** | Ein **Borg-Archiv je Spiel**, `prune` je Präfix. | sonst verdrängt das häufig gesicherte Spiel das seltene. |
| **E6** | Der Viertelstundenlauf **lässt gestoppte Spiele aus**. | sie ändern sich nicht und würden die Aufbewahrung verwässern. |
| **E18** | Sicherung **über Tailscale**, nicht über einen offenen Port. | kein zusätzlicher öffentlicher Dienst; das Tailnet ist zugleich der Notzugang. |
| **E22** | Die Sicherung lässt sich abschalten (`BORG_REPO=aus`), **aber nicht heimlich**. | beim ersten Aufbau fehlt oft das Ziel; gefährlich ist nur „aus, und keiner weiß es". |

> *Backup: one archive per game with per-prefix pruning; the quarter-hourly run
> skips stopped games; backups over Tailscale rather than an open port; and
> backups can be switched off, but never silently.*

## Spiele, Passwörter, Ports

| | Entscheidung | Warum |
|---|---|---|
| **E7** | Die Passwort-Einrichtung **sucht Feldnamen über Muster**, statt sie je Spiel einzutragen — und meldet nach sechs Stunden sichtbar. | die meisten Spiele schreiben ihre Konfiguration erst beim ersten Start, Feldnamen sind nirgends zuverlässig dokumentiert. |
| **E10** | Portkollisionen werden gegen die **tatsächlich belegten** Ports geprüft. | ein Lauf gegen den Katalog wollte TeamSpeak von 9987 wegschieben. |
| **E19** | Passwörter **ohne Sonderzeichen** und ohne `0/O`, `1/l/I` — 14 Zeichen, 81,7 Bit. | sie werden vorgelesen und abgetippt, manche Spiele filtern Sonderzeichen still. |
| **E23** | **Der Port kommt zuletzt**, nicht zuerst — auf genau einem Weg. | das Eintragen des Ports ist der Schritt, der den Server öffnet. |
| **E26** | **Auch Katalogports** kommen zuletzt; und kein Server geht **ohne bestätigtes Passwort** ans Netz. | die Installation war ein zweiter, unerwähnter Weg; die Entscheidung des Betreibers: *„Ein Server ohne Passwort darf nicht automatisch ans Netz gehen."* |
| **E27** | Beim Passwort als **Startparameter entscheidet der laufende Server** (A2S), nicht die Einrichtung. | eine mitgelieferte `server.cfg` kann den Parameter überschreiben — „gesetzt" ist kein Beweis. |
| **E31** | Bei **relay-fähigen** Servern (Unturned) ist das Passwort die einzige Sperre — es steht vor dem ersten Start. | über Steams Relay ist der Server ohne veröffentlichten Port erreichbar. |

> *Games, passwords, ports: the password setup matches field names by pattern
> and reports after six hours; port collisions are checked against really bound
> ports; passwords without special or look-alike characters; the port comes
> last on exactly one path; catalogue ports too, and no server goes online without
> a confirmed password (the operator's decision); for start-parameter passwords the
> running server decides via A2S; and for relay-capable servers the password is
> the only barrier and is written before the first start.*

## Netz

| | Entscheidung | Warum |
|---|---|---|
| **E8** | Spielports stehen **nicht in ufw**. | Docker geht an ufw vorbei — eine wirkungslose Regel täuscht. |
| **E9** | **Verwaltungsports auf `127.0.0.1`**, geprüft für den ganzen Katalog. | Necesse, FiveM, RedM und 52 Source-Spiele standen offen. |
| **E11** | Caddy fährt **nur HTTP/1.1**. | über HTTP/2 scheiterte der WebSocket des Terminals. |
| **E12** | **Getrennte Kopfzeilensätze** für Panel, Terminal, Passkey-Seiten und Statusseite. | das Terminal braucht JavaScript, das Panel darf es nicht bekommen. |
| **E17** | **Ein CNAME je Spiel** auf einen A-Eintrag; nie per `dig` prüfen. | ein Eintrag beim Umzug; ein Wildcard beantwortet jeden erfundenen Namen. |
| **E21** | Bei wechselnder Adresse **pflegt der Server den A-Eintrag selbst** (`SERVER_IPV4=dynamic`). | ein DDNS-Name in `SERVER_IPV4` tat nichts; ein fremder DDNS-Anbieter wäre ein zweiter Ort. |
| **E24** | Der **DNS-Anbieter ist eine Klasse**, kein Schalter im Ablauf. | die Regeln, was angelegt oder geändert wird, stehen einmal für alle. |
| **E28** | Die **SSH-Härtung ist ein Wert**, kein Dogma im Skript. | wer abweichen muss, soll es in der Konfiguration tun, nicht im Skript. |
| **E29** | Das **Zertifikat** kann auch **ohne eingehenden Port** kommen (`dns-01`). | hinter CGNAT oder einer belegten Weiterleitung kommt Port 80 nie an. |

> *Network: game ports not in ufw; management ports on localhost, checked for the
> whole catalogue; HTTP/1.1 only; separate header sets; one CNAME per game and no
> `dig` checks; the server maintains its A record when the address changes;
> providers as classes; SSH hardening as configuration values; and `dns-01` for
> a certificate without any inbound port.*

## Anmeldung

| | Entscheidung | Warum |
|---|---|---|
| **E14** | Das **TOTP-Geheimnis sieht niemand** außer dem Benutzer — auch die Wiederherstellungscodes nicht. | sonst wanderte der zweite Faktor durch einen Chat oder eine Mail. |

> *Login: nobody but the user sees the TOTP secret or the recovery codes, or the
> second factor would travel through a chat or a mail.*

## Neuere Funktionen

| | Entscheidung | Warum |
|---|---|---|
| **E30** | **Workshop:** Das Spiel lädt, das Panel pflegt nur die Liste — jede ID bei Steam geprüft. | ein eigener Downloader liefe mit dem Spiel auseinander; eine ID eines anderen Spiels würde geladen. |
| **E32** | **Valheim-Mods über BepInEx aus dem Image**, ungepinnt. | bleibt passend zu Valheim-Updates; der Preis ist fremder Code ohne Prüfsumme. |
| **E35** | **Module gehen einen eigenen Weg**, nicht den der Spiele. | der Spielweg bringt Passwort, DNS-Name, Kanal und Portregel mit; ein Dienst braucht nichts davon, und Ausnahmen gehören nicht in genau diesen Code. |
| **E36** | **Container-Zahlen kommen vom Sammler**, nicht von cAdvisor. | cAdvisor will den Docker-Socket — und wer den hat, ist faktisch root. |
| **E33** | **Kanäle je Spielserver**, erst TeamSpeak, dann Discord mit Sprachkanälen; gelöscht wird nur Unberührtes; der vorhandene Admin-Bot. | ein Kanal kann Monate an Unterhaltung tragen; „der Container ist weg" ist kein Grund, sie zu verlieren. |
| **E34** | Der **Assistent** schreibt nur die Eingaben der Stufen und ruft dann **dieselben Stufen** auf — er ersetzt sie nicht. | ein zweiter Einrichtungsweg liefe mit den erprobten Stufen auseinander; der Assistent fängt, was **vor** ihnen passieren muss (Schlüssel, SSH-Adresse, Host-Schlüssel, sudo-Passwort). |

> *Newer functions: the Workshop lets the game download and the panel only
> maintains the list, with every id verified; Valheim mods via the image's
> unpinned BepInEx; and channels per server — TeamSpeak first, then Discord with
> voice channels, deleting only untouched ones, using the existing admin bot;
> modules take their own path rather than the games' (the game path brings
> passwords, DNS names, channels and the port rule, and exceptions do not belong
> in that code); container numbers come from the host collector rather than
> cAdvisor, which would need the Docker socket and thus root;
> and the setup assistant writes only the stages' inputs and then calls the same
> stages rather than replacing them — a second setup path would drift, and the
> assistant catches what must happen before them.*
