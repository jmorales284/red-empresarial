# Grabaciones de terminal (asciinema)

Sesiones completas, sin editar, de la implementación de cada servidor. Las contraseñas se reemplazaron por `*`.

| Archivo | Servidor | Duración | En línea |
|---|---|---|---|
| `LabServidorWeb1.cast` | Web: red, Apache y sitio | ~22 min | [asciinema.org](https://asciinema.org/a/Lk90oy8KDEEBdP7D) |
| `LabServidorWeb2.cast` | Web: VirtualHost y TLS | ~54 min | [asciinema.org](https://asciinema.org/a/KXY8LQ13cjGR1Ac5) |
| `LabServidorMysql.cast` | MySQL | ~38 min | [asciinema.org](https://asciinema.org/a/EEotmHjeZ3M08GLC) |
| `LabServidorPostgres.cast` | PostgreSQL | ~24 min | [asciinema.org](https://asciinema.org/a/9Fj0WBDN17TXriYp) |
| `LabServidorDns.cast` | DNS maestro (BIND9) | ~52 min | [asciinema.org](https://asciinema.org/a/DODOCmiWYEbsGoUd) |
| `LabServidorDNSSlave.cast` | DNS esclavo | ~20 min | [asciinema.org](https://asciinema.org/a/s1WqGh4pJpmiy2HX) |

Para reproducirlas localmente:

```bash
pipx install asciinema      # o: sudo apt install asciinema
asciinema play -i 2 -s 3 LabServidorDns.cast    # pausas de máximo 2 s, velocidad x3
```
