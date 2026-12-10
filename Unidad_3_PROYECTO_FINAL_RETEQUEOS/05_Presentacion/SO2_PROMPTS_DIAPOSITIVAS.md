# Prompts por diapositiva — RETEQUE-OS en Sistemas Operativos II (datos al 10 de diciembre de 2026)

Formato tomado de la exposición «DIAPOS_PYFINAL-TARQUI-FLORES-DONGO.pdf» (Gestión de Proyectos de TI, 17 diapositivas). Contenido actualizado con lo verificado en el servidor, las pruebas y el repositorio. Son 20 diapositivas, de 20 a 25 minutos.

## Parte A. Prompt de estilo (pegar primero, una sola vez)

```text
Vas a crear una presentación de 20 diapositivas en español, formato 16:9 (836 x 470), para el curso Sistemas Operativos II
de la Universidad Privada de Tacna. Imita EXACTAMENTE el estilo de una exposición anterior del mismo equipo:

FONDO Y MARCO
- Fondo blanco con degradado muy suave celeste en las esquinas.
- Franja decorativa azul en la esquina superior izquierda y en la esquina inferior derecha (ondas azules diagonales).
- Pie de página: barra azul marino de lado a lado con el texto centrado en blanco
  «Sistemas Operativos II  •  Ingeniería de Sistemas  •  2026» entre dos líneas finas, y a la derecha el número
  «NN / 20» dentro de un recuadro azul con borde redondeado.
- Esquina superior derecha: escudo de la UPT (en todas las diapositivas menos la portada, donde va grande al centro).

COLORES
- Azul marino #0B2A6B (títulos, pie, textos fuertes), azul UPT #1565C0 (encabezados de tarjeta, íconos), celeste #E9F3FD (fondo de tarjetas).
- Rojo Retequeños #EE202A como acento (número de la diapositiva, indicadores clave, etiquetas «CRÍTICO»).
- Verde #2E9E4F solo para «correcto / aprobado / cumplido». Naranja #F59E0B para «alto / pendiente». Gris #5F6B7A para texto de apoyo.

TIPOGRAFÍA
- Sans-serif geométrica y negrita (como Poppins o Montserrat). Título de diapositiva: número en recuadro azul redondeado
  («02») seguido del título en azul marino, grande, arriba a la izquierda. Texto de cuerpo 12-14 pt.

COMPONENTES (repetirlos en todas)
- Tarjetas blancas con borde celeste y esquinas muy redondeadas; encabezado de tarjeta con un ícono lineal azul en un círculo
  y el título en azul.
- Franja inferior «Resultado» en azul: ícono de diana a la izquierda y una sola frase que resume la diapositiva.
- Cifras grandes en recuadros (como VAN, TIR y B/C del deck anterior) con una marca verde de verificación debajo.
- Íconos de línea y 3D suave. Ilustraciones del negocio: logo de Retequeños (R roja con tequeño) y fotos de tequeños.

REGLAS DE CONTENIDO
- No inventes datos. Copia literalmente las cifras, nombres de archivos, variables y comandos de cada prompt, y escríbelos en fuente monoespaciada.
- Máximo 6 elementos por diapositiva y frases de menos de 20 palabras. Sin párrafos largos.
- Lo que digo «pendiente» se muestra con borde discontinuo y etiqueta naranja «Pendiente»; nunca como hecho.
- Las capturas de pantalla se insertan dentro de un marco de ventana con sombra suave. Si no tienes una imagen, deja un recuadro
  con la etiqueta [IMAGEN: nombre] para que yo la inserte.
- Texto de la portada: título grande «SISTEMAS OPERATIVOS II», subtítulo «Exposición final del proyecto».
```

## Parte B. Prompts de cada diapositiva

Cada prompt se pega después del de estilo. Las imágenes sugeridas están en `documentacion/informe-capturas/`.

### 01. Portada
```text
Diapositiva 1 (portada, sin pie numerado). Escudo UPT grande al centro arriba, rótulo «UNIVERSIDAD PRIVADA DE TACNA».
Franja azul con el título «SISTEMAS OPERATIVOS II» y debajo, en un recuadro celeste: «Exposición final del proyecto».
Línea «Proyecto:» + «Despliegue y operación de un sistema multicanal de pedidos sobre Linux y contenedores en la nube: caso RETEQUE-OS (SIMAP-R)».
Bloque «Docente»: Dr. Renzo Alberto Taco Coayla. Bloque «Integrantes»: Milton H. Flores Chino, Manuel Andree Dongo Palza, Yerry Maycol Tarqui Collatupa.
Pie con «Ingeniería de Sistemas • 2026». A la derecha, fondo con tequeños y logo de Retequeños.
```

