# Installation beim Kunden - Windows mit Caddy (Variante D)

> **Stand:** Auf Windows 11 mit echtem JBoss durchgespielt, aber **ohne
> Let's Encrypt** (Testmodus, siehe [Testlauf ohne Let's Encrypt](#testlauf-ohne-lets-encrypt)):
> Dienst, Weiterleitung, Prüfskript als geplante Aufgabe, Fehlermail.
> **Noch nicht getestet:** echtes Zertifikat (auch der Probelauf mit
> `acme_ca`), Windows Server, Firewall-Regel und Neustart. Beim ersten
> Kundeneinsatz darauf achten und die Anleitung ergänzen.

Für Kunden, die nur Windows wollen: [Caddy](https://caddyserver.com) läuft
als Windows-Dienst auf **demselben** Server wie der JBoss, holt das
Let's-Encrypt-Zertifikat selbst und erneuert es selbst. nginx, certbot,
Docker und die Skripte aus `scripts/` werden hier nicht gebraucht.

Linux-Proxy (Varianten A-C): [installation-linux.md](installation-linux.md).
Welche Variante: [varianten.md](varianten.md).

Wie unter Linux ändert bis einschließlich Zertifikat nichts am laufenden
Betrieb - erst Schritt 8 (JBoss umstellen) bringt einen kurzen Ausfall.

Alle Befehle in **PowerShell als Administrator**. In PowerShell ist `curl`
ein anderer Befehl - immer `curl.exe` schreiben.

## Voraussetzung: Port 80 und 443 von außen erreichbar

Ohne diese zwei Freigaben gibt es kein Zertifikat bzw. keinen Zugriff -
**vor dem Termin** beim Kunden beauftragen (Portweiterleitung auf den
Windows-Server des JBoss).

| Port | Wofür | Wer greift zu | Wie lange offen |
|---|---|---|---|
| **80** (HTTP) | Let's-Encrypt-Prüfung | Server von Let's Encrypt aus dem Internet | **dauerhaft** |
| **443** (HTTPS) | die Anwendung | Browser, iOS- und Android-App, MDE-Geräte | dauerhaft |

**Warum Port 80:**

- Let's Encrypt stellt ein Zertifikat nur aus, wenn wir zeigen, dass die
  Domain zu uns gehört. Dafür ruft es von mehreren Standorten im Internet
  eine Prüfdatei unter `http://<domain>/.well-known/acme-challenge/` ab.
  Dieses Verfahren (HTTP-01) schreibt **Port 80** fest vor - ein anderer
  Port ist nicht möglich.
- Die Adressen der Let's-Encrypt-Server sind nicht fest und nicht
  veröffentlicht. Eine Freigabe nur für bestimmte Absender geht deshalb
  nicht; Port 80 muss für alle offen sein.
- Zertifikate gelten 90 Tage und werden etwa alle 60 Tage auf demselben
  Weg erneuert. Wird Port 80 nach der Ausstellung geschlossen, läuft das
  Zertifikat rund zwei Monate später ab - dann melden Browser und Apps
  einen Zertifikatsfehler und die Anwendung ist nicht mehr nutzbar.
- Das Offenhalten ist unbedenklich: Auf Port 80 liefert der Proxy nur die
  Prüfdatei aus und leitet alles andere auf HTTPS um. Anwendungsdaten
  laufen dort nicht, der JBoss ist über Port 80 nicht erreichbar.

**Warum Port 443:**

- Darüber läuft die Anwendung selbst, verschlüsselt. Clients rufen
  `https://<domain>/profi/` ohne Portnummer auf - das ist Port 443.
- Das gilt für **alle** Clients, nicht nur für iOS: Browser, iOS- und
  Android-App, MDE-Geräte, Schnittstellen.
- Gerade die Apps brauchen HTTPS mit einem gültigen Zertifikat: iOS lässt
  Apps grundsätzlich nur noch über HTTPS kommunizieren (App Transport
  Security), Android sperrt unverschlüsseltes HTTP ab Version 9
  standardmäßig ebenfalls. Ein selbst ausgestelltes Zertifikat lehnen
  beide ab - darum Let's Encrypt.
- Von außen nötig, sobald Geräte außerhalb des Firmennetzes arbeiten
  (Mobilfunk, Außendienst, Homeoffice). Arbeiten wirklich alle Geräte nur
  im Firmen-WLAN, reicht 443 intern (Split-DNS) - **Port 80 muss trotzdem
  von außen offen sein**, sonst gibt es kein Zertifikat.
- Caddy nutzt Port 80 genauso für Let's Encrypt; zusätzlich kann es die
  Prüfung über Port 443 abwickeln. Port 80 trotzdem offen lassen - er
  dient auch der Umleitung auf HTTPS und als Ausweichweg.

## 0. Vorab klären

Wie [installation-linux.md](installation-linux.md), Schritt 0 - mit einem Unterschied:
Firewall und DNS zeigen auf den **Windows-Server des JBoss**.

```
Firewall:   <öffentliche IP>:80  -> <Windows-Server>:80    DAUERHAFT offen
            <öffentliche IP>:443 -> <Windows-Server>:443
DNS öffentlich: <domain>  A  <öffentliche IP>
DNS intern:     <domain>  A  <Windows-Server>             (Split-DNS)
```

Windows Server 2019 oder neuer (bringt `curl.exe` mit).

## 1. Sind Port 80 und 443 frei?

```powershell
Get-NetTCPConnection -State Listen -LocalPort 80,443 -ErrorAction SilentlyContinue
```

Keine Ausgabe = frei. Steht dort `OwningProcess` **4**, gehören die Ports
dem Windows-HTTP-Dienst - meist IIS. Mit dem Kunden klären, ob IIS
gebraucht wird; sonst die IIS-Bindung auf Port 80/443 entfernen oder den
Dienst `W3SVC` beenden und deaktivieren.

## 2. Caddy herunterladen

```powershell
mkdir C:\caddy, C:\caddy\log
Invoke-WebRequest -UseBasicParsing "https://caddyserver.com/api/download?os=windows&arch=amd64" -OutFile C:\caddy\caddy.exe
C:\caddy\caddy.exe version
```

Vorlagen aus dem Repo:

```powershell
$r = 'https://raw.githubusercontent.com/AbulSDL/https-proxy/main/windows'
Invoke-WebRequest -UseBasicParsing "$r/Caddyfile.example" -OutFile C:\caddy\Caddyfile
Invoke-WebRequest -UseBasicParsing "$r/pruefung.ps1"      -OutFile C:\caddy\pruefung.ps1
```

`-UseBasicParsing`: Ohne den Schalter bricht `Invoke-WebRequest` auf
manchen Windows Servern ab, weil es den Internet Explorer benutzen will.

## 3. Caddyfile anpassen

```powershell
notepad C:\caddy\Caddyfile
```

Alle `<...>` ersetzen: `email`, Domain, JBoss-Port. Für den ersten Lauf
die Zeile `acme_ca ...staging...` **einkommentieren** (`#` entfernen) - das
ist der Probelauf gegen die Let's-Encrypt-Testumgebung, wie
`cert-issue.sh --trocken`.

Die Vorlage schaltet mit `admin off` die Verwaltungsschnittstelle von Caddy
(`localhost:2019`) ab. Sie hat keine Anmeldung - jeder angemeldete Benutzer
könnte sonst den als SYSTEM laufenden Caddy umkonfigurieren und z. B.
beliebige Dateien ausliefern lassen. Folge: `caddy reload` geht nicht,
Änderungen am Caddyfile wirken nach einem **Neustart des Dienstes**
(`sc.exe stop caddy` und `sc.exe start caddy`, rund eine Sekunde Unterbrechung).

Notepad speichert gern `Caddyfile.txt`: beim Speichern "Alle Dateien"
wählen.

```powershell
C:\caddy\caddy.exe validate --config C:\caddy\Caddyfile    # "Valid configuration"
```

**Erreicht Caddy den JBoss?**

```powershell
curl.exe -s -o NUL -m 5 -w "%{http_code}`n" http://127.0.0.1:28080/profi/
```

Erwartet: `200` oder eine Weiterleitung wie `302`. Bei `000` erst klären,
auf welcher Adresse der JBoss lauscht (`netstat -ano | findstr :28080`).

## 4. Windows-Firewall

```powershell
New-NetFirewallRule -DisplayName "Caddy HTTP/HTTPS" -Direction Inbound `
    -Protocol TCP -LocalPort 80,443 -Action Allow
```

Der JBoss-Port braucht **keine** Freigabe: Caddy spricht ihn über
`127.0.0.1` an. Empfehlung: den JBoss nur an `127.0.0.1` binden.

## 5. Caddy als Dienst

```powershell
sc.exe create caddy start= auto binPath= "C:\caddy\caddy.exe run --config C:\caddy\Caddyfile"
sc.exe failure caddy reset= 86400 actions= restart/5000/restart/5000/restart/60000
sc.exe start caddy
sc.exe query caddy                       # STATE: RUNNING
```

Die Leerzeichen nach `start=`, `binPath=` usw. sind Pflicht. `failure`
startet Caddy nach einem Absturz neu (wie `restart: unless-stopped`).

Der Dienst holt jetzt das (Test-)Zertifikat:

```powershell
Get-Content C:\caddy\log\caddy.log -Tail 20 -Wait     # Strg+C beendet
```

Erwartet: `certificate obtained successfully`. Bei `Timeout during
connect` oder `connection refused` ist Port 80 von außen nicht erreichbar
(Schritt 0). Caddy versucht es selbst weiter - nach der Korrektur einfach
warten.

**Echtes Zertifikat:** `acme_ca`-Zeile wieder auskommentieren, dann

```powershell
C:\caddy\caddy.exe validate --config C:\caddy\Caddyfile
sc.exe stop caddy
sc.exe start caddy
Start-Sleep 15
Get-Content C:\caddy\log\caddy.log -Tail 20
```

Prüfen:

```powershell
curl.exe -sI https://profi.kunde.at/profi/ --resolve profi.kunde.at:443:127.0.0.1
```

Ohne `-k` - das gelingt nur mit einem gültigen Let's-Encrypt-Zertifikat.

Die Zertifikate liegen unter
`C:\Windows\System32\config\systemprofile\AppData\Roaming\Caddy`
(gehört in die Datensicherung; fehlt der Ordner, holt Caddy sie neu).

## 6. Prüfung und Fehlermail

```powershell
notepad C:\caddy\pruefung.ps1          # Werte oben im Skript anpassen
```

- `$Domain` genau wie im Caddyfile - sonst meldet das Skript „Kein TLS“.
- Texte in `'...'`, Zahlen ohne (`$SmtpPort = 587`).
- `$SmtpPort`: meist **587** (mit Anmeldung, verschlüsselt). Port 25 ist
  oft gesperrt. Erreichbar?
  `Test-NetConnection smtp.example.com -Port 587` (`TcpTestSucceeded : True`).
- `$MailVon`: eine Adresse **des SMTP-Kontos**. Ein fremder Absender (z. B.
  eine Firmenadresse über den Server des Internetanbieters) wird oft
  abgewiesen oder landet im Spam (SPF/DMARC).

SMTP-Passwort ablegen, lesbar nur für SYSTEM und Administratoren
(entfällt bei einem Relay ohne Anmeldung, dann `$SmtpUser = ''`).
**Nicht** mit `Set-Content ... 'Passwort'` - PowerShell speichert jeden
getippten Befehl im Klartext im Verlauf
(`%APPDATA%\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt`).
Stattdessen mit Notepad:

```powershell
notepad C:\caddy\smtp-passwort.txt     # "Neue Datei erstellen?" - Ja; nur das Passwort, speichern
icacls C:\caddy\smtp-passwort.txt /inheritance:r /grant:r "*S-1-5-18:R" "*S-1-5-32-544:R"
(Get-Item C:\caddy\smtp-passwort.txt).Length    # nicht 0
```

Von Hand testen:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File C:\caddy\pruefung.ps1
Get-Content C:\caddy\log\pruefung.log -Tail 3      # "ok: Zertifikat noch .. Tage"
```

Mail testen: in `pruefung.ps1` vorübergehend `$WarnTage = 999` setzen,
Skript starten - die Mail muss ankommen. Danach zurück auf `20`.

Täglich um 08:00 als geplante Aufgabe:

```powershell
$a = New-ScheduledTaskAction -Execute powershell.exe `
    -Argument '-NoProfile -ExecutionPolicy Bypass -File C:\caddy\pruefung.ps1'
$t = New-ScheduledTaskTrigger -Daily -At 08:00
Register-ScheduledTask -TaskName 'Caddy-Pruefung' -Action $a -Trigger $t `
    -User 'SYSTEM' -RunLevel Highest
Start-ScheduledTask 'Caddy-Pruefung'
Start-Sleep 20                         # die Aufgabe läuft im Hintergrund
Get-Content C:\caddy\log\pruefung.log -Tail 1
```

Die letzte Zeile muss die Uhrzeit von eben tragen - sonst ist die Aufgabe
noch nicht fertig, kurz warten und erneut lesen.

## 7. Neustart testen

Server (oder nur den Dienst) neu starten, dann:

```powershell
sc.exe query caddy                     # RUNNING
curl.exe -s -o NUL -w "%{http_code}`n" https://profi.kunde.at/profi/ --resolve profi.kunde.at:443:127.0.0.1
```

## 8. JBoss umstellen (angekündigter Ausfall)

Genau wie unter Linux - nach der **internen Anleitung**:
[installation-linux.md](installation-linux.md), Schritt 8. Caddy gibt `Host`,
`X-Forwarded-Proto: https` und `X-Forwarded-For` von selbst weiter.

Abschlusstest: `https://profi.kunde.at/profi/` im Browser, anmelden,
mehrmals klicken.

## 9. Optional: HSTS

Erst wenn der Rückweg auf HTTP nicht mehr gebraucht wird: im Caddyfile die
Zeile `header Strict-Transport-Security ...` einkommentieren, dann den
Dienst neu starten wie unten.

## Später

**Caddyfile geändert:**

```powershell
C:\caddy\caddy.exe validate --config C:\caddy\Caddyfile    # erst prüfen
sc.exe stop caddy
sc.exe start caddy
```

Nicht `caddy reload` - das braucht die Verwaltungsschnittstelle, die mit
`admin off` abgeschaltet ist (Schritt 3).

**Caddy aktualisieren:**

```powershell
sc.exe stop caddy
Invoke-WebRequest -UseBasicParsing "https://caddyserver.com/api/download?os=windows&arch=amd64" -OutFile C:\caddy\caddy.exe
sc.exe start caddy
```

## Unterschiede zu Linux

- HTTP leitet mit Code `308` auf HTTPS um (Linux: `301`) - für Browser
  gleich.
- Caddy erneuert das Zertifikat selbst, etwa 30 Tage vor Ablauf; es gibt
  keine Timer. Scheitert das, steht es in `caddy.log`, und `pruefung.ps1`
  meldet es ab 20 Tagen vor Ablauf per Mail.
- Kann Caddy bei Let's Encrypt nichts holen, weicht es von selbst auf den
  Anbieter ZeroSSL aus. Das Zertifikat ist dann genauso gültig.

## Wenn etwas nicht geht

| Meldung | Ursache |
|---|---|
| Dienst startet nicht | `C:\caddy\log\caddy.log` lesen; `caddy validate` wie in Schritt 3 |
| `bind: An attempt was made to access a socket ...` | Port 80/443 belegt - Schritt 1 |
| `Timeout during connect` in `caddy.log` | Port 80 nicht von außen auf den Server weitergeleitet |
| `Anwendung antwortet mit '502'` | JBoss läuft nicht oder anderer Port im Caddyfile |
| Anmeldung geht, erster Klick führt ins Leere | JBoss noch nicht umgestellt (Schritt 8) |
| Mail kommt nicht | `C:\caddy\log\pruefung.log`; SMTP-Werte im Skript, Passwortdatei, Absender (`$MailVon`) |
| `Zugriff verweigert` bei `New-NetFirewallRule` / `[SC] OpenSCManager FEHLER 5` | PowerShell nicht als Administrator gestartet |
| `Kein TLS auf Port 443` in `pruefung.log` | `$Domain` in `pruefung.ps1` stimmt nicht mit dem Caddyfile überein, oder Caddy läuft nicht |
| `Anwendung antwortet mit '000' (... SEC_E_UNTRUSTED_ROOT ...)` | Zertifikat nicht vertrauenswürdig - im Testmodus (`tls internal`) erwartet |
| `caddy reload`: `connection refused ... localhost:2019` | `admin off` im Caddyfile - Dienst neu starten statt reload |

## Testlauf ohne Let's Encrypt

Den Ablauf einmal ohne Kunden durchspielen - auf einem eigenen
Windows-Rechner oder in einer Windows-VM, auf der ein JBoss (oder ein
anderer Webserver) auf `127.0.0.1:28080` läuft. Let's Encrypt erreicht den
Rechner nicht; Caddy stellt das Zertifikat deshalb selbst aus. Port 80/443
von außen, Firewall-Regel und DNS entfallen, getestet wird über
`127.0.0.1` mit `--resolve`.

Abweichungen von den Schritten oben:

- **Schritt 0, 1 und 4** entfallen.
- **Schritt 3:** Als Domain einen Testnamen eintragen, z. B.
  `profi.test.local`, und die beiden Testzeilen einkommentieren:
  `skip_install_trust` (oben, damit Caddy seine Test-Zertifizierungsstelle
  nicht in Windows einträgt) und `tls internal` (im Block der Domain).
- **Schritt 5** wie beschrieben (braucht Administratorrechte). Ohne
  Administratorrechte stattdessen im Vordergrund starten - das Fenster
  offen lassen, Strg+C beendet:
  ```powershell
  C:\caddy\caddy.exe run --config C:\caddy\Caddyfile
  ```
  Im `caddy.log` muss `certificate obtained successfully ... "issuer":"local"` stehen.

Prüfen (`-k`, weil Windows dem Test-Zertifikat nicht vertraut):

```powershell
$d = 'profi.test.local'
curl.exe -sk -o NUL -w "%{http_code}`n" --resolve "${d}:443:127.0.0.1" "https://$d/profi/"    # 200 oder 302
curl.exe -sI --resolve "${d}:80:127.0.0.1" "http://$d/profi/" | Select-Object -First 1       # 308
curl.exe -sk -o NUL -w "%{http_code}`n" --resolve "${d}:443:127.0.0.1" "https://$d/"           # 404
curl.exe -skI --resolve "${d}:443:127.0.0.1" "https://$d/profi/" | Select-String Location
```

Zeigt die letzte Zeile eine Weiterleitung auf `http://...`, ist das
Backend noch nicht auf den Betrieb hinter HTTPS umgestellt (Schritt 8) -
genau das, was die Umstellung behebt.

**Schritt 6** mit `$Domain = 'profi.test.local'`. Im Testmodus meldet
`pruefung.ps1` absichtlich drei Probleme und schickt die Mail - so ist
gleich der Versand geprüft:

| Meldung | warum im Test |
|---|---|
| `Zertifikat laeuft in 0 Tagen ab` | Caddys eigene Zertifikate gelten nur 12 Stunden, Caddy erneuert sie laufend |
| `Test-Zertifikat aktiv (tls internal ...)` | dafür ist die Prüfung da: `tls internal` darf beim Kunden nicht stehen bleiben |
| `Anwendung antwortet mit '000' (... SEC_E_UNTRUSTED_ROOT ...)` | das Skript prüft das Zertifikat (ohne `-k`) - mit Let's Encrypt kommt `200` |

Aufräumen (als Administrator):

```powershell
Unregister-ScheduledTask -TaskName 'Caddy-Pruefung' -Confirm:$false
sc.exe stop caddy; sc.exe delete caddy
```
