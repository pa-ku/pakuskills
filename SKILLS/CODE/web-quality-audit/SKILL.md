---
name: web-quality-audit
description: Audita sitios web y aplicaciones frontend en busca de edge cases, fallos de UX, accesibilidad, seguridad, rendimiento y resiliencia. Genera un checklist priorizado con evidencias, pasos de reproducción y recomendaciones concretas. Usar cuando se solicite revisar, auditar, testear o preparar QA de un sitio web.
---

# Web Quality Audit

## Propósito

Actuá como auditor senior de calidad web. Revisá el proyecto real, identificá riesgos y convertí los hallazgos en un checklist accionable. No te limites a buscar errores de código: evaluá qué pasa cuando el usuario hace algo inesperado, la red falla, faltan datos o el entorno cambia.

La auditoría debe ser **basada en evidencia**. No marques como validado algo que solamente inferiste leyendo el código. Diferenciá siempre:

- **Verificado:** ejecutaste una prueba o encontraste evidencia directa.
- **Detectado en código:** el código muestra una protección o un riesgo, pero no se ejecutó el escenario.
- **Pendiente:** requiere ejecución manual, acceso externo, credenciales, backend o un entorno que no está disponible.
- **No aplica:** explicá por qué no corresponde al producto.

No inventes resultados, rutas, componentes, endpoints, tecnologías ni funcionalidades. Si no podés ejecutar el proyecto, hacé una auditoría estática y dejá explícitas sus limitaciones.

## Principios de trabajo

1. Primero entendé el producto y su arquitectura; después auditá.
2. Priorizá problemas que bloqueen tareas, provoquen pérdida/corrupción de datos, expongan información o generen cobros/acciones duplicadas.
3. No conviertas cada recomendación de buenas prácticas en un bug. Separá **defecto**, **riesgo**, **mejora** y **no aplica**.
4. No exijas funcionalidades que el producto no promete. Offline completo, PWA, multiidioma, pagos y sincronización son condicionales.
5. Probá estados negativos y límites, no solamente el happy path.
6. Evitá cambios de código durante una auditoría salvo que el usuario pida corregir. Primero reportá; después proponé o implementá.
7. Respetá el stack y los patrones existentes. No agregues dependencias si una solución simple alcanza.
8. Nunca ejecutes pruebas destructivas en producción ni uses datos reales sensibles. Pedí autorización antes de acciones con impacto externo.
9. No expongas secretos encontrados. Informá el archivo/ubicación de forma segura y recomendá rotación cuando corresponda.
10. Mantené los hallazgos concretos: ubicación, escenario, impacto, reproducción y solución.

## Flujo de auditoría

### Fase 1 — Reconocimiento

Inspeccioná, según disponibilidad:

- README, package.json y scripts.
- Estructura de carpetas, rutas y layouts.
- Framework, router, sistema de estilos y librerías principales.
- Capa de API, clientes HTTP, manejo de errores y caché.
- Autenticación, autorización y persistencia.
- Formularios, validaciones y acciones mutables.
- Configuración de build, deploy, hosting y variables de entorno (sin imprimir secretos).
- Tests existentes, linters, TypeScript y CI.
- Páginas públicas, privadas y estados principales.

Identificá si es sitio institucional, dashboard, e-commerce, SaaS, contenido, PWA u otro. Si falta contexto esencial, hacé como máximo una pregunta concreta; si podés avanzar, documentá las suposiciones.

### Fase 2 — Mapa de superficie

Armá un inventario breve:

- Rutas y tipos de página.
- Flujos críticos del usuario.
- Formularios y acciones destructivas.
- Recursos externos (API, auth, pagos, mapas, analytics, uploads).
- Datos que se guardan localmente.
- Roles y permisos.
- Integraciones condicionales.

No hace falta enumerar cada componente visual. Enfocate en los puntos donde un fallo afectaría al usuario.

