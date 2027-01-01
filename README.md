# zenico-provisioner

Agent, der Kunden-Instanzen von Zenico auf dem Docker-Host bereitstellt und abbaut. Er fragt Zenico.admin nach Aufträgen ab, startet die Container per Docker Compose und meldet das Ergebnis zurück. Internes Werkzeug der Perculasoft e.K.

## Dokumentation

Die Dokumentation liegt in Outline, Sammlung Zenico:
[zenico-provisioner](https://out.angerlabs.de/doc/3ddcdb59-70bc-4099-870c-52d9b1e83095)
(Architektur, Konzept, Datenmodell, Core Services, Setup und Betrieb, Entscheidungen, Changelog).

Leitplanken für die Arbeit im Repository stehen in [CLAUDE.md](CLAUDE.md).

## Voraussetzungen

- Docker mit Compose-Plugin, Python 3.12
- Externes Docker-Netz für den Proxy: `docker network create npm_proxy`
- Einmalig `docker login ghcr.io -u gdsanger` mit einem Token, das nur `read:packages` darf. Das Image ist privat.
- Wildcard-DNS `*.zenico.app` auf den Host des Nginx Proxy Managers

## Installation

```bash
python3 -m venv venv
venv/bin/pip install -r requirements-agent.txt
cp .env.agent.example .env.agent    # Werte eintragen
sudo cp zenico-provisioner.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now zenico-provisioner
```

## Was der Agent NICHT macht

- Datenbanken sichern
- Bestehende Instanzen aktualisieren (bewusst von Hand)
