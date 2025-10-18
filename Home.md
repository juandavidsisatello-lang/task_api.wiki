# 🧠 Proyecto: API de Tareas con FastAPI (Arquitectura Limpia)

## 📋 Descripción General
Este proyecto es una **API REST** desarrollada en **Python con FastAPI**, basada en los principios de la **Arquitectura Limpia**.  
Permite crear, listar, actualizar y eliminar tareas, separando las responsabilidades en capas para mantener el código claro, escalable y fácil de mantener.

---

## 🎯 Objetivo del Proyecto
El propósito principal es aprender e implementar una API moderna con FastAPI aplicando **buenas prácticas de arquitectura**, uso de **controladores (routers)**, **servicios**, **modelos** y **repositorios**.

---

## ⚙️ Estructura del Proyecto

task_api/
│
├── app/
│ ├── main.py # Punto de entrada principal de la API
│ ├── routers/
│ │ └── tasks.py # Controladores y rutas de la API
│ ├── models/
│ │ └── task.py # Modelos de datos (entidades)
│ ├── services/
│ │ └── task_service.py # Lógica de negocio
│ ├── repository/
│ │ └── task_repository.py # Acceso a datos
│ ├── database.py # Conexión o configuración de base de datos
│ └── init.py
│
├── requirements.txt # Dependencias del proyecto
├── README.md # Descripción general del proyecto
└── .gitignore # Archivos ignorados por Git

yaml
Copiar código

---

## 🚀 Ejecución del Proyecto

### 1️⃣ Clonar el repositorio
```bash
git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
2️⃣ Entrar en el proyecto
bash
Copiar código
cd task_api
3️⃣ Crear un entorno virtual
bash
Copiar código
python -m venv venv
4️⃣ Activar el entorno virtual
En Windows PowerShell:

bash
Copiar código
venv\Scripts\activate
5️⃣ Instalar dependencias
bash
Copiar código
pip install -r requirements.txt
6️⃣ Ejecutar el servidor
bash
Copiar código
uvicorn app.main:app --reload
7️⃣ Acceder a la documentación interactiva
Abre el navegador y entra a:
👉 http://127.0.0.1:8000/docs

🧩 Endpoints Principales
Método	Endpoint	Descripción
GET	/tasks	Lista todas las tareas
POST	/tasks	Crea una nueva tarea
PATCH	/tasks/:id/status	Actualiza el estado de una tarea
DELETE	/tasks/:id	Elimina una tarea
GET	/tasks/overdue	(Opcional) Lista tareas vencidas

🧱 Arquitectura Limpia
El proyecto sigue el principio de Separación de Responsabilidades:

Routers (Controllers): manejan las rutas y peticiones HTTP.

Services: contienen la lógica de negocio.

Repository: gestionan el acceso a los datos.

Models: definen las entidades del sistema.

De esta forma, cada capa cumple una función específica y el sistema se vuelve más fácil de mantener y escalar.

🧑‍💻 Tecnologías Utilizadas
Python 3.12+

FastAPI

Uvicorn

Pydantic

Git y GitHub

💡 Autor
Tu Nombre Completo
📍 Proyecto desarrollado como práctica para el desarrollo de una API con FastAPI y Arquitectura Limpia.

yaml
Copiar código

---

¿Deseas que te dé ahora la **Página 2** llamada  
👉 “Guía paso a paso para subir el proyecto a GitHub desde PowerShell”?  
(ahí te explico todos los comandos Git con descripción clara, ideal para documentación).