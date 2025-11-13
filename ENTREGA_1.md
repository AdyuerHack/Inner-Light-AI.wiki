
# Deliverable 1 — Definición del Proyecto y Especificación de Requisitos de Software (SRS)
**Proyecto:** *Inner Light AI — Mentor Espiritual & Emocional 24/7*  
**Repositorio:** `git@github.com:AdyuerHack/Inner-Light-AI.git`  
**Autor:** Adyuer de Jesús Ojeda Badel — Ingeniería de Sistemas (EAFIT)  
**Versión del documento:** 1.0 — 2025-11-13

> Esta SRS sigue la guía ISO/IEC/IEEE 29148:2011 (redacción *implementation-free*, verificable, trazable y no ambigua). Se ha eliminado el ítem de video por no aplicar en este entregable.

---

## 1. Introducción

### 1.1 Propósito (*Purpose*)
El propósito de *Inner Light AI* es ofrecer una herramienta web que acompañe a personas que buscan cultivar hábitos de bienestar emocional y espiritual mediante: (i) un diario personal con análisis automático de patrones; (ii) orientación breve y segura basada en IA; y (iii) un espacio de comunidad anónima. La aplicación promueve o desincentiva comportamientos definidos por el usuario y brinda recordatorios y prácticas simples de autocuidado.

### 1.2 Alcance (*Scope*)
*Inner Light AI* entrega un modo adicional de cambio de hábitos y crecimiento personal al permitir que cada usuario:
- Registre pensamientos/sentimientos en un diario.
- Reciba análisis de patrones y recomendaciones generadas por IA (DeepSeek).
- Publique reflexiones anónimas en una comunidad segura con reacciones y comentarios.
- Acceda a meditaciones/acciones sugeridas de corta duración.

El MVP se centra en **web responsive** (desktop/móvil) y en español. El análisis de IA se limita al proveedor **DeepSeek**. No se expone información personal y todo contenido de comunidad es **anónimo por defecto**.

### 1.3 Perspectiva del producto
**Relación con otros sistemas.** El sistema es una aplicación web independiente que puede integrarse en el futuro con proveedores de correo/sms para recordatorios y con *wearables* para métricas de bienestar.  
**Interfaces del sistema.**
- **a) Interfaces de sistema:** API REST interna (Django REST Framework) para vistas y futuras integraciones.
- **b) Interfaces de usuario:** UI web responsive (HTML/CSS/JS + plantillas Django).
- **c) Interfaces de hardware:** Navegador moderno; no requiere hardware especializado.
- **d) Interfaces de software:** SDK HTTP de **DeepSeek** (compat. OpenAI) para `/v1/chat/completions`.
- **e) Interfaces de comunicación:** HTTPS/HTTP; JSON sobre HTTP(S).
- **f) Memoria:** Persistencia en SQLite (MVP) con opción a PostgreSQL.
- **g) Operación:** Despliegue simple en EC2/Lightsail (modo dev) sirviendo Django; producción futura con WSGI/ASGI.
- **h) Adaptación al sitio:** Variables de entorno (`.env`) para claves, idioma y *allowed hosts*.

### 1.4 Características de los usuarios
- Estudiantes y profesionales con interés en bienestar emocional/espiritual.  
- Alfabetización digital básica; uso en móvil o laptop.  
- Preferencia por lenguaje sencillo y guía breve.  
- Sensibilidad por privacidad/anonimato.

### 1.5 Limitaciones
a) Cumplir mejores prácticas de privacidad y manejo de datos sensibles.  
b) Hardware: navegador moderno (Chromium/Firefox/Safari).  
c) Integración: solo **DeepSeek** como motor de IA en MVP.  
d) Operación paralela: no aplica *multi-tenant* avanzado en MVP.  
e) Auditoría: registros básicos de actividad (sin contenido sensible).  
f) Control: moderación mínima de contenidos (sin PII).  
g) Protocolos: HTTP(S) + JSON.  
h) Calidad: disponibilidad básica; rendimiento acorde a MVP con ≤ 2s en respuestas promedio bajo carga ligera.  
i) Criticidad: no es dispositivo médico; no sustituye asesoría profesional.  
j) Seguridad: anonimato por defecto; cifrado en tránsito (HTTPS en producción).  
k) Accesibilidad: contraste adecuado, navegación teclado, textos legibles.

