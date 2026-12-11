# Despliegue en Vercel

El portafolio corre en dos proyectos de Vercel, ambos conectados a GitHub: cada fusión a `main` se
publica sola y cada pull request recibe una vista previa.

```
Visitante ── HTTPS ──> portafolio-web (Vercel) ─┬─ sitio Angular
                                               └─ /api ──> portafolio-api (Vercel Functions, NestJS)
                                                             ├─ Neon: PostgreSQL 18
                                                             └─ Vercel Blob: imágenes y CV
```

| Pieza | Servicio |
|---|---|
| Sitio | Proyecto `portafolio-web` |
| API | Proyecto `portafolio-api`, una Vercel Function con NestJS |
| Base de datos | Neon `portafolio-db`, integración de Vercel, región Washington D.C. |
| Archivos subidos | Vercel Blob `portafolio-media`, público |

## Dominio

`alejandroflores.dev` está registrado en Cloudflare, que también administra su DNS.

| Dirección | Comportamiento |
|---|---|
| `portafolio.alejandroflores.dev` | El portafolio |
| `alejandroflores.dev` | Redirección temporal (307) al portafolio, libre para otro uso |
| `portafolio-web-jade-ten.vercel.app` | Redirección permanente (308) al portafolio |

En Cloudflare hay dos registros CNAME, `portafolio` y `@`, hacia el destino que indica Vercel, en
modo **DNS only**: el proxy de Cloudflare interfiere con los certificados de Vercel. Vercel emite y
renueva el HTTPS.

## Decisiones

- **Mismo dominio para sitio y API.** El sitio reenvía `/api` a la API, así la cookie de sesión
  sigue siendo `SameSite=Strict`. La IP real del visitante llega a la API, por eso el límite de
  intentos funciona por visitante.
- **Prisma usa `POSTGRES_PRISMA_URL`**, la conexión con pooler que la integración de Neon define.
- **Las vistas previas usan una rama propia de Neon**: un PR nunca toca la base de producción.
- **El CV pesa como máximo 4 MB**, porque Vercel acepta peticiones de hasta 4.5 MB.
- **Las migraciones no corren en el build**, para que las vistas previas no cambien producción.

## Variables

La integración de Neon define `DATABASE_URL`, `POSTGRES_PRISMA_URL` y `DATABASE_URL_UNPOOLED`; la de
Blob, `BLOB_READ_WRITE_TOKEN`. Las propias de la API son `JWT_SECRET`, `JWT_EXPIRES_IN`,
`COOKIE_SECURE`, `SWAGGER_ENABLED`, `RATE_LIMIT_ENABLED`, `TRUST_PROXY_HOPS`, `UPLOADS_DIR` y
`CORS_ORIGINS`. Los secretos están marcados como *Sensitive*: no se pueden leer desde el panel ni la
CLI.

No hay que definir `NODE_ENV`: Vercel la fija en ejecución, y definirla en el build omitiría las
dependencias de desarrollo que necesita la compilación.

## Publicar cambios

1. Trabaja en una rama y abre un pull request.
2. Revisa la vista previa que Vercel comenta en el PR y espera el CI en verde.
3. Fusiona: Vercel publica `main` en producción.

## Migraciones

Si un cambio agrega una migración de Prisma, aplícala antes de fusionarlo, con la conexión directa
de Neon:

```bash
DATABASE_URL="<conexión directa de Neon>" npx prisma migrate deploy
```

La conexión directa se obtiene con `npx neonctl connection-string --project-id <id>`. No la pegues
en chats ni la guardes en archivos versionados.

## Copias de seguridad

Neon conserva el historial de la base para restaurarla a un momento anterior: en el plan Free,
6 horas. Para una copia propia:

```bash
pg_dump --format=custom --no-owner --dbname="<conexión directa de Neon>" --file=portafolio.dump
```

## Volver a una versión anterior

En el proyecto de Vercel, entra a **Deployments**, elige un despliegue anterior y pulsa
**Instant Rollback**.
