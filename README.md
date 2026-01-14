📅 QuickPlan – Agenda Web de Eventos (DAW)

Aplicación web desarrollada con React + Vite para consultar y organizar eventos del centro educativo, como charlas, torneos, talleres y excursiones.

Este proyecto forma parte de un trabajo práctico del ciclo Desarrollo de Aplicaciones Web (DAW) y está orientado a afianzar los fundamentos de React, la gestión de estado y el trabajo con componentes.

🚀 Tecnologías utilizadas

React

Componentes funcionales

useState y useEffect para gestión de estado y ciclo de vida

Vite

Entorno de desarrollo rápido

Ejecución con npm run dev

JavaScript (ES6+)

JSON (datos locales, sin backend)

📌 Funcionalidades

Carga de eventos desde un archivo local eventos.json

Listado de eventos en pantalla principal

Buscador por texto (filtra por título o lugar)

Filtro por categoría

Contador de resultados (“Mostrando X de Y eventos”)

Vista de detalle de cada evento

Sistema de favoritos:

Añadir a favoritos

Mostrar “En favoritos” y desactivar botón

Listado de favoritos

Quitar de favoritos

Manejo de estados de carga y errores

🧱 Estructura del proyecto

Proyecto creado desde cero con Vite + React

Código organizado en componentes

Gestión del estado desde el componente principal (App.jsx)

Datos cargados desde src/data/eventos.json

📂 Datos (sin backend)

Los eventos se cargan desde un archivo local eventos.json (mínimo 8 eventos).
Cada evento contiene:

id

titulo

categoria (Charla / Torneo / Taller / Excursión)

fecha (YYYY-MM-DD)

lugar

descripcion

⚙️ Estados y errores

Se muestra el mensaje “Cargando…” mientras se simula la lectura del JSON mediante useEffect

Si el archivo no carga o está vacío, se muestra un mensaje de error en pantalla

▶️ Cómo ejecutar el proyecto

Clonar el repositorio:

git clone <url-del-repositorio>


Entrar en la carpeta del proyecto:

cd quickplan


Instalar dependencias:

npm install


Ejecutar el proyecto:

npm run dev


Abrir en el navegador:

http://localhost:5173

📸 Capturas
<img width="1079" height="1134" alt="1" src="https://github.com/user-attachments/assets/6d8113bd-d47f-4524-82a5-b50e934eb092" />
<img width="874" height="725" alt="2" src="https://github.com/user-attachments/assets/68a48b73-c28d-4e66-ada3-668143edf4d2" />

🎓 Objetivo del proyecto

Practicar y consolidar:

Creación de proyectos con React y Vite

Uso de estados y efectos

Renderizado condicional

Filtrado de datos

Organización básica de una SPA
