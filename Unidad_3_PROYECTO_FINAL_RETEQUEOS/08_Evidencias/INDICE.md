# Evidencias del despliegue de RETEQUE-OS (SIMAP-R)

Capturas reales tomadas durante el montaje en AWS y diagramas del diseño. Carpetas 01 a 06: capturas del navegador y del terminal del servidor (EC2 Instance Connect). Carpeta 07: diagramas generados desde la configuración y los flujos reales.

## Datos clave

| Dato | Valor |
|---|---|
| Servidor | EC2 `t3.small`, Ubuntu 24.04 LTS, 2 vCPU, 2 GB, 20 GB gp3, us-east-2 (Ohio) |
| IP elástica | 13.184.206.47 |
| Servicios (Docker Compose) | `api` (Node 22), `n8n`, `waha` (NOWEB), `caddy` |
| Dominios con HTTPS | `api.`, `n8n.` y `waha.13-184-206-47.sslip.io` |
| Base de datos | Supabase (PostgreSQL), 9 tablas con RLS |
| IA | DeepSeek: `deepseek-flash` (un solo modelo para la conversación con herramientas y la lectura de comprobantes) |
| Código | GitHub `miltom123/RETEQUE-OS`, rama `despliegue-aws`, commit `5790424` |
| Flujos de n8n (capturas del 10 de diciembre de 2026) | 3: **Pedidos por WhatsApp** (22 nodos, publicado), **Despacho al motorizado** (15 nodos, publicado) y **Aviso de errores** (3 nodos, flujo de error). n8n 2.49.8 |

## 01-aws · AWS: región, instancia EC2, red, almacenamiento e IP elástica

- `01-aws/01-region-asignada-ohio-us-east-2.jpg`: AWS informa que la cuenta está asignada a us-east-2 (Ohio) y no a us-east-1.
- `01-aws/02-lista-de-instancias-ohio-chamilo-existente.jpg`: Antes de crear nada se revisa lo existente: solo está «chamilo» (otro proyecto).
- `01-aws/03-lanzar-instancia-nombre.jpg`: Asistente «Lanzar una instancia»: se nombra la instancia reteque-os.
- `01-aws/04-sistema-operativo-ubuntu.jpg`: Se elige Ubuntu como sistema operativo.
- `01-aws/05-eleccion-ami-ubuntu-24-04.jpg`: Se cambia de la 26.04 que ofrece por defecto a Ubuntu Server 24.04 LTS (para la que se escribió el kit).
- `01-aws/06-confirmar-cambio-de-ami.jpg`: AWS avisa que al cambiar de AMI se reinician los valores por defecto.
- `01-aws/07-tipo-de-instancia-t3-small-precio.jpg`: Tipo t3.small (2 vCPU, 2 GiB) y su precio por hora.
- `01-aws/08-par-de-claves-continuar-sin-clave.jpg`: Sin par de claves: se entra por EC2 Instance Connect desde el navegador.
- `01-aws/09-red-y-grupo-de-seguridad.jpg`: Red por defecto, IP pública y grupo de seguridad nuevo.
- `01-aws/10-reglas-ssh-http-https.jpg`: Reglas de entrada: SSH, HTTPS y HTTP.
- `01-aws/11-almacenamiento-20-gib.jpg`: Disco raíz de 20 GiB gp3.
- `01-aws/12-resumen-antes-de-lanzar.jpg`: Resumen: nombre, AMI, tipo, firewall y almacenamiento.
- `01-aws/13-instancia-lanzada-i-08bbd1cae512607d9.jpg`: La instancia se lanza correctamente.
- `01-aws/14-asignar-elastic-ip.jpg`: Asignación de una dirección IP elástica.
- `01-aws/15-elastic-ip-asignada-13-184-206-47.jpg`: IP elástica 13.184.206.47 asignada.
- `01-aws/16-asociar-elastic-ip.jpg`: Se asocia la IP a la instancia.
- `01-aws/17-seleccion-instancia-ip-privada.jpg`: Se elige la instancia reteque-os y su IP privada.
- `01-aws/18-elastic-ip-asociada-a-reteque-os.jpg`: La IP elástica queda asociada a reteque-os.
- `01-aws/19-estado-final-instancias-reteque-os-y-chamilo.jpg`: Estado final: reteque-os (t3.small) en ejecución, 3/3 comprobaciones; chamilo sin tocar.
- `01-aws/20-detalle-instancia-ips-tipo-vpc.jpg`: Detalle: IPs pública y privada, tipo de instancia, VPC y subred.
- `01-aws/21-detalle-instancia-ami-ubuntu-noble-24-04.jpg`: Detalle: AMI ubuntu-noble-24.04, fecha de lanzamiento.
- `01-aws/22-grupo-de-seguridad-reglas-de-entrada-y-salida.jpg`: Grupo de seguridad: entrada 22, 80 y 443; salida libre.
- `01-aws/23-estado-final-elastic-ips.jpg`: Estado final de las IP elásticas (la de reteque-os y la de chamilo).

