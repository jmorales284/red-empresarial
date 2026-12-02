# 02 — Servidor web Apache con VirtualHost y HTTPS

**Servidor:** `www.practica.test` · 192.168.100.2 · Ubuntu Server 24.04 · Apache 2

![VirtualHost y curl](../img/clips/web-virtualhost-curl.gif)

## Implementación

**1. Sitio propio**

```bash
sudo mkdir /var/www/practica
sudo chown -R $USER:$USER /var/www/practica
sudo chmod -R 755 /var/www/practica
sudo nano /var/www/practica/index.html          # configs/index.html
```

**2. VirtualHost por nombre** ([`configs/practica.test.conf`](configs/practica.test.conf))

```bash
sudo a2ensite practica.test.conf
sudo a2dissite 000-default.conf     # el sitio por defecto respondía antes que el VirtualHost
sudo apache2ctl configtest          # Syntax OK
sudo systemctl restart apache2
apachectl -S                        # comprobar qué VirtualHost atiende cada nombre
curl http://www.practica.test
```

**3. HTTPS con certificado autofirmado**

```bash
sudo a2enmod ssl
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/practica.key -out /etc/ssl/certs/practica.crt
# CN = www.practica.test, O = UTP, L = Pereira, C = CO
sudo a2ensite practica.test-ssl.conf
sudo apache2ctl configtest && sudo systemctl restart apache2
```

El VirtualHost del puerto 80 quedó con `Redirect / https://www.practica.test/`, así que **todo el tráfico HTTP se redirige a HTTPS**.

![Certificado TLS](../img/clips/web-certificado-ssl.gif)

**4. Firewall:** UFW con el perfil `Apache Full` (80 y 443) y SSH en el puerto 3000.

## Archivos

| Archivo | Descripción |
|---|---|
| [`configs/practica.test.conf`](configs/practica.test.conf) | VirtualHost :80 con redirección a HTTPS |
| [`configs/practica.test-ssl.conf`](configs/practica.test-ssl.conf) | VirtualHost :443 con `mod_ssl`. Es una configuración equivalente, porque la edición de este archivo no quedó en la grabación |
| [`configs/index.html`](configs/index.html) | Página del sitio |

## Notas y mejoras

- En el laboratorio la línea `CustomLog` quedó como `${APACHE_LOG_DIR}7access.log` por un error de tipeo, lo que escribe el log en `/var/log/apache27access.log`. Aquí está corregido.
- En producción el certificado se emitiría con una CA (por ejemplo, Let's Encrypt). Además convendría agregar HSTS y deshabilitar TLS 1.0 y 1.1.

**Grabaciones:** [parte 1](https://asciinema.org/a/Lk90oy8KDEEBdP7D) (red, Apache y sitio) · [parte 2](https://asciinema.org/a/KXY8LQ13cjGR1Ac5) (VirtualHost y TLS)
