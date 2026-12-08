(netzwerk-http)=
# HTTP

HTTP (*HyperText Transfer Protocol*) sind die Regeln, nach denen Browser und Server Daten austauschen. Der Client schickt eine **Anfrage** (Request), der Server antwortet mit einer **Antwort** (Response).

```{admonition} Auf einen Blick
:class: tip

- Anfrage und Antwort → [](#http-ablauf)
- Aufbau einer URL → [](#http-url)
- Methoden: `GET`, `POST`, `PUT`, `PATCH`, `DELETE` → [](#http-methoden)
- Statuscodes: `200`, `404`, `500` → [](#http-status)
- Header und Body → [](#http-aufbau)
- Cookies und Login → [](#http-cookies)
- HTTPS und Versionen → [](#http-https)
- Testen mit `curl` und DevTools → [](#http-testen)
```

---

(http-ablauf)=
## Anfrage und Antwort

HTTP funktioniert wie eine Bestellung im Restaurant: Du bestellst (Request), du bekommst dein Essen oder eine Absage (Response). Danach ist die Sache für den Server erledigt, er merkt sich nichts.

```{mermaid}
sequenceDiagram
    participant C as Client (Browser)
    participant D as DNS
    participant S as Server
    C->>D: Welche IP hat api.beispiel.ch?
    D-->>C: 203.0.113.10
    C->>S: Request: GET /users/1
    S-->>C: Response: 200 OK + Daten
```

| Begriff | Bedeutung | Beispiel |
| :--- | :--- | :--- |
| Client | Wer fragt | Browser, App, `curl` |
| Server | Wer antwortet | Webserver, API |
| Request | Die Anfrage des Clients | `GET /users/1` |
| Response | Die Antwort des Servers | `200 OK` mit Daten |
| Ressource | Das, was angefragt wird | Seite, Bild, Benutzer |

```{note}
Vorher muss DNS den Namen in eine IP-Adresse übersetzen (siehe {doc}`dns`).
```

---

(http-url)=
## Aufbau einer URL

```text
https://api.beispiel.ch:443/users?sort=name&limit=10#top
```

| Teil | Beispiel | Bedeutung |
| :--- | :--- | :--- |
| Schema | `https` | Protokoll |
| Host | `api.beispiel.ch` | Server (wird per DNS aufgelöst) |
| Port | `443` | Eingang am Server (`80` bei HTTP, `443` bei HTTPS) |
| Pfad | `/users` | Welche Ressource |
| Query | `?sort=name&limit=10` | Zusatzangaben, mehrere mit `&` verbunden |
| Fragment | `#top` | Stelle auf der Seite, wird nicht an den Server geschickt |

