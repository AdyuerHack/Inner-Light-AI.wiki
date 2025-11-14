# Deliverable 4 – Inner Light AI  
Proyecto Integrador 1 – Universidad EAFIT  
Autor: Adyuer de Jesús Ojeda Badel  

---

# 1. Project Requirements

| Requirement identifier | Requirement Description | Developed (Yes / No) | Sprint |
|------------------------|-------------------------|-----------------------|--------|
| FR01 | El sistema permitirá crear, listar y eliminar entradas de diario. | Yes | Sprint 1 |
| FR02 | El sistema almacenará la fecha/hora de cada entrada. | Yes | Sprint 1 |
| FR03 | Análisis de sentimientos y patrones con DeepSeek, guardados en JSON. | Yes | Sprint 2 |
| FR04 | Mostrar al usuario el último análisis disponible. | Yes | Sprint 2 |
| FR05 | Meditaciones guiadas simples (texto/audio corto). | Yes | Sprint 2 |
| FR06 | Recordatorios configurables. | No | — |
| FR07 | Comunidad anónima con posts de texto/imagen. | Yes | Sprint 3 |
| FR08 | Reacciones en posts. | Partial | Sprint 3 |
| FR09 | Comentarios encadenados por post. | No | — |
| FR10 | Chat IA 24/7 limitado con disclaimers. | Yes | Sprint 3 |
| FR11 | Emparejamiento con mentores pares. | No | — |
| FR12 | Mapa visual de progreso. | No | — |
| FR13 | Música/sonidos terapéuticos. | No | — |
| FR14 | Validación de archivos (tipo y tamaño ≤5 MB). | Yes | Sprint 3 |
| FR15 | Estadísticas agregadas. | Partial | Sprint 3 |
| FR16 | Encuestas rápidas. | No | — |
| FR17 | Personalización de estilo IA y UI. | Partial | Sprint 2 |
| FR18 | Manejo de errores de API. | Yes | Sprint 2 |
| FR19 | Impedir exposición de PII en comunidad. | Yes | Sprint 3 |
| FR20 | Cerrar sesión y limpiar estado. | Yes | Sprint 1 |

---

# 2. System Design

## 2.1 Deployment View
<img width="2464" height="1920" alt="image" src="https://github.com/user-attachments/assets/816ac723-d8ba-48e6-b2e5-40a37533f7a2" />



## 2.2 Component Diagram
<img width="3668" height="4560" alt="image" src="https://github.com/user-attachments/assets/54e2729c-df8c-470d-afaf-7849a0fd1a56" />


## 2.3 Data Model
<img width="3980" height="1800" alt="image" src="https://github.com/user-attachments/assets/d6865ecc-8f58-49cc-88b0-4a1049de77ca" />


---

# 3. Usability analysis

| Comment / Observation | Possible improvement action | Improvement implementation (Yes / No) |
|-----------------------|-----------------------------|----------------------------------------|
| El botón “Run analysis” no es muy visible tras crear una entrada. | Resaltar el botón y agregar un mensaje de éxito. | No |
| Mensajes técnicos al subir medios en la comunidad. | Cambiar mensajes a un formato más amigable. | Yes |
| Usuarios no entienden inmediatamente que los posts son anónimos. | Añadir un texto aclaratorio bajo el campo de publicación. | Yes |
| Chat IA pequeño en desktop. | Ampliar el modal y añadir auto-scroll. | No |
| Estadísticas sin visualización gráfica. | Agregar barras o gráficos simples. | No |

### Párrafo analítico

En términos generales, la evaluación de usabilidad del MVP de *Inner Light AI* evidenció que la solución es funcional y comprensible para usuarios novatos, pero aún requiere mejoras en aspectos de visibilidad, retroalimentación y claridad de la interfaz. Los usuarios lograron completar tareas clave sin bloqueos críticos, lo que indica una curva de aprendizaje baja. Sin embargo, surgieron dificultades en la localización de botones específicos y en la interpretación de mensajes técnicos, lo cual abre oportunidades para mejorar consistencia y jerarquía visual. También se evidenció la necesidad de feedback inmediato más claro, especialmente en el módulo de análisis y en la comunidad. Estas observaciones sirven como base para una versión futura mucho más pulida del sistema.

---

# 4. Repository

El repositorio oficial contiene:
- Código organizado por módulos.
- Commits trazables a los requisitos del entregable.
- README con instrucciones claras de instalación y ejecución.

### Instalación

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Ejecución

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
```

---

# 5. Video

El video se presenta en YouTube con una duración de 4–5 minutos.  
Incluye:
1. Pitch del proyecto  
2. Demostración del MVP  
3. Opinión del Product Owner / usuarios  

https://vimeo.com/1136803252/76186c04db

---

# 6. Project Management

## 6.1 Backlog

| ID | Requirement | Acceptance Criteria | Status | Tasks | Responsible |
|----|-------------|--------------------|--------|--------|-------------|
| FR03 | Análisis de sentimientos | Dado un texto, cuando se envía a IA, entonces retorna JSON válido y se almacena. | Done | API, parsing, guardado | Adyuer |
| FR04 | Mostrar análisis | Dado análisis previo, cuando abre el diario, entonces ve el resumen. | Done | UI, vista, integración | Adyuer |
| FR05 | Meditaciones | Dado panel, cuando selecciona meditación, entonces puede reproducirla o leerla. | Done | Modelo, UI, contenido | Adyuer |
| FR10 | Chat IA 24/7 | Dado un mensaje, cuando consulta, entonces recibe respuesta con límites. | Done | UI chat, DeepSeek, límites | Adyuer |

---

## 6.2 Weekly Meetings

### Semana 1
**Hecho:** Diario básico, estructura del proyecto.  
**Esta semana:** Integrar DeepSeek.  
**Obstáculos:** API y formato JSON.

### Semana 2
**Hecho:** Integración análisis completada.  
**Esta semana:** Meditaciones + Chat.  
**Obstáculos:** Archivos de audio.

### Semana 3
**Hecho:** Chat IA y meditaciones.  
**Esta semana:** Pulido y pruebas.  
**Obstáculos:** Límite de tokens estable.

---

## 6.3 Retrospective

### Continuar haciendo
- Commits claros.
- Modularidad por componentes.
- Pruebas rápidas con usuarios.

### Empezar a hacer
- Pruebas automatizadas.
- Diagramar UI antes de implementarla.
- Sesiones de retroalimentación más frecuentes.

### Dejar de hacer
- Mensajes técnicos al usuario.
- Retrasar diseño visual.
- Acumular tareas de frontend.

---

# 7. Sprint Review

### 1. Pitch
Presentación del concepto Inner Light AI: mentor emocional 24/7, análisis de diario con IA, meditaciones guiadas y chat inteligente.

### 2. Demo del MVP
- Creación y análisis de entradas con DeepSeek.  
- Visualización del resumen emocional.  
- Meditaciones guiadas texto/audio.  
- Chat IA funcional con límites de seguridad.  

### 3. Requisitos de mayor valor
- FR03, FR04, FR05, FR10.

---

Fin del documento.