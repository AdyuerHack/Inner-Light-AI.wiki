<p data-start="0" data-end="327">Perfecto, Adyuer 🙌<br data-start="19" data-end="22">
Aquí tienes el <strong data-start="37" data-end="65">formato completo y final</strong> del documento <strong data-start="80" data-end="99">Entrega3-MVP.md</strong>, con todos los apartados de la plantilla (1 a 6), tus diagramas integrados y los espacios para insertar tus imágenes o diagramas generados.<br data-start="239" data-end="242">
Todo está en <strong data-start="255" data-end="324">Markdown listo para copiar y pegar directamente en tu GitHub Wiki</strong>.</p>
<hr data-start="329" data-end="332">
<h1 data-start="334" data-end="373">🧠 Inner Light AI – MVP Deliverable 3</h1>
<hr data-start="375" data-end="378">
<h2 data-start="380" data-end="405">1. Architecture &amp; Data</h2>
<h3 data-start="407" data-end="433">1.1 Deployment Diagram</h3>
<p data-start="435" data-end="478"><strong data-start="435" data-end="478">Inner Light AI – Diagrama de Despliegue</strong></p>
<p data-start="480" data-end="703">El diagrama muestra la arquitectura de despliegue del sistema.<br data-start="542" data-end="545">
Representa la interacción del usuario con el servidor Django, la base de datos y la API de OpenAI para procesar emociones y generar respuestas personalizadas.</p>
<pre class="overflow-visible!" data-start="705" data-end="1469"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-plantuml"><span>@startuml
title Inner Light AI – Diagrama de Despliegue (Django + OpenAI)

node "Usuario (Cliente Web)" as Usuario {
  artifact "Navegador Web\nHTML / CSS / JS" as Navegador
}

node "Servidor Django" as Django {
  artifact "Aplicación Web\nFramework: Django 5.x (Python)\nMódulos: users, journal, ai_chat, community, meditations" as App
}

node "Base de Datos\n(SQLite / PostgreSQL)" as DB {
  database "Datos del Diario y Usuarios Anónimos" as Datos
}

node "API de OpenAI" as OpenAI {
  artifact "Endpoint: /v1/chat/completions\nProcesa emociones y genera respuestas IA" as API
}

Usuario --&gt; Django : HTTPS (formularios, chat, comunidad)
Django --&gt; OpenAI : HTTPS (JSON – Envío de texto emocional)
Django --&gt; DB : ORM (Lectura/Escritura)
@enduml
</span></code></div></div></pre>
<p data-start="1471" data-end="1652">📸 <em data-start="1474" data-end="1593">(Agrega aquí la imagen exportada de tu diagrama en formato <code data-start="1534" data-end="1540">.png</code> o <code data-start="1543" data-end="1549">.svg</code> si la tienes en lugar del código PlantUML)</em><br data-start="1593" data-end="1596">
<code data-start="1596" data-end="1652">![Deployment Diagram](ruta/a/tu/imagen_deployment.png)</code></p>
<hr data-start="1654" data-end="1657">
<h3 data-start="1659" data-end="1684">1.2 Component Diagram</h3>
<p data-start="1686" data-end="1730"><strong data-start="1686" data-end="1730">Inner Light AI – Diagrama de Componentes</strong></p>
<p data-start="1732" data-end="1946">El sistema está compuesto por módulos Django que se comunican con el servicio de IA y la base de datos.<br data-start="1835" data-end="1838">
Cada componente representa una funcionalidad del MVP: diario, chat, comunidad, meditaciones y recordatorios.</p>
<pre class="overflow-visible!" data-start="1948" data-end="3481"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-plantuml"><span>@startuml
title Inner Light AI – Diagrama de Componentes (Django + OpenAI)

