# lora-mesh-guard-monitoring

Real-time guard location and monitoring system using LoRa mesh and GNSS.
Final engineering thesis project (Telecommunications Engineering, UCASAL, Salta, Argentina).

Sistema de localización y monitoreo en tiempo real de personal de seguridad
mediante una red LoRa mesh con posicionamiento GNSS, sin depender de internet
ni de cobertura celular.

## What it does

- **Guard node (mobile):** ESP32-S3 + SX1262 LoRa radio + GNSS module, carried by the guard.
- **Base node (fixed):** same radio hardware, connected by USB to a PC.
- **Web monitoring app:** live satellite map, geofencing, checkpoint detection
  and timestamped event logging, running in the browser (Web Serial API).
- **Django backend:** multi-user system with Supervisor and Administrativo roles,
  management of guards, devices, routes and assignments, an append-only event log
  and automatic alarms when a route deviates from its expected time.

## Repository layout

| Folder | Contents |
|---|---|
| `web-app/` | Single-file monitoring app (`guardia_base_app.html`) |
| `backend/` | Django project |
| `docs/` | Thesis and technical documentation |
| `hardware/` | Enclosure design files |

## Field validation

Tested in two campaigns in Salta: a link-quality (SNR/RSSI) campaign against
distance, and a checkpoint/geofencing validation. Methodology and results are
documented in the thesis (`docs/`).

## Getting started

### Web app

1. Open `web-app/guardia_base_app.html` in Chrome or Edge (Web Serial API required).
2. Connect the base node by USB and select its serial port.

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # then edit the values
python manage.py migrate
python manage.py runserver
```

Requires Django 5.2.6 or newer.

## Security notes

Do not commit encryption keys, Bluetooth PINs or Django secrets.
Configure them through environment variables or local, untracked files
(see `.env.example`).

## Status and roadmap

Academic prototype, validated in field tests. Planned work:

- Permanent mounting mechanism for the guard device.
- Support for more nodes and further security hardening.
- Automated tests and bilingual (ES/EN) documentation.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Authors

Santiago Celiz and Maximiliano Guantay.
Advisor: Ing. Roberto Daniel Breslin.

## License

MIT. See [LICENSE](LICENSE).
