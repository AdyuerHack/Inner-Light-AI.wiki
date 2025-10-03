
---

## 🔁 Flujo General (Mermaid)

```mermaid
sequenceDiagram
  actor U as Usuario
  participant W as Web (Django)
  participant S as OpenAI API
  participant DB as Base de Datos

  U->>W: Escribe entrada en diario
  W->>DB: Guarda JournalEntry
  U->>W: Solicita análisis
  W->>S: Envía texto (prompt)
  S-->>W: Respuesta con label/score/tone
  W->>DB: Actualiza entrada
  W-->>U: Muestra sentimiento + sugerencia
