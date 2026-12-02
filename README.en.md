🌐 **English** · [Español](README.md)

# Enterprise network: design and implementation of network services

From-scratch build of the network infrastructure of a **simulated company** in VirtualBox: a gateway/firewall with NAT, a web server with HTTPS, MySQL and PostgreSQL databases, **primary DNS with secondaries and zone transfers**, DHCP and, finally, **consolidation of DHCP and DNS on the firewall**. Everything runs on **Ubuntu Server 24.04**, **OPNsense** and **Endian Firewall**, is managed over SSH and is documented with terminal recordings.

> Course *Design and Implementation of Enterprise Network Services*, Graduate Specialization in ICT, Universidad Tecnológica de Pereira, Colombia (2026).

<p align="center">
  <img src="img/clips/dns-slave-transferencia.gif" width="90%" alt="Zone transfer to the secondary DNS and dig query" />
  <br><sub>The secondary DNS receives the zones from the primary (AXFR) and answers authoritatively (<code>flags: aa</code>).</sub>
</p>

## Topology

```mermaid
flowchart TB
    INET((Internet)) --- NAT[VirtualBox NAT]
    NAT --- GW["<b>Gateway / Firewall</b><br/>OPNsense · Endian<br/>gateway.practica.test<br/>LAN 192.168.100.1 · OPT1 192.168.200.1"]

    subgraph SRV["servers network · 192.168.100.0/24"]
        WEB["<b>Web</b> · Apache 2 + TLS<br/>www.practica.test<br/>.2 · 80/443"]
        BD["<b>Database</b><br/>MySQL 8 · PostgreSQL 16<br/>bd.practica.test · .3"]
        DNS1["<b>Primary DNS</b> · BIND9<br/>dns1.practica.test · .4"]
        DHCP["<b>DHCP</b> · ISC DHCP<br/>dhcp.practica.test · .5"]
        DNS2["<b>Secondary DNS</b><br/>dns2 · .7"]
        DNS3["<b>Secondary DNS</b><br/>dns3 · .8"]
        CLI1["Linux clients<br/>DHCP .21–.254"]
    end

    subgraph LAB["lab network · 192.168.200.0/24"]
        CLI2["Lab clients"]
    end

    GW --- SRV
    GW --- LAB
    DNS1 -. AXFR / NOTIFY .-> DNS2
    DNS1 -. AXFR / NOTIFY .-> DNS3
    WEB -. 3306 / 5432 .-> BD
```

| Host | Hostname | IP | Service | Ports |
|---|---|---|---|---|
| Gateway | `gateway.practica.test` | 192.168.100.1 / 192.168.200.1 | OPNsense or Endian: NAT, firewall; later DHCP (Kea) and DNS (Unbound) | 443 / 10443 (web UI) |
| Web server | `www.practica.test` | 192.168.100.2 | Apache 2 with VirtualHost and TLS | 80 → 443 |
| DB server | `bd.practica.test` | 192.168.100.3 | MySQL 8.0 and PostgreSQL 16 | 3306, 5432 |
| Primary DNS | `dns1.practica.test` | 192.168.100.4 | BIND9, forward and reverse zones | 53 |
| DHCP | `dhcp.practica.test` | 192.168.100.5 | ISC DHCP | 67/udp |
| Secondary DNS | `dns2` / `dns3.practica.test` | 192.168.100.7 / .8 | BIND9 secondary | 53 |
| Clients | — | 192.168.100.21–254 (DHCP) | Lubuntu and other distributions for testing | — |

On every server **SSH listens on port 3000** and **UFW** only allows each service's ports.

## Implemented services

Detailed write-ups (in Spanish) with commands, real configuration files and screenshots:

| # | Service | What was done | Recording |
|---|---|---|---|
| 01 | [Gateway with OPNsense](01-gateway-opnsense/) | 3-interface firewall (WAN/LAN/OPT1), NAT to the Internet and rules for the second LAN | — |
| 02 | [Apache web server](02-servidor-web-apache/) | Name-based VirtualHost, custom site, HTTP → HTTPS redirect and self-signed certificate | [part 1](https://asciinema.org/a/Lk90oy8KDEEBdP7D) · [part 2](https://asciinema.org/a/KXY8LQ13cjGR1Ac5) |
| 03 | [Databases](03-bases-de-datos/) | MySQL and PostgreSQL with remote access restricted to the web server; least-privilege user per application | [MySQL](https://asciinema.org/a/EEotmHjeZ3M08GLC) · [PostgreSQL](https://asciinema.org/a/9Fj0WBDN17TXriYp) |
| 04 | [DNS with BIND9](04-dns-bind9/) | Forward and reverse zones, forwarders, **primary + 2 secondaries** with `allow-transfer` and `also-notify` | [primary](https://asciinema.org/a/DODOCmiWYEbsGoUd) · [secondary](https://asciinema.org/a/s1WqGh4pJpmiy2HX) |
| 05 | [ISC DHCP](05-dhcp-isc/) | Scope for the servers network, gateway and DNS options, lease verification | — |
| 06 | [Consolidation on OPNsense](06-centralizacion-opnsense/) | Migrated DHCP (Kea) and DNS (Unbound + host overrides) to the firewall and decommissioned the old servers | — |
| 07 | [Endian Firewall](07-endian-firewall/) | Alternative gateway with RED/GREEN/BLUE zones | — |

Configuration files (`named.conf.*`, zone files, VirtualHosts, `dhcpd.conf`, `pg_hba.conf`, Netplan) are in each folder's `configs/` directory.

## Demos

| Web server: VirtualHost + `curl` | Self-signed TLS certificate |
|---|---|
| ![](img/clips/web-virtualhost-curl.gif) | ![](img/clips/web-certificado-ssl.gif) |
| **Primary DNS: `dig` / `nslookup`** | **MySQL: database and user for WordPress** |
| ![](img/clips/dns-master-pruebas.gif) | ![](img/clips/mysql-bd-usuario.gif) |
| **PostgreSQL: database and user for Drupal** | |
| ![](img/clips/postgres-bd-usuario.gif) | |

The clips are sped up, with idle time removed. The full sessions are in [`grabaciones/`](grabaciones/) (asciinema format — play them with `asciinema play file.cast`) and at the links above.

## What this project shows

- **Network design:** two segmented LANs, IP addressing plan, internal domain names and NAT.
- **Linux administration:** Netplan, systemd, UFW, SSH on a non-standard port, package management and log analysis with `journalctl`.
- **DNS in depth:** SOA, NS, A and PTR records, serials, validation with `named-checkconf` / `named-checkzone`, AXFR transfers and NOTIFY, high availability with secondaries.
- **Application services:** Apache (VirtualHost, `a2ensite`, `mod_ssl`, OpenSSL) and databases with controlled remote access.
- **Perimeter firewalls:** OPNsense (interfaces, rules, Kea DHCP, Unbound DNS) and Endian (zones).
- **Troubleshooting:** the recordings show real errors and how I fixed them (zone syntax, Apache's default site shadowing the VirtualHost, MySQL `auth_socket` authentication).

## Author

**Juan Manuel Morales Santacruz** — [LinkedIn](https://www.linkedin.com/in/juan-manuel-morales-santacruz-43509b357) · juan.morales3@utp.edu.co

> Passwords that appeared in the recordings were replaced with `*`.
