# 04 — DNS con BIND9: maestro y dos esclavos

| Rol | Hostname | IP |
|---|---|---|
| Maestro | `dns1.practica.test` | 192.168.100.4 |
| Esclavo 1 | `dns2.practica.test` | 192.168.100.7 |
| Esclavo 2 | `dns3.practica.test` | 192.168.100.8 |

Zona directa **`practica.test`** y zona inversa **`100.168.192.in-addr.arpa`**. El maestro es la fuente de verdad, los esclavos reciben las zonas por **transferencia (AXFR)** y el maestro les avisa de los cambios con **NOTIFY**. Si el maestro cae, la resolución interna sigue funcionando.

## Maestro

```bash
sudo apt install bind9 dnsutils -y
sudo systemctl enable --now named
```

| Archivo | Contenido clave |
|---|---|
| [`named.conf.options`](configs/master/named.conf.options) | `recursion yes`, `allow-query` solo para localhost y 192.168.100.0/24, **forwarders** 8.8.8.8 y 8.8.4.4, `allow-transfer` solo para los esclavos |
| [`named.conf.local`](configs/master/named.conf.local) | Las dos zonas como `type master`, con `allow-update { none; }`, `allow-transfer` y `also-notify` |
| [`practica.test.db`](configs/master/practica.test.db) | SOA, NS y registros A de todos los equipos (incluidos `wordpress` y `drupal` como alias del servidor web) |
| [`practica.test.rev`](configs/master/practica.test.rev) | Registros PTR para la resolución inversa |

Validación antes de cada reinicio:

```bash
sudo named-checkconf
sudo named-checkzone practica.test /etc/bind/practica.test.db
sudo named-checkzone 100.168.192.in-addr.arpa /etc/bind/practica.test.rev
sudo systemctl restart named
sudo ufw allow 53
```

![Pruebas en el maestro](../img/clips/dns-master-pruebas.gif)

> En el clip, `nslookup gateway.practica.test` falla (NXDOMAIN) porque consulta al *stub resolver* local de systemd (`127.0.0.53`), mientras que `dig @192.168.100.4` sí resuelve, porque le pregunta directamente al BIND. Es un detalle típico de Ubuntu: hay que apuntar `resolved` o el cliente al servidor DNS correcto.

## Esclavo 1 (dns2, grabado)

IP fija con Netplan ([`50-cloud-init.yaml`](configs/slave/50-cloud-init.yaml)), las mismas opciones con **`allow-transfer { none; }`** ([`named.conf.options`](configs/slave/named.conf.options)) y las zonas como `type slave` apuntando al maestro ([`named.conf.local`](configs/slave/named.conf.local)):

```
zone "practica.test" {
    type slave;
    file "/var/cache/bind/practica.test.db";
    masters { 192.168.100.4; };
};
```

Verificación de la transferencia:

```bash
sudo journalctl -u named | tail -20    # "Transfer completed" para las dos zonas
ls -l /var/cache/bind/                 # practica.test.db y practica.test.rev creados automáticamente
dig @192.168.100.7 bd.practica.test    # NOERROR, flag aa (respuesta con autoridad)
```

![Transferencia al esclavo](../img/clips/dns-slave-transferencia.gif)

## Esclavo 2 (dns3)

Se clonó la plantilla y se configuró en 192.168.100.8. En el **maestro**:

1. Se agregaron `dns3` (A y PTR) y su registro `NS` a las dos zonas, **incrementando el serial** para que los esclavos detecten el cambio.
2. Se añadió `192.168.100.8` a `allow-transfer` (en `options` y en cada zona) y a `also-notify`.

| Zona con 3 servidores NS | Consulta al segundo esclavo |
|---|---|
| ![](img/01-zona-tres-ns.png) | ![](img/02-dig-dns3.png) |

## Conceptos aplicados

SOA y serial · NS / A / PTR · zona inversa · recursión controlada · forwarders · AXFR y NOTIFY · alta disponibilidad · `named-checkconf` y `named-checkzone` · `dig` y `nslookup` · systemd-resolved

**Grabaciones:** [maestro](https://asciinema.org/a/DODOCmiWYEbsGoUd) · [esclavo](https://asciinema.org/a/s1WqGh4pJpmiy2HX)
