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

## Functional Requirements (FR)

| ID   | Requirement Name               | Description                                                     | Acceptance Criteria                                                                                                                                      | Status         | Tasks                                                                                                                                             | Responsible   |
|------|--------------------------------|-----------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|---------------------------------------------------------------------------------------------------------------------------------------------------|----------------|
| FR1  | Diario emocional                | Registrar emociones y reflexiones diarias.                     | - El usuario escribe una entrada.<br>- La entrada se guarda en BD.<br>- Se listan entradas por fecha.<br>- Confirmación visual tras guardar.            | ✔️ Completed   | - Modelo JournalEntry<br>- Formulario y vistas<br>- Validación de datos<br>- UI estilo Inner Light AI                                             | Adyuer Ojeda |
| FR2  | Análisis emocional IA           | Analizar tono emocional usando OpenAI.                         | - El texto se envía a OpenAI.<br>- Retorna emoción (“triste”, “feliz”, etc.)<br>- Se asocia a la entrada.<br>- Se muestra en la UI.                     | ✔️ Completed   | - Integrar OpenAI<br>- Crear EmotionAnalysis<br>- Endpoint IA<br>- Mostrar la emoción                                                              | Adyuer Ojeda |
| FR3  | Meditaciones guiadas básicas    | Sugerir meditaciones simples según estado emocional.           | - Cada emoción produce una meditación.<br>- Aparece tras guardar diario.<br>- Contiene texto y/o audio.<br>- Flujo coherente.                            | ✔️ Completed   | - Modelo Meditation<br>- Asociación emoción/meditación<br>- Vista de sugerencia<br>- UI espiritual minimalista                                      | Adyuer Ojeda |
| FR4  | Comunidad anónima básica        | Publicaciones anónimas entre usuarios.                         | - El usuario publica sin mostrarse.<br>- Orden cronológico.<br>- Permite texto y emojis.<br>- Feed tipo muro espiritual.                                 | ✔️ Completed   | - Modelo CommunityPost<br>- Feed anónimo<br>- Validación de contenido<br>- UI estilo perfil espiritual                                              | Adyuer Ojeda |
| FR10 | Chat Mentor IA 24/7             | Chat básico con IA mentora.                                    | - Envía mensaje.<br>- IA responde.<br>- Historial guardado.<br>- UI tipo chat fluida.                                                                    | ✔️ Completed   | - Modelo ChatMessage<br>- Servicio OpenAI<br>- Vista de chat<br>- Manejo de prompts                                                               | Adyuer Ojeda |
| FR15 | Multimedia: emojis, imágenes, video | Extensión de comunidad con multimedia.                      | - Permite emojis.<br>- Subida de imágenes.<br>- Videos cortos.<br>- Control de tamaño y formato.                                                        | ✔️ Completed   | - Extender modelo<br>- Manejo de archivos<br>- Validación multimedia<br>- Render multimedia en UI                                                  | Adyuer Ojeda |


## Non-Functional Requirements (NFR)

| ID    | Requirement Name     | Description                                  | Acceptance Criteria                                                                                         | Status         | Tasks                                                                                          | Responsible   |
|-------|-----------------------|----------------------------------------------|-------------------------------------------------------------------------------------------------------------|----------------|------------------------------------------------------------------------------------------------|----------------|
| NFR1  | Seguridad mínima      | Garantizar protección básica de datos.      | - Inputs sanitizados.<br>- No almacenar datos sensibles.<br>- Alias seguro en comunidad.                    | ✔️ Completed   | - Sanitización HTML<br>- Alias anónimo<br>- Validación multimedia                              | Adyuer Ojeda |
| NFR2  | Disponibilidad básica | El sistema debe correr sin fallos locales.  | - Sistema estable.<br>- Manejo de errores adecuado.<br>- Validaciones mínimas.                              | ⚙️ In Progress | - Manejo de excepciones<br>- Validaciones UI/Backend<br>- Logs básicos                         | Adyuer Ojeda |
| NFR7  | Garantizar anonimato  | Proteger identidad del usuario en todo el sistema. | - No rastreable.<br>- IDs protegidos.<br>- Sin metadata sensible en archivos.                           | ✔️ Completed   | - Hash/alias<br>- Filtrado metadata multimedia<br>- Auditoría básica de BD                      | Adyuer Ojeda |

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






