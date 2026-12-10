# ABP-Programación

1. *Descripción del Proyecto y Problemática que Resuelve Problemática:* Tener sitios separados para moda, mascotas y lectura/comunidad BL dispersa la experiencia del usuario y obliga a repetir configuraciones, rutas y bases de datos innecesariamente.

*Solución:* Un proyecto en Django que reúne 3 aplicaciones independientes en un mismo ecosistema web: Estilos de Ropa (outfits y tendencias), Mascotas (cuidado, perfiles y adopción) y Kusuka & Sojou (historia y universo BL).

2. *Características Claves del Sitio*
👗 *Estilos de Ropa:* Catálogo de prendas, combinaciones de outfits y exploración por estilos.

🐾 *Mascotas:* Registro de mascotas, guías de cuidado y espacio de adopción.

💜 *Kusuka & Sojou (BL):* Capítulos, fichas de personajes y contenido de la historia BL.

🧩 *Independencia por App:* Cada aplicación maneja sus propias vistas, plantillas y modelos dentro del mismo proyecto Django.


+-------------------------------------------------------------------------+
|                        NAVEGADOR WEB (CLIENTE)                          |
+------------------------+------------------------+-----------------------+
|    Estilos de Ropa     |        Mascotas        |   BL: Kusuka&Sojou    |
|  Outfits y Catalogo    |  Perfiles y Cuidado    | Historia y Personajes |
+-----------+------------+-----------+------------+-----------+-----------+
            |                        |                        |
            +------------------------+------------------------+
                                     |
                 ( Peticiones HTTP: GET / POST  <-->  HTML )
                                     |
+------------------------------------v------------------------------------+
|                        SERVIDOR DJANGO (BACKEND)                        |
|                                                                         |
|                           +-------------------+                         |
|                           |      urls.py      |                         |
|                           +---------+---------+                         |
|             +-----------------------+-----------------------+           |
|             v                       v                       v           |
|     +---------------+       +---------------+       +---------------+   |
|     |   App Ropa    |       | App Mascotas  |       | App BL: K&S   |   |
|     | views/models/ |       | views/models/ |       | views/models/ |   |
|     |   templates   |       |   templates   |       |   templates   |   |
|     +-------+-------+       +-------+-------+       +-------+-------+   |
|             +-----------------------+-----------------------+           |
|                                     |                                   |
|                                     v                                   |
|                           +-------------------+                         |
|                           |    Django ORM     |                         |
|                           +---------+---------+                         |
+-------------------------------------|-----------------------------------+
                                      |
                           ( Consultas SQL / Datos )
                                      |
+-------------------------------------v-----------------------------------+
|                            BASE DE DATOS (BD)                           |
|   [ Tablas: Estilos Ropa ]  [ Tablas: Mascotas ]  [ Tablas: Kusuka&S. ] |
+-------------------------------------------------------------------------+