---

## 2. Referencias
- ISO/IEC/IEEE 29148:2011 — *Systems and software engineering — Life cycle processes — Requirements engineering*.
- Repositorio del proyecto: `git@github.com:AdyuerHack/Inner-Light-AI.git`.
- Documentación DeepSeek API (compat. OpenAI): `/v1/chat/completions`.
- Guías de accesibilidad WCAG 2.1 AA (referencial).

---

## 3. Requisitos específicos

> Identificadores: **FR** Funcional, **UR** Usabilidad, **DR** Datos/BD, **CR** Restricción.  
> Cada requisito es verificable (Criterio de Aceptación, CA).

### 3.1 Funciones (≥20)
**FR01. Diario – crear entrada.** El sistema deberá permitir crear una entrada de diario con texto.  
- **CA:** Dada una sesión iniciada, cuando el usuario envíe contenido no vacío, la entrada queda persistida y visible en el listado.

**FR02. Diario – listar entradas personales** ordenadas por fecha descendente.  
- **CA:** Se muestran entradas del usuario autenticado, más recientes primero.

**FR03. Diario – editar entrada propia** dentro de una sesión activa.  
- **CA:** Edición guarda cambios y versión final reemplaza el contenido mostrado.

**FR04. Diario – eliminar entrada propia.**  
- **CA:** Tras confirmar, la entrada deja de aparecer en listados y consultas.

**FR05. Diario – análisis IA por DeepSeek** sobre el histórico del usuario (modo JSON).  
- **CA:** Al solicitar análisis, el sistema envía prompt y recibe JSON válido; guarda resultado estructurado.

**FR06. Diario – visualizar último análisis** (emociones, disparadores, patrones, recomendaciones).  
- **CA:** Se renderiza tarjeta con claves reconocidas y fecha del análisis.

**FR07. Comunidad – publicar reflexión anónima** con texto y opcionalmente imagen o video.  
- **CA:** Post aparece en *feed* sin exponer PII del autor.

**FR08. Comunidad – listar publicaciones** globalmente, más recientes primero.  
- **CA:** Se muestran `content`, `image`, `video`, `created_at` y contadores de reacciones.

**FR09. Comunidad – reaccionar a publicación** (❤️ 😂 🙏 😢 🌟) con *toggle*.  
- **CA:** Un segundo clic quita la reacción; los contadores se actualizan.

**FR10. Comunidad – comentar publicación** en forma anónima.  
- **CA:** Comentario aparece debajo del post con sello temporal.

**FR11. Moderación mínima**: bloquear envío de PII explícita por heurística simple (emails/teléfonos).  
- **CA:** Cadenas con formato email o teléfono gatillan aviso y bloqueo del envío.

**FR12. Meditaciones/acciones sugeridas** breves según análisis.  
- **CA:** Al menos 3 sugerencias por análisis con título y pasos.

**FR13. Recordatorios básicos** (local/browser) configurables por el usuario.  
- **CA:** El usuario define frecuencia (diaria/semanal) y mensaje; se programa notificación en el cliente.

**FR14. Preferencias de idioma** (MVP en español).  
- **CA:** Los textos de la UI se muestran en español; mensajes de error y ayuda coherentes.

**FR15. Inicio de sesión y registro** con correo/contraseña (o cuenta académica futura).  
- **CA:** Usuarios pueden crear cuenta, iniciar y cerrar sesión de forma segura.

**FR16. Perfil mínimo** sin datos personales visibles (solo alias interno).  
- **CA:** La UI nunca expone nombre real, correo o foto del usuario.

**FR17. Exportación del diario** (descarga local `.txt` o `.md`).  
- **CA:** Descarga incluye entradas propias con marca temporal.

**FR18. Búsqueda/filtrado** de entradas por palabra clave y rango de fechas.  
- **CA:** Resultados coinciden con términos y fechas provistas.

**FR19. Límite de tamaño de adjuntos**: imagen ≤ 5 MB (JPG/PNG/WebP), video ≤ 5 MB (MP4/WebM/Ogg).  
- **CA:** Cargas que exceden tamaño o tipo son rechazadas con mensaje.

