# Despliegue del backend en VPS (Docker Compose)

El API de Nha Kinhon se despliega en un **VPS Ubuntu** con **Docker Compose**, **PostgreSQL 16** en contenedor y **Nginx Proxy Manager** (NPM) en la red externa `proxy-net`. El frontend sigue en **Vercel** (`vercel.json` en la raíz del repo).

## Requisitos en el VPS

- Docker Engine y el plugin Compose v2
- Red Docker externa `proxy-net` (creada por NPM u otro proxy)
- Git clone del repositorio (rama `main` o release tag)
- **No** hace falta publicar el puerto 3000 en el host: NPM enruta a `nha-kinhon-api:3000` por `proxy-net`

Crear la red si no existe:

```bash
docker network create proxy-net
```

## Archivos versionados

| Archivo | Uso |
|--------|-----|
| `backend/Dockerfile` | Imagen `node:20-bookworm-slim` + OpenSSL; `npm start` → migraciones Prisma + `node index.js` |
| `backend/.dockerignore` | Excluye `node_modules`, `.env`, tests, etc. |
| `deploy/compose.yml` | Servicios `postgres` y `nha-kinhon-api` |
| `deploy/db.env.example` | Plantilla credenciales Postgres |
| `deploy/api.env.example` | Plantilla variables del API |

## Primera instalación

Desde la raíz del repositorio en el VPS:

```bash
cd deploy
cp db.env.example db.env
cp api.env.example api.env
# Editar db.env y api.env: mismas contraseña/usuario en DATABASE_URL y POSTGRES_*
chmod 600 db.env api.env

docker compose -f compose.yml pull postgres
docker compose -f compose.yml build nha-kinhon-api
docker compose -f compose.yml up -d
```

Comprobar salud (desde el host, usando la red interna del contenedor o desde NPM):

```bash
docker compose -f compose.yml exec nha-kinhon-api \
  node -e "fetch('http://127.0.0.1:3000/api/health').then(r=>r.json()).then(console.log)"
```

### Nginx Proxy Manager

1. Añadir **Proxy Host** → dominio del API (p. ej. `api.ejemplo.com`).
2. **Forward hostname / IP**: `nha-kinhon-api` (nombre del servicio en `compose.yml`).
3. **Forward port**: `3000`.
4. **Network**: la misma red Docker donde está el contenedor (`proxy-net`).
5. HTTPS con certificado Let's Encrypt.

En Vercel, actualizar `VITE_API_URL` a `https://api.ejemplo.com/api`.

### Seed inicial (opcional)

Solo en entornos nuevos, una vez las migraciones hayan corrido:

```bash
docker compose -f compose.yml exec nha-kinhon-api \
  node prisma/seed.js
```

(El seed usa `DATABASE_URL` del contenedor API.)

## Actualizar tras un `git pull`

```bash
cd deploy
git pull
docker compose -f compose.yml build nha-kinhon-api
docker compose -f compose.yml up -d
```

`npm start` ejecuta `npx prisma migrate deploy` en cada arranque del contenedor API.

## Variables importantes

- **`DATABASE_URL`** en `api.env`: host `postgres`, no `localhost`.
- **`JWT_SECRET`**: valor largo y aleatorio; si cambia, invalida sesiones existentes.
- **`CLIENT_URL`**: origen del frontend en Vercel (CORS y cookies).
- **`APP_ENV`**: `production` o `staging` (alineación con claves Stripe test/live).

Ver también `backend/.env.example` para desarrollo local.

## Solución de problemas

| Síntoma | Comprobación |
|--------|----------------|
| API no arranca: falta `JWT_SECRET` | Revisar `api.env` |
| `PrismaClientInitializationError` | Postgres no listo o `DATABASE_URL` incorrecta |
| NPM no alcanza el API | Contenedor `nha-kinhon-api` en red `proxy-net`; nombre de host exacto |
| CORS en el navegador | `CLIENT_URL` debe coincidir con el dominio de Vercel |

Logs:

```bash
docker compose -f compose.yml logs -f nha-kinhon-api
docker compose -f compose.yml logs -f postgres
```