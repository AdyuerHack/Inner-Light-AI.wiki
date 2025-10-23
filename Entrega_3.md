# 🧠 Inner Light AI – MVP Deliverable 3

---

## 1. Architecture & Data

### 1.1 Deployment Diagram

**Inner Light AI – Diagrama de Despliegue**

El diagrama muestra la arquitectura de despliegue del sistema.  
Representa la interacción del usuario con el servidor Django, la base de datos y la API de OpenAI para procesar emociones y generar respuestas personalizadas.

📸 **Deployment Diagram**  
<img width="3720" height="2752" alt="image" src="https://github.com/user-attachments/assets/bb2271f1-ee72-4b80-9e4c-241f28b7692b" />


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


**Project Management**

What did you do last week?
Instalación de Django, estructura base del proyecto y creación del módulo Journal.

What are you going to do this week?
Conexión a la API de OpenAI.

Are there any obstacles in the way?

Retrospective

Categoría   Reflexión
✅ Continuar  Mantener enfoque modular y claridad del código.
🚀 Comenzar  Mejorar la disciplina y la gestión del tiempo.
⛔ Dejar de hacer  Dejar de procrastinar.
Procrastinación crónica.