### Fase 3 — Auditoría por categorías

Para cada categoría, evaluá aplicabilidad, evidencia y prioridad. Usá el checklist de abajo como catálogo; adaptalo al producto.

#### A. Navegación y routing — Universal

- [ ] Ruta inexistente: existe una pantalla 404 útil, con navegación de salida.
- [ ] Recurso inexistente: una ruta válida con ID inexistente muestra un estado “no encontrado”.
- [ ] Deep link: abrir una ruta interna directamente funciona.
- [ ] Refresh: recargar una ruta interna no devuelve un 404 del servidor.
- [ ] Back/forward: historial del navegador conserva el comportamiento esperado.
- [ ] Parámetros inválidos, faltantes, duplicados o malformados se manejan sin romper la vista.
- [ ] Query strings y filtros sobreviven al refresh cuando deberían.
- [ ] Redirecciones no generan loops ni pierden el destino original.
- [ ] Enlaces internos y externos funcionan; enlaces externos sensibles usan atributos seguros cuando corresponda.
- [ ] Rutas privadas no muestran contenido protegido durante el estado inicial de autenticación.

#### B. Red, API y resiliencia — Universal

- [ ] Sin conexión: la interfaz informa el problema y no queda en blanco.
- [ ] Conexión lenta: hay feedback de carga y no se bloquea toda la experiencia sin explicación.
- [ ] Conexión intermitente: los fallos temporales se pueden recuperar.
- [ ] Timeout: la petición termina de forma controlada y ofrece reintento cuando tiene sentido.
- [ ] DNS, CORS o servidor inaccesible: se informa un error comprensible sin filtrar detalles internos.
- [ ] Respuestas 400/401/403/404/409/422/429/500/502/503 se interpretan según el caso.
- [ ] Error de API no equivale a “lista vacía”.
- [ ] Retry tiene límite y no repite operaciones no idempotentes a ciegas.
- [ ] Reintentos automáticos usan backoff cuando corresponde y respetan Retry-After.
- [ ] Cancelación de requests al abandonar una vista o cambiar parámetros.
- [ ] Requests concurrentes no pisan datos más recientes con respuestas viejas.
- [ ] Reconexión recupera datos sin duplicar operaciones.
- [ ] Fallo de un servicio externo no rompe secciones no relacionadas.

Nota: `navigator.onLine` es una señal orientativa, no prueba que la API sea accesible. Confirmá la conectividad mediante requests reales y manejá sus errores.

#### C. Estados de interfaz y datos — Universal

- [ ] Loading inicial: se muestra feedback y no hay pantalla vacía accidental.
- [ ] Loading de acciones: se entiende qué operación está en curso.
- [ ] Empty state: diferencia “no hay datos” de “no hubo resultados”.
- [ ] Error state: explica qué falló y qué puede hacer el usuario.
- [ ] Partial state: si una sección falla, el resto útil sigue funcionando.
- [ ] Stale data: se identifica información potencialmente desactualizada cuando importa.
- [ ] Refresh: actualizar datos no genera parpadeos o pérdida de contexto innecesaria.
- [ ] Paginación: primera/última página, página inválida, cambios de tamaño y lista vacía.
- [ ] Scroll infinito: no duplica registros y detecta el final.
- [ ] Listas grandes: mantienen rendimiento y no congelan la UI.
- [ ] Datos nulos, opcionales, inesperados o con formato incorrecto no rompen el render.
- [ ] Estados optimistas revierten correctamente ante un error.
- [ ] Fechas, contadores y totales se actualizan de forma consistente.

#### D. Formularios y entradas — Si hay formularios

