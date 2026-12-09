# Fútbol Data LaLiga — Proyecto de Lenguaje de Marcas

Portal web estático de información y seguimiento de la Primera División de España (LaLiga) construido con HTML5 semántico y CSS moderno a partir de los datos de la API `football-data.org`.

## Lenguajes y estándares

* **HTML5:** Lenguaje de marcado utilizado para estructurar las páginas (`index.html`, `catalogo.html`, `comparativa.html`, `sobre-los-datos.html`, `propuesta.html` y las fichas en `fichas/`). Estándar vivo mantenido por el **WHATWG** (y con especificación de referencia W3C).
* **CSS3 (CSS moderno):** Lenguaje de hojas de estilo usado en `estilos.css` para el diseño *mobile-first*, maquetación con Grid/Flexbox, variables personalizadas (`:root`), adaptación a modo oscuro (`prefers-color-scheme`) y accesibilidad/validación visual. Mantenido por el **W3C** (CSS Working Group).
* **JSON:** Formato ligero de intercambio de datos estructurados empleado en `datos/sample.json` y en la documentación de transformación de datos de la API. Especificado en **RFC 8259** y **ECMA-404** (mantenido por **IETF / Ecma International**).
* **Markdown:** Lenguaje ligero de marcado utilizado en este `README.md` para documentar el proyecto. Especificado bajo **CommonMark** (y extensiones como GFM), impulsado por la comunidad de **CommonMark / GitHub**.
* **RSS / Atom (si aplica el canal de sindicación):** Estándar XML de sindicación de contenidos (`RSS 2.0` mantenido por **Harvard Law / RSS Advisory Board**, o `Atom 1.0` en **RFC 4287** mantenido por el **IETF**).

## Estructura del proyecto

* `index.html`: Portada del sitio con presentación de la fuente de datos, acceso rápido a equipos destacados y enlace al canal de sindicación.
* `catalogo.html`: Catálogo de equipos con escudo, posición, puntos, goles a favor y enlace a su ficha individual.
* `comparativa.html`: Tabla comparativa de rendimiento estadístico de equipos destacados con cabeceras de fila/columna y fila final de totales.
* `sobre-los-datos.html`: Detalles sobre la API, condiciones de uso y ejemplo de transformación de un objeto JSON a HTML semántico.
* `propuesta.html`: Formulario estructurado en grupos (`<fieldset>`/`<legend>`) con validación nativa en el navegador para proponer nuevos equipos.
* `fichas/`: Páginas individuales dedicadas a cada equipo, manteniendo una estructura común.
* `datos/sample.json`: Muestra en formato JSON con estructura de ejemplo basada en `football-data.org`.
* `assets/img/`: Escudos e imágenes de los equipos en formato PNG.
* `estilos.css`: Hoja de estilos externa con diseño *mobile-first*, variables CSS y soporte de tema claro y oscuro.

## Decisiones de HTML, multimedia y accesibilidad

* **Marcado semántico y coherencia:** Se emplean `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>` con `<figcaption>`, `<table>` (con `<caption>`, `<thead>`, `<tbody>`, `<tfoot>`, `scope="col"` y `scope="row"`) y listas de definición (`<dl>`, `<dt>`, `<dd>`) junto con `<time>`. Las fichas y bloques repetitivos siguen la misma estructura para facilitar la lectura y el mantenimiento.
* **Multimedia:** Las imágenes de `assets/img/` incluyen atributo `alt` descriptivo, dimensiones explícitas (`width` y `height`) y se agrupan con `<figcaption>` cuando llevan pie. *(Si incluyes vídeo o audio, indica aquí el elemento con `controls` y su alternativa textual/transcripción).*
* **Accesibilidad:** Enlace de salto al contenido principal (`#main-content`) visible al recibir foco por teclado, indicación de la página activa con `aria-current="page"`, etiqueta descriptiva en `<nav aria-label="Navegación principal">` y `:focus-visible` definido.
* **Formulario:** Agrupación lógica con `<fieldset>` y `<legend>`, asociación explícita `<label for="...">` e `id`, y restricciones nativas (`required`, `maxlength="3"`, `min`, `max`, `type="url"`, `type="number"`, `type="date"`).