```{tip}
Den Port musst du meist nicht angeben. Bei `https://` nimmt der Browser automatisch `443`, bei `http://` automatisch `80`.
```

---

(http-methoden)=
## Methoden

Die Methode sagt dem Server, **was** er tun soll.

| Methode | Zweck | Body | Sicher | Idempotent | Beispiel |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `GET` | Daten lesen | nein | ja | ja | Seite oder Liste laden |
| `HEAD` | Nur die Header lesen | nein | ja | ja | Prüfen, ob eine Datei existiert |
| `POST` | Neue Daten senden | ja | nein | nein | Neuen Benutzer anlegen |
| `PUT` | Daten komplett ersetzen | ja | nein | ja | Benutzer vollständig überschreiben |
| `PATCH` | Daten teilweise ändern | ja | nein | nein | Nur die E-Mail ändern |
| `DELETE` | Daten löschen | nein | nein | ja | Benutzer löschen |
| `OPTIONS` | Erlaubte Methoden abfragen | nein | ja | ja | Vorab-Anfrage des Browsers (CORS) |

| Begriff | Bedeutung |
| :--- | :--- |
| Sicher | Die Anfrage **verändert nichts** auf dem Server |
| Idempotent | Mehrfach senden ergibt dasselbe Ergebnis wie einmal senden |
| Body | Daten, die im Request mitgeschickt werden |

```{note}
Ein Link im Browser löst immer `GET` aus. Formulare nutzen meist `POST`. Ein doppelter `POST` kann zwei Einträge erzeugen, ein doppelter `PUT` nicht.
```

---

(http-status)=
## Statuscodes

Der Server sagt mit einer dreistelligen Zahl, wie es gelaufen ist. Die **erste Ziffer** zeigt die Gruppe.

| Gruppe | Bedeutung | Merkhilfe |
| :---: | :--- | :--- |
| {bdg-info}`1xx` | Information | Moment, ich arbeite noch |
| {bdg-success}`2xx` | Erfolg | alles gut |
| {bdg-primary}`3xx` | Weiterleitung | geh woanders hin |
| {bdg-warning}`4xx` | Fehler beim Client | **du** hast etwas falsch gemacht |
| {bdg-danger}`5xx` | Fehler beim Server | **der Server** hat ein Problem |

| Code | Name | Bedeutung | Gruppe |
| :---: | :--- | :--- | :---: |
| `200` | OK | Hat geklappt | 2xx |
| `201` | Created | Neu erstellt (nach `POST`) | 2xx |
| `202` | Accepted | Angenommen, wird später verarbeitet | 2xx |
| `204` | No Content | Hat geklappt, keine Daten zurück (nach `DELETE`) | 2xx |
| `301` | Moved Permanently | Adresse hat dauerhaft gewechselt | 3xx |
| `302` | Found | Vorübergehend woanders | 3xx |
| `304` | Not Modified | Nichts Neues, Cache nutzen | 3xx |
| `307` | Temporary Redirect | Vorübergehend woanders, Methode bleibt gleich | 3xx |
| `308` | Permanent Redirect | Dauerhaft woanders, Methode bleibt gleich | 3xx |
| `400` | Bad Request | Anfrage ist falsch aufgebaut | 4xx |
| `401` | Unauthorized | Nicht angemeldet | 4xx |
| `403` | Forbidden | Angemeldet, aber nicht erlaubt | 4xx |
| `404` | Not Found | Gibt es nicht | 4xx |
| `405` | Method Not Allowed | Methode für diese URL nicht erlaubt | 4xx |
| `409` | Conflict | Widerspruch mit dem aktuellen Stand (z. B. Name schon vergeben) | 4xx |
| `422` | Unprocessable Entity | Format ok, aber Inhalt falsch | 4xx |
| `429` | Too Many Requests | Zu viele Anfragen in kurzer Zeit | 4xx |
| `500` | Internal Server Error | Fehler im Server | 5xx |
| `502` | Bad Gateway | Server dahinter hat ungültig geantwortet | 5xx |
| `503` | Service Unavailable | Server gerade nicht verfügbar | 5xx |
| `504` | Gateway Timeout | Server dahinter hat zu lange gebraucht | 5xx |

```{tip}
Merke dir die drei häufigsten Verwechslungen: `401` = **wer bist du?** (nicht angemeldet), `403` = **du darfst nicht** (angemeldet, aber verboten), `404` = **gibt es nicht**.
```

---

(http-aufbau)=
## Aufbau von Request und Response

Beide bestehen aus **Startzeile**, **Headern** und optional einem **Body**.

Request:

```text
POST /users HTTP/1.1
Host: api.beispiel.ch
Content-Type: application/json
Accept: application/json

{"name": "Noemi"}
```

Response:

```text
HTTP/1.1 201 Created
Content-Type: application/json
Location: /users/7

{"id": 7, "name": "Noemi"}
```

| Teil | Im Request | In der Response |
| :--- | :--- | :--- |
| Startzeile | Methode, Pfad, Version (`POST /users HTTP/1.1`) | Version, Statuscode, Name (`HTTP/1.1 201 Created`) |
| Header | Zusatzinfos als `Name: Wert` | Zusatzinfos als `Name: Wert` |
| Leerzeile | Trennt Header und Body | Trennt Header und Body |
| Body | Daten, die gesendet werden (optional) | Daten, die zurückkommen (optional) |

### Wichtige Request-Header

| Header | Bedeutung | Beispiel |
| :--- | :--- | :--- |
| `Host` | An welche Domain geht die Anfrage | `api.beispiel.ch` |
| `Content-Type` | Format des gesendeten Body | `application/json` |
| `Accept` | Welches Format der Client haben möchte | `application/json` |
| `Authorization` | Zugangsdaten oder Token | `Bearer abc123` |
| `User-Agent` | Wer fragt | `Mozilla/5.0 ...`, `curl/8.0` |
| `Cookie` | Gespeicherte Cookies senden | `session=xyz` |
| `Origin` | Von welcher Seite kommt die Anfrage | `https://meine-seite.ch` |

