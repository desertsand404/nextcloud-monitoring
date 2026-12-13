# Wazuh mit Docker (Single-Node)

Wazuh ist eine Open-Source-Plattform für Sicherheitsüberwachung. Sie sammelt Logs und Sicherheitsereignisse von Rechnern ein und wertet sie aus.

In dieser Übung starten Sie Wazuh als drei Container auf einem Docker-Host:

| Dienst | Aufgabe |
|---|---|
| `wazuh.manager` | nimmt Daten von Agenten entgegen und wertet sie aus |
| `wazuh.indexer` | speichert die Ereignisse und macht sie durchsuchbar |
| `wazuh.dashboard` | Weboberfläche zum Auswerten |

Die drei Dienste sprechen nur verschlüsselt miteinander. Deshalb erzeugen Sie vor dem ersten Start Zertifikate.

Die Compose-Dateien liefert Wazuh selbst. Sie klonen dafür das offizielle Repository in der Version **v4.14.11**.

---

## Voraussetzungen

**Hardware des Docker-Hosts**

- mindestens 4 CPU-Kerne
- mindestens 8 GB RAM
- mindestens 50 GB freier Speicher

Prüfen Sie das mit:

```bash
nproc
free -h
df -h /var/lib/docker
```

**Software**

- Docker Engine mit Compose-Plugin (`docker compose version` liefert eine Versionsnummer)
- Git

**Freie Ports auf dem Host**

| Port | Dienst |
|---|---|
| 443/tcp | Dashboard (Weboberfläche) |
| 1514/tcp, 1515/tcp | Verbindung und Anmeldung der Agenten |
| 514/udp | Syslog-Empfang |
| 9200/tcp | Indexer |
| 55000/tcp | Wazuh-API |

Prüfen Sie, ob einer dieser Ports schon belegt ist:

```bash
sudo ss -tulpn | grep -E ':(443|1514|1515|514|9200|55000)\b'
```

Erscheint keine Ausgabe, sind alle Ports frei.

---

## Schritt 1: Kernel-Einstellung setzen

Der Indexer blendet viele Dateien direkt in den Arbeitsspeicher ein. Linux erlaubt dafür standardmäßig zu wenige Speicherbereiche (Memory Maps). Ohne diese Einstellung startet der Indexer nicht.

```bash
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-wazuh.conf
```

Die erste Zeile wirkt sofort. Die zweite sorgt dafür, dass der Wert nach einem Neustart erhalten bleibt.

Kontrolle:

```bash
sysctl vm.max_map_count
```

Erwartete Ausgabe: `vm.max_map_count = 262144`

---

## Schritt 2: Wazuh-Repository klonen

```bash
git clone https://github.com/wazuh/wazuh-docker.git -b v4.14.11 --depth 1
cd wazuh-docker/single-node
```

`-b v4.14.11` holt genau diese Version. `--depth 1` lädt nur den aktuellen Stand ohne die gesamte Historie.

Kontrolle:

```bash
ls
```

Sie sehen `config`, `docker-compose.yml`, `generate-indexer-certs.yml` und `README.md`.

---

## Schritt 3: Zertifikate erzeugen

### Warum Wazuh Zertifikate braucht

Die drei Wazuh-Dienste schicken sich gegenseitig Sicherheitsdaten. Diese Verbindungen sind verschlüsselt, so wie eine HTTPS-Webseite. Bevor zwei Dienste miteinander sprechen, zeigen sie sich gegenseitig einen Ausweis. Nur wenn der Ausweis echt ist, kommt die Verbindung zustande.

Drei Begriffe brauchen Sie dafür:

| Begriff | Vergleich | Datei |
|---|---|---|
| **Zertifikat** | der Ausweis eines Dienstes. Er sagt: "Ich bin `wazuh.indexer`." | `wazuh.indexer.pem` |
| **Privater Schlüssel** | die Unterschrift, mit der ein Dienst beweist, dass der Ausweis wirklich ihm gehört. Er bleibt geheim. | `wazuh.indexer-key.pem` |
| **Zertifizierungsstelle (CA)** | die Behörde, die alle Ausweise ausstellt. Jeder Dienst vertraut nur Ausweisen, die diese Behörde ausgestellt hat. | `root-ca.pem` |

Für diese Übung bauen Sie eine eigene kleine Behörde auf. Sie gilt nur innerhalb Ihrer Wazuh-Installation. Deshalb kennt Ihr Browser sie nicht und zeigt später eine Warnung (siehe Schritt 5).

### Was festlegt, welche Ausweise entstehen

Die Datei `config/certs.yml` listet die Dienste auf, für die ein Ausweis erstellt wird:

```bash
cat config/certs.yml
```

Sie sehen drei Einträge: `wazuh.indexer`, `wazuh.manager` und `wazuh.dashboard`. Diese Namen sind genau die Hostnamen aus der `docker-compose.yml`. Das muss so sein: Ein Ausweis gilt nur für den Namen, der darauf steht.

Diese Datei ändern Sie für die Übung nicht.

### Zertifikate erzeugen

Führen Sie im Ordner `wazuh-docker/single-node` aus:

```bash
docker compose -f generate-indexer-certs.yml run --rm generator
```

Was dabei passiert:

