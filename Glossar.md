Die Begriffe, die in Panel, Doku und Werkzeugen immer wieder vorkommen — mit ihrer
englischen Entsprechung.

> *Terms that keep coming up in the panel, the docs and the tools — with their
> English equivalents.*

| Begriff | English | Bedeutung |
|---|---|---|
| **A2S** | A2S | Die Steam-Abfrage, auf die viele Spielserver antworten (Name, Spieler, Plätze, „Passwort nötig"). Genutzt für Spielerzahlen und die Passwortbestätigung |
| **Abgleich** | comparison | `werkzeuge/abgleich.sh`: Repositorium gegen laufende Maschine, byte-genau |
| **Alarm** | alert | eine Regel im Statistik-Modul, die in den Stoerungskanal meldet |
| **Assistent** | assistant | `install/assistent.sh`: fragt, prüft, fasst zusammen und ruft nach Bestätigung die Stufen auf — Neueinrichtung, Wiederaufbau oder nur Konfiguration |
| **Ausrollen** | rollout | Dateien aus dem Repositorium mit eingesetzten Platzhaltern auf die Maschine bringen |
| **Ausschluss** | exclusion | Pfad, der nicht gesichert wird (meist die Spielinstallation); in `/etc/borg-ausschluss.txt` |
| **Bauart** | build style | Herkunft eines Katalogeintrags: ich777, LinuxGSM oder eigenes Image |
| **Befehlsdatei** | command file | Datei mit einem Befehl je Zeile, in der ein Spiel sein Passwort liest (Unturned `Commands.dat`) |
| **Beitrittsadresse** | join address | Name und Port, unter dem Mitspieler beitreten |
| **Beitrittspasswort** | join password | das Passwort zum Mitspielen; je Server gewürfelt |
| **bedienen / verwalten / admin** | roles | die drei Rollen: starten und anhalten · alles rund um die Spiele · dazu Maschine und Menschen |
| **Einrichtung** | setup | das automatische Setzen von Passwort und Spielerzahl nach der Installation; „offen", solange das Passwort nicht steht |
| **Endsicherung** | final backup | Sicherung unmittelbar vor dem Entfernen eines Servers; scheitert sie, wird nichts gelöscht |
| **Entwarnung** | all-clear | die Meldung, dass eine Störung vorbei ist |
| **Freigabe** | release | das bewusste Öffnen des Ports eines Spiels ohne Beitrittspasswort |
| **Gerüstvergleich** | structural comparison | der Vergleich der von Docker erzeugten Konfiguration vor und nach einer Änderung — der eigentliche Schutz beim Bearbeiten von Umgebungsvariablen |
| **handgepflegt / von Hand gebaut** | hand-maintained | Server aus `stacks/` ohne Katalogeintrag und ohne `panel.json` |
| **Integrationen** | integrations | Zugänge zu fremden Diensten: Steam-Schlüssel, TeamSpeak, Discord-Bot |
| **Katalog** | catalogue | `/etc/spiele-katalog.json`, die 179 installierbaren Spiele |
| **Katalog-Abgleich** | catalogue sync | installierte Server an einen neuen Katalog angleichen (Ausschlüsse, fehlende Variablen) |
| **Leerlauf** | idle sleep | leere Server schlafen legen und beim Beitritt wecken |
| **Meldungen / Störungen** | notices / faults | die zwei Discord-Kanäle, in die Platzwart meldet |
| **Oberkanal / Kategorie** | parent channel / category | unter dem bzw. in der die Kanäle der Spielserver auf TeamSpeak bzw. Discord entstehen |
| **`panel-aktion`** | bridge | das einzige Skript, das die Oberfläche mit Rechten aufrufen darf |
| **`panel.json`** | — | Datei eines Katalogservers mit Adresse, Passwörtern, Einrichtungsstand und zurückgehaltenen Ports |
| **Modul** | module | ein nachinstallierbarer Dienst, der kein Spiel ist (heute: Statistik); eigener Katalog, keine Beitrittsadresse, keine Ports nach aussen |
| **Platzhalter** | placeholder | `@@NAME@@` in den Dateien des Repositoriums, beim Einbau aus `konfiguration.env` gefüllt |
| **Positivliste** | allow-list | Liste dessen, was erlaubt ist — alles andere wird abgewiesen |
| **Probe** | test restore | `sicherung-probe`: ein Archiv auspacken und ansehen, ohne den Server anzufassen |
| **Protokoll** | audit log / server log | im Panel zweierlei: das Protokoll aller Aktionen (admin) und das Protokoll eines Servers (`docker logs`) |
| **Rückbau** | teardown | `werkzeuge/rueckbau.sh`: entfernt, was die Einrichtung eingebaut hat |
| **Stack** | stack | ein Spielserver als Compose-Projekt unter `/opt/stacks/<name>`; zugleich sein interner Name |
| **Stufe** | stage | ein Schritt der Einrichtung (10, 20, 25, 30, 40, 50, 60, 70) |
| **Unberührt** | untouched | ein Kanal, den Platzwart angelegt hat und den seitdem niemand umbenannt, verschoben, beschrieben oder betreten hat — nur solche werden gelöscht |
| **Verlauf** | history | Wochenpuffer mit Speicher, CPU und Spielern je Server |
| **Verwaltungsport** | management port | RCON, Webkonsole, ServerQuery — immer nur auf `127.0.0.1` |
| **Vollständigkeitsprüfung** | completeness check | `werkzeuge/vollstaendigkeit.sh`, die Bremse vor jedem Commit |
| **Wache** | watchdog | `platzwart-wache`: prüft alle fünf Minuten die Lage und meldet Änderungen |
| **Wiederaufbau** | rebuild | eine verlorene Maschine aus der Sicherung auf einer frischen zurückholen (Weg 2 des Assistenten) |
| **Weckposten** | wake socket | systemd-Socket, der die Ports eines schlafenden Servers hält und ihn beim ersten Paket weckt |
| **Wiederherstellungscode** | recovery code | einer von zehn Einmalcodes anstelle des TOTP-Codes |
| **Workshop** | Steam Workshop | Mods, die der Spielserver selbst von Steam lädt; das Panel pflegt nur die Liste |
| **Zugangsdaten** | credentials | Seite mit allen Beitritts- und Adminpasswörtern |

> *The glossary above pairs each German term with its English equivalent and a
> short definition — from A2S, the setup assistant and the comparison tool
> through setup, rebuild, release,
> idle sleep and the bridge to the watchdog, wake socket, recovery codes, the
> Workshop and the credentials page.*