### 02. Presentación del negocio y del equipo
```text
Diapositiva 2, título «Presentación del negocio». Tres tarjetas:
1) «¿Quiénes somos?»: FDT Solutions S.A.C., empresa conformada por estudiantes de Ingeniería de Sistemas que desarrolla soluciones tecnológicas para la gestión de pedidos.
2) «El cliente»: Retequeños, negocio de tequeños, pizzas y pastelitos de Tacna que atendía sus pedidos por WhatsApp de forma manual.
3) «Misión / Visión» resumidas en una frase cada una.
Datos en etiquetas: Sector Tecnología y Software · Ubicación Tacna, Perú · Especialidad Desarrollo de software y automatización.
Franja «Resultado»: «Un negocio local que necesita ordenar sus pedidos con tecnología».
```

### 03. Problema y propuesta
```text
Diapositiva 3, título «Problema y propuesta». Dos columnas.
Izquierda, tarjeta «Problema» con 4 viñetas con ícono: pedidos manuales por WhatsApp; demoras y errores en la toma de pedidos; poca trazabilidad del estado del pedido; riesgo de pagos sin verificar.
Derecha, tarjeta «Propuesta RETEQUE-OS (SIMAP-R)» con 4 mini-tarjetas: Tienda web, App Android, Panel de administración con tablero de cocina (KDS), Automatización con n8n y agente de IA por WhatsApp.
Logo de Retequeños a la izquierda. Franja «Resultado»: «Atención centralizada, pedidos con código y estado visible».
```

### 04. Qué se despliega y por qué importa en Sistemas Operativos
```text
Diapositiva 4, título «Enfoque en Sistemas Operativos». Cinco tarjetas en fila con ícono: Procesos y servicios (contenedores) · Memoria y swap · Redes y puertos · Seguridad y secretos · Almacenamiento y persistencia.
Debajo, una frase de apoyo: «El proyecto se centra en cómo se despliega, protege y opera el sistema sobre Linux en la nube».
Dato destacado en recuadro rojo: «1 servidor · 2 GiB de RAM · 4 servicios».
Franja «Resultado»: «Cada concepto del curso aparece en una decisión real del despliegue».
```

### 05. Infraestructura en AWS
```text
Diapositiva 5, título «Infraestructura en AWS». Izquierda: diagrama (imagen 07-diagramas/01-infraestructura.png). Derecha, tarjeta «Servidor» con filas:
Instancia: Amazon EC2 t3.small (2 vCPU, 2 GiB) · Región: us-east-2 (Ohio) · SO: Ubuntu Server 24.04 LTS · Disco: gp3 de 20 GiB ·
IP elástica asociada · Grupo de seguridad: solo puertos 22, 80 y 443.
Insignia verde: «3 de 3 comprobaciones de AWS aprobadas». Franja «Resultado»: «Un único servidor Linux, con red cerrada excepto lo necesario».
```

### 06. Contenedores con Docker Compose
```text
Diapositiva 6, título «Cuatro servicios en contenedores». Cuatro tarjetas con ícono de contenedor y su logo:
api (Node.js 22): tienda, panel y API · n8n 2.49.8: flujos de automatización · waha (motor NOWEB): sesión de WhatsApp · caddy 2: único punto de entrada con HTTPS automático.
Debajo, línea con herramienta: «Docker 29.1.3 · Docker Compose 2.40.3». Insignia verde: «Los 4 contenedores en ejecución».
Franja «Resultado»: «La infraestructura está descrita en archivos del repositorio: se reconstruye con un comando».
```

### 07. Memoria, swap y límites
```text
Diapositiva 7, título «Memoria: 4 servicios en 2 GiB». Gráfico de barras horizontales con los límites por contenedor:
api 512 MB · n8n 900 MB · waha 700 MB, y una barra aparte «Swap: 2 GB» en celeste.
Tarjeta de apoyo: «WAHA usa el motor NOWEB, sin navegador: una variante con navegador no cabría en 2 GiB».
Insignia verde: «Sin reinicios por falta de memoria en el periodo observado».
Franja «Resultado»: «Límites por contenedor + swap = estabilidad en un equipo pequeño».
```

