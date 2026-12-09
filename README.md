# Fútbol Data LaLiga — Proyecto de Lenguaje de Marcas

Portal web estático de información y seguimiento de la Primera División de España (LaLiga), construido con HTML5 semántico y CSS moderno a partir de datos estructurados de la API `football-data.org`.

## Lenguajes y estándares

* **HTML5:** Lenguaje de marcado utilizado para estructurar las páginas del sitio (`index.html`, `catalogo.html`, `comparativa.html`, `sobre-los-datos.html`, `propuesta.html` y las fichas individuales en `fichas/`). Es un estándar vivo mantenido por el **WHATWG** (con especificación de referencia del **W3C**).
* **CSS3 (CSS moderno):** Lenguaje de hojas de estilo empleado en `estilos.css` para el diseño *mobile-first*, maquetación con Grid y Flexbox, variables personalizadas (`:root`), adaptación automática a modo oscuro (`prefers-color-scheme`), foco visible (`:focus-visible`) y validación visual (`:user-invalid`). Mantenido por el **W3C** (CSS Working Group).
* **JSON:** Formato ligero de intercambio de datos estructurados utilizado en `datos/sample.json` y en la documentación de transformación de datos de la API. Estandarizado en **RFC 8259** y **ECMA-404**, mantenido por el **IETF** y **Ecma International**.
* **Markdown:** Lenguaje ligero de marcado usado en este `README.md` para documentar el proyecto. Especificado bajo **CommonMark** (y extensiones como GitHub Flavored Markdown), impulsado por la comunidad de **CommonMark** y **GitHub**.

## Estructura del proyecto

* `index.html`: Portada del sitio con la presentación del portal, la fuente de datos y el acceso a equipos destacados.
* `catalogo.html`: Catálogo de equipos de LaLiga con escudo, posición, puntos, goles a favor y enlace a cada ficha detallada.
* `comparativa.html`: Tabla comparativa de estadísticas de equipos destacados con cabeceras de fila y columna (`scope`) y fila de totales generales.
* `sobre-los-datos.html`: Información de la API `football-data.org`, condiciones de uso y ejemplo de transformación de JSON a HTML semántico.
* `propuesta.html`: Formulario estructurado en grupos (`<fieldset>` y `<legend>`) con etiquetas asociadas y validación nativa del navegador para proponer nuevos equipos.
* `fichas/`: Fichas individuales de cada equipo (`real-madrid.html`, `fc-barcelona.html`, `atletico-madrid.html`, etc.) con estructura homogénea.
* `datos/sample.json`: Muestra en formato JSON con estructura de ejemplo basada en `football-data.org`.
* `assets/img/` y `assets/media/`: Escudos de los equipos en PNG (rutas en minúscula) y recursos multimedia del proyecto.
* `estilos.css`: Hoja de estilos externa con enfoque *mobile-first*, variables CSS, tema claro/oscuro y reglas responsivas.

## Decisiones de HTML, multimedia y accesibilidad

* **Marcado semántico y coherencia:** Cada bloque se marca según su función real: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>` con `<figcaption>`, tablas accesibles con `<caption>`, `<thead>`, `<tbody>`, `<tfoot>` y `scope`, listas de definición (`<dl>`, `<dt>`, `<dd>`) para pares nombre–valor y `<time datetime="...">` para fechas. Todas las fichas mantienen una misma estructura base.
* **Multimedia:** Las imágenes de `assets/img/` incluyen atributo `alt` descriptivo, dimensiones explícitas (`width` y `height`) para evitar saltos de diseño y `<figcaption>` cuando llevan pie. Los recursos multimedia en `assets/media/` se integran con controles visibles y alternativa textual.
* **Accesibilidad:** Incluye enlace de salto al contenido principal (`#main-content`) visible al recibir foco, navegación con `aria-label` y `aria-current="page"` en la sección activa, recorrido completo por teclado y foco visible mediante `:focus-visible`.
* **Formulario:** Organizado con `<fieldset>` y `<legend>`, `<label for="...">` enlazados a cada control y validación nativa mediante `required`, `maxlength="3"`, `min`, `max`, `type="url"`, `type="number"` y `type="date"`.

## HTML de antes y de ahora

