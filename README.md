🌐 [English](README.en.md) · **Español**

# Red empresarial: diseño e implementación de servicios de red

Implementación desde cero de la infraestructura de red de una **empresa simulada** en VirtualBox: gateway/firewall con NAT, servidor web con HTTPS, bases de datos MySQL y PostgreSQL, **DNS maestro y esclavos con transferencia de zonas**, DHCP y, al final, la **centralización de DHCP y DNS en el firewall**. Todo sobre **Ubuntu Server 24.04**, **OPNsense** y **Endian Firewall**, administrado por SSH y documentado con grabaciones de terminal.

> Materia *Diseño e Implementación de Servicios de Red Empresariales*, Especialización en Tecnologías de la Información y las Comunicaciones, Universidad Tecnológica de Pereira (2026).

<p align="center">
  <img src="img/clips/dns-slave-transferencia.gif" width="90%" alt="Transferencia de zona al DNS esclavo y consulta con dig" />
  <br><sub>El DNS esclavo recibe las zonas del maestro (AXFR) y responde consultas con autoridad (<code>flags: aa</code>).</sub>
</p>

## Topología

```mermaid
flowchart TB
    INET((Internet)) --- NAT[VirtualBox NAT]
    NAT --- GW["<b>Gateway / Firewall</b><br/>OPNsense · Endian<br/>gateway.practica.test<br/>LAN 192.168.100.1 · OPT1 192.168.200.1"]

    subgraph SRV["red-servidores · 192.168.100.0/24"]
        WEB["<b>Web</b> · Apache 2 + TLS<br/>www.practica.test<br/>.2 · 80/443"]
        BD["<b>Base de datos</b><br/>MySQL 8 · PostgreSQL 16<br/>bd.practica.test · .3"]
        DNS1["<b>DNS maestro</b> · BIND9<br/>dns1.practica.test · .4"]
        DHCP["<b>DHCP</b> · ISC DHCP<br/>dhcp.practica.test · .5"]
        DNS2["<b>DNS esclavo</b><br/>dns2 · .7"]
        DNS3["<b>DNS esclavo</b><br/>dns3 · .8"]
        CLI1["Clientes Linux<br/>DHCP .21–.254"]
    end

    subgraph LAB["red-lab · 192.168.200.0/24"]
        CLI2["Clientes de laboratorio"]
    end

    GW --- SRV
    GW --- LAB
    DNS1 -. AXFR / NOTIFY .-> DNS2
    DNS1 -. AXFR / NOTIFY .-> DNS3
    WEB -. 3306 / 5432 .-> BD
```

| Equipo | Hostname | IP | Servicio | Puertos |
|---|---|---|---|---|
| Gateway | `gateway.practica.test` | 192.168.100.1 / 192.168.200.1 | OPNsense o Endian: NAT, firewall; después DHCP (Kea) y DNS (Unbound) | 443 / 10443 (web) |
| Servidor web | `www.practica.test` | 192.168.100.2 | Apache 2 con VirtualHost y TLS | 80 → 443 |
| Servidor BD | `bd.practica.test` | 192.168.100.3 | MySQL 8.0 y PostgreSQL 16 | 3306, 5432 |
| DNS maestro | `dns1.practica.test` | 192.168.100.4 | BIND9, zona directa e inversa | 53 |
| DHCP | `dhcp.practica.test` | 192.168.100.5 | ISC DHCP | 67/udp |
| DNS esclavos | `dns2` / `dns3.practica.test` | 192.168.100.7 / .8 | BIND9 esclavo | 53 |
| Clientes | — | 192.168.100.21–254 (DHCP) | Lubuntu y otras distribuciones para pruebas | — |

En todos los servidores **SSH escucha en el puerto 3000** y **UFW** solo permite los puertos de cada servicio.

## Servicios implementados