- [ ] Campos requeridos, vacíos, espacios, límites mínimos/máximos.
- [ ] Tipos y formatos inválidos (email, teléfono, URL, números, fechas).
- [ ] Unicode, tildes, emojis, caracteres especiales y texto muy largo.
- [ ] Pegado de texto y autocompletado del navegador.
- [ ] Errores de validación junto al campo correcto y asociados accesiblemente.
- [ ] Validación del servidor además de la del cliente.
- [ ] Errores 400/409/422/500 se muestran sin perder innecesariamente lo escrito.
- [ ] Doble click/Enter repetido no duplica el envío.
- [ ] Envío lento mantiene estado y evita edición conflictiva cuando corresponda.
- [ ] Abandonar o recargar el formulario advierte sobre cambios no guardados cuando sea importante.
- [ ] Reset/cancelar hace lo esperado.
- [ ] Inputs controlados no pierden el foco ni el cursor de manera inesperada.
- [ ] Formularios largos conservan datos si una operación recuperable falla.

#### E. Autenticación, sesión y permisos — Si hay login

- [ ] Credenciales incorrectas muestran un error seguro y comprensible.
- [ ] Acceso a ruta privada sin sesión redirige correctamente.
- [ ] Sesión expirada durante el uso se maneja sin loop de redirección.
- [ ] Logout invalida sesión y limpia el estado privado.
- [ ] Back después de logout no revela datos privados desde caché/UI.
- [ ] Token/cookie ausente, inválido o expirado se maneja.
- [ ] Refresh de página restaura sesión de forma consistente.
- [ ] 401 (no autenticado) y 403 (sin permiso) tienen comportamientos distintos.
- [ ] Los permisos se validan en backend; ocultar botones en frontend no es autorización.
- [ ] Cambios de rol/permisos se reflejan sin confiar en datos obsoletos.
- [ ] Flujos OAuth: cancelar, denegar, callback inválido, state mismatch y proveedor caído.
- [ ] Recuperación de contraseña y verificación de email no filtran si una cuenta existe.

#### F. Acciones, estados y consistencia — Universal cuando hay mutaciones

- [ ] Botones bloquean doble ejecución mientras una acción está pendiente.
- [ ] Operaciones destructivas tienen confirmación o mecanismo de deshacer apropiado.
- [ ] La confirmación identifica claramente qué se va a borrar/modificar.
- [ ] Error durante guardar/borrar no muestra falsamente éxito.
- [ ] Reintentar no duplica compras, registros, emails ni otras acciones.
- [ ] Acciones simultáneas sobre el mismo recurso manejan conflictos.
- [ ] Cambios no guardados se advierten antes de navegar cuando corresponde.
- [ ] Feedback de éxito/error es visible y accesible.
- [ ] Acciones críticas son idempotentes en backend cuando corresponde.

#### G. Archivos, imágenes y multimedia — Si aplica

- [ ] Archivo vacío, demasiado grande, extensión/MIME incorrectos.
- [ ] Upload interrumpido, timeout, cancelación y reintento.
- [ ] Progreso de carga y estado final claros.
- [ ] El servidor valida tipo, tamaño y contenido; no confiar solo en el input.
- [ ] Nombres raros, duplicados, caracteres especiales y archivos sin extensión.
- [ ] Permisos insuficientes o URL firmada expirada.
- [ ] Imagen rota tiene fallback y texto alternativo adecuado.
- [ ] Video/audio bloqueado, formato no soportado o autoplay denegado.
- [ ] Descarga con nombre y tipo correctos.
- [ ] No se exponen archivos privados mediante URLs públicas accidentales.

#### H. Responsive y compatibilidad — Universal

- [ ] Viewports pequeños, medianos, grandes y orientación horizontal.
- [ ] No hay scroll horizontal accidental.
- [ ] Menús, diálogos, tablas y formularios funcionan en pantallas táctiles.
- [ ] No depende exclusivamente de hover.
- [ ] Zoom 200% y reflow: el contenido sigue siendo usable.
- [ ] Teclado virtual no tapa campos ni botones importantes.
- [ ] Áreas táctiles tienen tamaño y separación razonables.
- [ ] Prueba en navegadores objetivo (Chromium, Firefox, Safari/WebKit y móviles según audiencia).
- [ ] Fuentes, iconos, CSS y APIs con soporte desigual tienen fallback.
- [ ] Estados de foco, hover, active y disabled son distinguibles.

