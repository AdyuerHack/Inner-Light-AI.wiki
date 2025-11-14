
# Entregable 2 – Inner Light AI  
## Solution Design + Functionality Preview  
Universidad EAFIT — Proyecto Integrador 1 
2025-1

---

# 1. Architecture & Data

## 1.1 Deployment Diagram  
Este diagrama muestra cómo se despliega el sistema Inner Light AI usando Django como backend, SQLite como base de datos en el MVP y OpenAI para procesamiento emocional.

<img width="1228" height="920" alt="b515df06-98e1-41e2-8871-61d53a9926ae (1)" src="https://github.com/user-attachments/assets/df23d4ce-41e8-48d5-a095-23cdf6dcde25" />


---

## 1.2 Component Diagram  
El siguiente diagrama describe los módulos principales del sistema y sus relaciones. Esta es una versión simplificada previa a la entrega 3.

<img width="1050" height="334" alt="07685a7f-dfd7-4e20-920c-3fd83751dd3c (2)" src="https://github.com/user-attachments/assets/f002ee5f-37d4-4f50-9889-a0687f1dd93a" />



---

## 1.3 Relational Data Model (RDS)  
El modelo relacional incluye entidades para usuarios, diario emocional, comunidad, chats IA y análisis emocional.

<img width="1292" height="1120" alt="c0e0bd74-b322-4570-af02-ddb8e84f0f99 (1)" src="https://github.com/user-attachments/assets/bd6df2cc-26fb-41cd-88a5-a09cd9ec7d43" />


---

# 2. Mockups (Figma–style UI)
A continuación se presentan los mockups de alta fidelidad generados para el MVP de la entrega 2.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/bd369126-646b-4402-b4cc-42918f7bcdca" />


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
📂 5. Project Management

(Versión lista para tu Wiki — puedes copiar/pegar tal cual)

5.1 Weekly Meetings Record

A continuación se presenta el registro semanal de actividades individuales siguiendo las preguntas guía:
¿Qué hice la semana pasada?
¿Qué haré esta semana?
¿Hay algún obstáculo en el camino?

Semana 1

¿Qué hice la semana pasada?

Definición del MVP inicial del proyecto.

Elaboración del modelo de requisitos funcionales y no funcionales.

Configuración del proyecto base en Django e integración inicial con OpenAI.

¿Qué voy a hacer esta semana?

Implementar el módulo del Diario Emocional (FR1).

Configurar la base de datos SQLite y los modelos iniciales.

Obstáculos:

Curva de adaptación al uso de OpenAI API desde Django.

Semana 2

¿Qué hice la semana pasada?

Implementación del CRUD de diario emocional.

Integración del análisis de sentimiento con OpenAI (FR2).

Creación del módulo de meditaciones básicas sugeridas (FR3).

Inicio del diseño de mockups en estilo Figma.

¿Qué voy a hacer esta semana?

Construcción del módulo de Comunidad Anónima (FR4).

Implementación del chat IA básico 24/7 (FR10).

Ajustes de UI y navegación general del sistema.

Obstáculos:

Organización del diseño visual para mantener una estética coherente.

Semana 3

¿Qué hice la semana pasada?

Finalización del módulo Comunidad Anónima incluyendo soporte para emojis, imágenes y videos (FR15).

Refinación del módulo del Chat IA.

Integración de mockups finales y documentación técnica de arquitectura.

¿Qué voy a hacer esta semana?

Preparación del entregable 2 (documentación, diagramas y mockups).

Ajustes finales al repositorio y estructura del proyecto.

Obstáculos:

Mantener coherencia entre el diseño visual, arquitectura y alcance del MVP previo a la Entrega 3.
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
| FR4 | Comunidad anónima | ✔️ |
| FR15 | Publicación multimedia (emojis, imágenes, videos) | ✔️ |
| NFR1 | Seguridad mínima | ✔️ |
| NFR7 | Anonimato | ✔️ |

---

# Fin del Documento