| # | Servicio | Qué se hizo | Grabación |
|---|---|---|---|
| 01 | [Gateway con OPNsense](01-gateway-opnsense/) | Firewall con 3 interfaces (WAN/LAN/OPT1), NAT a Internet y reglas para la segunda LAN | — |
| 02 | [Servidor web Apache](02-servidor-web-apache/) | VirtualHost por nombre, sitio propio, redirección HTTP → HTTPS y certificado autofirmado | [parte 1](https://asciinema.org/a/Lk90oy8KDEEBdP7D) · [parte 2](https://asciinema.org/a/KXY8LQ13cjGR1Ac5) |
| 03 | [Bases de datos](03-bases-de-datos/) | MySQL y PostgreSQL con acceso remoto restringido al servidor web, usuarios con privilegios mínimos por aplicación | [MySQL](https://asciinema.org/a/EEotmHjeZ3M08GLC) · [PostgreSQL](https://asciinema.org/a/9Fj0WBDN17TXriYp) |
| 04 | [DNS con BIND9](04-dns-bind9/) | Zona directa e inversa, *forwarders*, **maestro + 2 esclavos** con `allow-transfer` y `also-notify` | [maestro](https://asciinema.org/a/DODOCmiWYEbsGoUd) · [esclavo](https://asciinema.org/a/s1WqGh4pJpmiy2HX) |
| 05 | [DHCP con ISC](05-dhcp-isc/) | Ámbito para la red de servidores, opciones de gateway y DNS, verificación de *leases* | — |
| 06 | [Centralización en OPNsense](06-centralizacion-opnsense/) | Migración de DHCP (Kea) y DNS (Unbound + *host overrides*) al firewall y baja de los servidores anteriores | — |
| 07 | [Endian Firewall](07-endian-firewall/) | Gateway alternativo con zonas RED/GREEN/BLUE | — |

## Demostraciones

| Servidor web: VirtualHost + `curl` | Certificado TLS autofirmado |
|---|---|
| ![](img/clips/web-virtualhost-curl.gif) | ![](img/clips/web-certificado-ssl.gif) |
| **DNS maestro: `dig` / `nslookup`** | **MySQL: base de datos y usuario para WordPress** |
| ![](img/clips/dns-master-pruebas.gif) | ![](img/clips/mysql-bd-usuario.gif) |
| **PostgreSQL: base de datos y usuario para Drupal** | |
| ![](img/clips/postgres-bd-usuario.gif) | |

Los clips están acelerados y sin pausas. Las grabaciones completas están en [`grabaciones/`](grabaciones/) (formato asciinema; se reproducen con `asciinema play archivo.cast`) y en los enlaces de la tabla anterior.

## Qué muestra este proyecto

- **Diseño de red:** segmentación en dos LAN, direccionamiento IP, nombres de dominio internos y NAT.
- **Administración de Linux:** Netplan, systemd, UFW, SSH en un puerto no estándar, gestión de paquetes y lectura de logs con `journalctl`.
- **DNS a fondo:** SOA, NS, A y PTR, seriales, validación con `named-checkconf` y `named-checkzone`, transferencias AXFR y NOTIFY, alta disponibilidad con esclavos.
- **Servicios de aplicación:** Apache (VirtualHost, `a2ensite`, `mod_ssl`, OpenSSL) y bases de datos con acceso remoto controlado.
- **Firewalls perimetrales:** OPNsense (interfaces, reglas, Kea DHCP, Unbound DNS) y Endian (zonas).
- **Troubleshooting:** las grabaciones muestran errores reales y cómo los resolví (sintaxis de zonas, el sitio por defecto de Apache que tapaba el VirtualHost, la autenticación de MySQL con `auth_socket`).

## Autor

**Juan Manuel Morales Santacruz** — [LinkedIn](https://www.linkedin.com/in/juan-manuel-morales-santacruz-43509b357) · juan.morales3@utp.edu.co

> Las contraseñas que aparecían en las grabaciones fueron reemplazadas por `*`.
