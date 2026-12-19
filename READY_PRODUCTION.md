# Plan de Despliegue a Producción

Frontend → **Vercel** · Backend → **VPS (Docker Compose)** · Base de datos → **PostgreSQL 16 en el mismo VPS**

Guía operativa actual del API: [`docs/VPS_DEPLOY.md`](docs/VPS_DEPLOY.md).

---

## 1. Prerrequisitos

- Cuenta en [GitHub](https://github.com)
- Cuenta en [Vercel](https://vercel.com) (login con GitHub)
- VPS Ubuntu con Docker y Compose (ver [`docs/VPS_DEPLOY.md`](docs/VPS_DEPLOY.md))
- Node.js 20 instalado localmente
- Git instalado localmente

---

## 2. Subir el proyecto a GitHub

```bash
# Desde la raíz del proyecto
git init
git add .
git commit -m "init: nha-kinhon v1"
gh repo create nha-kinhon --public --push
```

(este paso ya está implementado)
Si no tienes `gh` CLI, créalo manualmente en https://github.com/new y luego:

```bash
git remote add origin https://github.com/tuusuario/nha-kinhon.git
git push -u origin main
```

---

## 3. Base de datos: Supabase

### 3.1 Crear proyecto

1. Ir a https://supabase.com → **Start a project**
2. Configurar:
   - **Organization**: tu organización personal
   - **Name**: `nha-kinhon`
   - **Database Password**: generarlo y **guardarlo**
   - **Region**: `EU West` (la más cercana a Guinea-Bissau)
   - **Pricing Plan**: Free
3. Esperar a que termine la creación (~2 min)

### 3.2 Obtener connection string

1. Ir a **Project Settings** → **Database**
2. En **Connection string**, seleccionar **URI**
3. Copiar la cadena que se ve así:
   ```
   postgresql://postgres:[PASSWORD]@db.[REF].supabase.co:5432/postgres
   ```
4. Añadir `?sslmode=require` al final:
   ```
   postgresql://postgres:[PASSWORD]@db.[REF].supabase.co:5432/postgres?sslmode=require
   ```

### 3.3 Configurar localmente

En `backend/.env`, actualizar `DATABASE_URL` con la cadena del paso anterior.

### 3.4 Ejecutar migraciones y seed

```bash
cd backend
npx prisma migrate deploy
node prisma/seed.js
```

---

## 4. Backend: VPS (Docker Compose)

El backend ya no se despliega en Railway. Usa los archivos en `deploy/` y `backend/Dockerfile` según **[`docs/VPS_DEPLOY.md`](docs/VPS_DEPLOY.md)**:

1. Copiar `deploy/db.env.example` → `deploy/db.env` y `deploy/api.env.example` → `deploy/api.env`.
2. Alinear usuario/contraseña/BD entre ambos archivos (`DATABASE_URL` apunta al servicio `postgres`).
3. `docker compose -f deploy/compose.yml up -d --build`.
4. Configurar Nginx Proxy Manager hacia `nha-kinhon-api:3000` en la red `proxy-net`.
5. Health: `GET /api/health` en el dominio público del API.

Seed opcional: `docker compose -f deploy/compose.yml exec nha-kinhon-api node prisma/seed.js`.

---

## 5. Frontend: Vercel

### 5.1 El `vercel.json` ya existe

El archivo en la raíz del proyecto ya está configurado:

```json
{
  "framework": "vite",
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

### 5.2 Importar proyecto en Vercel

1. Ir a https://vercel.com → **Add New** → **Project**
2. Importar el repo `nha-kinhon`
3. Configurar:
   - **Root Directory**: `/` (default)
   - **Framework Preset**: `Vite` (se detecta automáticamente)
   - **Build Command**: se deja vacío (usa el de `vercel.json`)
   - **Output Directory**: se deja vacío (usa el de `vercel.json`)
4. **Environment Variables**:
   - `VITE_API_URL` → `https://api.ejemplo.com/api`
5. Click **Deploy**

### 5.3 Verificar frontend

Vercel asigna un dominio tipo `nha-kinhon.vercel.app`. Ábrelo y verifica:

- Se ve la página de inicio (home)
- Navegar a `/login` → se ve el formulario
- Navegar a `/mapa` → carga el mapa
- **Probar recarga directa:** estando en `/mapa`, recarga F5. Si ves un 404 de Vercel, el `vercel.json` no se está aplicando correctamente.

---

## 6. Ajustar CORS

1. En el VPS, editar `deploy/api.env`.
2. Actualizar `CLIENT_URL` → `https://nha-kinhon.vercel.app` (el dominio real de tu proyecto en Vercel).
3. Recrear el contenedor API: `docker compose -f deploy/compose.yml up -d nha-kinhon-api`.

---

## 7. Post-despliegue: verificación completa

### 7.1 Backend

```bash
curl https://api.ejemplo.com/api/health
curl https://api.ejemplo.com/api/markets
curl https://api.ejemplo.com/api/categories
```

### 7.2 Frontend (desde el navegador)

| Paso | Acción                                     | Resultado esperado                                                   |
| ---- | ------------------------------------------ | -------------------------------------------------------------------- |
| 1    | Abrir `https://nha-kinhon.vercel.app`      | Home cargado con categorías y mercados                               |
| 2    | Click "Iniciar Sesión" en navbar           | Formulario de login                                                  |
| 3    | Login: `admin@nhakinhon.com` / `admin1234` | Redirige a home, navbar muestra nombre                               |
| 4    | Recargar página en home                    | Sesión persiste (navbar sigue mostrando nombre)                      |
| 5    | Click "Registrarse" en navbar              | Formulario de registro                                               |
| 6    | Registrar nuevo usuario                    | Redirige a home, navbar muestra nombre del nuevo usuario             |
| 7    | Cerrar sesión                              | Navbar vuelve a mostrar "Iniciar Sesión" / "Registrarse"             |
| 8    | Navegar a `/buscar`                        | Página de búsqueda funcional                                         |
| 9    | Navegar a `/mapa`                          | Mapa con mercados                                                    |
| 10   | Navegar a `/carrito`                       | Carrito (vacío o con items)                                          |
| 11   | Navegar a `/perfil`                        | Perfil con tabs (dashboard, favoritos, pedidos, contactos, settings) |
| 12   | Recarga directa en `/perfil`               | No debe dar 404                                                      |

### 7.3 Verificar flujo de autenticación

1. Abrir DevTools → **Application** → **Local Storage**
2. Después de login deben existir: `accessToken`
3. Recargar página → la sesión debe persistir (el refresh token está en cookie HttpOnly)
4. Si se borra el accessToken manualmente y se recarga → debe renovarse automáticamente

---

## 8. Stripe Webhook

Para que los pagos funcionen en producción, el webhook de Stripe debe apuntar al dominio público del API (vía NPM):

```bash
stripe listen --forward-to https://api.ejemplo.com/api/stripe/webhook
```

O configurar el endpoint en el dashboard de Stripe:
1. Ir a https://dashboard.stripe.com/webhooks
2. **Add endpoint**
3. Endpoint URL: `https://api.ejemplo.com/api/stripe/webhook`
4. Eventos: `checkout.session.completed`, `checkout.session.async_payment_failed`
5. Copiar el **Signing secret** y ponerlo como `STRIPE_WEBHOOK_SECRET` en `deploy/api.env`

---

## 9. Dominio personalizado (opcional)

### Vercel

1. Project → **Settings** → **Domains**
2. Añadir tu dominio (ej: `nhakinhon.com`)
3. Seguir instrucciones de configuración DNS (registro CNAME apuntando a `cname.vercel-dns.com`)

### API (Nginx Proxy Manager en el VPS)

1. En NPM, proxy host para `api.nhakinhon.com` → `nha-kinhon-api:3000` en `proxy-net`.
2. DNS: registro A o CNAME hacia la IP del VPS.

### Actualizar CORS

1. `deploy/api.env` → `CLIENT_URL=https://nhakinhon.com`
2. Vercel → Variables → `VITE_API_URL` → `https://api.nhakinhon.com/api`
3. Recrear contenedor API y redeploy frontend en Vercel

---

## 10. Redeploy después de cambios

### Frontend (Vercel)

Cada push a `main` dispara deploy automático.

### Backend (VPS)

Ver [`docs/VPS_DEPLOY.md`](docs/VPS_DEPLOY.md): `git pull` en el VPS y `docker compose -f deploy/compose.yml up -d --build`.

Si hiciste cambios en el esquema de Prisma:

1. Ejecutar `npx prisma migrate dev` localmente (crea nueva migración)
2. Commitear y pushear la migración
3. Tras `git pull` en el VPS, `npm start` en el contenedor ejecuta `npx prisma migrate deploy` al arrancar

---

## 11. Rollback

### Vercel

Dashboard → Project → **Deployments** → última versión estable → **···** → **Promote to Production**

### Backend (VPS)

Volver a la imagen anterior (`docker compose` con tag/commit previo) o `git checkout` del commit estable y `up -d --build`.

---

## 12. Solución de problemas comunes

| Problema                                                  | Causa                                                   | Solución                                                                                 |
| --------------------------------------------------------- | ------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `401 Unauthorized` tras login exitoso                     | `JWT_SECRET` no coincide entre login y verificación     | Verificar que `JWT_SECRET` en `deploy/api.env` no cambió sin migrar sesiones              |
| `CORS error` en consola del navegador                     | `CLIENT_URL` no coincide con el dominio de Vercel       | Actualizar `deploy/api.env` y recrear contenedor API                                      |
| Base de datos no responde (500 en cualquier endpoint)     | `DATABASE_URL` incorrecta o Postgres caído                | Revisar `deploy/db.env` / `api.env` y logs del servicio `postgres`                        |
| `PrismaClientInitializationError` en logs del API         | Migraciones no aplicadas                                | `docker compose logs nha-kinhon-api`; `npm start` ejecuta `prisma migrate deploy`        |
| Frontend muestra 404 en rutas directas                    | Faltan rewrites en `vercel.json`                        | Asegurar que el archivo existe con la config correcta                                    |
| Error `Missing required environment variable: JWT_SECRET` | `JWT_SECRET` no configurado                             | Añadirlo en `deploy/api.env` y recrear contenedor                                         |
| Error `Cannot find module '@prisma/client'`               | Imagen desactualizada o build fallido                   | `docker compose -f deploy/compose.yml build --no-cache nha-kinhon-api`                     |
| Seed da error de conexión                                 | Seed fuera del contenedor con URL incorrecta              | `docker compose exec nha-kinhon-api node prisma/seed.js`                                   |
| NPM no alcanza el API                                     | Contenedor fuera de `proxy-net`                           | Ver [`docs/VPS_DEPLOY.md`](docs/VPS_DEPLOY.md)                                            |

---

## 13. Costos estimados

| Servicio           | Plan                        | Costo/mes  |
| ------------------ | --------------------------- | ---------- |
| VPS (API + Postgres) | según proveedor             | variable   |
| Vercel             | Free (100GB ancho de banda) | $0         |
| **Total MVP**      |                             | **coste VPS + $0 Vercel** |

---

## 14. Seguridad

- [ ] `JWT_SECRET` generado con `crypto.randomBytes(32)` — **nunca** usar el default
- [ ] `.env` en `.gitignore` — confirmar que no se subió al repo
- [ ] Stripe keys en modo `sk_live_*` solo en producción, `sk_test_*` en desarrollo
- [ ] CORS limitado a `CLIENT_URL` — no usar `*` en producción
- [ ] Supabase: **Connection Pooling** desactivado para Prisma (usar directo, no pooled)
- [ ] Supabase: SSL obligatorio (`sslmode=require`)

---

## Checklist final de pre-lanzamiento

- [ ] Supabase: proyecto creado con DATABASE_URL anotada
- [ ] Backend: migraciones aplicadas contra Supabase
- [ ] Backend: seed ejecutado contra Supabase
- [ ] Backend: health check responde 200 desde el dominio público del API
- [ ] Frontend: build exitoso sin errores
- [ ] Frontend: recarga en ruta anidada no da 404
- [ ] Autenticación: login funciona contra el API en producción
- [ ] Autenticación: registro funciona
- [ ] Autenticación: sesión persiste al recargar
- [ ] CORS: frontend puede llamar al backend sin errores
- [ ] Git: `.env` no está en el repo, `dist/` está en `.gitignore`
- [ ] Git: `vercel.json` está commiteado
- [ ] Git: `.node-version` está commiteado