* **Decisión elegida:** Uso de etiquetas semánticas (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<time>`) separadas de la presentación visual.
* **Cómo se resolvía antes:** En HTML clásico (como HTML 4.01 o XHTML 1.0) era habitual abusar de contenedores `<div>` con nombres arbitrarios, maquetar con tablas o emplear atributos de presentación (`align`, `bgcolor`, `<font>`) mezclados con el contenido.
* **Qué tienen en común:** Ambas versiones conservan las estructuras esenciales del documento web (encabezados, párrafos, listas, enlaces, imágenes y tablas) y buscan organizar la información de forma legible.
* **Qué aporta la forma actual:** Mejora la semántica para navegadores, buscadores y lectores de pantalla, facilita el mantenimiento del código y delega por completo el aspecto visual en CSS.

## Decisiones de CSS y separación de contenido y presentación

* **Enfoque *mobile-first*:** Los estilos parten de pantallas estrechas (como 360 px) y escalan con `@media (width >= 48rem)`, sin desbordamientos horizontales y con `overflow-x: auto` en la tabla comparativa cuando el ancho es reducido.
* **Variables CSS y modo oscuro:** Uso de variables en `:root` (`--bg`, `--surface`, `--fg`, `--accent`, `--border`), `color-scheme: light dark` y adaptación en `@media (prefers-color-scheme: dark)`.
* **Maquetación y estados:** Aplicación de `box-sizing: border-box`, Grid adaptable (`repeat(auto-fit, minmax(16rem, 1fr))`), Flexbox en cabecera y navegación, centrado en pantallas amplias (`padding-inline: max(1rem, calc((100% - 64rem) / 2 + 1rem))`), estados `:hover` y `:focus-visible`, y marcado de campos inválidos con `:user-invalid`.
* **Ventaja de separar contenido y presentación (ejemplo del proyecto):** En `catalogo.html` y `comparativa.html`, el marcado HTML permanece intacto al alternar entre modo claro y oscuro o al pasar de móvil a escritorio; los cambios de disposición, colores o espaciado se resuelven en `estilos.css` sin modificar el contenido.

## Validación, accesibilidad y sindicación

* **Validación HTML y CSS:** Todas las páginas HTML y `estilos.css` se revisan en los validadores oficiales del W3C (añade aquí los enlaces o capturas de validación sin errores y cualquier justificación de avisos).
* **Accesibilidad:** Comprobación con teclado (`Tab`), contraste en modos claro y oscuro y auditoría con Lighthouse / WAVE (anota aquí los resultados y los ajustes realizados).
* **Sindicación:** Indica aquí la URL del canal de sindicación del catálogo, su anuncio en la portada y la captura en un lector de *feeds*. Suscribirse resulta útil para seguidores de LaLiga que desean recibir actualizaciones de equipos y datos de forma centralizada y periódica sin revisar manualmente cada página.

---

## Apartado sobre la API

* **Cómo se llama:** `football-data.org`
* **Categoría:** **Sports** (Deportes / Fútbol).
* **Mantenimiento:** Desarrollada y mantenida por Daniel Freitag.
* **Documentación oficial:** [Documentación de football-data.org](https://www.football-data.org/documentation)
* **Condiciones de uso:** Plan gratuito (*Free Tier*) sujeto a límite de peticiones por minuto y autenticación mediante cabecera `X-Auth-Token`, con atribución visible a la fuente de datos y planes superiores de pago si se requiere mayor cuota.
* **Peticiones realizadas:** Consultas HTTP GET sobre competiciones, clasificaciones (*standings*), partidos y detalles de equipos de LaLiga.

---

## Tabla de campos de un elemento de la colección (Ejemplo: Objeto Partido / *Match*)

A partir de la estructura JSON de un partido devuelto por la API, cada campo se traduce en la interfaz con el siguiente sentido:

| Campo del JSON | Tipo de dato | Qué es para el lector |
| :--- | :--- | :--- |
| `id` | Número | Identificador único del partido para referenciarlo sin ambigüedad. |
| `utcDate` | Texto (fecha) | Fecha y hora oficial en UTC en la que se disputa o está programado el encuentro. |
| `status` | Texto | Estado del partido (`SCHEDULED`, `TIMED`, `IN_PLAY`, `FINISHED`, etc.), indicando si está pendiente, en juego o finalizado. |
| `homeTeam.name` | Texto | Nombre del equipo local, mostrado a la izquierda en el marcador. |
| `awayTeam.name` | Texto | Nombre del equipo visitante, mostrado a la derecha en el marcador. |
| `score.fullTime.home` / `score.fullTime.away` | Números | Goles marcados por local y visitante al final del tiempo reglamentario. |