**FR20. Página de ayuda y disclaimers** (no reemplaza terapia/asesoría profesional).  
- **CA:** Página accesible desde menú lateral con contenido informativo.

**FR21. Reporte/borrado de contenido propio** en comunidad.  
- **CA:** Autor puede eliminar sus publicaciones y comentarios.

**FR22. Paginación del *feed*** para rendimiento aceptable.  
- **CA:** El *feed* entrega bloques (p. ej., 10 ítems por página).

### 3.2 Requisitos de usabilidad (≥5)
**UR01. Responsive.** La interfaz deberá adaptarse a móviles (≥360px), tablet y escritorio.  
- **CA:** Pruebas en *viewport* 360×640, 768×1024 y ≥1280×720 muestran composición usable sin desbordes.

**UR02. Tiempo para tarea clave.** Crear una entrada de diario debe tomar ≤ 30 s para un usuario nuevo.  
- **CA:** Prueba con 5 usuarios: mediana ≤ 30 s desde abrir la página hasta confirmar guardado.

**UR03. Legibilidad.** Altura de línea y contraste cumplirán WCAG 2.1 AA.  
- **CA:** Chequeo de contraste y tamaño de fuente mínimo (≥14 px) pasa validadores.

**UR04. Claridad de acciones.** Botones principales con rótulos y *hover states*.  
- **CA:** Inspección visual: acciones “Guardar”, “Publicar”, “Analizar” están visibles y etiquetadas.

**UR05. Mensajería consistente.** Confirmaciones y errores con lenguaje sencillo en español.  
- **CA:** Revisión heurística de copys y mensajes en flujos principales.

### 3.3 Requisitos lógicos de base de datos (≥5)
**DR01. Entidad `JournalEntry`.** Campos: `user_id`, `content`, `created_at`, `updated_at`.  
- **CA:** Esquema en migraciones y consultas CRUD operativas.

**DR02. Entidad `JournalAnalysis`.** Campos: `user_id`, `result_json`, `created_at`.  
- **CA:** Guarda JSON válido por análisis y permite recuperar el último.

**DR03. Entidad `CommunityPost`.** Campos: `user_id`, `content`, `image`, `video`, `created_at`.  
- **CA:** *Feed* consulta y muestra multimedia si existe.

**DR04. Entidad `Reaction`** con (`post_id`, `user_id`, `reaction_type`) única por combinación.  
- **CA:** Restricción de unicidad o lógica de *toggle* verificada por pruebas.

**DR05. Entidad `CommunityComment`.** Campos: `post_id`, `user_id`, `content`, `created_at`.  
- **CA:** Comentarios asociados aparecen en orden cronológico.

**DR06. Retención.** Entradas y posts se conservan hasta borrado explícito del autor.  
- **CA:** No hay tareas de purga automática en MVP.

### 3.4 Restricciones (constraints)
**CR01. IA.** El análisis usará exclusivamente **DeepSeek** mediante endpoint `/v1/chat/completions`.  
**CR02. Privacidad.** Contenido de comunidad es anónimo; no se muestran PII.  
**CR03. Idioma.** La UI y las salidas se entregan en **español**.  
**CR04. Despliegue MVP.** Entorno *dev* en EC2/Lightsail (sin Nginx/Gunicorn); producción futura con WSGI/ASGI y HTTPS.  
**CR05. Tamaños de archivo.** Imagen/video ≤ 5 MB; tipos permitidos definidos por configuración.  
**CR06. Seguridad.** Variables de entorno para llaves y hosts; HTTPS obligatorio en producción.

---

## 4. Trazabilidad (alto nivel)
- **Necesidad:** Acompañamiento emocional/espiritual anónimo y disponible 24/7.  
- **Funciones clave:** FR01–FR10 (diario, análisis, comunidad).  
- **Calidad de uso:** UR01–UR05.  
- **Datos:** DR01–DR06.  
- **Restricciones:** CR01–CR06.

---

### Apéndice A — Glosario breve
- **PII:** Información personal identificable.  
- **MVP:** Producto mínimo viable.  
- **DeepSeek:** Proveedor de modelo de lenguaje usado para análisis.