## 02-servidor · Servidor: instalación con Docker, diagnóstico y estado final

- `02-servidor/01-terminal-ec2-instance-connect-ubuntu-24-04.jpg`: Terminal del navegador (EC2 Instance Connect) conectado al servidor.
- `02-servidor/02-instalador-pasos-1-y-2-swap-docker.jpg`: instalar.sh: memoria de intercambio de 2 GB y Docker.
- `02-servidor/03-instalador-codigo-ip-y-dominios.jpg`: instalar.sh: descarga del código, IP pública y dominios sslip.io propuestos.
- `02-servidor/04-instalador-pide-contrasenas-sin-mostrarlas.jpg`: instalar.sh pide las contraseñas sin mostrarlas (las escribe la persona).
- `02-servidor/05-instalacion-terminada-y-avisos.jpg`: Fin de la instalación: contenedores levantados y dos avisos a resolver.
- `02-servidor/06-waha-responde-200-y-consumo-de-memoria.jpg`: WAHA responde HTTP 200 y consumo de memoria de los contenedores.
- `02-servidor/07-diagnostico-api-reiniciando-error-supabase-url.jpg`: Diagnóstico: la API se reinicia por una URL de Supabase inválida.
- `02-servidor/08-env-almacenamiento-postgres-url-incorrecta.jpg`: Causa: SUPABASE_URL apuntaba al sitio de Supabase y no al proyecto.
- `02-servidor/09-api-corriendo-con-supabase.jpg`: Corregido: la API corre con persistencia PostgreSQL mediante Supabase.
- `02-servidor/10-estado-final-sistema-y-recursos-ubuntu-24-04.jpg`: Estado final: Ubuntu 24.04.5, 2 vCPU, 1.9 GiB de RAM, disco de 19 GB, Docker 29 y Compose 2.40.
- `02-servidor/11-estado-final-contenedores-api-n8n-waha-caddy.jpg`: Estado final: los cuatro contenedores (api, n8n, waha, caddy), imágenes, puertos y memoria.
- `02-servidor/12-compose-y-caddy-estructura-sin-secretos.jpg`: Estructura de docker-compose.yml y Caddyfile (solo variables, sin secretos).
- `02-servidor/13-codigo-desplegado-flujos-n8n-y-registro-api.jpg`: Código desplegado (commit 5790424), los dos flujos de n8n y el registro de la API.
- `02-servidor/14-endpoints-publicos-https-verificados.jpg`: Endpoints públicos por HTTPS con certificado válido (200, 405 y 401 esperados).

## 03-supabase · Supabase: base de datos y migración de WhatsApp

