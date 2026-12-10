# ABP-Programación

1. *Descripción del Proyecto y Problemática que Resuelve Problemática:* Tener sitios separados para moda, mascotas y lectura/comunidad BL dispersa la experiencia del usuario y obliga a repetir configuraciones, rutas y bases de datos innecesariamente.

*Solución:* Un proyecto en Django que reúne 3 aplicaciones independientes en un mismo ecosistema web: Estilos de Ropa (outfits y tendencias), Mascotas (cuidado, perfiles y adopción) y Kusuka & Sojou (historia y universo BL).

2. *Características Claves del Sitio*
👗 *Estilos de Ropa:* Catálogo de prendas, combinaciones de outfits y exploración por estilos.

🐾 *Mascotas:* Registro de mascotas, guías de cuidado y espacio de adopción.

💜 *Kusuka & Sojou (BL):* Capítulos, fichas de personajes y contenido de la historia BL.

🧩 *Independencia por App:* Cada aplicación maneja sus propias vistas, plantillas y modelos dentro del mismo proyecto Django.

+-----------------------------------+
|      NAVEGADOR WEB (CLIENTE)      |
|-----------------------------------|
|  1. App Estilos de Ropa (Outfits) |
|  2. App Mascotas (Cuidado/Adop.)  |
|  3. App BL: Kusuka & Sojou        |
+-----------------+-----------------+
                  |
                  |  Peticiones HTTP (GET / POST)
                  |  Respuestas HTML
                  v
+-----------------+-----------------+
|     SERVIDOR DJANGO (BACKEND)     |
|-----------------------------------|
|             urls.py               |
|                |                  |
|    +-----------+-----------+      |
|    |           |           |      |
|    v           v           v      |
| [Ropa]    [Mascotas]  [Kusuka&S] |
|    |           |           |      |
|    +-----------+-----------+      |
|                |                  |
|                v                  |
|         Django ORM (models)       |
+-----------------+-----------------+
                  |
                  |  Consultas SQL / Datos
                  v
+-----------------+-----------------+
|         BASE DE DATOS (BD)        |
|-----------------------------------|
|  Tablas: Ropa | Mascotas | K&S    |
+-----------------------------------+

4. Diagrama del Patrón MVT (Model-View-Template) — Flujo de una Petición4. Diagrama del Patrón MVT (Model-View-Template) — Flujo de una Petición

[ Usuario / Navegador ]
             |
             | (1) Peticion HTTP
             v
  +---------------------+
  |   urls.py (Rutas)   |
  +----------+----------+
             |
             | (2) Llama a la vista
             v
  +---------------------+
  |  View (views.py)    |
  +----+-----------+----+
       |           ^
       | (3) Pide  | (4) Devuelve
       |  datos    |  registros
       v           |
  +---------------------+
  | Model (models.py)   |
  |   y Base de Datos   |
  +---------------------+
       |
       | (5) Envia contexto (desde View)
       v
  +---------------------+
  | Template (HTML)     |
  +----------+----------+
             |
             | (6) Respuesta HTTP (HTML listo)
             v
  [ Pantalla del Usuario ]

