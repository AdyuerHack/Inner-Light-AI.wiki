# 🧠 Inner Light AI – MVP Deliverable 3

---

## 1. Architecture & Data

### 1.1 Deployment Diagram

**Inner Light AI – Diagrama de Despliegue**

El diagrama muestra la arquitectura de despliegue del sistema.  
Representa la interacción del usuario con el servidor Django, la base de datos y la API de OpenAI para procesar emociones y generar respuestas personalizadas.

📸 **Deployment Diagram**  
![Deployment Diagram](innerlight_deployment.png)

---

### 1.2 Component Diagram

**Inner Light AI – Diagrama de Componentes**

El sistema está compuesto por módulos Django que se comunican con el servicio de IA y la base de datos.  
Cada componente representa una funcionalidad del MVP: diario, chat, comunidad, meditaciones y recordatorios.

📸 **Component Diagram**  
![Component Diagram](innerlight_component.png)

---

### 1.3 Data Model

**Inner Light AI – Relational Data Model (RDS)**

El modelo define las entidades del sistema (usuarios, diario, chat, comunidad, meditaciones, recordatorios, análisis emocional y logs del sistema) y sus relaciones.

📸 **Data Model (RDS)**  
![Data Model](innerlight_rds.png)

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
![Logo Inner Light AI](logo_innerlight.png)  
![UI Screenshot](interfaz_innerlight.png)

---

## 3. Repository

🔗 [https://github.com/AdyuerHack/Inner-Light-AI](https://github.com/AdyuerHack/Inner-Light-AI)

**Desarrollador:**  
👤 *Proyecto individual – Adyuer de Jesús Ojeda Badel*  

**Ejecución:**
```bash
git clone https://github.com/AdyuerHack/Inner-Light-AI.git
cd Inner-Light-AI
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py runserver


<h2 data-start="2426" data-end="2450">4. Project Management</h2>
<h3 data-start="2452" data-end="2475">4.1 Weekly Meetings</h3>
<p data-start="2477" data-end="2509"><strong data-start="2477" data-end="2509">Sprint 1 – Registro personal</strong></p>
<ul data-start="2511" data-end="2770">
<li data-start="2511" data-end="2630">
<p data-start="2513" data-end="2630"><strong data-start="2513" data-end="2543">What did you do last week?</strong> Instalación de Django, estructura base del proyecto y creación del módulo <em data-start="2618" data-end="2627">Journal</em>.</p>
</li>
<li data-start="2631" data-end="2703">
<p data-start="2633" data-end="2703"><strong data-start="2633" data-end="2672">What are you going to do this week?</strong> Conexión a la API de OpenAI.</p>
</li>
<li data-start="2704" data-end="2770">
<p data-start="2706" data-end="2770"><strong data-start="2706" data-end="2745">Are there any obstacles in the way?</strong> Procrastinación crónica.</p>
</li>
</ul>
<hr data-start="2772" data-end="2775">
<h3 data-start="2777" data-end="2798">4.2 Retrospective</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Categoría | Reflexión
-- | --
✅ Continuar | Mantener enfoque modular y claridad del código.
🚀 Comenzar | Mejorar la disciplina y la gestión del tiempo.
⛔ Dejar de hacer | Dejar de procrastinar.

</div></div>
