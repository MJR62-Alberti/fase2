# Fútbol Data LaLiga — Proyecto de Lenguaje de Marcas

Portal web estático de información y seguimiento de la Primera División de España (LaLiga) construido con HTML5 semántico y CSS moderno a partir de los datos de la API `football-data.org`.

## Estructura del proyecto

* `index.html`: Portada del sitio con presentación de la fuente de datos y acceso rápido a equipos destacados.
* `catalogo.html`: Catálogo de equipos con escudo, posición, puntos, goles a favor y enlace a su ficha individual.
* `comparativa.html`: Tabla comparativa de rendimiento estadístico de equipos destacados con totales generales.
* `sobre-los-datos.html`: Detalles sobre la API, condiciones de uso y ejemplo de transformación de JSON a HTML semántico.
* `propuesta.html`: Formulario estructurado y validado de forma nativa para proponer nuevos equipos.
* `fichas/`: Páginas individuales dedicadas a cada equipo (`real-madrid.html`, `fc-barcelona.html`, etc.).
* `datos/sample.json`: Muestra en formato JSON con estructura de ejemplo basada en `football-data.org`.
* `assets/img/`: Escudos e imágenes de los equipos en formato PNG.
* `estilos.css`: Hoja de estilos principal con diseño *mobile-first*, variables CSS y soporte de tema claro y oscuro.

## Decisiones de HTML y accesibilidad

* **Marcado semántico:** Uso de `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`/`<figcaption>`, `<table>` (con `<caption>`, `<thead>`, `<tbody>`, `<tfoot>` y `scope`) y listas de definición (`<dl>`, `<dt>`, `<dd>`) junto con `<time>`.
* **Accesibilidad:** Enlace de salto al contenido principal (`#main-content`) visible al recibir foco por teclado, indicación de página activa con `aria-current="page"`, textos alternativos descriptivos en las imágenes y foco visible (`:focus-visible`).
* **Formulario:** Agrupación lógica con `<fieldset>` y `<legend>`, etiquetas vinculadas mediante `for` e `id`, y validación nativa en el navegador (`required`, `maxlength`, `min`, `max`, `type="url"`, `type="number"`, `type="date"`).

## Decisiones de CSS (`estilos.css`)

* **Enfoque *mobile-first*:** Estilos base pensados primero para pantallas pequeñas y adaptados progresivamente con *media queries* (`@media (width >= 48rem)`).
* **Variables CSS y tema claro/oscuro:** Definición de tokens en `:root` (`--bg`, `--surface`, `--fg`, `--accent`, `--border`), declaración de `color-scheme: light dark` y adaptación automática mediante `@media (prefers-color-scheme: dark)`.
* **Diseño y componentes:** `box-sizing: border-box` global, cuadrículas adaptables (`grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr))`), desplazamiento horizontal seguro en tablas estrechas (`overflow-x: auto`), centrado interior en pantallas anchas con `max()` y `calc()`, e indicador visual para campos inválidos tras interacción (`:user-invalid`).

## Validación y comprobaciones

* Revisión de enlaces relativos y rutas de imágenes en minúscula (`assets/img/`) para evitar errores de mayúsculas/minúsculas.
* Comprobación de estructura HTML5 y contraste/legibilidad en modos claro y oscuro.

---

## Apartado sobre la API

* **Cómo se llama:** `football-data.org`
* **Categoría:** Encontrada en la categoría de **Sports (Deportes / Fútbol)**.
* **Mantenimiento:** Desarrollada y mantenida por Daniel Freitag.
* **Documentación oficial:** [Documentación de football-data.org](https://www.football-data.org/documentation)
* **Condiciones de uso:** Ofrece un plan gratuito (*Free Tier*) con un límite de peticiones (habitualmente 10 solicitudes por minuto) que requiere el uso obligatorio de un token de autenticación (`X-Auth-Token`), además de opciones de suscripción de pago para mayor volumen y frecuencia de datos.
* **Peticiones realizadas:** Peticiones HTTP GET para consultar información sobre competiciones, calendarios de partidos, clasificaciones de ligas (*standings*) y detalles de los equipos.

---

## Tabla de campos de un elemento de la colección (Ejemplo: Objeto Partido / *Match*)

Tomando como referencia la respuesta en formato JSON de un partido de fútbol dentro de la API, la tabla que relaciona los campos del JSON con su significado visual en la web es la siguiente:

| Campo del JSON | Tipo de dato | Qué es para el lector |
| :--- | :--- | :--- |
| `id` | Número | El identificador único del partido, que sirve para referenciar el encuentro de forma unívoca. |
| `utcDate` | Texto (fecha) | La fecha y la hora oficial en formato UTC en la que está programado o se disputa el partido. |
| `status` | Texto | El estado actual del encuentro (por ejemplo: `SCHEDULED`, `TIMED`, `IN_PLAY`, `FINISHED`), indicando si ya se jugó, se está jugando o está pendiente. |
| `homeTeam.name` | Texto | El nombre oficial del equipo que actúa como local, situado a la izquierda en el marcador del partido. |
| `awayTeam.name` | Texto | El nombre oficial del equipo visitante, situado a la derecha en el marcador del partido. |
| `score.fullTime.home` / `score.fullTime.away` | Números | Los goles anotados por el equipo local y visitante al final del tiempo reglamentario, formando el resultado final visible en la tarjeta del partido. |