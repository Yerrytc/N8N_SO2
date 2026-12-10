# Código fuente de RETEQUE-OS (SIMAP-R)

Rama `despliegue-aws` del repositorio https://github.com/miltom123/RETEQUE-OS, ordenada por componente para leerla con facilidad (400 archivos). No incluye `node_modules`, `dist`, datos de clientes ni claves.

| Carpeta | Qué contiene | Origen en el repositorio |
|---|---|---|
| `api/` | Servidor Node.js: núcleo, rutas, repositorios, agente de IA y migrador | `tools/` |
| `web/` | Tienda de los clientes (React, Vite, TypeScript) | `web/` |
| `panel/` | Panel de administración y caja, y el APK | `app/` |
| `app-android/` | Aplicación Android (WebView y notificaciones push) | `android/` |
| `n8n/` | Los tres flujos de automatización en JSON | `automation/n8n/` |
| `despliegue-aws/` | Docker Compose, Caddyfile y scripts de instalación | `deploy/aws/` |
| `supabase/` | Nueve migraciones SQL de la base de datos | `supabase/` |
| `pruebas/` | 28 archivos de prueba automatizada | `tools/test-*.js` |

**Cómo ejecutarlo.** Esta carpeta está reorganizada para lectura: las rutas internas esperan el árbol original. Para ejecutar el sistema use el repositorio original (rama `despliegue-aws`) y siga el manual de despliegue (`../03_Manual_de_Despliegue/`). Las pruebas se ejecutan en el repositorio original con `node tools/test-system.js` y las demás del mismo estilo.
