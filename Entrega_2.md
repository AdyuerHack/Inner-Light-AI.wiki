
# Entregable 2 – Inner Light AI  
## Solution Design + Functionality Preview  
Universidad EAFIT — Ingeniería de Software 2  
2025-1

---

# 1. Architecture & Data

## 1.1 Deployment Diagram  
Este diagrama muestra cómo se despliega el sistema Inner Light AI usando Django como backend, SQLite como base de datos en el MVP y OpenAI para procesamiento emocional.

![Deployment Diagram](sandbox:/mnt/data/b515df06-98e1-41e2-8871-61d53a9926ae.png)

---

## 1.2 Component Diagram  
El siguiente diagrama describe los módulos principales del sistema y sus relaciones. Esta es una versión simplificada previa a la entrega 3.

![Component Diagram](sandbox:/mnt/data/07685a7f-dfd7-4e20-920c-3fd83751dd3c.png)

---

## 1.3 Relational Data Model (RDS)  
El modelo relacional incluye entidades para usuarios, diario emocional, comunidad, chats IA y análisis emocional.

![Data Model](sandbox:/mnt/data/c0e0bd74-b322-4570-af02-ddb8e84f0f99.png)

---

# 2. Mockups (Figma–style UI)
A continuación se presentan los mockups de alta fidelidad generados para el MVP de la entrega 2.

![Mockups Inner Light AI](sandbox:/mnt/data/A_set_of_six_user_interface_mockup_screens_for_an_.png)

---

# 3. Repository

Repositorio oficial:  
https://github.com/AdyuerHack/Inner-Light-AI

## 3.1 requirements.txt

```
django
openai
python-dotenv
pillow
requests
```

## 3.2 Instructions to Run

```
git clone https://github.com/AdyuerHack/Inner-Light-AI.git
cd Inner-Light-AI

python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

export OPENAI_API_KEY="tu_api_key"

python manage.py migrate
python manage.py runserver
```

---

# 4. Video  
Este componente fue omitido por autorización del profesor.

---

# 5. Project Management

## 5.1 Weekly Meetings Summary

### Semana 1  
• Definición del MVP  
• Configuración del proyecto Django  
• Obstáculos: integración OpenAI inicial  

### Semana 2  
• Implementación de diario emocional  
• Integración de análisis emocional  
• Mockups iniciales  
• Obstáculos: diseño UI  

### Semana 3  
• Comunidad anónima + multimedia  
• Chat IA básico  
• Preparación del entregable  

---

## 5.2 Sprint Retrospective

**Continuar:**  
– Arquitectura modular  
– Buen ritmo de commits  
– Documentación constante  

**Comenzar:**  
– Pruebas unitarias  
– Validación de datos en frontend  

**Dejar:**  
– Cambios grandes a mitad del sprint  

---

## 5.3 Requirements Status

| ID | Descripción | Estado |
|----|-------------|--------|
| FR1 | Diario emocional | ✔️ |
| FR2 | Análisis emocional IA | ✔️ |
| FR3 | Meditaciones sugeridas | ✔️ |
| FR4 | Comunidad anónima | ✔️ |
| FR10 | Chat IA | ✔️ |
| FR15 | Publicación multimedia (emojis, imágenes, videos) | ✔️ |
| NFR1 | Seguridad mínima | ✔️ |
| NFR7 | Anonimato | ✔️ |

---

# Fin del Documento