- `03-supabase/01-cuenta-equivocada-organizacion-portales-gym.jpg`: Incidente: la sesión de Supabase del navegador era otra cuenta (no se tocó nada).
- `03-supabase/02-sql-editor-proyecto-reteque-os.jpg`: SQL Editor del proyecto RETEQUE-OS con la cuenta correcta.
- `03-supabase/03-migracion-7-ejecutada-success.jpg`: Migración 7 (tablas de WhatsApp) ejecutada: «Success».
- `03-supabase/04-verificacion-9-tablas-rls-funcion-actualizada.jpg`: Verificación: 9 tablas, todas con RLS, tablas de WhatsApp y función actualizada.
- `03-supabase/05-estado-final-tablas-del-proyecto-9-tablas.jpg`: Table Editor: las 9 tablas del proyecto.

## 04-n8n-waha · n8n y WAHA

- `04-n8n-waha/01-n8n-importa-flujo-de-pedidos.jpg`: n8n: el flujo de pedidos se importa correctamente.
- `04-n8n-waha/02-waha-sesion-creada-scan-qr-code.jpg`: WAHA: sesión «default» creada, en estado SCAN_QR_CODE (falta escanear el QR).
- `04-n8n-waha/03-n8n-dos-flujos-con-id-fijo.jpg`: n8n: dos flujos importados con id fijo (sin duplicados).
- `04-n8n-waha/04-n8n-pantalla-crear-usuario-dueno-pendiente.jpg`: n8n en el navegador: pantalla para crear el usuario dueño (aún pendiente).
**Estado actual de n8n (capturas del 10 de diciembre de 2026).** Las cuatro anteriores son de la instalación del 30 de noviembre, cuando había 2 flujos; las siguientes muestran los 3 flujos actuales, con los reintentos, la respuesta 401 sin token y el aviso al operador agregados después.

- `04-n8n-waha/05-n8n-lista-de-flujos-pedidos-por-whatsapp-publicado.jpg`: Lista de flujos: «Pedidos por WhatsApp», estado Published, creado el 30 de noviembre.
- `04-n8n-waha/06-n8n-lista-de-flujos-despacho-al-motorizado-publicado.png`: Lista de flujos: «Despacho al motorizado», estado Published.
- `04-n8n-waha/07-n8n-flujo-pedidos-por-whatsapp-22-nodos.jpg`: Flujo «Pedidos por WhatsApp» completo (22 nodos), Published: webhook con token, respuestas 200 y 401, tipo de evento, conversación con la IA y envío por WhatsApp con reintentos, y aviso al operador.
- `04-n8n-waha/08-n8n-flujo-pedidos-detalle-token-tipo-de-evento-ia.png`: Detalle, mitad izquierda: evento del webhook, «Token válido» (responde 200 o 401), «Tipo de evento» (mensaje o cambio de estado), «¿Lo atiende una persona?» y «Conversar con la IA».
- `04-n8n-waha/09-n8n-flujo-pedidos-detalle-reintentos-y-aviso-al-operador.png`: Detalle, mitad derecha: esperar y reintentar la IA y el envío, y los avisos «falló la IA» y «falló el envío» que llegan a «Avisar al operador».
- `04-n8n-waha/10-n8n-flujo-despacho-al-motorizado-15-nodos.jpg`: Flujo «Despacho al motorizado» completo (15 nodos), Published: espera un plazo, consulta si alguien tomó el pedido y avisa al operador dos veces.
- `04-n8n-waha/11-n8n-flujo-despacho-detalle-primer-aviso.png`: Detalle: webhook con token, espera del plazo, «¿Alguien lo tomó?» y primer aviso.
- `04-n8n-waha/12-n8n-flujo-despacho-detalle-segundo-aviso-urgente.png`: Detalle: segunda espera, segunda consulta y segundo aviso (urgente).
- `04-n8n-waha/13-n8n-flujo-aviso-de-errores-3-nodos-sin-publicar.jpg`: Flujo «Aviso de errores» (3 nodos: «Un flujo falló», «Armar aviso» y «Avisar al operador»). Muestra «Publish» y no «Published»: es normal en un flujo de error, que se activa al asignarlo en los ajustes de los otros dos.
- `04-n8n-waha/14-n8n-ejecuciones-recientes-exitosas-55-y-54.jpg`: Ejecuciones: «Pedidos por WhatsApp» con estado Success, la más reciente del 2 de diciembre (n.° 55 y 54).
- `04-n8n-waha/15-n8n-ejecuciones-recientes-exitosas-51-y-50.jpg`: Ejecuciones anteriores, también Success (n.° 51 y 50).
- `04-n8n-waha/16-n8n-ajustes-pedidos-flujo-de-error-zona-horaria-y-guardado.jpg`: Ajustes de «Pedidos por WhatsApp»: Error Workflow = «RETEQUE-OS · Aviso de errores», zona horaria America/Lima, guarda las ejecuciones con error y no las exitosas.
- `04-n8n-waha/17-n8n-resumen-25-ejecuciones-0-fallidas-y-flujo-de-errores.jpg`: Resumen de n8n: 25 ejecuciones de producción, 0 fallidas, tasa de fallos 0 %; en la lista aparece «Aviso de errores», creado el 2 de diciembre.

