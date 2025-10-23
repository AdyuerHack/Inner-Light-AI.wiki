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

**Ejecución:**
```bash
git clone https://github.com/AdyuerHack/Inner-Light-AI.git
cd Inner-Light-AI
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py runserver




