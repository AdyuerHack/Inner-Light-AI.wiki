
# Deliverable 1: Definición del proyecto y **SRS** (Software Requirements Specification)
**Proyecto:** Inner Light AI – Mentor espiritual & emocional 24/7  
**Autor:** Adyuer de Jesús Ojeda Badel · Ingeniería de Sistemas (EAFIT)  
**Repositorio:** `git@github.com:AdyuerHack/Inner-Light-AI.git`

> **Nota de cumplimiento:** Esta especificación sigue la estructura y buenas prácticas de ISO/IEC/IEEE 29148:2011 (adaptada a formato wiki/Markdown). Se eliminó el apartado de video según lineamientos del curso.

---

## 1. Introducción

### 1.1 Propósito
Inner Light AI es una aplicación web que acompaña a las personas en su crecimiento espiritual y emocional mediante un **diario inteligente**, **análisis de patrones emocionales con IA**, **meditaciones guiadas** y una **comunidad anónima**.  
El propósito del sistema es **fomentar hábitos de bienestar** y **reducir ansiedad/estrés** al brindar reflexiones guiadas y recomendaciones personalizadas de forma respetuosa, **anónima por defecto** y disponible 24/7.

### 1.2 Alcance
El MVP incluye: diario emocional, análisis de sentimientos con DeepSeek, meditaciones guiadas básicas, comunidad anónima, y chat IA limitado.  
Quedan como opcionales: recordatorios, emparejamiento par‑a‑par, música terapéutica y mapa visual de progreso.  
Excluidos: gamificación avanzada, estadísticas colectivas/globales, y reconocimiento de voz continuo.

### 1.3 Panorama del producto

#### 1.3.1 Perspectiva del producto
- **Arquitectura:** Web app **Django 5** (Python 3.11), DB SQLite (MVP). Frontend con templates + JS.  
- **Integraciones:** API **DeepSeek** (modo OpenAI‑compatible) para análisis y chat.  
- **Despliegue actual:** EC2 Amazon Linux (modo desarrollo).  
- **Seguridad:** Anonimato por defecto, sin perfiles públicos; sanitización de entradas; CSRF, HTTPS (futuro).

**Interfaces y restricciones clave**  
- a) Interfaces de sistema: navegador web moderno (desktop/móvil).  
- b) Interfaces de usuario: UI responsiva; accesible; español.  
- c) Interfaces de hardware: sin requisitos especiales (cliente web).  
- d) Interfaces de software: REST/HTTP con DeepSeek; archivos estáticos/media.  
- e) Comunicaciones: HTTPS/HTTP (MVP); límites de tasa del proveedor IA.  
- f) Memoria: consumo moderado (textos e imágenes cortas).  
- g) Operación: 24/7 con tolerancia a reinicios; logs básicos.  
- h) Adaptación al sitio: configuración por entorno (.env).

#### 1.3.2 Funciones del producto (resumen)
- Capturar entradas del diario y listarlas cronológicamente.  
- Analizar patrones emocionales con IA y sugerir prácticas/meditaciones.  
- Publicar reflexiones anónimas (texto/imagen/video) en Comunidad y reaccionar/comentar.  
- Chat IA limitado y seguro (sin revelar información sensible).

#### 1.3.3 Características de usuario
- Estudiantes y adultos jóvenes interesados en bienestar emocional/espiritual.  
- Nivel técnico general/básico; uso desde móvil; idioma **es**.  
- Sensibles a privacidad/anónimo por defecto; inclusivo (accesibilidad AA).

#### 1.3.4 Limitaciones
- **Políticas/regulatorias:** protección de datos personales; consentimiento informado.  
- **Límites de APIs:** cuotas, latencia y disponibilidad de DeepSeek.  
- **Interoperabilidad:** formatos de media ligeros (≤5 MB).  
- **Seguridad:** evitar datos sensibles y PII en comunidad/diario; cifrado en tránsito.  
- **Accesibilidad:** contraste y navegación por teclado.  
- **Crítica:** no es sustituto de atención clínica; mensajes de soporte y red de ayuda.

### 1.4 Definiciones
| Término | Definición |
|---|---|
| **SRS** | *Software Requirements Specification*: documento de requisitos del software. |
| **IA / LLM** | Modelo de lenguaje grande utilizado para análisis y generación de texto. |
| **DeepSeek** | Proveedor de API de IA compatible con esquema OpenAI Chat Completions. |
| **Entrada de diario** | Texto breve que el usuario escribe sobre sus emociones/pensamientos. |
| **Comunidad** | Muro anónimo para publicar reflexiones con reacciones y comentarios. |
| **Reacción** | Marcador emocional: ❤️😂🙏😢🌟 contabilizado por publicación. |
| **Anonimato por defecto** | No se muestran nombres/PII en comunidad; solo marca de tiempo. |
| **MVP** | Producto mínimo viable: conjunto de funciones esenciales para validar el producto. |

---

## 2. Referencias
- ISO/IEC/IEEE **29148:2011** — *Systems and software engineering — Life cycle processes — Requirements engineering*.  
- DeepSeek API — *Chat Completions (OpenAI‑compatible)*.  
- Documentación Django 5 — *Django Project*.  
- Guías de accesibilidad **WCAG 2.1** (nivel AA).  
- Buenas prácticas OWASP ASVS / Top 10 (input validation, auth, session, storage).  
- Apuntes y README del proyecto *Inner Light AI* (Adyuer de Jesús Ojeda Badel).  
- Fuentes auxiliares: ChatGPT para ideación/redacción técnica (sin código propietario).

---

## 3. Requisitos específicos

