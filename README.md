# ABP-Programación

1. *Descripción del Proyecto y Problemática que Resuelve Problemática:* Tener sitios separados para moda, mascotas y lectura/comunidad BL dispersa la experiencia del usuario y obliga a repetir configuraciones, rutas y bases de datos innecesariamente.

*Solución:* Un proyecto en Django que reúne 3 aplicaciones independientes en un mismo ecosistema web: Estilos de Ropa (outfits y tendencias), Mascotas (cuidado, perfiles y adopción) y Kusuka & Sojou (historia y universo BL).

2. *Características Claves del Sitio*
👗 *Estilos de Ropa:* Catálogo de prendas, combinaciones de outfits y exploración por estilos.

🐾 *Mascotas:* Registro de mascotas, guías de cuidado y espacio de adopción.

💜 *Kusuka & Sojou (BL):* Capítulos, fichas de personajes y contenido de la historia BL.

🧩 *Independencia por App:* Cada aplicación maneja sus propias vistas, plantillas y modelos dentro del mismo proyecto Django.


╔═════════════════════════════════════════════════════════════════════════╗
  ║                    🌐 NAVEGADOR WEB (CLIENTE)                           ║
  ╠═══════════════════════╦══════════════════════╦════════════════════════╣
  ║   👗 Estilos Ropa     ║    🐾 Mascotas       ║  💜 BL: Kusuka&Sojou   ║
  ║  Outfits y Catálogo   ║  Perfiles y Cuidado  ║  Historia y Personajes ║
  ╚═══════════╤═══════════╩═══════════╤══════════╩═══════════╤════════════╝
              │                       │                      │
              ▼                       ▼                      ▼
       ( Solicitudes HTTP: GET / POST  ◄──►  Respuestas HTML )
  ╔═════════════════════════════════════════════════════════════════════════╗
  ║                    ⚙️ SERVIDOR DJANGO (BACKEND)                        ║
  ║                                                                         ║
  ║                        ┌─────────────────┐                              ║
  ║                        │     urls.py     │                              ║
  ║                        └────────┬────────┘                              ║
  ║         ┌───────────────────────┼───────────────────────┐               ║
  ║         ▼                       ▼                       ▼               ║
  ║  ┌─────────────┐         ┌─────────────┐         ┌─────────────┐        ║
  ║  │  App Ropa   │         │App Mascotas │         │ App BL: K&S │        ║
  ║  │views/models/│         │views/models/│         │views/models/│        ║
  ║  │  templates  │         │  templates  │         │  templates  │        ║
  ║  └──────┬──────┘         └──────┬──────┘         └──────┬──────┘        ║
  ║         └───────────────────────┼───────────────────────┘               ║
  ║                                 ▼                                       ║
  ║                        ┌─────────────────┐                              ║
  ║                        │   Django ORM    │                              ║
  ║                        └────────┬────────┘                              ║
  ╚═════════════════════════════════╪═══════════════════════════════════════╝
                                    │
                        ( Consultas SQL / Datos )
                                    ▼
  ╔═════════════════════════════════════════════════════════════════════════╗
  ║                    🗄️ BASE DE DATOS (BD)                               ║
  ║  [ Tablas: Estilos Ropa ]  [ Tablas: Mascotas ]  [ Tablas: Kusuka&Sojou]║
  ╚═════════════════════════════════════════════════════════════════════════╝

4. Diagrama del Patrón MVT (Model-View-Template) — Flujo de una Petición
[ 👤 Usuario / Navegador ]
             │
             │  (1) Petición HTTP (ej. /ropa/, /mascotas/, /kusuka-sojou/)
             ▼
  ┌──────────────────────┐
  │  🔀 urls.py (Rutas)  │  ──► (2) Busca y dirige a la vista de la app
  └──────────┬───────────┘
             │
             ▼
  ┌──────────────────────┐
  │  🧠 View (views.py)  │  ──► (3) Pide datos al modelo de la app
  └──────┬────────┬──────┘         │
         │        ▲                ▼
         │        │       ┌──────────────────────┐
         │        │       │ 🗄️ Model (models.py) │
         │        └───────│    & Base de Datos   │ (4) Devuelve registros
         │                └──────────────────────┘
         │
         │  (5) Envía contexto de datos
         ▼
  ┌──────────────────────┐
  │ 🎨 Template (HTML)   │  ──► (6) Combina HTML + datos y arma la vista
  └──────────┬───────────┘
             │
             │  (7) Respuesta HTTP (HTML listo)
             ▼
  [ 🖥️ Pantalla del Usuario ]
