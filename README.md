# web82-mail-server

Servidor de correo de **web82.es** con [docker-mailserver](https://github.com/docker-mailserver/docker-mailserver) (Postfix + Dovecot + Rspamd).

- Puertos: **25** (SMTP entrante), **465** (SMTPS), **587** (submission STARTTLS) y **993** (IMAPS).
- Certificados: los de Let's Encrypt que emite **Traefik** para `mail.web82.es` (`acme.json`, montado en solo lectura; `SSL_TYPE=letsencrypt`).
- `mailserver.env`: configuración de docker-mailserver. **No contiene contraseñas**: las cuentas viven en `docker-data/dms/config/` (no está en el repositorio).

## Datos (fuera del repositorio)
`/mnt/raid0/mail-server/docker-data/dms/` → `mail-data` (buzones), `mail-state`, `mail-logs`, `config` (cuentas, DKIM).

## Despliegue
Stack de **Portainer** desde este repositorio (`compose.yaml`). Copia de trabajo en el servidor: `/mnt/raid0/mail-server`.

```bash
docker compose up -d
docker exec -it mailserver setup email add usuario@web82.es   # alta de cuentas
```