### 3.1 Interfaces externas (resumen)
| Interfaz | Propósito | I/O | Formato | Reglas |
|---|---|---|---|---|
| **Web UI** | Interacción principal usuario | Input/Output | HTML/JS/CSS | Responsive, accesible, español |
| **DeepSeek API** | Análisis y chat IA | Req/Resp | HTTP+JSON | Límite 5 MB media, tokens seguros |
| **Almacenamiento media** | Guardar imágenes/videos de Comunidad | I/O | FS/URL | Tipos: jpg/png/webp/mp4/webm/ogg; ≤5 MB |

### 3.2 Funciones (20+ requisitos funcionales)
> Están redactados en formato **qué** (no **cómo**), numerados y verificables.

| Código | Requisito funcional |
|---|---|
| **FR01** | El sistema **debe** permitir crear una entrada de diario con texto. |
| **FR02** | El sistema **debe** listar entradas del diario del usuario en orden descendente por fecha. |
| **FR03** | El sistema **debe** permitir enviar las entradas a la función de análisis con IA (DeepSeek). |
| **FR04** | El sistema **debe** almacenar el **JSON** de análisis y mostrar su última versión al usuario. |
| **FR05** | El sistema **debe** evitar enviar análisis si no hay entradas suficientes e informar al usuario. |
| **FR06** | El sistema **debe** permitir publicar en Comunidad **anónima** texto y opcionalmente imagen/video. |
| **FR07** | El sistema **debe** validar tipo de archivo (imagen: jpg/png/webp; video: mp4/webm/ogg) y peso ≤5 MB. |
| **FR08** | El sistema **debe** permitir reaccionar a publicaciones con ❤️😂🙏😢🌟 y contabilizarlas. |
| **FR09** | El sistema **debe** permitir comentar publicaciones (texto) en Comunidad. |
| **FR10** | El sistema **debe** permitir eliminar la propia reacción (toggle). |
| **FR11** | El sistema **debe** ofrecer meditaciones guiadas básicas según resultados del análisis. |
| **FR12** | El sistema **debe** impedir que Comunidad muestre información personal identificable (PII). |
| **FR13** | El sistema **debe** incluir un chat IA limitado y opcional que no revele PII ni diagnósticos clínicos. |
| **FR14** | El sistema **debe** registrar errores de integración con IA y notificar de forma comprensible. |
| **FR15** | El sistema **debe** ofrecer UI en **español**; el contenido generado por IA deberá ser en español. |
| **FR16** | El sistema **debe** registrar fecha/hora de publicaciones, comentarios y reacciones. |
| **FR17** | El sistema **debe** permitir buscar/filtrar en Comunidad por texto (MVP simple). |
| **FR18** | El sistema **debe** permitir previsualizar imagen/video antes de publicar. |
| **FR19** | El sistema **debe** rechazar publicaciones sin **alguno** de: texto, imagen o video. |
| **FR20** | El sistema **debe** exponer mensajes de validación claros cuando una acción no pueda ejecutarse. |
| **FR21** | El sistema **debería** limitar solicitudes IA por usuario/periodo para evitar abuso (cuota básica). |
| **FR22** | El sistema **podría** permitir silenciar notificaciones en el futuro (no MVP). |

### 3.3 Requisitos de usabilidad (UR)
| Código | Requisito de usabilidad |
|---|---|
| **UR01** | Contraste AA/AAA en textos y controles (WCAG 2.1 AA). |
| **UR02** | Diseño responsive (móvil primero) con tiempos de ida y vuelta visibles (feedback inmediato). |
| **UR03** | Mensajes de error **no técnicos**, accionables y en español. |
| **UR04** | Navegación por teclado y focus visible en elementos interactivos. |
| **UR05** | Tiempos de carga percibidos < 2 s en páginas principales bajo condiciones normales. |

### 3.4 Requisitos lógicos de base de datos (LDR)
| Código | Requisito | Información | Frecuencia | Acceso | Relación/Integridad |
|---|---|---|---|---|---|
| **LDR01** | Guardar entradas de diario por usuario | texto, timestamp | alta (R/W) | usuario | FK usuario; orden por fecha |
| **LDR02** | Guardar análisis IA | JSON, timestamp, advertencias/errores | media | usuario | 1‑a‑N diario→análisis |
| **LDR03** | Guardar publicaciones comunidad | texto, media(url), timestamp | alta | usuario (anónimo en UI) | FK usuario; media opcional |
| **LDR04** | Guardar reacciones | tipo {heart,laugh,pray,sad,light} | alta | usuario/post | Único (usuario, post, tipo) |
| **LDR05** | Guardar comentarios | texto, timestamp | alta | usuario/post | FK a post; cascada al borrar post |

### 3.5 Restricciones de diseño (DC)
| Código | Restricción |
|---|---|
| **DC01** | Pila tecnológica: **Django (Python)** + templates; DB SQLite en MVP; API **DeepSeek**. |
| **DC02** | Política de privacidad: **anonimato por defecto** en Comunidad y no exposición de PII. |
| **DC03** | Límite de media: **≤5 MB** por archivo; tipos seguros (imagen/video). |
| **DC04** | Accesibilidad **WCAG 2.1 AA** como línea base. |
| **DC05** | Seguridad: CSRF, validación de entradas, desinfección HTML, HTTPS en producción. |
| **DC06** | Cuotas IA por usuario/ventana temporal para evitar abuso/costos imprevistos. |
| **DC07** | No reemplaza atención clínica; avisos de responsabilidad y enlaces de ayuda. |

---

> **Trazabilidad mínima (ejemplo):** FR01–FR05 ↔ objetivos de diario/análisis; FR06–FR10 ↔ comunidad; FR11–FR15 ↔ guía y seguridad; LDRxx ↔ entidades persistentes; DCxx ↔ normas técnicas/éticas.
