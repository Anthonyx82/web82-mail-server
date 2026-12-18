# MailOpsDocker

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

## Puesta en marcha desde cero

```bash
git clone https://github.com/Anthonyx82/MailOpsDocker.git
cd MailOpsDocker
cp .env.example .env      # y edita los valores (dominio, rutas, y en mailserver.env tu dominio)
docker network create web 2>/dev/null || true   # red de Traefik (si no existe)
docker compose up -d
```

Requisitos: Docker con *compose v2* y un **Traefik** en la red `web` con el *certresolver* `myresolver`
(por ejemplo [BlackOpsDocker](https://github.com/Anthonyx82/BlackOpsDocker)). Si no defines una variable se usa el
valor por defecto del compose (el de mi servidor).

## Variables (`.env`)

| Variable | Para qué | Por defecto |
|---|---|---|
| `MAIL_HOSTNAME` | nombre del servidor de correo (DNS A + MX) | `mail.web82.es` |
| `DMS_DATA` | datos: buzones, estado, logs y cuentas (ABSOLUTA) | `/mnt/raid0/mail-server/docker-data/dms` |
| `ACME_JSON` | acme.json de Traefik con el certificado de MAIL_HOSTNAME | `/mnt/raid0/BlackOpsDocker/traefik/acme.json` |

## En Portainer
Stack desde este repositorio (*Repository*). Pon las variables de arriba como variables del stack con **rutas
absolutas** (Portainer CE no admite rutas relativas en stacks de Git).

## Más repos de la familia OpsDocker

- [BlackOpsDocker](https://github.com/Anthonyx82/BlackOpsDocker): proxy inverso Traefik y monitorización.
- [MineOpsDocker](https://github.com/Anthonyx82/MineOpsDocker): Minecraft con Velocity, Pterodactyl y Dynmap.
- [CloudOpsDocker](https://github.com/Anthonyx82/CloudOpsDocker): tu propio «Google Drive» con Nextcloud.
- [MailOpsDocker](https://github.com/Anthonyx82/MailOpsDocker): servidor de correo con docker-mailserver.
- [VoidOpsDocker](https://github.com/Anthonyx82/VoidOpsDocker): bloqueo de anuncios en toda la red con AdGuard Home.
