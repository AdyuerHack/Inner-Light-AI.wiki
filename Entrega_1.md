# Deliverable 1: Project definition and Software Requirements Specification (SRS) — Inner Light AI

> Versión: 1.2 · Fecha: 2025‑11‑13 · Autor: Adyuer de Jesús Ojeda Badel

---

## Tabla de contenidos
- [1. Introduction](#1-introduction)
  - [1.1 Purpose](#11-purpose)
  - [1.2 Scope](#12-scope)
  - [1.3 Product overview](#13-product-overview)
    - [1.3.1 Product perspective](#131-product-perspective)
    - [1.3.2 Product functions](#132-product-functions)
    - [1.3.3 User characteristics](#133-user-characteristics)
    - [1.3.4 Limitations](#134-limitations)
  - [1.4 Definitions](#14-definitions)
- [2. References](#2-references)
- [3. Specific requirements](#3-specific-requirements)
  - [3.1 External interfaces](#31-external-interfaces)
  - [3.2 Functions](#32-functions)
  - [3.3 Usability requirements](#33-usability-requirements)
  - [3.4 Performance requirements](#34-performance-requirements)
  - [3.5 Logical database requirements](#35-logical-database-requirements)
  - [3.6 Design constraints](#36-design-constraints)

---

## 1. Introduction

### 1.1 Purpose
Inner Light AI es una aplicación web que actúa como **mentor emocional y espiritual 24/7**. El propósito del sistema es **ayudar a los usuarios a registrar emociones, identificar patrones, recibir prácticas guiadas y compartir reflexiones de forma anónima**, preservando la **seguridad mínima de datos** y el **control del usuario** sobre su información.

### 1.2 Scope
El alcance del MVP incluye: **diario emocional**, **análisis automático de sentimientos/patrones** (DeepSeek), **meditaciones guiadas simples**, **recordatorios**, **comunidad anónima** (posts, reacciones, comentarios), **chat IA 24/7 (limitado)**, **personalización ligera del estilo IA**, **mapa visual del progreso**, **encuestas rápidas**, y **estadísticas agregadas**.  
Excluye: reconocimiento de voz 24/7, gamificación compleja y AR/IoT. El despliegue objetivo del MVP es **AWS Lightsail (Ubuntu)**.

### 1.3 Product overview

#### 1.3.1 Product perspective
- **Tipo**: Aplicación web independiente con backend Django 5.x e integración externa de IA (DeepSeek API, OpenAI‑compatible).
- **Entorno**: Navegador moderno (desktop/móvil). Almacenamiento local de medios en MVP.
- **Integraciones**:
  - **System interfaces**: DeepSeek `/v1/chat/completions` (respuesta JSON).
  - **Communications**: HTTP en desarrollo; HTTPS cuando se configure terminación TLS.
  - **Parametrización**: variables de entorno para claves y endpoints.
- **Operación**: despliegue en **AWS Lightsail (Ubuntu)**, base de datos **SQLite** en desarrollo (opcional migración a PostgreSQL).

#### 1.3.2 Product functions
Resumen de funciones: diario, análisis IA, meditaciones, recordatorios, comunidad anónima, chat IA, personalización de estilo, mapa de progreso, encuestas rápidas y estadísticas agregadas.

#### 1.3.3 User characteristics
Usuarios ≥ 16 años, manejo básico de aplicaciones web, interés en bienestar emocional/espiritual. Idioma inicial: **español**.

#### 1.3.4 Limitations
- Cuotas y políticas de la API de DeepSeek.
- Ausencia de moderación humana continua (solo reglas/heurísticas).
- Publicaciones **anónimas por defecto** (sin PII).
- Disponibilidad “best‑effort” (no tolerancia a fallos estricta en MVP).
- Navegadores muy antiguos no soportados.

### 1.4 Definitions
- **SRS**: Software Requirements Specification.
- **FR**: Functional Requirement (requisito funcional).
- **UR**: Usability Requirement (requisito de usabilidad).
- **PR**: Performance Requirement (requisito de desempeño).
- **DBR**: Database Requirement (requisito lógico de base de datos).
- **NFR**: Non‑Functional Requirement (requisito no funcional).
- **MVP**: Producto mínimo viable.
- **PII**: Personally Identifiable Information (datos personales identificables).
- **API**: Application Programming Interface.
- **JWT**: JSON Web Token (si aplica para sesiones/APIs).

---

## 2. References
1. **DeepSeek API** — Chat Completions (OpenAI‑compatible).  
   URL base: `https://api.deepseek.com`
2. **Django 5.x Documentation** — Framework web Python.  
   `https://docs.djangoproject.com/`
3. **ISO/IEC/IEEE 29148:2011** — Requirements Engineering (estructura de SRS).
4. **Bootstrap** (opcional para estilos).  
   `https://getbootstrap.com/`

---

## 3. Specific requirements

> **Criterios de redacción**: los requisitos se formulan como “**SHALL**” (obligatorio) o “**SHOULD**” (deseable), **evitan ambigüedad**, y son **verificables** (Dado‑Cuando‑Entonces).

### 3.1 External interfaces

**a) System interfaces**  
- **DeepSeek API**: `/v1/chat/completions` (JSON). Autenticación por `Authorization: Bearer <API_KEY>`. Timeout y manejo de errores (429, 5xx).

**b) User interfaces**  
- **Web responsive** con layout consistente azul‑turquesa‑dorado, vistas: Diario, Comunidad, Panel de Prácticas, Chat IA, Estadísticas, Configuración. Inputs con validación y mensajes de error claros.

**c) Hardware interfaces**  
- Cliente: dispositivos desktop/laptop/móvil con navegador moderno.  
- Servidor: instancia AWS Lightsail (Ubuntu) con recursos mínimos para el MVP (1 vCPU/1–2 GB RAM).

**d) Software interfaces**  
- Backend: Django 5.x, ORM SQLite (desarrollo) / PostgreSQL (opcional).  
- Frontend: HTML5, CSS, JS (sin framework obligatorio).

**e) Communications interfaces**  
- HTTP en desarrollo, HTTPS recomendado en pre‑producción/producción. Posible CORS limitado a dominios de la app.

**f) Memory**  
- Límite de subida de medios por post: **5 MB**. Almacenamiento local de imágenes/videos (MVP).

**g) Operations**  
- Arranque de servidor de desarrollo (`runserver`) y scripts de migración (`migrate`, `collectstatic`). Logs mínimos habilitados.

**h) Site adaptation requirements**  
- Variables de entorno (`.env`) para claves API, `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, rutas de estáticos/media.

### 3.2 Functions

> Se listan **20 requisitos funcionales (FR01–FR20)**, basados y extendidos del conjunto provisto (FR1–FR14).

| ID   | Descripción (qué debe hacer) | Prioridad | Criterio de verificación (Dado‑Cuando‑Entonces) |
|------|-------------------------------|-----------|--------------------------------------------------|
| FR01 | El sistema **SHALL** permitir crear, listar y eliminar entradas de diario (texto). | M | Dado un usuario autenticado, cuando crea una entrada, entonces esta aparece en su lista y persiste tras recargar. |
| FR02 | El sistema **SHALL** almacenar la fecha/hora de cada entrada de diario. | M | Dado una nueva entrada, cuando se guarda, entonces el timestamp se almacena y se muestra. |
| FR03 | El sistema **SHALL** ejecutar análisis de sentimientos/patrones con DeepSeek y guardar el resultado en JSON. | M | Dado entradas existentes, cuando se solicita análisis, entonces se obtiene JSON válido y se persiste con timestamp. |
| FR04 | El sistema **SHALL** mostrar al usuario el último análisis disponible (resumen) en su panel. | M | Dado un análisis previo, cuando abre el diario, entonces ve el resumen sin exponer keys internas. |
| FR05 | El sistema **SHALL** ofrecer meditaciones guiadas simples (texto/audio corto). | M | Dado el panel de prácticas, cuando el usuario selecciona una meditación, entonces puede leer/reproducirla. |
| FR06 | El sistema **SHOULD** permitir configurar recordatorios (frecuencia/horario) para escribir o practicar. | S | Dado una configuración, cuando llega la hora, entonces se dispara la notificación local/servidor según alcance. |
| FR07 | La **comunidad anónima** **SHALL** permitir publicar texto e imagen/video (≤5 MB). | M | Dado un post, cuando se publica, entonces aparece sin PII y con medios válidos. |
| FR08 | La comunidad **SHALL** permitir reacciones (❤️ 😂 🙏 😢 🌟) y contarlas. | M | Dado un post, cuando otros reaccionan, entonces los contadores se actualizan. |
| FR09 | La comunidad **SHALL** permitir comentarios encadenados por post. | M | Dado un post, cuando un usuario comenta, entonces el comentario se lista en orden cronológico. |
| FR10 | El **chat IA 24/7 (limitado)** **SHALL** responder a consultas breves con límites de tokens y disclaimers. | M | Dado el chat, cuando el usuario pregunta, entonces recibe respuesta y no se exceden límites configurados. |
| FR11 | El sistema **SHOULD** sugerir emparejamiento básico con mentores pares (temas/intereses). | S | Dado preferencias, cuando se solicita emparejamiento, entonces se sugiere al menos un par compatible. |
| FR12 | El sistema **SHOULD** mostrar un **mapa visual de progreso** (tendencias por semana/mes). | C | Dado datos históricos, cuando se abre el panel, entonces se visualizan métricas en gráfico. |
| FR13 | El sistema **SHOULD** ofrecer **música/sonidos terapéuticos** seleccionables. | C | Dado el catálogo, cuando se elige un sonido, entonces se reproduce in‑app. |
| FR14 | El sistema **SHALL** validar archivos subidos (tipo: jpg/png/webp/mp4/webm/ogg; tamaño ≤5 MB). | M | Dado un archivo inválido, cuando se intenta subir, entonces se rechaza con mensaje claro. |
| FR15 | El sistema **SHALL** registrar y mostrar **estadísticas agregadas** (n.º entradas, frecuencia, horarios). | S | Dado datos, cuando se abre “Estadísticas”, entonces se muestran KPIs y se actualizan con nuevas entradas. |
| FR16 | El sistema **SHOULD** lanzar **encuestas rápidas** (1‑3 preguntas) y registrar respuestas. | C | Dado una encuesta activa, cuando el usuario responde, entonces se guarda y se reflejan métricas. |
| FR17 | El sistema **SHALL** permitir **personalización básica** del estilo IA (tono y paleta UI). | S | Dado preferencias guardadas, cuando el usuario inicia sesión, entonces se aplica el estilo seleccionado. |
| FR18 | El sistema **SHALL** manejar errores de API (timeout/cuota) mostrando mensajes no técnicos. | M | Dado un 429/5xx, cuando ocurre, entonces el usuario ve un aviso claro y la app no se rompe. |
| FR19 | El sistema **SHALL** impedir exposición de PII en comunidad (nombre/correo/metadatos). | M | Dado una publicación, cuando se consulta, entonces no se retornan campos identificables del usuario. |
| FR20 | El sistema **SHALL** permitir cerrar sesión y limpiar estado de sesión en el cliente. | M | Dado un usuario autenticado, cuando pulsa “Salir”, entonces se invalida la sesión y se redirige a login. |

**Prioridad**: M = Must, S = Should, C = Could (según MoSCoW del proyecto).

### 3.3 Usability requirements

| ID  | Requisito (medible) | Criterio de aceptación |
|-----|----------------------|------------------------|
| UR01 | **Tareas críticas ≤ 3 clics** (crear entrada, ver análisis). | Prueba con 5 usuarios: ≥ 80% logra ambas tareas sin asistencia. |
| UR02 | **Consistencia visual** azul‑turquesa‑dorado en todas las vistas. | Revisión UI: misma paleta y componentes coherentes en Diario y Comunidad. |
| UR03 | **Mensajes claros de error** y confirmación en operaciones clave. | Inspección: textos no técnicos y visibles en contexto del formulario. |
| UR04 | **Responsive** en pantallas ≥ 360 px de ancho. | Pruebas en móvil y desktop sin desbordes ni scroll horizontal innecesario. |
| UR05 | **Descubribilidad del análisis** (CTA visible). | Heatmap/inspección: botón/acción “Analizar” visible sin scroll inicial. |

### 3.4 Performance requirements

| ID  | Requisito (desempeño) | Criterio de aceptación |
|-----|------------------------|------------------------|
| PR01 | **Tiempo de respuesta** para guardar entrada. | ≤ 1.5 s promedio bajo carga normal. |
| PR02 | **Llamada a IA** (DeepSeek) para análisis. | ≤ 8 s P95; manejo de timeout a 60 s. |
| PR03 | **Carga de página principal** (diario). | LCP ≤ 3.0 s en red 4G simulada. |
| PR04 | **Simultaneidad básica** en MVP. | ≥ 50 sesiones concurrentes sin errores 5xx. |
| PR05 | **Disponibilidad** mensual. | ≥ 95% (excluye mantenimientos programados). |

### 3.5 Logical database requirements

| ID  | Requisito lógico BD | Detalle / Integridad |
|-----|----------------------|----------------------|
| DBR01 | **Diario**: `JournalEntry(id, user_id, content, created_at)` | Índices por `(user_id, created_at)`; `content` no nulo. |
| DBR02 | **Análisis**: `JournalAnalysis(id, user_id, result_json, created_at)` | `result_json` JSON válido; tamaño recomendado ≤ 64 KB. |
| DBR03 | **Comunidad**: `CommunityPost(id, user_id, content, image, video, created_at)` | FK a `user_id`; `image/video` opcionales; `content` opcional si hay medio. |
| DBR04 | **Reacciones/Comentarios**: `Reaction(post_id, user_id, type)`, `Comment(post_id, user_id, content, created_at)` | Unicidad por `(post_id, user_id, type)`; cascada al eliminar `post`. |
| DBR05 | **Preferencias**: `UserPrefs(user_id, theme, tone)` | Un registro por usuario; valores enumerados controlados. |
| DBR06 | **Recordatorios**: `Reminder(id, user_id, purpose, schedule_cron, is_active)` | Validación de expresiones de horario; `is_active` booleano. |
| DBR07 | **Retención**: borrado lógico opcional para `CommunityPost`/`Comment`. | Campo `deleted_at`; filtrado por defecto en consultas. |

### 3.6 Design constraints

- **Despliegue**: **AWS Lightsail (Ubuntu)** para MVP.  
- **Dependencia externa**: API DeepSeek; la app debe fallar de forma segura si hay cuotas/errores de red.  
- **Seguridad mínima**: claves en `.env`, sin exponer en repositorio; saneamiento de entradas; CSRF/Session activas de Django.  
- **Almacenamiento de medios**: sistema de archivos local (MVP); migración futura a S3.  
- **Anonimato**: separación entre identidad y contenido público (IDs y vistas sin PII).  
- **Idioma**: Español por defecto.  
- **Compatibilidad**: Chrome/Brave/Firefox recientes; sin soporte para IE/legacy.  

---

> Fin del documento.