1. `-f generate-indexer-certs.yml` sagt Docker Compose, dass es diesmal nicht die normale `docker-compose.yml` verwenden soll, sondern die Datei für den Zertifikats-Generator.
2. `run generator` startet einen Hilfscontainer namens `generator`.
3. Der Hilfscontainer liest `config/certs.yml`, erstellt zuerst die Zertifizierungsstelle und danach für jeden Dienst ein Zertifikat mit privatem Schlüssel.
4. Er legt alle Dateien im Ordner `config/wazuh_indexer_ssl_certs/` ab.
5. `--rm` löscht den Hilfscontainer, sobald er fertig ist. Die Zertifikate bleiben im Ordner liegen.

### Kontrolle

```bash
ls config/wazuh_indexer_ssl_certs/
```

Sie sehen diese Dateien:

| Datei | Wer sie benutzt |
|---|---|
| `root-ca.pem`, `root-ca-manager.pem` | alle Dienste, um Ausweise zu prüfen |
| `wazuh.indexer.pem`, `wazuh.indexer-key.pem` | Indexer |
| `wazuh.manager.pem`, `wazuh.manager-key.pem` | Manager |
| `wazuh.dashboard.pem`, `wazuh.dashboard-key.pem` | Dashboard |
| `admin.pem`, `admin-key.pem` | Verwaltungszugang zum Indexer |

Wie die Dateien zu den Diensten kommen, sehen Sie in der `docker-compose.yml`:

```bash
grep wazuh_indexer_ssl_certs docker-compose.yml
```

Jede Zeile hängt eine Zertifikatsdatei in einen Container ein. Links steht die Datei auf Ihrem Host, rechts der Pfad im Container.

### Wichtig

- Erzeugen Sie die Zertifikate **vor** dem ersten Start. Fehlen sie, findet Docker die eingebundenen Dateien nicht, und die Dienste starten nicht.
- Dateien mit `-key` im Namen sind geheim. Geben Sie sie nicht weiter und laden Sie sie nicht in ein Git-Repository hoch.
- Führen Sie den Befehl nur einmal aus. Wollen Sie die Zertifikate neu erzeugen, stoppen Sie Wazuh zuerst mit `docker compose down`, löschen den Inhalt des Ordners mit `sudo rm -f config/wazuh_indexer_ssl_certs/*` und führen den Befehl erneut aus.

---

## Schritt 4: Wazuh starten

```bash
docker compose up -d
```

Docker lädt die drei Images und startet die Container im Hintergrund.

Kontrolle:

```bash
docker compose ps
```

Alle drei Dienste müssen den Status `Up` (bzw. `running`) zeigen.

Beim ersten Start legt der Indexer seine Datenbank an. Das Dashboard ist erst danach erreichbar. Verfolgen Sie den Fortschritt mit:

```bash
docker compose logs -f wazuh.dashboard
```

Mit `Strg+C` beenden Sie die Log-Anzeige. Die Container laufen dabei weiter.

---

## Schritt 5: Dashboard öffnen

Öffnen Sie im Browser:

```
https://<IP-Ihres-Docker-Hosts>
```

Auf dem Docker-Host selbst funktioniert auch `https://localhost`.

Der Browser warnt vor einem unsicheren Zertifikat. Das ist erwartet, weil Wazuh ein selbst signiertes Zertifikat verwendet. Bestätigen Sie die Ausnahme.

Anmeldung:

| Feld | Wert |
|---|---|
| Benutzer | `admin` |
| Passwort | `SecretPassword` |

Zeigt der Browser "Wazuh dashboard server is not ready yet", ist der Indexer noch nicht fertig. Warten Sie und laden Sie die Seite neu.

---

## Aufräumen

Container stoppen und entfernen, Daten behalten:

```bash
docker compose down
```

Container **und** gespeicherte Daten (Volumes) löschen:

```bash
docker compose down -v
```

---

## Fehlerbehebung

**Der Container `wazuh.indexer` startet immer wieder neu oder beendet sich**

Prüfen Sie die Logs:

```bash
docker compose logs wazuh.indexer | tail -50
```

Häufigste Ursache: `vm.max_map_count` ist nicht gesetzt. Wiederholen Sie Schritt 1.

Zweithäufigste Ursache: zu wenig Arbeitsspeicher. Prüfen Sie mit `free -h`.

**Fehlermeldung "port is already allocated" oder "address already in use"**

Ein anderer Dienst belegt einen der Ports. Finden Sie ihn mit:

```bash
sudo ss -tulpn | grep ':443'
```

Ersetzen Sie `443` durch den Port aus der Fehlermeldung.

**Zertifikatsfehler in den Logs**

Die Zertifikate fehlen oder sind unvollständig. Prüfen Sie den Ordner aus Schritt 3. Erzeugen Sie die Zertifikate bei Bedarf neu, nachdem Sie Wazuh mit `docker compose down` gestoppt haben.

---

## Hinweis zur Sicherheit

Die Passwörter `SecretPassword` und das API-Passwort stehen öffentlich in der Wazuh-Dokumentation und in der Datei `docker-compose.yml`. Für ein abgeschottetes Schulungsnetz ist das vertretbar. Ist Wazuh aus anderen Netzen erreichbar, müssen Sie die Passwörter ändern. Das Vorgehen beschreibt die offizielle Dokumentation:

https://documentation.wazuh.com/current/deployment-options/docker/wazuh-container.html