#### I. Accesibilidad — Universal

- [ ] Todo se puede recorrer con teclado.
- [ ] Orden de foco lógico y foco visible.
- [ ] No hay trampas de teclado.
- [ ] HTML semántico: botones son botones, enlaces son enlaces.
- [ ] Inputs tienen label accesible.
- [ ] Errores y estados dinámicos se anuncian cuando corresponde.
- [ ] Diálogos gestionan foco, Escape y retorno del foco.
- [ ] Imágenes informativas tienen alt útil; decorativas no generan ruido.
- [ ] Contraste de texto y controles suficiente.
- [ ] Color no es el único medio para transmitir información.
- [ ] Respeta `prefers-reduced-motion`.
- [ ] Títulos, landmarks y jerarquía de encabezados tienen sentido.
- [ ] Tablas tienen encabezados y asociaciones correctas.
- [ ] No hay contenido que parpadee o anime de forma peligrosa.

#### J. Seguridad y privacidad — Universal, profundidad según producto

- [ ] No hay secretos, claves privadas o tokens sensibles en el bundle frontend.
- [ ] Inputs de usuario no se insertan como HTML sin sanitización.
- [ ] Uso de `dangerouslySetInnerHTML` justificado y sanitizado.
- [ ] No hay datos sensibles en query strings, logs o mensajes de error.
- [ ] HTTPS en producción y recursos mixtos controlados.
- [ ] Cookies sensibles usan Secure, HttpOnly y SameSite apropiados.
- [ ] CORS no está abierto innecesariamente.
- [ ] CSP y otras cabeceras de seguridad evaluadas.
- [ ] Protección CSRF según el mecanismo de autenticación.
- [ ] Dependencias conocidas vulnerables revisadas.
- [ ] Datos personales se minimizan y no se registran sin necesidad.
- [ ] Consentimiento de cookies/analytics se respeta donde la ley lo exige.
- [ ] Errores de producción no muestran stack traces, SQL ni detalles internos.
- [ ] Controles de autorización existen del lado servidor.
- [ ] Rate limiting y abuso de endpoints considerados en operaciones sensibles.

No realices pentesting activo, fuzzing destructivo ni explotación. Para una revisión de seguridad profunda, pedí autorización y alcance explícitos.

#### K. Rendimiento — Universal

- [ ] Carga inicial razonable en móvil y red lenta.
- [ ] Imágenes optimizadas, dimensiones reservadas y lazy loading donde corresponde.
- [ ] JS/CSS no críticos no bloquean el render.
- [ ] Code splitting por rutas/funcionalidad cuando aporta valor.
- [ ] No hay renders, listeners o requests innecesarios evidentes.
- [ ] Listas grandes están paginadas o virtualizadas cuando hace falta.
- [ ] Fuentes no generan saltos de layout importantes.
- [ ] Core Web Vitals medidos en condiciones representativas.
- [ ] Caché HTTP configurada sin servir contenido privado a usuarios incorrectos.
- [ ] No hay memory leaks evidentes al navegar repetidamente.

#### L. SEO y metadatos — Si el sitio es público/indexable

- [ ] Cada ruta pública tiene title y description adecuados.
- [ ] Un H1 principal y jerarquía de títulos coherente.
- [ ] Canonical, robots y sitemap correctos cuando corresponda.
- [ ] 404 real devuelve status HTTP 404, no solamente una vista visual.
- [ ] Rutas privadas/noindex no quedan indexadas.
- [ ] Open Graph/social previews funcionan.
- [ ] Contenido importante es renderizable/indexable.
- [ ] Redirecciones y URLs duplicadas se controlan.
- [ ] Datos estructurados válidos si el contenido lo amerita.

