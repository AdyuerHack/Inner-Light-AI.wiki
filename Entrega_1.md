# Entregable 1: Definición del Proyecto y Especificación de Requisitos de Software (SRS) — Inner Light AI

> Versión: 1.2 · Fecha: 2025‑11‑13 · Autor: Adyuer de Jesús Ojeda Badel

---

## Tabla de contenidos
- [1. Introducción](#1-introducción)
  - [1.1 Propósito y alcance](#11-propósito-y-alcance)
  - [1.2 Perspectiva del producto](#12-perspectiva-del-producto)
  - [1.3 Funciones del producto (visión general)](#13-funciones-del-producto-visión-general)
  - [1.4 Características de usuario](#14-características-de-usuario)
  - [1.5 Limitaciones](#15-limitaciones)
- [2. Definiciones y acrónimos](#2-definiciones-y-acrónimos)
- [3. Referencias](#3-referencias)
- [4. Requisitos específicos](#4-requisitos-específicos)
  - [4.1 Requisitos funcionales (FR)](#41-requisitos-funcionales-fr)
  - [4.2 Requisitos de usabilidad (UR)](#42-requisitos-de-usabilidad-ur)
  - [4.3 Requisitos lógicos de base de datos (DBR)](#43-requisitos-lógicos-de-base-de-datos-dbr)
  - [4.4 Restricciones de diseño y del sistema](#44-restricciones-de-diseño-y-del-sistema)

---

## 1. Introducción

### 1.1 Propósito y alcance
**Propósito.** Inner Light AI es una aplicación web que funciona como mentor emocional‑espiritual 24/7. Su propósito es **ayudar a las personas a registrar emociones, identificar patrones, recibir prácticas breves y compartir reflexiones de forma anónima** con seguridad básica y control del usuario sobre su información.

**Alcance.** El sistema incluye: (a) **diario emocional**; (b) **análisis automático** de sentimientos/patrones con IA (DeepSeek); (c) **meditaciones guiadas simples** y **música/sonidos**; (d) **recordatorios**; (e) **comunidad anónima** (texto/imágenes/video con reacciones y comentarios); (f) **chat IA 24/7 (limitado)**; (g) **personalización ligera** de estilo; (h) **mapa de progreso**; (i) **encuestas rápidas** y **estadísticas agregadas**. Funciones avanzadas como reconocimiento de voz 24/7, gamificación compleja y AR/IoT **no** están incluidas en este MVP.

### 1.2 Perspectiva del producto
El producto es un sistema web independiente que integra servicios de IA de terceros.

**Interfaces y operación (ISO 29148, 1.1 a–h):**  
a) **Interfaces de sistema:** API de DeepSeek (endpoint *OpenAI‑compatible* `/v1/chat/completions`).  
b) **Interfaces de usuario:** UI web responsiva (diario, comunidad, panel personal).  
c) **Hardware:** navegador moderno en escritorio/portátil/móvil.  
d) **Software:** Django (Python), SQLite (MVP) / PostgreSQL (opcional), HTML/CSS/JS.  
e) **Comunicaciones:** HTTP en pruebas controladas; **HTTPS** cuando se publique en internet.  
f) **Memoria/almacenamiento:** base de datos + ficheros multimedia locales (migrable a S3).  
g) **Operación:** despliegue **AWS Lightsail (Ubuntu)** para MVP; variables en `.env`.  
h) **Adaptación al sitio:** configuración de claves, límites de subida (5 MB), idioma (es), zona horaria (America/Bogota).

### 1.3 Funciones del producto (visión general)
- Registrar y visualizar **entradas** personales del diario.  
- Solicitar **análisis** de patrones/emo­siones (JSON) y consultarlo.  
- Acceder a **meditaciones** y **música** de apoyo.  
- Configurar **recordatorios**.  
- Publicar en **comunidad anónima**, con reacciones y comentarios.  
- Usar **chat IA** para orientación breve.  
- Ver **progreso** y **estadísticas** agregadas.  
- Ajustar **preferencias** de estilo.

### 1.4 Características de usuario
Usuarios ≥ 16 años, con conocimiento básico de apps web; interesados en bienestar emocional/espiritual. Idioma inicial **español**. Publicación anónima por defecto en comunidad.

### 1.5 Limitaciones
- Cuotas y políticas de la **API DeepSeek**.  
- **Sin moderación humana** continua (solo reglas/heurísticas).  
- **Anonimato por defecto**: no mostrar PII en comunidad.  
- MVP “best‑effort” en disponibilidad (no HA).  
- Navegadores muy antiguos no soportados.

---

## 2. Definiciones y acrónimos
| Término | Definición |
|---|---|
| **SRS** | Software Requirements Specification (Especificación de Requisitos de Software). |
| **MVP** | Producto mínimo viable. |
| **FR** | Functional Requirement (requisito funcional). |
| **UR** | Usability Requirement (requisito de usabilidad). |
| **DBR** | Database Requirement (requisito lógico de base de datos). |
| **NFR** | Non‑Functional Requirement (requisito no funcional, p.ej. seguridad, disponibilidad). |
| **IA** | Inteligencia Artificial. |
| **API** | Interfaz de Programación de Aplicaciones. |
| **JSON** | Formato de datos para intercambio estructurado. |

---

## 3. Referencias
- **DeepSeek API** — Chat Completions (OpenAI‑compatible).  
- **Django 5.x** — Documentación oficial.  
- **ISO/IEC/IEEE 29148:2011** — Ingeniería de requisitos (estructura SRS).  
- **Towards a new template for the specification of requirements in semi‑structured natural language** — Artículo académico citado en la guía del curso.

---

## 4. Requisitos específicos

> **Nota:** Los requisitos están redactados para ser **necesarios, no ambiguos, medibles y verificables**. Se usan criterios *Given/When/Then* (G/W/T).

### 4.1 Requisitos funcionales (FR)

| ID | Descripción (qué debe hacer) | Prioridad | Verificación (G/W/T) |
|---|---|---|---|
| **FR01** | Crear, listar y eliminar **entradas de diario** (texto). | **M** | **Dado** un usuario autenticado, **cuando** registra una entrada, **entonces** aparece en su lista y persiste tras recargar. |
| **FR02** | Ejecutar **análisis de sentimientos/patrones** con DeepSeek y almacenar **JSON** con timestamp. | **M** | Dado entradas existentes, cuando solicita análisis, entonces se guarda un JSON válido recuperable. |
| **FR03** | Proveer **meditaciones guiadas simples** (texto/audio corto). | **M** | Dado el catálogo, cuando selecciona una meditación, entonces puede leer/reproducirla. |
| **FR04** | Configurar **recordatorios** (frecuencia/horario) para hábitos (escritura/prácticas). | **S** | Dado una configuración, cuando llega la hora, entonces el usuario recibe el recordatorio definido. |
| **FR05** | **Comunidad anónima**: publicar texto e **imagen/video** (≤ 5 MB). | **M** | Dado un post, cuando publica, entonces aparece sin PII visible. |
| **FR06** | **Reacciones** a posts (❤️ 😂 🙏 😢 🌟) con conteo. | **M** | Dado un post, cuando reacciona, entonces el contador cambia (toggle por usuario). |
| **FR07** | **Comentarios** en posts (texto). | **M** | Dado un post, cuando comenta, entonces el comentario se lista con fecha. |
| **FR08** | **Chat IA** 24/7 (limitado) para orientación breve. | **M** | Dado el chat, cuando envía una pregunta, entonces recibe respuesta bajo límites de tokens. |
| **FR09** | **Personalización de estilo** (tema turquesa‑azul‑dorado, tono del asistente). | **S** | Dado preferencias guardadas, cuando vuelve a iniciar sesión, entonces se aplica el estilo. |
| **FR10** | **Mapa de progreso** (tendencias de ánimo/actividad por semana/mes). | **C** | Dado datos históricos, cuando abre “Progreso”, entonces se grafica la tendencia. |
| **FR11** | **Estadísticas agregadas** (KPI: #entradas, horarios, frecuencia). | **S** | Dado datos, cuando abre “Estadísticas”, entonces ve KPIs y se actualizan tras nuevas entradas. |
| **FR12** | **Encuestas rápidas** contextuales (1‑3 preguntas) y registro de respuestas. | **C** | Dada una encuesta activa, cuando responde, entonces queda guardada. |
| **FR13** | **Validación cliente/servidor** para medios (tipos y tamaño ≤ 5 MB). | **M** | Dado un archivo inválido, cuando intenta subir, entonces se bloquea y se informa el motivo. |
| **FR14** | **Borrado lógico** opcional de posts/comentarios (para moderación futura). | **W** | Dado un post marcado, cuando consulta, entonces no aparece públicamente pero persiste el rastro interno. |
| **FR15** | **Descarga** de exportación personal del diario (texto) bajo solicitud del usuario. | **S** | Dado que solicita exportación, cuando procesa, entonces obtiene archivo con sus entradas. |
| **FR16** | **Preferencias** (idioma, zona horaria) leídas desde perfil/session. | **S** | Dadas las preferencias, cuando inicia, entonces fechas/horas se muestran en su zona e idioma. |
| **FR17** | **Paginación** en comunidad y diario para listas extensas. | **S** | Dadas >N entradas, cuando navega, entonces puede avanzar/retroceder páginas. |
| **FR18** | **Búsqueda** por palabras clave en el diario. | **C** | Dado un término, cuando busca, entonces lista entradas que coinciden. |
| **FR19** | **Sugerencia de prácticas** basada en último análisis JSON. | **C** | Dado un análisis, cuando abre “Sugerencias”, entonces ve prácticas asociadas. |
| **FR20** | **Manejo de errores de IA** (sin saldo/timeout) con mensajes claros y reintentos. | **M** | Dado un fallo de API, cuando ocurre, entonces se muestra mensaje y se registra el evento. |

> Priorización basada en tu Canvas: **M/S/C/W**.

### 4.2 Requisitos de usabilidad (UR)

| ID | Requisito medible | Criterio de aceptación |
|---|---|---|
| **UR01** | **Tareas críticas ≤ 3 clics** (crear entrada, ver análisis). | Prueba con 5 usuarios: ≥ 80% lo logra sin asistencia. |
| **UR02** | **Tiempo de respuesta** de vistas clave (diario, comunidad) **≤ 2 s** en red doméstica. | Medición con devtools: p95 ≤ 2 s (sin CDN). |
| **UR03** | **Descubribilidad** de acciones (publicar, reaccionar, comentar) mediante botones visibles y textos guía. | Encuesta SUS ≥ 70/100 en prototipo. |
| **UR04** | **Consistencia visual** (paleta turquesa‑azul‑dorado, tipografía) en todas las páginas. | Auditoría UI: 100% componentes cumplen guía de estilos. |
| **UR05** | **Errores comprensibles** (validaciones de medios, IA) con mensajes accionables. | Revisión heurística Nielsen: severidad ≤ 2/4. |

### 4.3 Requisitos lógicos de base de datos (DBR)

| ID | Tipo de información | Frecuencia de uso | Accesos | Integridad/Reglas | Retención |
|---|---|---|---|---|---|
| **DBR01** | **JournalEntry**(id,user_id,content,created_at) | Alta (diario) | CRUD por propietario | Índice `(user_id, created_at)`; `content` no nulo | Indefinida; exportación bajo demanda |
| **DBR02** | **JournalAnalysis**(id,user_id,result_json,created_at) | Media | C (IA) / R por propietario | JSON válido; tamaño ≤ 64 KB | 12 meses (limpieza programable) |
| **DBR03** | **CommunityPost**(id,user_id,content,image,video,created_at,deleted_at?) | Alta | C/R/U/D por autor; R público | Tipos MIME válidos; tamaño ≤ 5 MB | Borrado lógico opcional |
| **DBR04** | **Reaction**(post_id,user_id,type,created_at) | Alta | C/D por usuario | Unicidad (post_id,user_id,type) | 24 meses (agregado) |
| **DBR05** | **Comment**(post_id,user_id,content,created_at,deleted_at?) | Media | C/R/D por autor; R público | FK a Post; `content` no nulo | Borrado lógico opcional |
| **DBR06** | **UserPrefs**(user_id,theme,tone) | Media | C/R/U por propietario | Unicidad por `user_id` | Vigente mientras la cuenta exista |
| **DBR07** | **Reminder**(id,user_id,purpose,schedule,is_active) | Baja‑Media | C/R/U/D por propietario | Validación cron/horario | Vigente hasta desactivar |

**Consultas típicas:** últimas N entradas por usuario; posts con conteos de reacciones; análisis más reciente; KPIs por semana/mes.  
**Integridad referencial** obligatoria en todas las FK.  
**PII en comunidad**: no exponer nombre/correo; usar IDs internos.

### 4.4 Restricciones de diseño y del sistema
- **Despliegue objetivo:** **AWS Lightsail (Ubuntu)** para el MVP.  
- **Dependencia externa:** **DeepSeek API** (cuotas, latencia). Manejo de errores y reintentos.  
- **Almacenamiento de medios:** sistema de archivos local (migración futura a S3).  
- **Seguridad mínima:** secretos en `.env`; no comprometer claves en el repositorio; saneamiento de entradas.  
- **Idioma:** Español por defecto.  
- **Navegadores:** Chrome/Brave/Firefox recientes.

---

> Fin del documento.