## HTML de antes y de ahora

* **Decisión elegida:** Estructura semántica moderna con `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>` y `<time datetime="...">`, en lugar de contenedores genéricos o marcado de presentación.
* **Cómo se resolvía antes:** En versiones antiguas de HTML (como HTML 4.01 / XHTML 1.0), era habitual construir la estructura con múltiples `<div>` con nombres de clase arbitrarios (`<div id="header">`, `<div id="nav">`, `<div class="noticia">`), recurrir a tablas para maquetar o usar atributos visuales en etiquetas como `<font>`, `<center>` o `align`.
* **Qué tienen en común:** Ambas versiones mantienen etiquetas fundamentales del documento (encabezados `<h1>`–`<h6>`, párrafos `<p>`, listas `<ul>`/`<ol>`/`<dl>`, enlaces `<a>`, imágenes `<img>` y tablas `<table>`) y persiguen representar información estructurada en la web.
* **Qué aporta la forma actual:** Mejora la semántica real para navegadores, motores de búsqueda y tecnologías de asistencia (lectores de pantalla), hace el código más legible y permite que la presentación visual recaiga por completo en CSS.

## Decisiones de CSS y separación de contenido y presentación

* **Enfoque *mobile-first*:** Estilos base pensados primero para pantallas estrechas (como 360 px) y adaptados progresivamente con *media queries* (`@media (width >= 48rem)`), evitando desbordamientos horizontales y resolviendo la tabla comparativa en pantallas pequeñas con `overflow-x: auto`.
* **Variables CSS y modo oscuro:** Definición de tokens en `:root` (`--bg`, `--surface`, `--fg`, `--accent`, `--border`), `color-scheme: light dark` y ajuste en `@media (prefers-color-scheme: dark)`.
* **Maquetación y estados:** Uso de `box-sizing: border-box`, cuadrículas adaptables (`grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr))`), Flexbox en cabecera/navegación, centrado interior en pantallas amplias (`padding-inline: max(1rem, calc((100% - 64rem) / 2 + 1rem))`), estados `:hover` y `:focus-visible`, y estilado de campos inválidos con `:user-invalid`.
* **Ventaja de separar contenido y presentación (ejemplo real del proyecto):** En este proyecto, el catálogo (`catalogo.html`) y la tabla comparativa (`comparativa.html`) mantienen exactamente el mismo marcado HTML tanto en modo claro como en modo oscuro, y al pasar de móvil a escritorio reorganizan las tarjetas o la cabecera sin tocar una sola etiqueta HTML. Si mañana se decide cambiar la paleta o el espaciado de todas las fichas y tarjetas, basta con modificar las variables o reglas en `estilos.css`.

## Validación y accesibilidad

* **Validación HTML y CSS:** *(Añade aquí los enlaces o resultados de las comprobaciones en el validador W3C HTML y W3C CSS sin errores, y justifica cualquier aviso si lo hubiera).*
* **Revisión de accesibilidad:** Comprobación de navegación por teclado con `Tab`, foco visible, enlace de salto a `#main-content`, contraste en temas claro y oscuro, y revisión con Lighthouse / WAVE *(anota aquí los hallazgos y mejoras aplicadas tras el análisis)*.

## Sindicación

* *(Si dispones de canal RSS/Atom en el catálogo y enlazado desde `index.html`, indica aquí su ruta, valida que cumpla el estándar y adjunta la captura en un lector).*
* **Para quién y por qué tiene sentido suscribirse:** Resulta útil para aficionados o seguidores de LaLiga que quieran consultar novedades, cambios en el catálogo o actualizaciones de equipos desde un lector de *feeds* sin tener que visitar manualmente el portal cada día, aprovechando que el canal agrupa entradas estructuradas con fecha y enlace directo a cada ficha.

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