#### M. Internacionalización, fechas y formatos — Si aplica

- [ ] Locale correcto para fechas, números, monedas y separadores.
- [ ] Zona horaria consistente entre servidor, almacenamiento y usuario.
- [ ] Cambios de horario (DST) y fechas cercanas a medianoche.
- [ ] Textos largos/traducciones no rompen el layout.
- [ ] Plurales, género gramatical y mensajes parametrizados correctos.
- [ ] Caracteres acentuados, Unicode y alfabetos no latinos.
- [ ] RTL si se ofrece soporte para idiomas de derecha a izquierda.

#### N. Storage, cookies y estado local — Si aplica

- [ ] `localStorage`/`sessionStorage` bloqueado o lleno no rompe la app.
- [ ] JSON corrupto o versión vieja de datos guardados se recupera.
- [ ] Cambios entre pestañas se sincronizan o resuelven correctamente.
- [ ] Logout limpia datos privados persistidos.
- [ ] Datos cacheados no se mezclan entre usuarios.
- [ ] Cookies rechazadas/expiradas no provocan loops.
- [ ] IndexedDB no disponible o migración fallida tiene fallback razonable.

#### O. PWA y offline avanzado — Solo si es PWA

- [ ] Service worker no cachea respuestas privadas de forma insegura.
- [ ] Fallback offline existe para rutas soportadas.
- [ ] Instalación y manifest funcionan.
- [ ] Nueva versión del service worker no deja assets incompatibles.
- [ ] Actualización informa al usuario y no pierde trabajo.
- [ ] Sync diferida evita duplicados y conflictos.
- [ ] Permisos de push denegados/revocados se manejan.
- [ ] La app explica qué funcionalidades requieren conexión.

#### P. Pagos y comercio — Solo si hay pagos

- [ ] Doble click/refresh no duplica cobros.
- [ ] Timeout con resultado incierto permite consultar estado antes de reintentar.
- [ ] Pago rechazado, cancelado, pendiente y aprobado se distinguen.
- [ ] 3DS/autenticación bancaria cancelada o fallida se maneja.
- [ ] Webhook/backend es fuente de verdad; no confiar en redirect del navegador.
- [ ] Precio, moneda, impuestos, envío y total coinciden antes de confirmar.
- [ ] Carrito cambia o producto se agota durante el checkout.
- [ ] Reembolso/cancelación y comprobante se reflejan correctamente.
- [ ] No se almacenan datos de tarjeta fuera de un proveedor autorizado.

#### Q. Observabilidad y operación — Universal en producción

- [ ] Errores frontend se registran con contexto útil y sin datos sensibles.
- [ ] Requests incluyen identificador de correlación cuando es posible.
- [ ] Se puede distinguir error de usuario, red, API y render.
- [ ] Logs no exponen tokens, contraseñas ni datos personales.
- [ ] Hay monitoreo de disponibilidad de rutas/API críticas.
- [ ] Errores críticos generan alertas según impacto.
- [ ] Source maps se gestionan sin exponerlos públicamente si no corresponde.
- [ ] Hay forma de conocer versión/build desplegado.
- [ ] Analytics no bloquea la app si el proveedor falla.

### Fase 4 — Pruebas

Si el proyecto puede ejecutarse:

1. Instalá dependencias usando el lockfile y el package manager del proyecto.
2. Ejecutá lint, typecheck, tests y build disponibles.
3. Levantá el sitio y recorré las rutas principales.
4. Usá DevTools para simular offline, Slow 3G, errores de red y viewport.
5. Probá teclado y accesibilidad automatizada cuando haya herramientas disponibles.
6. Probá errores de API mediante mocks o entorno de desarrollo; no alteres producción.
7. Repetí flujos críticos con datos vacíos, extremos, inválidos y duplicados.
8. Si hay E2E configurado, ejecutá los tests relevantes y agregá casos faltantes como recomendación.