### 08. Red, HTTPS y puertos
```text
Diapositiva 8, título «Red y HTTPS con Caddy». Diagrama simple: Internet → Caddy (80/443) → api, n8n, waha en red interna de Docker.
Tarjeta «Direcciones públicas» con formato monoespaciado: api., n8n. y waha. + .13-184-206-47.sslip.io (certificados válidos de Let's Encrypt vía ACME).
Tarjeta «Comprobaciones»: webhook de n8n responde 401 sin token y 200 con token; rutas protegidas responden 401 sin credenciales.
Franja «Resultado»: «Solo Caddy está expuesto; los servicios internos no tienen puertos públicos».
```

### 09. Base de datos y seguridad por filas
```text
Diapositiva 9, título «Base de datos y seguridad». Izquierda: logo de Supabase y PostgreSQL 17.12. Cifras grandes en tres recuadros:
«12» tablas · «RLS» activado en todas · «0» políticas públicas.
Derecha, tarjeta «Cómo se accede»: solo desde el servidor con una clave secreta; funciones rtq_repository y rtq_push; los roles anónimo y autenticado no pueden ejecutarlas.
Insignia verde: «Los 19 pedidos existentes se conservaron tras las migraciones».
Franja «Resultado»: «El acceso público directo a los datos de clientes está bloqueado».
```

### 10. Flujo de un pedido
```text
Diapositiva 10, título «Flujo de un pedido». Diagrama de pasos numerados (imagen 07-diagramas/02-flujo-de-un-pedido.png):
1 Cliente arma el pedido en la tienda → 2 La API lo registra con código RTQ → 3 Cliente escribe por WhatsApp con el código → 4 WAHA entrega el mensaje a n8n →
5 La API confirma y n8n responde → 6 Caja confirma → 7 Cocina y despacho a motorizados.
Etiqueta lateral: «El precio y el total los calcula el servidor, no el cliente».
Franja «Resultado»: «Cada pedido tiene código, estado y trazabilidad de punta a punta».
```

### 11. Automatización con n8n
```text
Diapositiva 11, título «Flujos de n8n». Tres tarjetas con el nombre de cada flujo y su cantidad de nodos:
Pedidos (22 nodos) · Despacho (15 nodos) · Aviso de errores (3 nodos, flujo de error).
Cifras grandes: «25» ejecuciones · «0» fallidas. Lista corta de buenas prácticas: responde 401 sin token; reintenta solo errores 5xx; claves de idempotencia; aviso al operador.
Franja «Resultado»: «Los flujos se versionan como código y se importan por línea de comandos».
```

### 12. WhatsApp y agente de IA
```text
Diapositiva 12, título «WhatsApp e inteligencia artificial». Izquierda: logos de WAHA y DeepSeek (modelo deepseek-flash). Centro: captura de la respuesta del asistente con la carta
(05-ia-y-pruebas/03-ia-encendida-y-respuesta-real-con-la-carta.jpg). Derecha, tarjeta «Límites»: los montos y confirmaciones los calcula el código, no el modelo;
no inventa precios; no aplica descuentos; respaldo con plantillas si la IA falla.
Dato técnico: clientes con número oculto llegan como @lid y se responde al mismo chatId.
Franja «Resultado»: «La IA atiende dudas; el sistema decide lo importante».
```

### 13. Tienda web y panel
```text
Diapositiva 13, título «Tienda web y panel de administración». Dos capturas en marcos de ventana: la tienda en un celular (imagen web-inicio-celular.png) y el panel de caja o dashboard
(imagen capturas/dashboard 2026-10-03). Debajo, cuatro etiquetas: Carta de 53 productos · Roles administrador y caja · Tablero KDS · Cupones y reportes.
Franja «Resultado»: «Un mismo sistema sirve al cliente y al personal».
```

### 14. Aplicación Android
```text
Diapositiva 14, título «Aplicación Android». Izquierda: foto del celular real con la app (08-sesion-diciembre/12-celular-app-con-gradle-funcionando-menu-de-bebidas.jpg).
Derecha, tarjeta con datos: versión 1.1 (código 2) · compilada con Gradle 9.3.1 y plugin 9.1.0 · descarga directa en /retequenos.apk · firma v1, v2 y v3.
Tarjeta «Lección»: un paquete armado a mano fue rechazado por un celular con Android 14; el compilado con Gradle se instaló y funcionó.
Etiqueta naranja «Pendiente»: notificaciones push con Firebase (listas y probadas; falta el proyecto de Firebase).
Franja «Resultado»: «Se validó el artefacto final en un dispositivo real».
```