package "Inner Light AI System (Django)" {

  [Core] as Core
  [Users] as Users
  [Journal] as Journal
  [AI_Chat] as AIChat
  [Community] as Community
  [Meditations] as Meditations
  [Reminders] as Reminders
  [OpenAI_Service] as OpenAIService
  [Analytics (Futuro)] as Analytics

  database "Base de Datos\n(SQLite / PostgreSQL)" as DB
  cloud "API de OpenAI\n(Procesamiento IA)" as OpenAI

  Core --&gt; Users : Configura seguridad y autenticación
  Users &lt;.. Journal : Identificación de usuario
  Users &lt;.. AIChat : Sesiones de usuario
  Users &lt;.. Community : Anonimato de publicaciones
  Users &lt;.. Reminders : Recordatorios personalizados
  Users &lt;.. Meditations : Acceso personalizado (opcional)

  Journal --&gt; OpenAIService : Envía textos emocionales
  AIChat --&gt; OpenAIService : Envía mensajes del chat
  OpenAIService --&gt; OpenAI : Llama al endpoint /v1/chat/completions

  Journal --&gt; DB : Guarda emociones y reflexiones
  AIChat --&gt; DB : Guarda historial resumido
  Community --&gt; DB : Guarda publicaciones anónimas
  Meditations --&gt; DB : Guarda metadatos de contenido
  Reminders --&gt; DB : Guarda recordatorios

  Core --&gt; DB : Logs y configuraciones
  Analytics ..&gt; DB : Lectura de datos emocionales (futuro)
  Analytics ..&gt; Journal : Recibe emociones analizadas
  Analytics ..&gt; AIChat : Recibe conversaciones procesadas
}

note bottom of Analytics
Módulo futuro para analizar patrones
emocionales de manera anónima.
end note
@enduml
</span></code></div></div></pre>
<p data-start="3483" data-end="3619">📸 <em data-start="3486" data-end="3562">(Agrega aquí la imagen exportada del diagrama de componentes si la tienes)</em><br data-start="3562" data-end="3565">
<code data-start="3565" data-end="3619">![Component Diagram](ruta/a/tu/imagen_component.png)</code></p>
<hr data-start="3621" data-end="3624">
<h3 data-start="3626" data-end="3644">1.3 Data Model</h3>
<p data-start="3646" data-end="3694"><strong data-start="3646" data-end="3694">Inner Light AI – Relational Data Model (RDS)</strong></p>
<p data-start="3696" data-end="3860">El modelo define las entidades del sistema (usuarios, diario, chat, comunidad, meditaciones, recordatorios, análisis emocional y logs del sistema) y sus relaciones.</p>
<pre class="overflow-visible!" data-start="3862" data-end="5532"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-plantuml"><span>@startuml
title Inner Light AI – Relational Data Model (RDS)

entity "User" as User {
  * user_id : UUID &lt;&lt;PK&gt;&gt;
  --
  alias : varchar(50)
  created_at : datetime
  is_anonymous : boolean
}

entity "Journal" as Journal {
  * journal_id : UUID &lt;&lt;PK&gt;&gt;
  --
  entry_text : text
  emotion_label : varchar(50)
  ai_response : text
  created_at : datetime
  user_id : UUID &lt;&lt;FK&gt;&gt;
}

entity "AI_Chat" as AIChat {
  * chat_id : UUID &lt;&lt;PK&gt;&gt;
  --
  message : text
  ai_reply : text
  timestamp : datetime
  user_id : UUID &lt;&lt;FK&gt;&gt;
}

entity "Community_Post" as Community {
  * post_id : UUID &lt;&lt;PK&gt;&gt;
  --
  content : text
  created_at : datetime
  likes : int
  user_id : UUID &lt;&lt;FK&gt;&gt;
}

entity "Meditation" as Meditation {
  * meditation_id : UUID &lt;&lt;PK&gt;&gt;
  --
  title : varchar(100)
  type : varchar(50)
  file_path : varchar(200)
  duration : int
}

entity "Reminder" as Reminder {
  * reminder_id : UUID &lt;&lt;PK&gt;&gt;
  --
  text : varchar(255)
  schedule_time : datetime
  status : varchar(20)
  user_id : UUID &lt;&lt;FK&gt;&gt;
}