## 05-ia-y-pruebas · Agente de IA, panel y verificaciones en vivo

- `05-ia-y-pruebas/01-prueba-en-vivo-ia-lista-saldo-herramientas-imagen.jpg`: Prueba en vivo de la IA: saldo de la cuenta US$ 2.00, modelo deepseek-flash, herramientas, conversación larga y lectura de imagen.
- `05-ia-y-pruebas/02-servidor-actualizado-contenedores-en-ejecucion.jpg`: El servidor corre el commit 5790424 y los cuatro contenedores (api, caddy, n8n, waha) están en ejecución.
- `05-ia-y-pruebas/03-ia-encendida-y-respuesta-real-con-la-carta.jpg`: Estado de la API con la IA encendida (deepseek-flash) y una respuesta real: lista los tequeños con los precios de la carta.
- `05-ia-y-pruebas/04-ia-fuera-de-tema-y-descuento-pedido-con-limites.jpg`: Límites del agente: ante una pregunta ajena al negocio vuelve al tema, y ante un pedido de descuento responde que los precios son los de la carta.
- `05-ia-y-pruebas/05-api-usa-tablas-whatsapp-y-estado-waha.jpg`: La API usa las tablas de WhatsApp y consulta el estado de la sesión de WAHA.
- `05-ia-y-pruebas/06-panel-administrador-pantalla-de-ingreso-https.jpg`: Panel administrador de Retequeños por HTTPS (pantalla de ingreso).
- `05-ia-y-pruebas/07-api-catalogo-publico-53-productos-desde-supabase.jpg`: API pública del catálogo (53 productos) servida desde Supabase.

## 06-github · GitHub: código, rama despliegue-aws y pull request

- `06-github/01-commits-rama-despliegue-aws.jpg`: GitHub: historial de la rama despliegue-aws (WAHA y agente de IA).
- `06-github/02-carpeta-deploy-aws-infraestructura-como-codigo.jpg`: GitHub: carpeta deploy/aws (Caddyfile, compose, scripts).
- `06-github/03-carpeta-automation-n8n-flujos.jpg`: GitHub: carpeta automation/n8n con los flujos.
- `06-github/04-pull-request-7-kit-aws.jpg`: GitHub: pull request #7 del kit de AWS (abierto, sin unir a main).

## 07-diagramas · Diagramas de infraestructura y diseño (generados desde la configuración real)

