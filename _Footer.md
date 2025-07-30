## 🚀 Installation auf anderen Systemen

Diese Python-basierte Netzwerküberwachungssuite kann auch auf anderen Maschinen (z. B. Linux-PCs, Raspberry Pis oder GitHub Codespaces) verwendet werden.

### 🛠 Voraussetzungen
- Python 3.11+
- Git
- Internetverbindung (für erste Paketinstallation)

### 🔧 Lokale Installation

```bash
git clone https://github.com/TimInTech/Pi-hole-Unbound-PiAlert-Setup.git
cd Pi-hole-Unbound-PiAlert-Setup
python3 scripts/bootstrap.py
./start_suite.py
```

### 🔁 Start als systemd-Service (optional)

```ini
[Unit]
Description=Pi-hole Python Monitoring Suite
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/pihole-suite
ExecStart=/usr/bin/python3 /opt/pihole-suite/start_suite.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Speichern unter `/etc/systemd/system/pihole-suite.service` und starten mit:
```bash
sudo systemctl enable --now pihole-suite
```

---

## 🐳 Docker-Container (Quickstart)

### Dockerfile
```Dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY . /app

RUN apt-get update && apt-get install -y libffi-dev build-essential libsqlite3-dev \
    && pip install --no-cache-dir -r requirements.txt

EXPOSE 8090
CMD ["python3", "start_suite.py"]
```

### Starten mit Docker Compose (optional)
```yaml
services:
  pihole-suite:
    build: .
    ports:
      - "8090:8090"
    environment:
      - SUITE_API_KEY=yourkey123
```

---

## 🧪 GitHub Codespaces Support (`.devcontainer`)

### `.devcontainer/devcontainer.json`
```json
{
  "name": "Pi-hole Python Suite",
  "image": "mcr.microsoft.com/devcontainers/python:3.11",
  "postCreateCommand": "python3 scripts/bootstrap.py",
  "customizations": {
    "vscode": {
      "settings": {},
      "extensions": [
        "ms-python.python",
        "ms-python.vscode-pylance"
      ]
    }
  }
}
```

Damit kann jeder per "Open in Codespaces" eine lauffähige Umgebung erstellen – sofort mit API-Zugriff auf `127.0.0.1:8090`.
