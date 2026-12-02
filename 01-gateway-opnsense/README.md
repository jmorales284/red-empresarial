# 01 — Gateway y firewall con OPNsense

El gateway es la única salida de la red interna a Internet y el punto de control del tráfico entre redes.

## Diseño

| Interfaz | Adaptador VirtualBox | Red | IP |
|---|---|---|---|
| WAN (`le0`) | NAT | Internet | DHCP de VirtualBox (10.0.2.15) |
| LAN (`le1`) | Red interna `red-servidores` | Servidores y clientes | **192.168.100.1/24** |
| OPT1 (`le2`) | Red interna `red-lab` | Segunda LAN de laboratorio | **192.168.200.1/24** |

## Implementación

1. VM FreeBSD de 64 bits (2 GB de RAM y 20 GB de disco) con **I/O APIC** activado. OPNsense instalado sobre **UFS**.
2. Desde la consola: asignación de interfaces (opción 1, sin LAGG ni VLAN) y direccionamiento IP (opción 2) de LAN y OPT1.
3. Desde la interfaz web (`https://192.168.100.1`, con certificado autofirmado): **regla de firewall en OPT1**. Las interfaces opcionales de OPNsense bloquean todo el tráfico por defecto, así que se creó una regla *pass* que permite el tráfico de la red OPT1 hacia otras redes e Internet.
4. Los servidores de la red se configuraron con IP fija por Netplan apuntando a `192.168.100.1` como gateway:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [192.168.100.X/24]
      routes:
        - to: default
          via: 192.168.100.1
      nameservers:
        addresses: [192.168.100.4, 192.168.100.1]
```

## Verificación

- Un cliente en `red-servidores` y otro en `red-lab` navegan en Internet a través del NAT del gateway.
- Desde los servidores, `ping 192.168.100.1` y `ping 8.8.8.8` responden.

> En el [lab 06](../06-centralizacion-opnsense/) este mismo gateway asume además el DHCP y el DNS de la red, y en el [lab 07](../07-endian-firewall/) se implementó el mismo rol con Endian Firewall.
