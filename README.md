# docker-nextjs-starter

Template production-ready para deployar Next.js con Docker. Multi-stage build, PostgreSQL, Nginx y todo lo que necesitás para ir a producción sin morir en el intento.

> 📖 Post completo: [Docker para desarrolladores Node.js: de cero a producción](https://juanchi.dev/blog/docker-nodejs-de-cero-a-produccion)

## ¿Qué incluye?

- **Dockerfile multi-stage** — imagen final ~150MB (vs 1GB+ sin optimizar)
- **docker-compose.yml** — producción con app + PostgreSQL + Nginx
- **docker-compose.dev.yml** — desarrollo con hot reload
- **nginx.conf** — reverse proxy, SSL, gzip y cache de assets
- **Health check** — para Railway, Fly.io, ECS y cualquier orchestrator
- **Usuario sin privilegios** — corre como `nextjs:nodejs`, no como root

## Quick start

```bash
# Clonar
git clone https://github.com/JuanTorchia/docker-nextjs-starter
cd docker-nextjs-starter

# Configurar variables
cp .env.example .env
# Editar .env con tus valores

# Desarrollo (hot reload)
docker compose -f docker-compose.dev.yml up

# Producción
docker compose up --build -d
```

## Estructura

```
├── Dockerfile          # Multi-stage build para producción
├── Dockerfile.dev      # Dev con hot reload
├── docker-compose.yml  # Stack completo: app + db + nginx
├── docker-compose.dev.yml
├── nginx.conf          # Reverse proxy + SSL + cache
├── .dockerignore
└── .env.example
```

## Por qué multi-stage?

| Stage | Tamaño | Propósito |
|-------|--------|-----------|
| deps  | ~400MB | Instala dependencias |
| builder | ~800MB | Compila Next.js |
| runner | **~150MB** | Imagen final de producción |

Solo la imagen `runner` llega a producción. Las otras son temporales.

## Configurar SSL

1. Conseguir certificados (Let's Encrypt con Certbot recomendado)
2. Copiarlos a `./certs/fullchain.pem` y `./certs/privkey.pem`
3. Actualizar `server_name` en `nginx.conf`

```bash
# Con Certbot (fuera del container)
certbot certonly --standalone -d tudominio.com
```

## Health check

La app necesita exponer `GET /api/health` que retorne `{ status: "ok" }`.

```ts
// app/api/health/route.ts
export async function GET() {
  return Response.json({ status: "ok" })
}
```

## Deployar en Railway / Fly.io / DigitalOcean

Para Railway y similares, solo necesitás el `Dockerfile` — ellos manejan el orquestado. El `docker-compose.yml` es para tu propio servidor (VPS, EC2, etc.).

## Autor

**Juan Torchia** — [juanchi.dev](https://juanchi.dev) — Nativo Digital
