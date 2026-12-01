# Parking Smart ASIX

Infraestructura segura para detectar plazas de aparcamiento libres
mediante visión artificial (simulación) y notificar por Telegram.

## Miembros
- Bryan Nahin Escalante Bautista
- Ruben Cortijo Pacheco
- Alejandro Vasquez Zerpa


## Escenario
Prueba de concepto (PoC) con vídeo simulado sobre Proxmox: 4 VMs
(OPNsense, IA+BBDD, Web 1, Web 2), 3 VLANs y VPN WireGuard.

## Estructura
- `docs/`: diagramas y memoria
- `configs/`: configuraciones (OPNsense, Nginx, Keepalived, UFW, WireGuard)
- `scripts/`: detector, backups y hardening
- `app/`: API y web
- `data/`: polígonos de plazas
- `systemd/`: unidades de servicio

## Tecnologías
Proxmox, OPNsense, Suricata, WireGuard, Debian, Nginx, Keepalived,
MariaDB, Python, OpenCV, YOLOv8n, Leaflet, Telegram.

## Estado
Lliurament 1 en curso.