- `07-diagramas/01-infraestructura.png`: Diagrama de infraestructura: AWS, Docker, Caddy, WAHA, n8n, API, Supabase, DeepSeek y GitHub.
- `07-diagramas/02-flujo-de-un-pedido.png`: Secuencia de un pedido por WhatsApp, de punta a punta.
- `07-diagramas/03-agente-ia-y-limites.png`: Diseño del agente de IA y los límites que impone el código.
- `07-diagramas/04-flujos-de-n8n.png`: Los dos flujos de n8n dibujados desde sus JSON reales.
- `07-diagramas/05-linea-de-tiempo-del-despliegue.png`: Cómo se montó todo, en 10 pasos, con la carpeta de capturas de cada uno.

## Qué no se pudo capturar (y por qué)

- **Flujos de n8n en el editor visual:** ya están capturados (10 de diciembre de 2026, carpeta `04-n8n-waha`, capturas 05 a 17). La nota original decía que no se podían capturar porque el usuario dueño de n8n aún no existía.
- **Dashboard de WAHA y QR de WhatsApp:** no hay captura del panel de WAHA ni del código QR, porque requieren la clave de WAHA y el celular del negocio. La sesión ya está vinculada y en estado WORKING (capturas `08-sesion-diciembre/08`).
- **Lectura de capturas reales de Yape:** la prueba en vivo usa una imagen gris y comprueba que el modelo recibe la imagen y la reconoce como no comprobante; falta probar con capturas reales de clientes.
- **Panel administrador con sesión iniciada:** solo se captura la pantalla de ingreso, porque no se escriben contraseñas.

## Notas

- Las capturas muestran el nombre de la cuenta de AWS y el identificador de la cuenta; revisa si quieres difuminarlos antes de publicar el informe.
- Ninguna captura muestra contraseñas, claves ni el archivo `.env`.

## 08-sesion-diciembre · Despliegues, n8n, app en el celular y pausa de Supabase (1 al 3 de diciembre de 2026)

Capturas tomadas durante el trabajo de esos días, en orden. Se dejaron fuera a propósito las que mostraban nombres y celulares de clientes reales (consultas de Supabase), las pantallas de inicio de sesión y los errores de conexión sin información. En la captura 15 se tapó el correo de la cuenta, y las capturas 11 y 13 se recortaron para no mostrar nada ajeno al proyecto.

**AWS y servidor (1 y 2 de diciembre)**

- `08-sesion-diciembre/01-aws-lista-de-instancias-reteque-os-en-ejecucion.jpg`: Lista de instancias: `reteque-os` en ejecución.
- `08-sesion-diciembre/02-aws-grupos-de-seguridad.jpg`: Grupos de seguridad de la cuenta.
- `08-sesion-diciembre/03-aws-menu-estado-de-la-instancia-para-reiniciar.jpg`: Menú «Estado de la instancia» con la opción de reiniciar, usado para reiniciar `reteque-os`.
- `08-sesion-diciembre/04-servidor-despliegue-arreglo-clientes-con-numero-oculto.jpg`: Despliegue en el servidor del arreglo para clientes que ocultan su número en WhatsApp: `git pull` y `docker compose up -d --build api`; los contenedores se recrean.
- `08-sesion-diciembre/05-n8n-reimporta-el-flujo-de-pedidos-desde-el-servidor.jpg`: n8n: «Deactivating workflow… Successfully imported 1 workflow». Al importar, n8n desactiva el flujo y hay que publicarlo de nuevo.
- `08-sesion-diciembre/06-n8n-importa-el-flujo-de-despacho.jpg`: n8n: se importa también el flujo de despacho al motorizado.
- `08-sesion-diciembre/07-n8n-publica-el-flujo-de-pedidos-y-reinicia-n8n.jpg`: n8n: «Publishing workflow with ID: rtqPedidosWhatsapp» y reinicio del contenedor.
- `08-sesion-diciembre/08-servidor-webhook-responde-200-y-sesion-de-waha-working.jpg`: Comprobación: el webhook responde 200 y la sesión de WAHA sigue en WORKING (el número ya está vinculado).
- `08-sesion-diciembre/09-servidor-mensaje-de-disculpa-enviado-por-whatsapp-200.jpg`: Un mensaje manual a un cliente sale por la API de WhatsApp: respuesta 200 con `ok: true`.
- `08-sesion-diciembre/10-servidor-despliegue-401-reintentos-y-aviso-al-operador.jpg`: Despliegue de los cambios de n8n (401 sin token, reintentos solo ante errores 5xx y aviso al operador) y reimportación de los flujos.

