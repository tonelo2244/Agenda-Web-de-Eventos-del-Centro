PROYECTO DAW QuickPlan: Agenda Web de Eventos del Centro
 
Crear desde cero una aplicación web en React (con Vite) para consultar y organizar eventos del centro: charlas, torneos, talleres, etc.
La app debe permitir ver eventos, buscar/filtrar, ver detalle y marcar favoritos.
 
Obligatorio: React + Vite
•	React: porque vas a construir la interfaz por componentes y gestionar estado con useState y useEffect.
•	Vite: porque es el estándar actual para crear proyectos React rápidos, con entorno profesional (npm run dev) y build optimizado.
 
Entregables
1.	Proyecto React
2.	README.md con pasos para ejecutar (npm install, npm run dev)
3.	Capturas
 
Requisitos
 
1️.Crear el proyecto desde cero
•	Crear el proyecto con Vite (React)
•	Estructurar el código en componentes
 
2️. Datos (sin backend)
Los eventos deben cargarse desde un archivo local eventos.json (mínimo 8 eventos).
Cada evento debe tener:
•	id
•	titulo
•	categoria (Charla / Torneo / Taller / Excursión)
•	fecha (YYYY-MM-DD)
•	lugar
•	descripcion (2–3 líneas)
 
 
 
3️. Pantalla principal: Lista de eventos
Debe mostrar:
•	Título: Agenda de eventos
•	Lista en tarjetas o tabla con: título, categoría, fecha, lugar
•	Botón “Ver detalle” por evento
 
Obligatorio en esta pantalla:
•	Buscador por texto (filtra por título o lugar)
•	Filtro por categoría (select o botones)
•	Contador: “Mostrando X de Y eventos”
 
4️. Detalle del evento
Al pulsar “Ver detalle”, se debe ver otra pantalla que muestre:
•	Título
•	Categoría
•	Fecha
•	Lugar
•	Descripción completa
Además:
•	Botón “Añadir a favoritos”
•	Si ya está en favoritos, mostrar “En favoritos” y desactivar botón
 
5️.. Favoritos
En la pantalla principal (o en una sección aparte) debe aparecer:
•	Lista de favoritos (títulos)
•	Botón “Quitar de favoritos”
 
6️. Estados y errores
•	Mostrar “Cargando…” mientras se lee el JSON (simula carga con useEffect)
•	Si el archivo no carga o está vacío, mostrar un mensaje de error
<img width="445" height="639" alt="image" src="https://github.com/user-attachments/assets/1feb4dbb-7e3d-471f-b421-dad3a6f57e0a" />
