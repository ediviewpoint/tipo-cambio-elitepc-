# Tipo de cambio ElitePC

**Integración web para consultar una tasa USD/BOB, conservarla en PostgreSQL y ofrecerla mediante una API JSON.**

Proyecto pequeño orientado a automatizar un dato que otros sistemas de la tienda pueden consultar. Implementado con Next.js, JavaScript y Prisma.

## Cómo funciona

1. Una tarea programada de Vercel llama a `/api/cron/scrape`.
2. La ruta comprueba el encabezado de autorización configurado con `CRON_SECRET`.
3. Consulta la API externa de CUCU y toma el campo `tc_oficial.compra`.
4. Valida el dato y compara con el último registro antes de guardar una nueva tasa.
5. La interfaz y `/api/rate` permiten consultar el valor almacenado.

## Fuente del dato

La implementación actual consulta `https://apibcb.cucu.bo/api/v1/tc/oficial`. **La aplicación no extrae directamente la portada del BCB**: consume un proveedor intermediario que entrega datos de tipo de cambio.

El valor mostrado depende de la disponibilidad y actualización de esa fuente y de la última ejecución del proceso. No es un servicio oficial del BCB ni una cotización bancaria en tiempo real.

## Stack

| Componente | Tecnología |
| --- | --- |
| Web y API | Next.js 14 · React 18 · JavaScript |
| Persistencia | PostgreSQL · Prisma 5 |
| Automatización | Vercel Cron |

## Ejecutar en local

Necesitas Node.js, npm y una base PostgreSQL de desarrollo.

```powershell
git clone https://github.com/ediviewpoint/tipo-cambio-elitepc-.git
cd tipo-cambio-elitepc-
npm ci
Copy-Item .env.example .env
```

Completa `DATABASE_URL`, `DIRECT_URL` y un `CRON_SECRET` propio en `.env`. Después, sobre una base de desarrollo nueva:

```powershell
npx prisma generate
npx prisma migrate dev
npm run dev
```

Abre <http://localhost:3000>. La actualización manual en desarrollo usa una petición GET a `/api/cron/scrape` con `Authorization: Bearer <CRON_SECRET>`. El endpoint consulta un servicio externo y puede fallar si cambia su respuesta o no está disponible.

## Archivos para revisar

- `app/api/cron/scrape/route.js`: consulta externa, validación y persistencia.
- `app/api/rate/`: exposición del último valor mediante JSON.
- `prisma/`: modelo de datos y migraciones.
- `vercel.json`: programación de la tarea.

## Comprobaciones disponibles

```bash
npm run build
```

Para inspeccionar la base de desarrollo: `npm run prisma:studio`. Las variables reales de cada despliegue deben mantenerse fuera del repositorio.