### 15. Pruebas automatizadas
```text
Diapositiva 15, título «Pruebas automatizadas». Cifras grandes: «20» baterías ejecutadas el 10 de diciembre de 2026 · «20/20» con código de salida 0 · «21/21» pruebas en test-system.
Lista en monoespaciado: test-integracion, test-system, test-access, test-pricing, test-web-orders, test-reports, test-push, test-despacho, test-ia-respaldo, test-whatsapp-carta.
Aclaración pequeña: la batería con PostgreSQL 17 real no se repitió en esta fecha.
Franja «Resultado»: «Verificación repetible, sin servicios externos».
```

### 16. Incidentes y lecciones
```text
Diapositiva 16, título «Incidentes y lecciones». Tabla de 5 filas (Incidente → Lección), con ícono de alerta:
API en reinicio continuo (SUPABASE_URL incorrecta) → fallar con mensaje claro ·
Clientes @lid sin respuesta → probar con formatos reales del proveedor ·
APK rechazado → validar en un dispositivo real ·
Error de HTTPS por inspección de la red → no desactivar la verificación TLS ·
Tienda caída por proyecto de Supabase pausado → conocer los límites del plan.
Cifra roja: «9 incidentes · 9 resueltos». Franja «Resultado»: «Los fallos más costosos fueron de operación, no de código».
```

### 17. Continuidad: la pausa de la base de datos
```text
Diapositiva 17, título «Continuidad del servicio». Línea de tiempo en 4 hitos:
3 dic: proyecto de Supabase pausado · 10 dic: tienda con error 500 en la carta · Se pausa otro proyecto (límite de 2 activos en plan gratuito) · Se reanuda RETEQUE-OS y la carta vuelve con 200 (datos conservados).
Tarjeta de decisión pendiente (borde discontinuo, etiqueta naranja): plan de pago o consulta periódica que mantenga activo el proyecto.
Franja «Resultado»: «Un servicio gratuito puede detener todo el sistema aunque el servidor esté encendido».
```

### 18. Resultados del trabajo
```text
Diapositiva 18, título «Resultados». Cuatro cifras grandes: «101» commits · «62» capturas de evidencia · «4» contenedores · «8» fases.
Debajo, cuatro documentos entregados con ícono de PDF: Proyecto (92 pp) · Artículo IMRD (88 pp) · Manual de despliegue (83 pp) · Manual de usuario (83 pp).
Franja «Resultado»: «Sistema operativo, documentado y verificable».
```

### 19. Factibilidad económica
```text
Diapositiva 19, título «Indicadores económicos». Mantén el diseño del deck anterior: tres recuadros grandes VAN «S/ 4,760.64» (mayor que cero), TIR «48.56 %» (superior al COK del 12 %), B/C «1.41».
Debajo: «Horizonte de evaluación: 3 años · COK: 12 %» y «Costo total estimado: S/ 7,058.70».
Nota pequeña: estimaciones del escenario base, sujetas a validación en un piloto con clientes reales.
Franja «Resultado»: «Proyecto viable en el escenario base».
```

### 20. Conclusiones, pendientes y preguntas
```text
Diapositiva 20, título «Conclusiones y trabajo pendiente». Izquierda, tarjeta verde «Logrado» con 4 viñetas: 4 servicios en 2 GiB con HTTPS · datos con RLS sin políticas públicas ·
integración WhatsApp + IA + n8n tolerante a fallos · app Android instalada y 20/20 baterías de pruebas.
Derecha, tarjeta naranja «Pendiente»: proyecto de Firebase y push real · piloto con clientes reales · copias de seguridad programadas · plan de continuidad de Supabase · rotar la clave de DeepSeek.
Centro inferior: «¡Gracias! ¿Preguntas?» con el logo de Retequeños y los nombres de los tres integrantes.
```

## Parte C. Antes de exponer

- Revisa que las capturas con datos de clientes reales no entren en las diapositivas 12 y 13; usa las de datos de prueba si hace falta.
- La diapositiva 19 repite las cifras de la exposición de Gestión de Proyectos; son estimaciones, no resultados medidos.
- Si hay menos tiempo, se pueden quitar la 04 y la 13.
