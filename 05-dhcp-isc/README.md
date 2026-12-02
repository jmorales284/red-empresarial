# 05 — Servidor DHCP con ISC DHCP

**Servidor:** `dhcp.practica.test` · 192.168.100.5 · Ubuntu Server 24.04

## Diseño del ámbito

| Parámetro | Valor |
|---|---|
| Subred | 192.168.100.0/24 |
| Rango dinámico | **192.168.100.21 – 192.168.100.254** (las IPs .1 a .20 quedan para servidores con IP fija) |
| Gateway (`routers`) | 192.168.100.1 |
| DNS | 192.168.100.1 |
| Dominio | `practica.test` |
| Concesión | 600 s por defecto, 7200 s como máximo |

Configuración completa: [`configs/dhcpd.conf`](configs/dhcpd.conf)

## Implementación

```bash
sudo apt install isc-dhcp-server -y
sudo nano /etc/dhcp/dhcpd.conf
sudo systemctl enable --now isc-dhcp-server
sudo ufw allow 67/udp && sudo ufw allow 68/udp && sudo ufw reload
```

| `dhcpd.conf` | Servicio activo y UFW |
|---|---|
| ![](img/01-dhcpd-conf.png) | ![](img/02-servicio-ufw.png) |

## Verificación

Con el cliente Lubuntu en modo **Automático (DHCP)**:

| IP asignada al cliente | Concesión registrada en el servidor |
|---|---|
| ![](img/03-cliente-ip.png) | ![](img/04-leases.png) |

- El cliente recibió **192.168.100.21**, la primera del rango.
- En `/var/lib/dhcp/dhcpd.leases` aparecen la concesión, la MAC y el hostname del cliente.

> En el [lab 06](../06-centralizacion-opnsense/) este servicio se migró al firewall (Kea DHCP de OPNsense) y se deshabilitó en este servidor.