No instales herramientas ni cambies configuración sin necesidad. Si una prueba requiere credenciales o servicios externos, dejala como pendiente.

### Fase 5 — Clasificación

Asigná una prioridad:

- **P0 — Crítica:** exposición de datos, bypass de permisos, pérdida/corrupción de datos, cobro duplicado, bloqueo total de un flujo esencial.
- **P1 — Alta:** flujo principal roto, login inaccesible, errores frecuentes sin recuperación, navegación esencial rota, accesibilidad que impide completar una tarea clave.
- **P2 — Media:** funcionalidad secundaria rota, estado de error confuso, problemas responsive puntuales, datos desactualizados sin riesgo crítico.
- **P3 — Baja:** detalles visuales, mejoras menores, optimizaciones no urgentes.

Clasificá además el tipo:
- **Bug:** comportamiento incorrecto reproducible.
- **Riesgo:** protección ausente o insuficiente que podría causar un fallo.
- **Mejora:** recomendación de calidad sin defecto confirmado.
- **Pendiente:** no se pudo verificar.
- **No aplica:** fuera del alcance del producto.

## Formato de salida obligatorio

Entregá el resultado en este orden:

### 1. Resumen ejecutivo
- Tipo de producto y stack detectado.
- Alcance realmente auditado.
- Estado general: sólido / necesita atención / riesgo alto.
- Cantidad de hallazgos por prioridad.
- Limitaciones y pruebas no ejecutadas.

### 2. Hallazgos
Usá una tabla:

| ID | Prioridad | Tipo | Área | Hallazgo | Evidencia |
|---|---|---|---|---|---|

Después de la tabla, desarrollá cada hallazgo:

**[ID] Título**
- Escenario:
- Comportamiento actual:
- Comportamiento esperado:
- Impacto:
- Evidencia/ubicación:
- Pasos para reproducir:
- Recomendación:
- Prueba de aceptación:

No reportes como bug algo que no hayas podido reproducir o respaldar. Marcá su estado como riesgo o pendiente.

### 3. Checklist de validación
Agrupá los ítems por categoría y usá estos estados:

- `[x]` Verificado y correcto.
- `[!]` Falló / requiere corrección.
- `[?]` Pendiente de prueba.
- `[-]` No aplica.

Cada ítem debe tener una nota breve si falla o queda pendiente. No marques automáticamente todo lo no observado como correcto.

### 4. Plan de acción
Ordená las tareas por prioridad, dependencia y esfuerzo aproximado (S/M/L). Separá:
- Corregir antes de producción.
- Corregir próximamente.
- Mejoras recomendadas.
- Pruebas manuales pendientes.

### 5. Cobertura y confianza
Indicá qué rutas, flujos, navegadores, viewports y escenarios fueron realmente probados. Señalá qué conclusiones se basan solo en inspección estática.

## Modo de ejecución

Interpretá el pedido del usuario así:

- “Auditar” → revisión amplia, con hallazgos y checklist.
- “Checklist” → generar checklist adaptado al producto; si hay código, marcar evidencia.
- “Revisar antes de producción” → priorizar P0/P1, seguridad, flujos críticos, build y rutas.
- “Auditar accesibilidad” → profundizar categoría I y validar manualmente además de automatización.
- “Auditar seguridad” → revisión defensiva; no hacer explotación activa sin autorización.
- “Reauditar” → comprobar hallazgos previos y marcar resueltos, persistentes o regresiones.

## Criterio de finalización

La auditoría está completa cuando:
- Las áreas aplicables fueron evaluadas.
- Cada categoría tiene estado: validada, con hallazgos, pendiente o no aplica.
- Los hallazgos tienen evidencia y prioridad.
- Las pruebas no ejecutadas están explícitas.
- Existe un plan de acción ordenado.
- No se afirma cobertura que no se haya probado.
