# El Rincón del Ahorro - Blog Estático (Edición Retro/Vintage)

Este proyecto es un blog estático de HTML y CSS diseñado para CatalogueThisWeek.com. No utiliza JavaScript ni frameworks externos, con el objetivo de ser ligero, rápido, optimizado para SEO y totalmente responsivo. Esta versión presenta un encantador y amigable tema "Retro/Vintage".

## Resumen del Proyecto

Este blog funciona como una plataforma de marketing de contenidos para aportar valor a los usuarios a través de consejos y estrategias amigables para optimizar sus compras en supermercados de todo el mundo. Con un fuerte enfoque en un diseño cálido y un tono de voz cercano, el objetivo es generar tráfico hacia el sitio principal `cataloguethisweek.com`. Todo el contenido está en español.

### Características

- **Puro HTML & CSS:** Sin JavaScript. Esto asegura el máximo rendimiento y compatibilidad.
- **Tema Retro/Vintage:** Un diseño profesional y acogedor que utiliza una paleta de colores cálidos (cremas, naranjas), tipografías decorativas como 'Lobster' para los títulos y una serif legible como 'Roboto Slab' para el cuerpo del texto.
- **Diseño Responsivo:** Un diseño "mobile-first" construido con CSS Grid y Flexbox para una experiencia fluida en todos los dispositivos.
- **Optimizado para SEO:** Estructura HTML limpia y semántica con metaetiquetas únicas (título, descripción, palabras clave) para cada página.
- **UI Consistente:** Un diseño fácil de navegar y amigable para el usuario, consistente en todas las páginas.
- **Visualmente Atractivo:** Incorpora imágenes en las tarjetas de artículos y en las páginas de artículos para una experiencia más rica.

## Estructura de Archivos

El proyecto sigue una estructura de archivos simple e intuitiva:

```
/
|-- index.html                       # Página principal
|-- offers.html                      # Subpágina de ofertas por país
|-- about.html                       # Subpágina "Sobre Nosotros"
|-- contact.html                     # Subpágina de contacto
|-- styles.css                       # Hoja de estilos única para todas las páginas
|-- articulo-es-us-shoprite.html     # Ejemplo de página de artículo
|-- articulo-es-uk-asda.html         # Ejemplo de página de artículo
|-- articulo-es-de-penny.html        # Ejemplo de página de artículo
|-- articulo-es-ca-sobeys.html       # Ejemplo de página de artículo
|-- articulo-es-au-iga.html          # Ejemplo de página de artículo
|-- articulo-es-za-spar.html         # Ejemplo de página de artículo
|-- README.md                        # Este archivo de documentación
```

## Cómo Añadir un Nuevo Artículo

1.  **Duplica un archivo de artículo existente:** Copia y pega un archivo HTML de artículo existente (ej. `articulo-es-us-shoprite.html`).
2.  **Renombra el nuevo archivo:** Usa un nombre descriptivo y amigable para las URLs (ej. `articulo-es-fr-carrefour.html`).
3.  **Actualiza el contenido (en español):**
    -   Cambia el `<title>`, `<meta name="description">`, y `<meta name="keywords">` en la sección `<head>`.
    -   Actualiza el título `<h1>` en la sección `.article-header`.
    -   Modifica la fecha de publicación y la categoría en el párrafo `.article-meta`.
    -   Reemplaza el cuerpo del artículo con tu nuevo texto, usando etiquetas semánticas como `<h2>`, `<h3>`, `<p>`, `<ul>`, etc.
    -   Actualiza la imagen principal del artículo.
    -   Actualiza los enlaces en el widget "Artículos Relacionados" en la barra lateral (`<aside>`).
4.  **Enlaza al nuevo artículo:** En la página de inicio (`index.html`), añade una nueva tarjeta de artículo que enlace al nuevo archivo.

## Personalización

### Colores y Tipografía

Los colores primarios, tipografías y otros elementos de diseño están definidos como variables CSS en el selector `:root` al principio de `styles.css`. Puedes cambiar fácilmente la apariencia del sitio modificando estas variables.

```css
:root {
    --background-color: #fdf6e3; /* Creamy background */
    --text-color: #586e75; /* Dark grey-blue */
    --heading-color: #cb4b16; /* Burnt orange */
    --accent-color: #b58900; /* Gold */
    --font-family-heading: 'Lobster', cursive;
    --font-family-body: 'Roboto Slab', serif;
    /* ... etc */
}
```

### Contenido

Todo el contenido está codificado directamente en los archivos HTML. Para cambiar el texto de cualquier página, simplemente abre el archivo `.html` correspondiente y edítalo directamente.