### Wichtige Response-Header

| Header | Bedeutung | Beispiel |
| :--- | :--- | :--- |
| `Content-Type` | Format der Antwort | `application/json` |
| `Content-Length` | Grösse des Body in Bytes | `27` |
| `Location` | Wohin weitergeleitet wird oder wo die neue Ressource liegt | `/users/7` |
| `Set-Cookie` | Browser soll ein Cookie speichern | `session=xyz; HttpOnly` |
| `Cache-Control` | Wie lange die Antwort gespeichert werden darf | `max-age=3600` |
| `Access-Control-Allow-Origin` | Von welcher Seite die Antwort genutzt werden darf (CORS) | `https://meine-seite.ch` |

Häufige Inhaltstypen (`Content-Type`):

| Wert | Inhalt |
| :--- | :--- |
| `text/html` | Webseite |
| `application/json` | {doc}`JSON <json>`-Daten |
| `text/plain` | Reiner Text |
| `image/png` | PNG-Bild |
| `application/x-www-form-urlencoded` | Daten aus einem Formular |

---

(http-cookies)=
## Cookies und Login

HTTP vergisst nach jeder Antwort alles (*stateless*). Damit eine Seite dich trotzdem wiedererkennt, schickt der Server ein **Cookie** oder ein **Token**, das dein Browser bei jeder Anfrage mitsendet.

```{mermaid}
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: POST /login (Benutzer und Passwort)
    S-->>B: 200 OK + Set-Cookie: session=xyz
    B->>S: GET /profil + Cookie: session=xyz
    S-->>B: 200 OK + Profil von Noemi
```

| Begriff | Bedeutung | Gespeichert wo? |
| :--- | :--- | :--- |
| Cookie | Kleine Information, die der Browser automatisch mitsendet | Browser |
| Session | Login-Zustand, der auf dem Server gespeichert wird (Cookie enthält nur die ID) | Server |
| Token (z. B. JWT) | Signierter Ausweis, der in `Authorization` mitgeschickt wird | Browser oder App |

Wichtige Cookie-Eigenschaften:

| Eigenschaft | Bedeutung |
| :--- | :--- |
| `HttpOnly` | JavaScript kann das Cookie nicht lesen (schützt vor Diebstahl) |
| `Secure` | Wird nur über HTTPS gesendet |
| `SameSite` | Schränkt ein, ob das Cookie bei Anfragen von anderen Seiten mitgeschickt wird |
| `Max-Age` | Wie lange das Cookie gültig ist |

---

(http-https)=
## HTTPS und Versionen

**HTTPS** ist HTTP mit Verschlüsselung (TLS). Niemand im Netzwerk kann mitlesen oder die Daten verändern. Benutze immer HTTPS, wenn möglich.

| | HTTP | HTTPS |
| :--- | :--- | :--- |
| Verschlüsselt | nein | ja |
| Standard-Port | `80` | `443` |
| Schloss im Browser | nein | ja |
| Für Passwörter geeignet | nein | ja |

HTTP gibt es in mehreren Versionen. Die Befehle und Statuscodes bleiben gleich, nur die Übertragung wird schneller.

| Version | Neuerung | Transport |
| :--- | :--- | :--- |
| HTTP/1.1 | Textformat, eine Anfrage nach der anderen pro Verbindung | TCP |
| HTTP/2 | Mehrere Anfragen gleichzeitig über eine Verbindung | TCP |
| HTTP/3 | Schnellerer Verbindungsaufbau, robuster bei Netzwechsel | QUIC (über UDP) |

---

(http-testen)=
## HTTP testen

### Mit curl

```bash
curl https://api.github.com           # Antwort anzeigen
curl -i https://api.github.com        # Header und Body
curl -I https://api.github.com        # nur Header und Statuscode
curl -v https://api.github.com        # alles anzeigen, auch den Request
```

Daten senden (`POST`):

```bash
curl -X POST https://jsonplaceholder.typicode.com/posts \
  -H "Content-Type: application/json" \
  -d '{"title": "Hallo", "userId": 1}'
```

