# Aparka-t

Infraestructura segura i resilient per detectar places d'aparcament lliures
mitjançant visió artificial i avisar l'usuari per Telegram.
Projecte final d'ASIX2 (Ciberseguretat).

## Descripció

Aparka-t és un sistema d'aparcament intel·ligent.
Unes càmeres (simulades amb vídeo o imatges) envien el flux a un servidor d'anàlisi,
que detecta quins cotxes ocupen cada plaça amb YOLOv8 Nano i OpenCV. L'usuari pot
marcar zones com a preferides, consultar l'historial de disponibilitat en un mapa web
i rebre un avís per Telegram quan s'allibera una plaça.

L'objectiu principal del projecte és la **infraestructura i la seguretat**: segmentació
de xarxa, bastionat, VPN, IDS, alta disponibilitat i còpies de seguretat.

## Membres de l'equip

| Nom | Rol |
|---|---|
| Bryan Nahin Escalante Bautista | |
| Ruben Cortijo Pacheco | |
| Alejandro Vasquez Zerpa | |

## Escenari

Entorn virtualitzat sobre Proxmox amb 3 VLAN:

| VLAN | Funció | Màquines |
|---|---|---|
| Càmeres | Simulació de càmeres IP, sense accés a Internet | Simulador de càmera |
| Servidors | Processament IA, base de dades i còpies | Servidor IA + BBDD, backup |
| DMZ | Serveis web exposats | Servidor Web 1, Servidor Web 2 |

Màquines principals:

- **OPNsense:** router, tallafoc, VPN WireGuard i IDS Suricata.
- **Servidor IA + BBDD:** YOLOv8n, OpenCV, bot de Telegram i MariaDB (RAID 1 + LVM).
- **Servidor Web 1 i 2:** Nginx com a proxy invers, balanceig de càrrega i failover amb Keepalived.

## Estructura del repositori

```
Aparka-t/
├── README.md
├── .gitignore
├── docs/
│   ├── diagramas/      # Diagrames de xarxa i arquitectura (.drawio i .png)
│   └── memoria/        # Memòria del projecte
├── configs/
│   ├── opnsense/       # Configuració del tallafoc (sense secrets)
│   ├── nginx/          # VirtualHosts i proxy invers
│   ├── keepalived/     # Alta disponibilitat
│   ├── ufw/            # Regles de tallafoc de host
│   └── wireguard/      # Configuració VPN (sense claus)
├── scripts/
│   ├── detector/       # Detecció de places amb YOLO i polígons
│   ├── backup/         # Scripts de còpies de seguretat
│   └── hardening/      # Scripts de bastionat
├── app/
│   ├── api/            # API del servidor d'anàlisi
│   └── web/            # Web amb mapes i estadístiques
├── data/               # Polígons de les places (poligons.json)
└── systemd/            # Unitats de servei
```

## Tecnologies

| Àrea | Eines |
|---|---|
| Virtualització | Proxmox VE |
| Xarxa i seguretat | OPNsense, Suricata, WireGuard, UFW, fail2ban |
| Sistemes | Debian / Ubuntu Server, mdadm, LVM |
| Visió artificial | Python, OpenCV, YOLOv8n (Ultralytics) |
| Dades | MariaDB |
| Web | Nginx, Leaflet.js, OpenStreetMap |
| Notificacions | Telegram Bot API |
| Alta disponibilitat | Keepalived, Nginx upstream |
| Còpies de seguretat | mysqldump, restic, cron |
| Auditoria | Lynis, Nmap |
| Documentació | Draw.io, Git |

## Seguretat

- Càmeres aïllades en una VLAN pròpia, sense accés a Internet.
- Política de tallafoc de denegació per defecte (ACL restrictives entre VLAN).
- Accés remot d'administració exclusivament per VPN WireGuard.
- Autenticació SSH per clau i tallafoc local a cada host.
- IDS amb Suricata i auditories amb Lynis i Nmap.
- Cap secret (contrasenyes, tokens, claus) es guarda en aquest repositori.

## Estat del projecte

| Lliurament | Contingut | Estat |
|---|---|---|
| 1 | Arquitectura, repositori i entorn base | En curs |
| 2 | Infraestructura base | Pendent |
| 3 | Serveis web i de dades | Pendent |
| 4 | Ciberseguretat i hardening | Pendent |
| 5 | Alta disponibilitat i resiliència | Pendent |

> Ajusta la taula d'estat als lliuraments reals del curs.

## Llicència i ús

Projecte acadèmic sense finalitats comercials.
