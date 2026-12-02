# 03 — Servidor de bases de datos: MySQL y PostgreSQL

**Servidor:** `bd.practica.test` · 192.168.100.3 · Ubuntu Server 24.04

El servidor ofrece dos motores para las aplicaciones del servidor web: **MySQL** para WordPress y **PostgreSQL** para Drupal. Cada aplicación tiene **su propio usuario, con privilegios solo sobre su base de datos y solo desde la IP del servidor web**.

## MySQL 8.0

![MySQL](../img/clips/mysql-bd-usuario.gif)

```bash
sudo apt install mysql-server -y
sudo systemctl enable --now mysql
sudo mysql_secure_installation      # sin usuarios anónimos ni login remoto de root; se elimina la BD de pruebas
```

En Ubuntu, `root` usa **`auth_socket`** por defecto (solo entra con `sudo mysql`). Para el laboratorio se cambió a autenticación por contraseña:

```sql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '********';
```

Base de datos y usuario de la aplicación, limitado al host del servidor web:

```sql
CREATE DATABASE wordpress;
CREATE USER 'user_wordpress'@'192.168.100.2' IDENTIFIED BY '********';
GRANT ALL PRIVILEGES ON wordpress.* TO 'user_wordpress'@'192.168.100.2';
FLUSH PRIVILEGES;
```

Acceso por red: `bind-address = 192.168.100.3` ([`configs/mysqld.cnf.fragmento`](configs/mysqld.cnf.fragmento)) y `sudo ufw allow 3306/tcp`.

## PostgreSQL 16

![PostgreSQL](../img/clips/postgres-bd-usuario.gif)

```bash
sudo apt install postgresql postgresql-contrib
sudo -i -u postgres psql
```

```sql
CREATE USER user_drupal WITH PASSWORD '********';
CREATE DATABASE db_drupal;
GRANT ALL PRIVILEGES ON DATABASE db_drupal TO user_drupal;
```

- [`postgresql.conf`](configs/postgresql.conf.fragmento): `listen_addresses = '*'`.
- [`pg_hba.conf`](configs/pg_hba.conf.fragmento): solo `user_drupal` puede conectarse a `db_drupal` desde el servidor web.
- `sudo ufw allow 5432/tcp`.

## Notas y mejoras

- En `pg_hba.conf` la regla quedó como `192.168.100.2/24`, que en la práctica **autoriza a toda la red /24**. Lo correcto es `/32` (un solo host). Además, `md5` debería reemplazarse por **`scram-sha-256`**, que es el método por defecto en PostgreSQL 16.
- `mysql_native_password` está obsoleto en MySQL 8.4 o superior. Es preferible `caching_sha2_password`, o dejar `auth_socket` para `root` y crear un usuario administrador aparte.
- Las reglas de UFW deberían limitar el origen: `sudo ufw allow from 192.168.100.2 to any port 3306 proto tcp`.

**Grabaciones:** [MySQL](https://asciinema.org/a/EEotmHjeZ3M08GLC) · [PostgreSQL](https://asciinema.org/a/9Fj0WBDN17TXriYp)