| Option | Bedeutung |
| :--- | :--- |
| `-i` | Header und Body anzeigen |
| `-I` | Nur Header anzeigen (`HEAD`-Anfrage) |
| `-v` | Ausführliche Ausgabe mit Request |
| `-X` | Methode festlegen (`POST`, `PUT`, `DELETE`) |
| `-H` | Header mitschicken |
| `-d` | Body mitschicken |
| `-L` | Weiterleitungen (`3xx`) automatisch folgen |

```{warning}
In Windows nutzt du `curl.exe` (in PowerShell ist `curl` ein Alias). In CMD müssen die Anführungszeichen im `-d` escaped werden: `-d "{\"title\": \"Hallo\"}"`. In PowerShell geht auch `Invoke-RestMethod`. Mehr dazu: {doc}`../betriebssysteme/windows/netzwerk`.
```

### Mit den Browser-DevTools

1. `F12` drücken und den Reiter **Network** öffnen.
2. Seite neu laden.
3. Auf eine Zeile klicken: Du siehst Methode, Statuscode, Header und Antwort.

| Reiter | Zeigt |
| :--- | :--- |
| Headers | Request- und Response-Header, Statuscode |
| Payload | Gesendete Daten (Body, Query) |
| Preview / Response | Antwort des Servers |
| Cookies | Gesendete und gesetzte Cookies |

Mehr dazu: {doc}`../tools/devtools`.

---

(http-fehler)=
## Häufige Fehler

| Meldung | Ursache | Lösung |
| :--- | :--- | :--- |
| `404 Not Found` | Falsche URL oder Pfad | URL und Tippfehler prüfen |
| `401 Unauthorized` | Kein oder falscher Login | `Authorization`-Header prüfen |
| `403 Forbidden` | Keine Berechtigung | Rechte des Benutzers prüfen |
| `405 Method Not Allowed` | Falsche Methode (z. B. `GET` statt `POST`) | Methode anpassen |
| `415 Unsupported Media Type` | `Content-Type` fehlt oder passt nicht | `Content-Type: application/json` setzen |
| `429 Too Many Requests` | Zu viele Anfragen | Kurz warten, weniger oft anfragen |
| `500 Internal Server Error` | Fehler im Server-Code | Server-Log prüfen |
| `502` / `504` | Server hinter dem Proxy antwortet nicht | Server-Dienst und Weiterleitung prüfen |
| `Connection refused` | Server läuft nicht oder falscher Port | Port und Server prüfen |
| `CORS error` (Browser) | Server erlaubt die Anfrage von dieser Seite nicht | `Access-Control-Allow-Origin` im Server setzen |

---

## Beispiel: Ein kleiner Ablauf

```bash
nslookup api.github.com              # 1. DNS: Welche IP?
curl -I https://api.github.com       # 2. Request senden, Statuscode ansehen
curl https://api.github.com          # 3. Antwort (JSON) lesen
```

---

## Merksätze

```{admonition} Das Wichtigste in Kürze
:class: important

1. HTTP = **Request** vom Client, **Response** vom Server.
2. `GET` liest, `POST` erstellt, `PUT` ersetzt, `PATCH` ändert, `DELETE` löscht.
3. Statuscodes: `2xx` gut, `3xx` Weiterleitung, `4xx` Client-Fehler, `5xx` Server-Fehler.
4. `401` = nicht angemeldet, `403` = nicht erlaubt, `404` = nicht gefunden.
5. HTTP merkt sich nichts (stateless), Cookies und Tokens übernehmen das Erinnern.
6. HTTPS = HTTP verschlüsselt, Port `443`. Immer bevorzugen.
```

---

## Weiterführend (offizielle Dokumentation)

- [HTTP (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP): Übersicht und Anleitungen
- [HTTP-Methoden (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods): alle Methoden
- [HTTP-Statuscodes (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status): alle Codes
- [HTTP-Header (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers): alle Header
- [HTTP-Cookies (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies): Cookies im Detail
- [curl Dokumentation](https://curl.se/docs/manpage.html): alle Optionen

Zurück zu: {doc}`dns`. Weiter mit: {doc}`json`. Übersicht: {doc}`index`
