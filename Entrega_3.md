# 🧠 Inner Light AI – MVP Deliverable 3

---

## 1. Architecture & Data

### 1.1 Deployment Diagram

**Inner Light AI – Diagrama de Despliegue**

El diagrama muestra la arquitectura de despliegue del sistema.  
Representa la interacción del usuario con el servidor Django, la base de datos y la API de OpenAI para procesar emociones y generar respuestas personalizadas.

📸 **Deployment Diagram**  

<img width="1228" height="920" alt="image" src="https://github.com/user-attachments/assets/9a80a420-bac7-455a-8690-51a444afa38f" />



### 1.2 Component Diagram

**Inner Light AI – Diagrama de Componentes**

El sistema está compuesto por módulos Django que se comunican con el servicio de IA y la base de datos.  
Cada componente representa una funcionalidad del MVP: diario, chat, comunidad, meditaciones y recordatorios.

📸 **Component Diagram**  
<img width="1050" height="334" alt="image" src="https://github.com/user-attachments/assets/3d518305-1ac7-401a-81bd-a80e9f56e4c4" />




---

### 1.3 Data Model

**Inner Light AI – Relational Data Model (RDS)**

El modelo define las entidades del sistema (usuarios, diario, chat, comunidad, meditaciones, recordatorios, análisis emocional y logs del sistema) y sus relaciones.

📸 **Data Model (RDS)**  
<img width="1292" height="1120" alt="image" src="https://github.com/user-attachments/assets/8182fb12-560f-4c7d-b4c7-a190b8ad5a5d" />



---

## 2. Corporate Image

**Logo:** 

Mandala geométrico con tonos azules, turquesa y ámbar que representa conciencia, equilibrio y serenidad.  

**Slogan:**  
> *Illuminate Your Inner Path.*

**Color Palette:**

| Elemento | Color | Hex |
|-----------|--------|------|
| Fondo principal | Azul cielo | `#4FA3D1` |
| Detalles / acentos | Turquesa | `#48C9B0` |
| Energía / propósito | Ámbar | `#FFB84D` |
| Fondo claro / texto | Blanco | `#FFFFFF` |

📸 **Logo e interfaz del producto**  
<img width="684" height="684" alt="image" src="https://github.com/user-attachments/assets/d53c7fbe-d290-4fca-ab3b-6bcd5963904d" />

---

## 3. Repository

🔗 [https://github.com/AdyuerHack/Inner-Light-AI](https://github.com/AdyuerHack/Inner-Light-AI)

**Desarrollador:**  
👤 *Proyecto individual – Adyuer de Jesús Ojeda Badel*  

**Project Management**

**Backlog:**

<html><head></head><body>
ID | Requirement Name | Description | Acceptance Criteria | Status | Tasks | Responsible
-- | -- | -- | -- | -- | -- | --
FR1 | Diario emocional | Permite registrar emociones y reflexiones diarias. | - El usuario escribe una entrada.- La entrada se guarda en BD.- Se listan entradas por fecha.- Confirmación visual tras guardar. | ✔️ Completado | - Modelo JournalEntry.- Formulario y vistas.- Validación de datos.- UI estilo Inner Light AI. | Adyuer Ojeda
FR2 | Análisis emocional IA | Analiza tono emocional usando OpenAI. | - El texto se envía a OpenAI.- Retorna emoción (“triste", "feliz", etc.)- Se asocia la emoción al diario.- Se muestra en la UI. | ✔️ Completado | - Integrar OpenAI.- Crear EmotionAnalysis.- Endpoint IA.- Mostrar emoción. | Adyuer Ojeda
FR3 | Meditaciones guiadas básicas | Sugiere meditaciones según estado emocional. | - Cada emoción produce una meditación.- Aparece tras guardar diario.- Contiene texto y/o audio.- Flujo coherente. | ✔️ Completado | - Modelo Meditation.- Asociación emoción/meditación.- Vista de sugerencia.- UI espiritual minimalista. | Adyuer Ojeda
FR4 | Comunidad anónima básica | Publicaciones anónimas entre usuarios. | - El usuario publica sin mostrarse.- Se listan en orden temporal.- Permite texto y emojis.- Interface tipo feed. | ✔️ Completado | - Modelo CommunityPost.- Feed anónimo.- Validación de contenido.- UI estilo muro espiritual. | Adyuer Ojeda
FR10 | Chat Mentor IA | Chat básico 24/7 con IA mentora. | - Envía mensaje.- IA responde.- Historial guardado.- UI fluida tipo chat. | ✔️ Completado | - Modelo ChatMessage.- Servicio OpenAI.- Vista de chat.- Manejo de prompts. | Adyuer Ojeda
FR15 | Soporte multimedia (emojis, imágenes, videos) | Extiende FR4 para enviar contenido multimedia. | - Permite emojis.- Permite subir imágenes.- Permite videos cortos.- Control de tamaño y formato. | ✔️ Completado | - Extender modelo.- Manejo de archivos Django.- Validación multimedia.- Render multimedia en UI. | Adyuer Ojeda

</body></html>

What did you do last week?
Instalación de Django, estructura base del proyecto y creación del módulo Journal.

What are you going to do this week?
Conexión a la API de OpenAI.

Are there any obstacles in the way?
El enfoque de la app

Retrospective

Categoría   Reflexión
✅ Continuar  Mantener enfoque modular y claridad del código.
🚀 Comenzar  Mejorar la disciplina y la gestión del tiempo.
⛔ clarificar enfoque nicho de la app






