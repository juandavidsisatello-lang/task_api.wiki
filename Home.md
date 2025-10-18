# 🧠 Proyecto: API de Tareas con FastAPI (Arquitectura Limpia)

## 📋 Descripción General
Este proyecto es una **API REST** desarrollada en **Python con FastAPI**, siguiendo los principios de la **Arquitectura Limpia**.  
El objetivo es permitir la gestión de tareas (crear, listar, actualizar y eliminar) de manera organizada, separando la lógica de negocio de la infraestructura.

---

## ⚙️ Estructura del Proyecto

</code></pre>
<p>task_api/<br>
│<br>
├── app/<br>
│   ├── main.py                # Punto de entrada principal de la API<br>
│   ├── routers/<br>
│   │   └── tasks.py           # Rutas y endpoints de tareas<br>
│   ├── models/<br>
│   │   └── task.py            # Definición del modelo de datos<br>
│   ├── services/<br>
│   │   └── task_service.py    # Lógica de negocio<br>
│   ├── database.py            # Conexión a base de datos (si aplica)<br>
│   └── <strong>init</strong>.py<br>
│<br>
├── requirements.txt           # Dependencias del proyecto<br>
├── README.md                  # Descripción general<br>
└── .gitignore                 # Archivos ignorados por Git</p>
<pre><code>
---

## 🚀 Instalación y Ejecución

### 1️⃣ Clonar el repositorio
```bash
git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
</code></pre>
<h3>2️⃣ Entrar a la carpeta del proyecto</h3>
<pre><code class="language-bash">cd task_api
</code></pre>
<h3>3️⃣ Crear un entorno virtual</h3>
<pre><code class="language-bash">python -m venv venv
</code></pre>
<h3>4️⃣ Activar el entorno virtual</h3>
<ul>
<li>
<p>En <strong>Windows PowerShell</strong>:</p>
<pre><code class="language-bash">venv\Scripts\activate
</code></pre>
</li>
</ul>
<h3>5️⃣ Instalar dependencias</h3>
<pre><code class="language-bash">pip install -r requirements.txt
</code></pre>
<h3>6️⃣ Ejecutar el servidor FastAPI</h3>
<pre><code class="language-bash">uvicorn app.main:app --reload
</code></pre>
<p>📍 Luego abre tu navegador en<br>
👉 <strong><a href="http://127.0.0.1:8000/docs">http://127.0.0.1:8000/docs</a></strong><br>
para ver la documentación interactiva de la API (Swagger UI).</p>
<hr>
<h2>🧩 Endpoints Principales</h2>

Método | Endpoint | Descripción
-- | -- | --
GET | /tasks | Lista todas las tareas
POST | /tasks | Crea una nueva tarea
GET | /tasks/{id} | Obtiene una tarea por su ID
PUT | /tasks/{id} | Actualiza una tarea existente
DELETE | /tasks/{id} | Elimina una tarea


<hr>
<h2>🧱 Arquitectura Limpia</h2>
<p>La aplicación sigue los principios de <strong>Clean Architecture</strong>:</p>
<ul>
<li>
<p><strong>Routers (Presentación):</strong> define los endpoints.</p>
</li>
<li>
<p><strong>Services (Dominio):</strong> maneja la lógica de negocio.</p>
</li>
<li>
<p><strong>Models (Entidades):</strong> estructura los datos.</p>
</li>
<li>
<p><strong>Database (Infraestructura):</strong> conexión y operaciones con la base de datos.</p>
</li>
</ul>
<p>Esto facilita mantener y escalar el sistema sin afectar otras capas.</p>
<hr>
<h2>🧑‍💻 Tecnologías Utilizadas</h2>
<ul>
<li>
<p><strong>Python 3.12+</strong></p>
</li>
<li>
<p><strong>FastAPI</strong></p>
</li>
<li>
<p><strong>Uvicorn</strong></p>
</li>
<li>
<p><strong>Pydantic</strong></p>
</li>
<li>
<p><strong>Git / GitHub</strong></p>
</li>
</ul>
<hr>
<h2>🧾 Comandos Git Usados</h2>
<pre><code class="language-bash">git init
git add .
git commit -m "Primer commit - API FastAPI (Arquitectura Limpia)"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/TU_REPOSITORIO.git
git push -u origin main
</code></pre>
<hr>
<h2>💡 Autor</h2>
<p><strong>Tu Nombre</strong><br>
📍 Proyecto desarrollado como práctica de <strong>API con FastAPI y Arquitectura Limpia</strong>.</p>
<pre><code>
---

¿Quieres que te dé también **una segunda página** para la wiki llamada  
➡️ “Guía paso a paso para subir el proyecto a GitHub desde PowerShell”  
con los comandos explicados uno por uno y qué hace cada uno?  
Puedo generártela en el mismo formato Markdown para que la pegues enseguida.
</code></pre></body></html><!--EndFragment-->
</body>
</html>