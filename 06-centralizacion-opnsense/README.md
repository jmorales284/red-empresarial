# 06 — Centralización de DHCP y DNS en OPNsense

**Objetivo:** simplificar la administración moviendo **DHCP y DNS al gateway**, de modo que OPNsense quede como puerta de enlace, servidor DHCP y servidor DNS a la vez, y dar de baja los servidores Ubuntu que cumplían esos roles.

## 1. Baja controlada de los servicios anteriores

Para evitar dos servidores DHCP repartiendo direcciones a la vez o respuestas DNS contradictorias:

```bash
# Servidor DNS (192.168.100.4)
sudo systemctl stop named && sudo systemctl disable named
# Servidor DHCP (192.168.100.5)
sudo systemctl stop isc-dhcp-server && sudo systemctl disable isc-dhcp-server
```

## 2. DHCP con Kea (Services → Kea DHCP → Kea DHCPv4)

- Servicio habilitado en la interfaz **LAN** (`red-servidores`).
- Subred `192.168.100.0/24`, *pool* `192.168.100.21 – 192.168.100.254`, gateway y DNS `192.168.100.1`, dominio `practica.test`.

![Subred en Kea](img/01-kea-subred.png)

## 3. DNS con Unbound

- **System → Settings → General:** servidores DNS externos 8.8.8.8 y 8.8.4.4 para resolver Internet.
- **Services → Unbound DNS → General:** Unbound habilitado y escuchando en LAN.
- **Overrides:** un *host override* por equipo (`bd`, `www`, `dns1`, `dhcp`, etc.) en el dominio `practica.test`. OPNsense genera los PTR automáticamente, así que no hace falta mantener una zona inversa a mano.

![Host override](img/02-unbound-override.png)

## 4. Verificación desde el cliente

1. Lubuntu en DHCP automático: recibió **192.168.100.21** de Kea.
2. `/etc/resolv.conf` apuntando a `192.168.100.1`.
3. `nslookup google.com`: resolución externa a través de OPNsense.
4. `dig @192.168.100.1 bd.practica.test`: **NOERROR**, respuesta con autoridad (`aa`) → `192.168.100.3`.

![dig contra OPNsense](img/03-dig-opnsense.png)

## Comparación

| | Servidores dedicados (labs 04 y 05) | Centralizado en OPNsense |
|---|---|---|
| Administración | Archivos de texto en 3 o más servidores | Una interfaz web |
| Zona inversa | Manual (PTR y seriales) | Automática |
| Alta disponibilidad DNS | Maestro con 2 esclavos | Un único punto (requiere HA de OPNsense) |
| Superficie de ataque | Más servidores que mantener | Menos servidores, pero el firewall concentra funciones críticas |