**App en el celular y panel (2 de diciembre)**

- `08-sesion-diciembre/11-celular-instalacion-fallida-el-paquete-no-es-valido-apk-anterior.jpg`: Celular: el primer APK (57,83 kB, armado a mano) no se instala: «No se instaló la app porque parece que el paquete no es válido».
- `08-sesion-diciembre/12-celular-app-con-gradle-funcionando-menu-de-bebidas.jpg`: Celular: el APK compilado con Gradle sí funciona y muestra el menú de bebidas. En esta captura todas las bebidas muestran todavía la foto de la Coca-Cola; se corrigió después.
- `08-sesion-diciembre/13-panel-cupones-fechas-2025-que-nacian-vencidas.jpg`: Panel de administración, Cupones y ofertas: el formulario traía las fechas del 02/12/2025 al 04/12/2025, así que el cupón nacía vencido en 2026. Se corrigió: las fechas por defecto salen de hoy.

**Supabase: pausa, reanudación y migración del push (2 y 3 de diciembre)**

- `08-sesion-diciembre/14-supabase-proyecto-reteque-os-pausado.jpg`: Supabase avisa «Project RETEQUE-OS is paused»: la base de producción estaba pausada y la tienda respondía error 500.
- `08-sesion-diciembre/15-supabase-no-deja-reanudar-limite-de-2-proyectos-gratis.jpg`: «Unable to resume project»: el plan gratuito permite como máximo 2 proyectos activos por cuenta.
- `08-sesion-diciembre/16-supabase-organizaciones-de-la-cuenta.jpg`: Organizaciones de la cuenta.
- `08-sesion-diciembre/17-supabase-proyectos-de-la-organizacion-y-su-estado.jpg`: Organización Miltom123: 2 proyectos activos y 4 pausados, con el menú de QueryOptima abierto.
- `08-sesion-diciembre/18-supabase-confirmar-la-pausa-de-queryoptima.jpg`: Se pausa QueryOptima para liberar un cupo (decisión del equipo).
- `08-sesion-diciembre/19-supabase-queryoptima-pausandose.jpg`: QueryOptima en proceso de pausa.
- `08-sesion-diciembre/20-supabase-confirmar-reanudar-reteque-os.jpg`: Confirmación de «Resume this project» para RETEQUE-OS, ya sin el aviso de límite.
- `08-sesion-diciembre/21-supabase-reteque-os-comprobando.jpg`: RETEQUE-OS: estado «Checking…».
- `08-sesion-diciembre/22-supabase-reteque-os-arrancando.jpg`: RETEQUE-OS: estado «Coming up…».
- `08-sesion-diciembre/23-supabase-reteque-os-healthy.jpg`: RETEQUE-OS: estado «Healthy», la base vuelve a estar disponible.
- `08-sesion-diciembre/24-supabase-migracion-del-push-cargada-en-el-editor-sql.jpg`: Editor SQL con la migración del push: tablas `push_devices` y `push_campaigns` y función `rtq_push`.
- `08-sesion-diciembre/25-supabase-migracion-del-push-success.jpg`: La migración se ejecuta: «Success. No rows returned».
- `08-sesion-diciembre/26-supabase-confirmar-la-pausa-de-reteque-os.jpg`: Confirmación de la pausa de RETEQUE-OS, para volver a liberar el cupo gratuito.
- `08-sesion-diciembre/27-supabase-reteque-os-pausandose.jpg`: RETEQUE-OS en proceso de pausa.
