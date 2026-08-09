# MeshCore Observer → MQTT Bridge

Ein Docker-Stack, der einen **MeshCore-Companion-Node** übers Netzwerk anzapft,
jedes gehörte LoRa-Paket nach MQTT schiebt und es damit an einen
Netzwerk-Analyzer (z. B. eine Mesh-Map) meldet — und gleichzeitig lokal
spiegelt.

Läuft auf jedem Linux-Host mit Docker. Kein Raspberry Pi nötig, kein USB-Kabel
zum Node, kein Reflash.

---

## Inhalt

1. [Was das hier ist](#1-was-das-hier-ist)
2. [Das Konzept](#2-das-konzept)
3. [Architektur](#3-architektur)
4. [Warum genau diese Software](#4-warum-genau-diese-software)
5. [Voraussetzungen](#5-voraussetzungen)
6. [Installation Schritt für Schritt](#6-installation-schritt-für-schritt)
7. [Verifikation](#7-verifikation)
8. [Betrieb](#8-betrieb)
9. [Troubleshooting](#9-troubleshooting)
10. [Sicherheit](#10-sicherheit)
11. [Dateien im Repo](#11-dateien-im-repo)

---

## 1. Was das hier ist

### Das Problem

Du hast einen MeshCore-Node, der Funkverkehr hört. Diese Information bleibt im
Node. Ein Analyzer/eine Map will sie haben — aber der Node kann nicht selbst
MQTT über TLS sprechen. Es braucht etwas dazwischen.

### Die übliche Lösung

Raspberry Pi, USB-Kabel zum Node, Python-Skript. Funktioniert, heißt aber: ein
zusätzliches Gerät, ein Kabel, und der Node muss physisch neben dem Pi liegen.

### Diese Lösung

Der Node hängt per **WLAN** im LAN und macht einen **TCP-Port** auf. Ein
Container auf einem Server, den du ohnehin schon betreibst, verbindet sich
dorthin. Der Node darf stehen, wo der Funk gut ist — der Server, wo Strom und
Netz sind.

### Was du am Ende hast

- Jedes gehörte Paket landet beim Analyzer, dein Node erscheint auf dessen Map
- Dieselben Pakete liegen zusätzlich in einem **lokalen** MQTT-Broker: deine
  Daten, deine Historie, unabhängig davon, ob der Upstream läuft
- Der Stack startet mit einem Befehl neu und verbindet sich von selbst wieder

### Was das hier *nicht* ist

- **Kein Repeater.** Der Node hört zu und leitet nichts weiter.
- **Keine Brücke zwischen Funknetzen.** Pakete gehen nur in eine Richtung: Funk
  → MQTT. Nichts wird zurück in den Äther gesendet.
- **Kein Ersatz für die Map.** Wenn dir die Map des Betreibers reicht, brauchst
  du den lokalen Teil nicht.

> **Der Node kann mehr als dieser Stack.** Der MeshCore-Companion trägt mehrere
> gleichzeitige TCP-Clients. Dieser Stack sendet weiterhin nichts — aber wer
> einen zweiten Client anhängt, kann über denselben Node sehr wohl senden.
>
> Bei uns läuft dafür ein zweiter Stack auf einem eigenen Host im selben Netz
> (`ipnet-mesh/meshcore-mqtt`, eigener Topic-Prefix, eigener Automatik-Kanal,
> eigener Rate-Limit-Layer).
> **Der Node ist damit nicht mehr ausschließlich empfangend.** Der
> Observer-Betrieb bleibt davon unberührt: beide Verbindungen stehen parallel,
> die Paketzählung läuft über den Verbindungsaufbau des zweiten Clients hinweg
> lückenlos weiter.

---

## 2. Das Konzept

### MeshCore-Rollen in einem Satz

| Rolle | Aufgabe |
|---|---|
| **Companion** | Hängt an einem Client (App, Rechner). Sendet und empfängt für *dich*. Leitet fremde Pakete **nicht** weiter. |
| **Repeater** | Nimmt fremde Pakete an und sendet sie weiter. Trägt das Netz. |
| **Room Server** | Wie ein Repeater, plus Nachrichtenspeicher für Gruppen. |

Wir benutzen einen **Companion**. Klingt zunächst falsch — aber genau das ist
der Punkt.

### Warum ein Companion und kein Repeater

Ein Companion hat einen **Client-Port**. Über den kann sich Software anhängen
und bekommt strukturierte Ereignisse: „Paket empfangen, Typ X, SNR 12.5,
RSSI −48, Rohdaten ABCD…". Genau das brauchen wir.

Ein Repeater hat so einen Port nicht. Bei ihm bleibt nur, die serielle
Debug-Ausgabe mitzulesen und Text zu parsen — brüchig, und er muss per USB am
Rechner hängen.

Dass der Companion nichts weiterleitet, ist hier ein **Vorteil**: Er hört mit,
ohne das Netz zusätzlich zu belasten. Ein reiner Beobachter.

### Der Ablauf

```
1.  LoRa-Paket kommt über Funk an
2.  Node dekodiert Header, misst SNR und RSSI
3.  Node schiebt das Ereignis über TCP an alle verbundenen Clients
4.  Bridge (Container) baut daraus JSON
5.  Bridge publiziert dasselbe JSON an ZWEI MQTT-Broker
       -> lokaler Mosquitto   (dein Spiegel)
       -> Upstream-Broker     (Analyzer/Map)
6.  Analyzer aggregiert, was alle Observer gemeldet haben, und zeichnet die Map
```

Schritt 5 ist der Kern: **eine Quelle, zwei Ziele.** Nicht zwei Programme, die
sich beide an den Node hängen. Ein Programm, das doppelt publiziert.

### Was ein „Observer" ist

Ein Observer ist ein Node plus Software, die dessen Beobachtungen meldet. Diese
Software sendet keine eigenen Inhalte ins Netz (außer dem normalen Advert, mit
dem sich jeder Node vorstellt) — der Node selbst kann daneben durchaus einen
zweiten, sendenden Client tragen, siehe Hinweis in Abschnitt 1. Der Analyzer
sieht:

> „Observer A hat Paket `28376B19…` mit SNR 13.25 gehört, Observer B dasselbe
> Paket mit SNR 4.0."

Aus vielen solchen Meldungen entsteht die Netzkarte. Mehr Observer = genaueres
Bild. Deshalb ist es sinnvoll, einen beizusteuern.

### Das Topic-Schema

```
meshcore/<IATA>/<PUBLIC_KEY>/packets     jedes gehörte Paket
meshcore/<IATA>/<PUBLIC_KEY>/status      online/offline, Firmware, Radio-Settings
```

- `<IATA>` — dreistelliger Flughafencode der Region (`KLU`, `ORD`, `SEA`, …).
  Der Analyzer sortiert danach in Netze.
- `<PUBLIC_KEY>` — 64 Hex-Zeichen, die Identität **deines Observer-Nodes**. Die
  Bridge liest sie beim Verbinden aus. Nicht von Hand setzen.

Auf `status` liegt ein **Last Will and Testament**: Bricht die Verbindung weg,
schickt der Broker automatisch `offline`. So sieht der Analyzer den Ausfall,
ohne dass jemand Bescheid geben muss.

---

## 3. Architektur

```
                    ~~~ LoRa 868 MHz ~~~
                             │
                             ▼
        ┌────────────────────────────────────┐
        │  MeshCore Companion Node           │
        │  z. B. Heltec V3 (ESP32-S3+SX1262) │
        │  im WLAN, TCP-Port 5000            │
        └────────────────────────────────────┘
                             │
                             │  TCP  (mehrere Clients erlaubt)
                             ▼
   ╔═════════════════════════════════════════════════════════════╗
   ║  Docker-Host                                                ║
   ║                                                             ║
   ║   ┌─────────────────────────────────────────────────┐       ║
   ║   │  bridge                                         │       ║
   ║   │  meshcore-packet-capture                        │       ║
   ║   │                                                 │       ║
   ║   │   liest Ereignisse ──► baut JSON ──► publiziert │       ║
   ║   └───────────┬──────────────────────┬──────────────┘       ║
   ║               │ MQTT1                │ MQTT2                ║
   ║               ▼                      │                      ║
   ║   ┌───────────────────────┐          │                      ║
   ║   │  mosquitto            │          │                      ║
   ║   │  lokaler Broker       │          │                      ║
   ║   │  1883 / 9001          │          │                      ║
   ║   └───────────┬───────────┘          │                      ║
   ║               │                      │                      ║
   ╚═══════════════╪══════════════════════╪══════════════════════╝
                   │                      │
                   ▼                      │  WebSockets + TLS, Port 443
        deine Auswertung                  ▼
        (Grafana, Node-RED,   ┌──────────────────────────────┐
         eigene Skripte)      │  Upstream-Broker (Analyzer)  │
                              │  → Map                       │
                              └──────────────────────────────┘
```

### Die zwei Container

| Service | Image | Aufgabe |
|---|---|---|
| `bridge` | `ghcr.io/agessaman/meshcore-packet-capture` | Node → MQTT, doppelt publizieren |
| `mosquitto` | `eclipse-mosquitto:2` | lokaler Broker, dein Spiegel |

Mehr braucht es nicht. Zusammen ~150 MB RAM.

### Bewusst weggelassen: ein Web-UI

Es gibt fertige Oberflächen (z. B. MeshMonitor), die sich an den lokalen Broker
hängen. Sie sind hier absichtlich **nicht** dabei: Der Analyzer des Betreibers
zeigt dieselben Daten bereits aufbereitet und über alle Observer aggregiert. Ein
eigenes UI verdoppelt das nur — und kostet Speicher, eine Datenbank und
Angriffsfläche.

Wer es trotzdem will, hängt es später an `mosquitto` (Topic `meshcore/#`). Der
Stack ändert sich dafür nicht.

### Warum überhaupt ein lokaler Broker

Der Upstream ist fremde Infrastruktur. Er kann abschalten, dich sperren, Daten
nach 30 Tagen wegwerfen. Der lokale Mosquitto kostet ~10 MB RAM und gibt dir:

- **Debugging** — `mosquitto_sub -t '#'` zeigt sofort, ob überhaupt etwas ankommt
- **Unabhängigkeit** — deine Daten bleiben, egal was oben passiert
- **Anschlusspunkt** — Grafana, Node-RED, Home Assistant, eigene Skripte

### Warum WebSockets auf Port 443

Nicht wegen MQTT, sondern wegen der Netze dazwischen. Der native MQTT-Port 8883
ist in Firmennetzen, Hotel-WLANs und hinter manchen Providern dicht. Port 443
mit TLS sieht für jede Firewall aus wie normales HTTPS und kommt praktisch
überall durch. Der Analyzer terminiert das per Reverse Proxy und reicht es
intern an seinen Broker weiter.

### Zwei Auth-Verfahren

| Verfahren | Wie | Wann |
|---|---|---|
| **Benutzer/Passwort** | Betreiber gibt dir Zugangsdaten | einfach, üblich bei kleinen Netzen |
| **JWT-Token** | Node signiert selbst mit seinem privaten Schlüssel | selbstregistrierend, kein manuelles Anlegen |

Dieser Stack ist auf **Benutzer/Passwort** eingestellt
(`PACKETCAPTURE_MQTT2_USE_AUTH_TOKEN=false`). Für JWT stattdessen `true` setzen
und `PACKETCAPTURE_MQTT2_TOKEN_AUDIENCE` auf den Hostnamen des Brokers.

> **Stolperstein `OWNER_PUBLIC_KEY`:** Der Wert wird im Tool ausschließlich als
> JWT-Claim `owner` gesetzt. Bei Benutzer/Passwort-Auth geht er **gar nicht**
> über die Leitung. Wenn ein Betreiber ihn verlangt, muss er entweder JWT
> aktivieren oder den Key außerhalb erfassen.

---

## 4. Warum genau diese Software

Drei Kandidaten wurden geprüft. Zwei Anforderungen mussten gleichzeitig erfüllt
sein:

- **A** — MeshCore-**Companion**-Protokoll über TCP sprechen
- **B** — MQTT über **WSS auf 443** mit Benutzer/Passwort, im Topic-Format mit
  IATA-Code

| Kandidat | A | B | Ergebnis |
|---|---|---|---|
| **meshcore-packet-capture** | ✅ | ✅ | **gewählt** |
| openhop_repeater | ❌ | ✅ | verworfen |
| meshcoretomqtt | ❌ | ❌ | verworfen |

**meshcore-packet-capture** — `PACKETCAPTURE_CONNECTION_TYPE=tcp`, Default-Port
5000, exakt der Companion-Port. MQTT mit `TRANSPORT=websockets`, `USE_TLS`,
`TLS_VERIFY`, `USERNAME`/`PASSWORD`. Topics
`meshcore/{IATA}/{PUBLIC_KEY}/packets`. Mehrere Broker parallel über
`MQTT1_*`, `MQTT2_*`. Fertiges Image auf GHCR.

**openhop_repeater** — kann MQTT tadellos (`format: letsmesh`, `iata_code`,
`transport: websockets`). Aber `radio_type: pymc_tcp` erwartet ein
**openhop_modem** auf **TCP 5055**. Anderes Protokoll, anderer Port. Es spricht
nicht mit einem MeshCore-Companion.

**meshcoretomqtt** — liest die serielle Debug-Ausgabe eines Repeaters, kein
Companion-Protokoll. MQTT ohne WSS, ohne TLS, feste Topics
(`meshcore/raw`, `/debug`, `/packets`) ohne IATA. Scheitert an beidem.

---

## 5. Voraussetzungen

### Hardware

- Ein **MeshCore-Companion-Node** mit WLAN und aktivem TCP-Server. Getestet mit
  Heltec WiFi LoRa 32 V3 und der `..._companion_radio_usb_tcp`-Firmware.
- Ein **Linux-Host** mit Docker. Ein bestehender Server genügt; der Stack
  braucht ~150 MB RAM.

### Am Node vorher einstellen

Das passiert **am Node**, nicht in diesem Stack. Ohne das hört er nichts.

| Einstellung | Bedeutung |
|---|---|
| WLAN + TCP-Server | muss aus dem LAN erreichbar sein |
| Feste IP | DHCP-Reservierung im Router — **nicht optional** |
| Radio-Preset | Frequenz, Bandbreite, Spreading Factor, Coding Rate |
| Node-Name | erscheint so beim Analyzer |
| Position | für die Map |

Das **Radio-Preset** muss exakt dem deiner Region entsprechen. Weicht auch nur
ein Wert ab, ist der Node taub — die Bridge verbindet sich sauber und liefert
nie ein Paket. Das Preset gibt der Netzbetreiber vor.

### Vom Betreiber besorgen

- Hostname und Port des Upstream-Brokers
- Benutzername und Passwort
- den IATA-Code der Region

### Prüfen, ob der Node erreichbar ist

```bash
timeout 2 bash -c 'echo > /dev/tcp/<NODE_IP>/5000' && echo "erreichbar" || echo "NICHT erreichbar"
```

Die IP nicht raten. Im Router nachsehen oder das Subnetz absuchen:

```bash
for i in $(seq 1 254); do
  (timeout 1 bash -c "echo > /dev/tcp/192.168.1.$i/5000" 2>/dev/null \
     && echo "Port 5000 offen: 192.168.1.$i") &
done; wait
```

Melden sich mehrere Hosts, hilft der zweite Port: MeshCore-Companions machen
zusätzlich **8765** (WebSocket) auf. Wer beides offen hat, ist der Node.

---

## 6. Installation Schritt für Schritt

### Schritt 1 — Repo holen

```bash
git clone https://github.com/achildrenmile/carinthiameshobserver.git
cd carinthiameshobserver/stack
```

### Schritt 2 — Konfiguration anlegen

```bash
cp .env.example .env
chmod 600 .env
```

`.env` öffnen und ausfüllen. Die Kommentare in der Datei erklären jedes Feld.

**Die Quoting-Regel, an der die meisten scheitern:**

```bash
# richtig
CARINTHIA_PASS=aB3d]Xy7"qz?

# falsch - die Anführungszeichen werden Teil des Passworts
CARINTHIA_PASS="aB3d]Xy7\"qz?"
```

`]`, `"`, `?`, `!`, `&` und Leerzeichen sind unproblematisch. Zwei Zeichen
nicht:

- `#` — leitet einen Kommentar ein, der Rest der Zeile verschwindet
- `$` — löst Compose-Interpolation aus

Enthält dein Passwort eines davon, lass es dir vom Betreiber ändern.

### Schritt 3 — Host-Ports prüfen

```bash
for p in 1883 9001; do
  ss -ltn "sport = :$p" | grep -q LISTEN && echo "$p BELEGT" || echo "$p frei"
done
```

Belegt? In `.env` ausweichen:

```
MOSQUITTO_HOST_PORT=1884
MOSQUITTO_WS_HOST_PORT=9002
```

Das betrifft nur die Ports **nach außen**. Container-intern bleibt alles auf
1883/9001, die Bridge erreicht den Broker über den Namen `mosquitto` im
Compose-Netz — unabhängig davon, was du außen wählst.

### Schritt 4 — Passwort für den lokalen Broker erzeugen

Nur alphanumerisch, siehe Quoting-Regel:

```bash
tr -dc 'A-Za-z0-9' </dev/urandom | head -c 32; echo
```

Ergebnis in `.env` als `LOCAL_MQTT_PASS` eintragen.

### Schritt 5 — Passwortdatei für Mosquitto anlegen

Mosquitto liest Benutzer aus einer gehashten Datei. Die erzeugt sein eigenes
Werkzeug — deshalb der Umweg über einen Wegwerf-Container:

```bash
cd config/mosquitto

docker run --rm --user $(id -u):$(id -g) -v "$PWD":/work eclipse-mosquitto:2 \
  mosquitto_passwd -c -b /work/passwd meshbridge 'DEIN_PASSWORT'

docker run --rm -v "$PWD":/work alpine:3 \
  sh -c 'chown 1883:1883 /work/passwd && chmod 600 /work/passwd'

cd ../..
```

Was hier passiert:

- `-c` legt die Datei **neu** an und verwirft alle bestehenden Benutzer.
  Zum *Hinzufügen* eines weiteren Benutzers **ohne** `-c` aufrufen.
- Der zweite Befehl setzt Eigentümer **1883** — die UID, unter der Mosquitto im
  Container läuft. Ohne das kann er die Datei nicht lesen und startet nicht.
- `600` heißt: dein Host-Benutzer kann sie danach selbst nicht mehr lesen. Das
  ist Absicht.

> Die Datei steht in `.gitignore`. Sie enthält zwar nur Hashes, aber Hashes sind
> angreifbar. Nicht committen.

### Schritt 6 — Mosquitto starten

Zuerst allein, damit ein Fehler eindeutig zuzuordnen ist:

```bash
docker compose up -d mosquitto
docker compose ps
```

Erwartet: `healthy`. Sonst:

```bash
docker compose logs mosquitto
```

### Schritt 7 — Bridge starten

```bash
docker compose up -d bridge
docker compose logs -f bridge
```

Erwartet:

```
Connecting via TCP to <NODE_IP>:5000
Connected to: {'public_key': '…', 'name': 'DEIN-NODE', 'radio_freq': 869.618, …}
Connected to local-mosquitto at mosquitto:1883 (transport=tcp, tls=False)
Connected to carinthiamesh at mqtt.example-mesh.org:443 (transport=websockets, tls=True)
Connected to 2 MQTT broker(s)
```

**Prüfe die Zeile `Connected to:`.** Sie zeigt Name, Public Key und die
tatsächlichen Radio-Einstellungen des Nodes. Stimmt das Preset nicht mit deiner
Region überein, siehst du es hier — und weißt sofort, warum später keine Pakete
kommen.

### Schritt 8 — Passwort im Container verifizieren

Der wichtigste Schritt, und der am häufigsten übersprungene:

```bash
docker compose exec bridge printenv PACKETCAPTURE_MQTT2_PASSWORD | od -c
```

`od -c` zeigt jedes Byte einzeln. Vergleiche zeichenweise mit dem Sollwert.
Tauchen am Anfang oder Ende `"` auf, die nicht hingehören, ist die
Quoting-Falle zugeschnappt.

### Schritt 9 — Alles zusammen

```bash
docker compose up -d
docker compose ps
```

Zwei Services, beide `healthy`. Fertig.

---

## 7. Verifikation

Der Reihe nach. Bei einem Fehlschlag dort stehen bleiben, nicht weiterlaufen.

### 7.1 Kommen Pakete lokal an?

```bash
docker compose exec mosquitto sh -c \
  'mosquitto_sub -h 127.0.0.1 -t "#" -v -u "$MOSQ_USER" -P "$MOSQ_PASS"'
```

Erwartet: laufend Zeilen wie

```
meshcore/XXX/A1B2…/packets {"origin":"DEIN-NODE","type":"PACKET","SNR":"12.5","RSSI":"-48",…}
```

Kommt nichts? Erst in die Bridge-Logs sehen. Steht dort `Captured packet`, liegt
es am Broker. Steht dort nichts, hört der Node nichts — dann ist das
Radio-Preset dran, nicht die Software.

Bei einem stillen Netz kann es dauern. Zum Erzwingen im Funknetz eine Nachricht
absetzen; der Observer sollte sie sehen.

### 7.2 Steht der Upstream?

```bash
docker compose logs bridge | grep -i carinthia
```

Erwartet:

```
Connected to carinthiamesh at mqtt.example-mesh.org:443 (transport=websockets, tls=True)
Connected to MQTT broker: carinthiamesh
```

**Beide** Zeilen müssen da sein. Die erste heißt nur „Socket steht". Die zweite
kommt aus dem Connect-Callback und bedeutet: der Broker hat CONNACK ohne Fehler
geschickt — Authentifizierung akzeptiert.

`Connection Refused: not authorised` → Passwort. Zurück zu Schritt 8.

### 7.3 Geht es an beide Broker?

```bash
docker compose logs bridge | grep "Captured packet"
```

```
📦 Captured packet #1: F type 4, 126 bytes, SNR: 13.25, RSSI: -48, hash: 2837…  (MQTT: 2/2)
```

`(MQTT: 2/2)` heißt: an beide Broker publiziert. Steht dort `1/2`, hat einer
abgelehnt.

### 7.4 Ist der Node beim Analyzer sichtbar?

Viele Analyzer bieten offene JSON-Endpunkte:

```bash
curl -s https://map.example-mesh.org/api/observers | jq '.observers[]'
curl -s https://map.example-mesh.org/api/stats
```

Suche deinen Node-Namen. `first_seen` sollte ungefähr dem Zeitpunkt entsprechen,
an dem du den Upstream scharf gemacht hast.

> `last_seen` steigt nur, wenn Funkverkehr hereinkommt. Bei stillem Netz bleibt
> der Wert stehen, ohne dass etwas kaputt ist. Immer gegen die Bridge-Logs
> gegenprüfen.

### 7.5 Übersteht es einen Neustart?

```bash
docker compose down
docker compose up -d
sleep 30
docker compose ps
docker compose logs bridge | grep "Connected to MQTT broker"
```

Beide Broker müssen wieder auftauchen. Erst wenn das klappt, ist der Stack
fertig.

---

## 8. Betrieb

### Alltag

```bash
docker compose ps                    # Status
docker compose logs -f bridge        # mitlesen
docker compose restart bridge        # nur Bridge neu
docker compose down                  # stoppen, Volumes bleiben
docker compose up -d                 # starten
```

### Aktualisieren

```bash
docker compose pull
docker compose up -d
```

### Mitlesen

Im Container:

```bash
docker compose exec mosquitto sh -c \
  'mosquitto_sub -h 127.0.0.1 -t "#" -v -u "$MOSQ_USER" -P "$MOSQ_PASS"'
```

Von außen (Host-Port):

```bash
source .env
mosquitto_sub -h 127.0.0.1 -p "$MOSQUITTO_HOST_PORT" -t '#' -v \
  -u "$LOCAL_MQTT_USER" -P "$LOCAL_MQTT_PASS"
```

### Benutzer im lokalen Broker ändern

```bash
cd config/mosquitto

# HINZUFÜGEN - ohne -c, sonst sind alle anderen weg
docker run --rm --user $(id -u):$(id -g) -v "$PWD":/work eclipse-mosquitto:2 \
  mosquitto_passwd -b /work/passwd NEUER_USER NEUES_PASSWORT

# Rechte wiederherstellen - nach JEDER Änderung
docker run --rm -v "$PWD":/work alpine:3 \
  sh -c 'chown 1883:1883 /work/passwd && chmod 600 /work/passwd'

cd ../.. && docker compose up -d
```

> Änderst du das Passwort des Bridge-Benutzers, muss `LOCAL_MQTT_PASS` in `.env`
> mit. Und: **`docker compose restart` liest eine geänderte `.env` nicht.**
> Immer `docker compose up -d`, sonst läuft der Healthcheck mit dem alten
> Passwort und der Container kippt auf `unhealthy`.

### Upstream vorübergehend abschalten

```bash
sed -i 's/^CARINTHIA_ENABLED=.*/CARINTHIA_ENABLED=false/' .env
docker compose up -d bridge
```

Lokal läuft weiter. Praktisch beim Debuggen von Zugangsdaten.

---

## 9. Troubleshooting

| Symptom | Wahrscheinliche Ursache | Behebung |
|---|---|---|
| `Connection refused` zum Node | Node nicht im WLAN, IP gewandert | DHCP-Reservierung prüfen; `timeout 2 bash -c 'echo > /dev/tcp/<IP>/5000'` |
| Bridge verbindet, aber **nie** ein Paket | Radio-Preset am Node falsch | Werte in der `Connected to:`-Zeile gegen das Regions-Preset halten. Am Node korrigieren, nicht hier |
| Pakete nur sehr selten | HF-Lage | Antenne, Standort, Höhe. Keine Softwarefrage |
| `Failed to connect to any MQTT broker`, Container endet | kein Broker erreichbar | Reihenfolge: erst `mosquitto` `healthy`, dann `bridge` |
| TLS-Handshake scheitert | Systemzeit falsch, dann Zertifikatskette | `timedatectl` prüfen (abgelaufene Zertifikate bei falscher Uhr!), dann `openssl s_client -connect HOST:443` |
| `Connection Refused: not authorised` (Upstream) | Passwort abgeschnitten oder mit Quotes | `docker compose exec bridge printenv PACKETCAPTURE_MQTT2_PASSWORD \| od -c` |
| `Connection Refused: not authorised` (lokal) | `.env` passt nicht zu `passwd` | Benutzer neu setzen, dann `docker compose up -d` (nicht `restart`) |
| Nur MQTT1 verbindet | Lücke in der Broker-Nummerierung | Die Suche bricht beim ersten fehlenden `PACKETCAPTURE_MQTT<n>_ENABLED` ab. Lückenlos ab 1, jeder Slot mit `_ENABLED` |
| Bridge publiziert an fremde Broker | Mount von `config/meshcore-etc` fehlt | Das Image bringt ein Broker-Preset mit, das ohne den Mount die Slots belegt. Mount prüfen, `docker compose up -d --force-recreate bridge` |
| mosquitto startet nicht, `Error opening password file` | `passwd` gehört nicht UID 1883 oder fehlt | `chown`-Befehl aus Schritt 5 wiederholen |
| `passwd` ist plötzlich ein **Verzeichnis** | Bind-Mount zeigte auf eine nicht existierende Datei | Verzeichnis löschen, Datei nach Schritt 5 neu erzeugen |
| Node nicht auf der Map | falscher IATA-Code oder falsches Topic | Topic beim Mitlesen gegen `meshcore/<IATA>/<PUBKEY>/packets` halten |
| `Failed to enable TCP keepalive` | Socket lässt die Option nicht setzen | kosmetisch. Auto-Reconnect greift trotzdem |
| Port bereits belegt | anderer Dienst auf dem Host | Host-Port in `.env` ändern |

### Vorgehen, wenn nichts offensichtlich ist

1. **Von unten nach oben.** Node erreichbar? → Bridge verbunden? → lokale
   Pakete? → Upstream verbunden? → Upstream nimmt an?
2. **Der erste Fehler zählt.** Alles danach ist Folgefehler.
3. **Log lesen, nicht raten.** `docker compose logs bridge | head -50` zeigt die
   komplette Startsequenz.
4. **Bei TLS immer zuerst die Uhr.** Eine falsche Systemzeit erzeugt
   Zertifikatsfehler, die wie ein Zertifikatsproblem aussehen und keines sind.

---

## 10. Sicherheit

### Was hier nicht hineingehört

Dieses Repo ist öffentlich. Es enthält **keine** Zugangsdaten und darf nie
welche enthalten.

| Datei | Im Repo? | Warum |
|---|---|---|
| `.env.example` | ✅ | nur Platzhalter |
| `.env` | ❌ | echte Passwörter |
| `config/mosquitto/passwd` | ❌ | Passwort-Hashes |
| `docker-compose.yml` | ✅ | nur `${VARIABLEN}` |
| `config/**` | ✅ | Struktur, keine Geheimnisse |

Beide gefährlichen Dateien stehen in `.gitignore`. Vor jedem Commit:

```bash
git status --short
git diff --cached | grep -i -E 'password|passwd|secret|token' || echo "sauber"
```

### Ist der Public Key geheim?

Nein. Der **Public** Key ist die öffentliche Identität des Nodes; er steht
ohnehin in jedem Advert und auf der Map. Der **private** Schlüssel bleibt auf
dem Node und verlässt ihn nie — die Bridge sieht ihn nicht.

### Netzwerk

- Der lokale Broker läuft ohne TLS. Das ist in Ordnung, solange er im LAN
  bleibt. **Nicht ins Internet exponieren.**
- Hängst du später doch ein Web-UI an, gehört es hinter einen Reverse Proxy mit
  Authentifizierung — die meisten dieser Oberflächen sind vor dem ersten Login
  offen.
- Der Upstream läuft über TLS mit Zertifikatsprüfung. `TLS_VERIFY=false` ist
  ausschließlich ein Debug-Werkzeug — danach zurückstellen.

### Was du nicht tun solltest

Keine synthetischen Pakete oder Adverts an den Upstream schicken. Analyzer-
Betreiber sperren Zugänge, wenn ihre Daten oder APIs zum Überbrücken getrennter
Funknetze benutzt werden. Wenn du so etwas zum Testen brauchst: ausschließlich
gegen den lokalen Broker, und klar als manuell gepflegt markieren.

---

## 11. Dateien im Repo

```
.
├── README.md                              dieses Dokument
├── LICENSE
├── .gitignore                             schützt .env und passwd
└── stack/
    ├── docker-compose.yml                 die zwei Services
    ├── .env.example                       Vorlage - kopieren nach .env
    └── config/
        ├── mosquitto/
        │   └── mosquitto.conf             Listener, Persistence, Auth
        └── meshcore-etc/
            ├── config.toml                Basis-Config der Bridge
            └── config.d/                  leer, absichtlich
```

### Warum `config/meshcore-etc` gemountet wird

Das Bridge-Image bringt unter `/etc/meshcore-packet-capture/config.d/` ein
Broker-Preset mit, das beim Start die Broker-Slots `MQTT1`/`MQTT2` belegt — mit
fremden Brokern und Token-Auth. Der Mount ersetzt das Verzeichnis **komplett**
und räumt das Preset weg. Deshalb liegt hier ein leeres `config.d/`.

Die Reihenfolge ist: echte Prozessumgebung (`environment:` in Compose) schlägt
TOML. Was in `config.toml` steht, ist also nur Vorgabe für alles, was Compose
nicht setzt. Zugangsdaten stehen bewusst **nicht** dort, sondern kommen aus
`.env`.

### Broker-Slots

Die Bridge sucht Broker fortlaufend ab `MQTT1` und bricht beim ersten fehlenden
`PACKETCAPTURE_MQTT<n>_ENABLED` ab. Die Nummerierung muss also **lückenlos**
sein, und jeder Slot braucht ein `_ENABLED` — auch wenn es `false` ist.

Ein dritter Broker geht so:

```yaml
PACKETCAPTURE_MQTT3_ENABLED: "true"
PACKETCAPTURE_MQTT3_NAME: zweiter-analyzer
PACKETCAPTURE_MQTT3_SERVER: mqtt.anderer-analyzer.org
PACKETCAPTURE_MQTT3_PORT: "443"
PACKETCAPTURE_MQTT3_TRANSPORT: websockets
PACKETCAPTURE_MQTT3_USE_TLS: "true"
PACKETCAPTURE_MQTT3_USE_AUTH_TOKEN: "false"
PACKETCAPTURE_MQTT3_USERNAME: ${ANDERER_USER}
PACKETCAPTURE_MQTT3_PASSWORD: ${ANDERER_PASS}
```

---

## Danke an

- [agessaman/meshcore-packet-capture](https://github.com/agessaman/meshcore-packet-capture)
  — die Bridge
- [MeshCore](https://meshcore.co.uk/) — Firmware und Protokoll

## Lizenz

MIT, siehe [LICENSE](LICENSE).
