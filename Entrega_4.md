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
<img width="1688" height="1320" alt="image" src="https://github.com/user-attachments/assets/40a80ec6-ade4-4f4b-b710-7a96d8ef15d6" />

link:https://drive.google.com/file/d/1C9B0TNUqFuJcZ7nHARXLkLeeygzUyYKH/view?usp=drive_link


## 2.2 Component Diagram  
<img width="2260" height="2804" alt="image" src="https://github.com/user-attachments/assets/193dfd74-8f2f-4963-8e8b-75d2b4ce5eeb" />

link:https://drive.google.com/file/d/1-ke_D4nmFKxQJdKYHIuUFERmCocaFxDV/view?usp=drive_link


## 2.3 Data Model  
<img width="1804" height="840" alt="image" src="https://github.com/user-attachments/assets/c2b84918-7f3b-47f9-ad11-0e0ac3c0facf" />

https://drive.google.com/file/d/12bdocRTog8NvDVBREc105-bw6YO20SHX/view?usp=drive_link


---

# 3. Usability analysis

| Comment / Observation | Possible improvement action | Improvement implementation (Yes / No) |
|-----------------------|-----------------------------|----------------------------------------|
| El botón “Run analysis” no es muy visible tras crear una entrada. | Resaltar el botón y agregar un mensaje de éxito. | No |
| Mensajes técnicos al subir medios en la comunidad. | Cambiar mensajes a un formato más amigable. | Yes |
| Usuarios no entienden inmediatamente que los posts son anónimos. | Añadir un texto aclaratorio bajo el campo de publicación. | Yes |
| Chat IA pequeño en desktop. | Ampliar el modal y añadir auto-scroll. | No |
| Estadísticas sin visualización gráfica. | Agregar barras o gráficos simples. | No |

### Párrafo analítico (versión concisa y académica)

La evaluación de usabilidad del MVP de *Inner Light AI* evidenció que, aunque la plataforma permite completar las tareas principales sin fricción, persisten oportunidades claras de mejora relacionadas con la visibilidad de acciones clave, la claridad de los mensajes de retroalimentación y la presentación visual de la información. La experiencia general demuestra que el sistema es funcional, pero la interacción puede optimizarse mediante un diseño más intuitivo, mensajes más comprensibles y una mayor coherencia visual en el flujo de uso.

---

# 4. Repository

El repositorio oficial contiene:
- Código modular y organizado.  
- Commits trazados a requisitos funcionales.  
- README y requirements.txt en la raíz del repositorio.  

### Instalación:se espesifica en el readme

---

# 5. Video

El video del entregable se encuentra en:  
🔗 https://vimeo.com/1136803252/76186c04db

Incluye:  
1. Pitch del proyecto  
2. Demostración del MVP  
3. Retroalimentación de usuarios  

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
- **Hecho:** Diario básico, estructura del proyecto.  
- **Esta semana:** Integrar DeepSeek.  
- **Obstáculos:** Formato de respuestas de API.

### Semana 2
- **Hecho:** Integración completa de análisis.  
- **Esta semana:** Meditaciones y chat IA.  
- **Obstáculos:** Gestión de archivos de audio.

### Semana 3
- **Hecho:** Chat IA funcional y meditaciones.  
- **Esta semana:** Pulido final del MVP.  
- **Obstáculos:** Ajuste de límites de tokens.

---

## 6.3 Retrospective

### Continuar haciendo
- Commits claros y trazables.  
- Estructura modular por componentes.  
- Validación temprana con usuarios.

### Empezar a hacer
- Pruebas automatizadas básicas.  
- Bocetos UI antes de desarrollar.  
- Sesiones frecuentes de retroalimentación.

### Dejar de hacer
- Mensajes técnicos al usuario.  
- Acumular trabajo visual al final.  
- Desarrollar sin validar flujos previamente.

---

# 7. Sprint Review

### 1. Pitch
Inner Light AI es un mentor emocional inteligente que combina análisis de diario, meditaciones guiadas y un chat 24/7 para apoyar al usuario en su bienestar emocional de forma accesible y privada.

### 2. Demo del MVP
- Creación de entradas y análisis con DeepSeek.  
- Vista de resumen emocional.  
- Reproducción de meditaciones.  
- Chat IA funcional con límites de seguridad.

### 3. Requisitos de mayor valor desarrollados
- FR03  
- FR04  
- FR05  
- FR10  

---

Fin del documento.