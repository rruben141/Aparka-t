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

Entorn virtualitzat sobre Proxmox VE (compartit amb altres grups), amb una zona SDN
(`zona2`) i una sola VNet amb VLAN Aware (`vnet2`). Les VLAN es diferencien amb etiquetes
802.1Q i OPNsense fa de router entre elles (*router on a stick*).

### Xarxes

| VLAN | Nom | Subxarxa | Funció |
|---|---|---|---|
| 10 | Servidors | 10.2.10.0/24 | Processament IA, base de dades i còpies |
| 20 | Càmeres | 10.2.20.0/24 | Simulador de càmera, sense accés a Internet |
| 30 | DMZ | 10.2.30.0/24 | Serveis web exposats (IP virtual 10.2.30.10) |
| 99 | VPN WireGuard | 10.2.99.0/24 | Administració remota |

### Màquines

| ID | Nom | Tipus | Recursos | VLAN | IP |
|---|---|---|---|---|---|
| 101 | VM1-opnsense | VM | 2 vCPU, 3 GB, 20 GB | Troncal + WAN | 192.168.0.232 (WAN) |
| 102 | VM2-core-bbdd | VM | 4 vCPU, 6 GB, 40 + 2×20 GB | 10 | 10.2.10.10 |
| 103 | VM3-web1 | VM | 2 vCPU, 2 GB, 15 GB | 30 | 10.2.30.11 |
| 104 | VM4-web2 | VM | 2 vCPU, 2 GB, 15 GB | 30 | 10.2.30.12 |
| 105 | CT105-backup | LXC | 0,5 vCPU, 0,5 GB, 30 GB | 10 | 10.2.10.20 |
| 106 | CT106-cam | LXC | 0,5 vCPU, 0,5 GB, 6 GB | 20 | 10.2.20.10 |

- **OPNsense:** router, tallafoc, DHCP, DNS, VPN WireGuard i IDS Suricata.
- **Servidor IA + BBDD:** YOLOv8n, OpenCV, bot de Telegram i MariaDB (RAID 1 + LVM).
- **Servidors web 1 i 2:** Nginx com a proxy invers amb balanceig de càrrega, i failover amb Keepalived.
- **Backup:** còpies cifrades amb restic.
- **Càmera:** vídeo en bucle per RTSP amb ffmpeg i MediaMTX.

Recursos totals: 11 vCPU, 14 GB de RAM i 166 GB de disc, dins del límit del grup
(10 vCPU, 14 GB i 190 GB).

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
| Virtualització | Proxmox VE 8.4 (SDN) |
| Xarxa i seguretat | OPNsense, Suricata, WireGuard, UFW, fail2ban |
| Sistemes | Ubuntu Server 26.04 LTS, mdadm, LVM |
| Visió artificial | Python, OpenCV, YOLOv8n (Ultralytics) |
| Dades | MariaDB |
| Web | Nginx, Leaflet.js, OpenStreetMap |
| Notificacions | Telegram Bot API |
| Alta disponibilitat | Keepalived, Nginx upstream |
| Còpies de seguretat | mysqldump, restic, cron |
| Auditoria | Lynis, Nmap |
| Documentació | Draw.io, Git |

## Seguretat

- Càmeres aïllades en una VLAN pròpia, sense accés a Internet. Només poden enviar RTSP al servidor d'anàlisi, restringit per ACL.
- Política de tallafoc de denegació per defecte (ACL restrictives entre VLAN).
- Accés remot d'administració exclusivament per VPN WireGuard.
- Autenticació SSH per clau i tallafoc local (UFW) a cada host.
- Nginx amb limitació de peticions (*rate limiting*) i HTTPS.
- IDS amb Suricata (i IPS si és viable) i auditories amb Lynis i Nmap.
- Cap secret (contrasenyes, tokens, claus) es guarda en aquest repositori.

## Limitacions i millores futures

- OPNsense i la base de dades són punts únics de fallada.
- Les dues webs corren al mateix node Proxmox: no cobreixen la caiguda del servidor físic.
- El RAID 1 és sobre discos virtuals i no substitueix la còpia de seguretat.
- Millora futura: SIEM centralitzat (Wazuh).

## Estat del projecte

| Lliurament | Contingut | Dates | Estat |
|---|---|---|---|
| 1 | Arquitectura i repositoris | 30/11/2026 – 18/12/2026 | En curs |
| 2 | Infraestructura base | 08/01/2027 – 12/02/2027 | Pendent |
| 3 | Serveis web i dades | 15/02/2027 – 19/03/2027 | Pendent |
| 4 | Ciberseguretat (hardening) | 30/03/2027 – 23/04/2027 | Pendent |
| 5 | Alta disponibilitat | 26/04/2027 – 13/05/2027 | Pendent |
| 6 | Code freeze i memòria final | 18/05/2027 – 23/05/2027 | Pendent |
| 7 | Presentacions i defensa | 18/05/2027 – 23/05/2027 | Pendent |

## Llicència i ús

Projecte acadèmic sense finalitats comercials.
