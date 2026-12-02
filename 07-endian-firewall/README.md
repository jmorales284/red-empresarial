# 07 — Gateway alternativo con Endian Firewall

Implementación del mismo rol de gateway del [lab 01](../01-gateway-opnsense/) con **Endian Firewall Community 3.3.2**, para comparar plataformas. Endian organiza la red por **zonas de colores**:

| Zona | Uso | Interfaz | Adaptador VirtualBox | Configuración |
|---|---|---|---|---|
| 🔴 **RED** | Internet (WAN) | `eth0` | NAT | DHCP. DNS 8.8.8.8 y 8.8.4.4 |
| 🟢 **GREEN** | Red de servidores | `eth1` | Red interna `red-servidores` | **192.168.100.1/24**, DHCP de Endian apagado |
| 🔵 **BLUE** | Red de laboratorio o invitados | `eth2` | Red interna `red-lab` | **192.168.200.1/24** |
| 🟠 ORANGE | DMZ | — | — | No se usó |

## Implementación

1. VM de 2 GB de RAM y 15 GB de disco con 3 adaptadores de red.
2. Instalación con la IP de la zona GREEN (192.168.100.1/24).
3. Asistente de red de la consola (opción 5): cambio de la contraseña de root por defecto, hostname `gateway` y asignación de cada zona. Para saber qué zona va con qué interfaz (`eth0`, `eth1`, `eth2`), **comparé las direcciones MAC** que mostraba Endian con las de cada adaptador en VirtualBox.
4. SSH habilitado, pero **sin abrir los puertos 22, 80 y 10443 en todas las interfaces**: la administración queda limitada a la red interna.

![Resumen de la configuración](img/01-resumen-configuracion.png)

## Verificación

| Cliente con salida a Internet a través de Endian | Interfaz web en `https://192.168.100.1:10443` |
|---|---|
| ![](img/02-cliente-navegando.png) | ![](img/03-interfaz-web-10443.png) |

## OPNsense frente a Endian

| | OPNsense | Endian Community |
|---|---|---|
| Base | FreeBSD | Linux |
| Modelo | Interfaces (WAN/LAN/OPTn) y reglas por interfaz | Zonas de colores con políticas predefinidas |
| DHCP y DNS integrados | Kea y Unbound ([lab 06](../06-centralizacion-opnsense/)) | dnsmasq |
