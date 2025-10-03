# 🏗️ Arquitectura del Proyecto – Inner Light AI

Este documento describe la arquitectura técnica del prototipo **Inner Light AI**, pensado para completarse en 2 meses, con énfasis en **Django**, **HTML/CSS**, y la integración con la **API de OpenAI**.

---

## 🔹 Stack Tecnológico

- **Django 5.x (Python 3.11+)** – backend, rutas, autenticación, ORM.
- **Django Templates + Tailwind CSS** – interfaz rápida y limpia.
- **HTMX** – interacciones dinámicas sin necesidad de SPA.
- **PostgreSQL** (producción) / **SQLite** (desarrollo).
- **OpenAI API** – análisis de sentimientos y chat mentor.
- **Whitenoise** – servir archivos estáticos en despliegue sencillo.
- *(Opcional)* **Celery + Redis** – tareas en background (recordatorios, análisis).

---

## 🧩 Módulos del Sistema

1. **Usuarios y Perfiles**
   - Registro e inicio de sesión con Django.
   - Alias anónimo para comunidad (NFR7).

2. **Diario Emocional**
   - CRUD de entradas.
   - Auto-guardado.
   - Análisis de sentimientos vía API de OpenAI.

3. **Meditaciones Guiadas**
   - Catálogo mínimo de audios/textos.
   - Sugerencias basadas en estado emocional.

4. **Comunidad Anónima**
   - Publicaciones sin nombre real.
   - Reportes de contenido inapropiado.
   - Moderación básica.

5. **Chat Mentor IA**
   - Interacción 24/7 con IA empática.
   - Límite de turnos diarios en MVP.

6. **Recordatorios**
   - Configuración de hábitos (ej. escribir diario).
   - Notificaciones por email o en app.

7. **Progreso y Estadísticas**
   - Gráficas con evolución de emociones y hábitos.
   - Uso de Chart.js u otra librería simple.

---

## 🗃️ Modelo de Datos (simplificado)