entity "EmotionAnalysis" as EmotionAnalysis {
  * analysis_id : UUID &lt;&lt;PK&gt;&gt;
  --
  dominant_emotion : varchar(50)
  intensity_score : float
  created_at : datetime
  user_id : UUID &lt;&lt;FK&gt;&gt;
}

entity "SystemLog" as SystemLog {
  * log_id : UUID &lt;&lt;PK&gt;&gt;
  --
  level : varchar(20)
  message : text
  timestamp : datetime
}

User ||--o{ Journal : "1:N"
User ||--o{ AIChat : "1:N"
User ||--o{ Community : "1:N"
User ||--o{ Reminder : "1:N"
User ||--o{ EmotionAnalysis : "1:N"

Journal ||--|| EmotionAnalysis : "1:1 (análisis emocional)"
AIChat }o--o{ EmotionAnalysis : "N:N (futuro correlación IA)"

SystemLog }o--|| User : "N:1 (logs del sistema)"
@enduml
</span></code></div></div></pre>
<p data-start="5534" data-end="5651">📸 <em data-start="5537" data-end="5607">(Agrega aquí la imagen exportada del modelo relacional si la tienes)</em><br data-start="5607" data-end="5610">
<code data-start="5610" data-end="5651">![Data Model](ruta/a/tu/imagen_rds.png)</code></p>
<hr data-start="5653" data-end="5656">
<h2 data-start="5658" data-end="5679">2. Corporate Image</h2>
<p data-start="5681" data-end="5799"><strong data-start="5681" data-end="5690">Logo:</strong><br data-start="5690" data-end="5693">
Mandala geométrico con tonos azules, turquesa y ámbar que representa conciencia, equilibrio y serenidad.</p>
<p data-start="5801" data-end="5814"><strong data-start="5801" data-end="5812">Slogan:</strong></p>
<blockquote data-start="5815" data-end="5846">
<p data-start="5817" data-end="5846"><em data-start="5817" data-end="5846">Illuminate Your Inner Path.</em></p>
</blockquote>
<p data-start="5848" data-end="5866"><strong data-start="5848" data-end="5866">Color Palette:</strong></p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Elemento | Color | Hex
-- | -- | --
Fondo principal | Azul cielo | #4FA3D1
Detalles / acentos | Turquesa | #48C9B0
Energía / propósito | Ámbar | #FFB84D
Fondo claro / texto | Blanco | #FFFFFF

</div></div>
<hr data-start="8547" data-end="8550">
<h2 data-start="8552" data-end="8571">6. Sprint Review</h2>
<p data-start="8573" data-end="8750"><strong data-start="8573" data-end="8599">Estado actual del MVP:</strong><br data-start="8599" data-end="8602">
Solo el módulo <strong data-start="8617" data-end="8628">Journal</strong> está completamente funcional.<br data-start="8658" data-end="8661">
Permite registrar entradas emocionales y generar respuestas analíticas mediante OpenAI.</p>
<p data-start="8752" data-end="8874"><strong data-start="8752" data-end="8772">Valor entregado:</strong><br data-start="8772" data-end="8775">
El diario permite al usuario expresarse libremente, recibiendo acompañamiento emocional empático.</p>
<p data-start="8876" data-end="8897"><strong data-start="8876" data-end="8895">Próximos pasos:</strong></p>
<ul data-start="8898" data-end="9014">
<li data-start="8898" data-end="8926">
<p data-start="8900" data-end="8926">Integrar Chat IA (FR10).</p>
</li>
<li data-start="8927" data-end="8964">
<p data-start="8929" data-end="8964">Añadir anonimato completo (NFR7).</p>
</li>
<li data-start="8965" data-end="9014">
<p data-start="8967" data-end="9014">Mejorar interfaz visual y agregar meditaciones.</p></li></ul>