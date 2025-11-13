
# Especificación de Requisitos de Software (SRS) — Inner Light AI

> Versión: 1.1 · Fecha: 2025‑11‑13 · Autor: Adyuer de Jesús Ojeda Badel

---

## Tabla de contenidos
- [1. Introducción](#1-introducción)
  - [1.1 Propósito](#11-propósito)
  - [1.2 Alcance](#12-alcance)
  - [1.3 Perspectiva del producto](#13-perspectiva-del-producto)
  - [1.4 Características de usuario](#14-características-de-usuario)
  - [1.5 Limitaciones](#15-limitaciones)
- [2. Definiciones y acrónimos](#2-definiciones-y-acrónimos)
- [3. Referencias](#3-referencias)
- [4. Requisitos específicos](#4-requisitos-específicos)
  - [4.1 Requisitos funcionales (FR)](#41-requisitos-funcionales-fr)
  - [4.2 Requisitos no funcionales (NFR)](#42-requisitos-no-funcionales-nfr)
  - [4.3 Requisitos lógicos de base de datos](#43-requisitos-lógicos-de-base-de-datos)
  - [4.4 Restricciones del sistema](#44-restricciones-del-sistema)
- [5. Priorización MoSCoW](#5-priorización-moscow)
- [6. Trazabilidad (alto nivel)](#6-trazabilidad-alto-nivel)

---

## 1. Introducción

### 1.1 Propósito
Inner Light AI es una aplicación web que actúa como mentor emocional y espiritual 24/7. El propósito del sistema es **ayudar a las personas a registrar emociones, identificar patrones, recibir prácticas breves y compartir reflexiones de forma anónima**, manteniendo la seguridad básica y el control del usuario sobre su información.

### 1.2 Alcance
El sistema proporciona:
- **Diario emocional** con entradas de texto.
- **Análisis automático de sentimientos/patrones** sobre las entradas.
- **Meditaciones guiadas simples** y **música/sonidos** de apoyo.
- **Recordatorios configurables**.
- **Comunidad anónima básica** con reacciones y comentarios.
- **Chat IA 24/7 (limitado)** para orientación breve.
- **Personalización ligera** del estilo del asistente y **mapa de progreso**.
- **Encuestas rápidas** y **estadísticas agregadas** sin exponer identidad.
Se excluyen funcionalidades de reconocimiento de voz 24/7, gamificación compleja y AR/IoT.

### 1.3 Perspectiva del producto
El producto es un sistema web independiente que integra servicios de terceros para IA.
**Interfaces y operación**:
- **Interfaces de sistema**: API de DeepSeek (chat/completions JSON).
- **Interfaces de usuario**: web responsive (diario, comunidad, panel personal).
- **Hardware**: navegador moderno en desktop/laptop/móvil.
- **Software**: Django (Python), SQLite (desarrollo) / PostgreSQL (opcional), HTML/CSS/JS.
- **Comunicaciones**: HTTPS cuando se despliegue con terminación TLS; HTTP en entornos de prueba controlados.
- **Memoria/almacenamiento**: según base de datos y ficheros multimedia subidos.
- **Operación**: despliegue en **AWS Lightsail (Ubuntu)** para el MVP.
- **Parametrización**: claves y URLs vía variables de entorno.

### 1.4 Características de usuario
Usuarios mayores de 16 años con conocimiento básico de aplicaciones web. Interesados en bienestar emocional/espiritual y dispuestos a registrar pensamientos. Idioma inicial: **español**.

### 1.5 Limitaciones
- Políticas de uso de la API de DeepSeek y límites de cuota.
- Sin moderación humana continua (solo reglas/heurísticas).
- Identidad: uso **anónimo por defecto**; el usuario no publica nombre real.
- MVP sin tolerancia a fallos estricta; disponibilidad “best‑effort”.
- Navegadores muy antiguos no soportados.

---

## 2. Definiciones y acrónimos
- **SRS**: Software Requirements Specification.
- **MVP**: Producto mínimo viable.
- **FR**: Functional Requirement (requisito funcional).
- **NFR**: Non‑Functional Requirement (requisito no funcional).
- **IA**: Inteligencia Artificial.
- **JWT**: JSON Web Token (si aplica a sesiones/API).
- **API**: Interfaz de Programación de Aplicaciones.

---

## 3. Referencias
- DeepSeek API — *Chat Completions (OpenAI‑compatible)*: https://api.deepseek.com
- Django 5.x Documentation: https://docs.djangoproject.com/
- Bootstrap (opcional para estilos): https://getbootstrap.com/
- ISO/IEC/IEEE 29148:2011 — *Requirements Engineering* (estructura de SRS).

---

## 4. Requisitos específicos

### 4.1 Requisitos funcionales (FR)

| ID  | Descripción (qué debe hacer) | Prioridad | Criterio de verificación (G/W/T) |
|-----|------------------------------|-----------|----------------------------------|
| FR1 | El sistema permitirá crear, listar y eliminar **entradas de diario** personales (texto). | **M** | **Dado** un usuario autenticado, **cuando** guarda una entrada, **entonces** aparece en su lista y persiste tras recargar. |
| FR2 | El sistema ofrecerá **análisis de sentimientos/patrones** sobre el historial del diario usando DeepSeek y guardará el resultado en JSON. | **M** | Dado entradas existentes, cuando el usuario solicita análisis, entonces se obtiene JSON válido y se almacena con timestamp. |
| FR3 | El sistema proveerá **meditaciones guiadas simples** (texto/audio corto). | **M** | Dado el panel de prácticas, cuando el usuario selecciona una meditación, entonces puede reproducirla/leerla. |
| FR4 | El usuario podrá configurar **recordatorios** (frecuencia/horario) para escribir en el diario o practicar. | **S** | Dado una configuración, cuando llega la hora, entonces se dispara la notificación del lado servidor/cliente (según alcance MVP). |
| FR5 | Existirá una **comunidad anónima** para publicar textos y medios (imagen/video) y recibir reacciones/comentarios. | **M** | Dado un post anónimo, cuando otros usuarios reaccionan/comentan, entonces se reflejan contadores y lista de comentarios. |
| FR6 | El sistema sugerirá **emparejamiento con mentores pares** de manera básica (intereses/temas). | **S** | Dado el perfil temático, cuando se solicita emparejamiento, entonces se sugiere al menos 1 par compatible. |
| FR7 | Se mostrará un **mapa visual de progreso** (tendencias de ánimo/actividad). | **C** | Dado datos históricos, cuando se abre el panel, entonces se grafica línea/barras de estados agregados por semana/mes. |
| FR8 | El sistema ofrecerá **música/sonidos terapéuticos** seleccionables. | **C** | Dado el catálogo de sonidos, cuando el usuario elige uno, entonces se reproduce dentro de la app. |
| FR9 | Existirá **moderación automática** (filtros de lenguaje y bloqueo de medios peligrosos) antes de publicar. | **W** | Dado un contenido con términos prohibidos, cuando se intenta publicar, entonces la app rechaza y muestra causa. |
| FR10 | **Chat IA 24/7 (limitado)** para orientación breve y segura. | **M** | Dado el chat, cuando el usuario pregunta, entonces se obtiene respuesta de la IA con límites de tokens y disclaimers. |
| FR12 | **Personalización de estilo** del asistente (tono formal/neutro y paleta UI light/dark/turquesa‑dorado). | **S** | Dado preferencias guardadas, cuando el usuario vuelve a iniciar sesión, entonces se aplica el estilo seleccionado. |
| FR13 | **Estadísticas agregadas** (número de entradas, frecuencia, horarios). | **S** | Dado datos, cuando se abre “Estadísticas”, entonces se muestran KPIs básicos y se actualizan tras nuevas entradas. |
| FR14 | **Encuestas rápidas** contextuales (1‑3 preguntas) para retroalimentación. | **C** | Dado una encuesta activa, cuando el usuario responde, entonces se guarda y se refleja en métricas. |

> Nota: Prioridades siguen el Canvas suministrado (M/S/C/W).

### 4.2 Requisitos no funcionales (NFR)

| ID   | Descripción verificable | Criterio de aceptación |
|------|-------------------------|-------------------------|
| NFR1 | **Seguridad mínima de datos**: credenciales protegidas; claves API en variables de entorno; cifrado TLS en ambientes públicos; saneamiento de entradas. | Evidencia de `.env`, ausencia de claves en repositorio, cabeceras de seguridad activas al usar proxy HTTPS. |
| NFR2 | **Disponibilidad básica**: el servicio debe estar disponible ≥ 95% mensual en MVP. | Logs/monitoreo muestran ≤ 36 h/mes de indisponibilidad. |
| NFR5 | **Usabilidad mínima**: tareas críticas (crear entrada, ver análisis) realizables en ≤ 3 clics. | Prueba con 5 usuarios: ≥ 80% logra las tareas sin asistencia. |
| NFR7 | **Anonimato**: publicaciones en comunidad no exponen nombre/correo ni metadatos personales. | Verificación de vistas/API: no se retornan PII; base de datos separa usuario de contenido público por IDs anónimos. |

### 4.3 Requisitos lógicos de base de datos

1. **Diario**: `JournalEntry(id, user_id, content, created_at)`; índice por `(user_id, created_at)`.
2. **Análisis**: `JournalAnalysis(id, user_id, result_json, created_at)`; tamaño máximo por entrada 64 KB.
3. **Comunidad**: `CommunityPost(id, user_id, content, image, video, created_at)` + `Reaction(post_id, user_id, type)` + `Comment(post_id, user_id, content, created_at)`; integridad referencial obligatoria.
4. **Preferencias**: `UserPrefs(user_id, theme, tone)`.
5. **Recordatorios**: `Reminder(id, user_id, purpose, schedule_cron, is_active)`.
6. **Retención**: borrado lógico opcional para posts/comentarios; entradas del diario **no públicas** por defecto.

### 4.4 Restricciones del sistema

- **Despliegue objetivo**: **AWS Lightsail (Ubuntu)** para el MVP.
- **Dependencia externa**: API DeepSeek; fallos de cuota o red deben manejarse con mensajes claros.
- **Almacenamiento de medios**: sistema de archivos local en MVP; migración futura a S3.
- **Idioma**: Español como idioma por defecto del sistema.
- **Navegadores**: Chrome/Brave/Firefox recientes.

---

## 5. Priorización MoSCoW

| Categoría | Requisitos |
|---|---|
| **M — Must Have** | FR1, FR2, FR3, FR5, FR10, NFR1, NFR7 |
| **S — Should Have** | FR4, FR6, FR12, NFR2, NFR5 |
| **C — Could Have** | FR7, FR8, FR14 |
| **W — Won’t Have (por ahora)** | FR9, FR13 (agregadas más adelante según alcance) |

> La tabla se alinea con las prioridades proporcionadas por el equipo.

---

## 6. Trazabilidad (alto nivel)
- **Objetivo “Acompañamiento 24/7”** → FR1, FR2, FR3, FR5, FR10.
- **Hábito de escritura** → FR1, FR4, NFR5.
- **Bienestar guiado** → FR3, FR8.
- **Comunidad segura** → FR5, FR9 (futuro), NFR7.
- **Medición de progreso** → FR7, FR13, NFR2.

---

### Anexos
- Flujos de excepción de IA (sin saldo/timeout): mensaje claro y persistencia del intento.
- Gestión de medios: validación cliente/servidor (tipos/5 MB).
