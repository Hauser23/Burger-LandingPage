# Burger Landing Page

Página de práctica para un restaurante, presentada como una landing page de una sola página. El sitio muestra la marca ficticia Taste, contenido de ejemplo y fotografías de comida.

[Ver demo en GitHub Pages](https://hauser23.github.io/Burger-LandingPage/)

## Contenido y funcionalidades

La navegación enlaza a las secciones de inicio, presentación, ofertas, menú, galería, contacto y mapa. La página incluye una portada, una presentación del restaurante, platos y precios de ejemplo, una galería de imágenes y un pie con enlaces sociales.

La barra de navegación cambia al desplazarse y cuenta con un menú para pantallas pequeñas. Las secciones incorporan animaciones con ScrollReveal y el CSS incluye ajustes para adaptar la distribución.

## Tecnologías y recursos

El proyecto utiliza HTML, CSS y JavaScript sin un proceso de compilación. También carga fuentes de Google Fonts, ScrollReveal e imágenes externas. Se incluye la hoja de estilos de Swiper, aunque su inicialización en JavaScript está comentada.

## Estructura

`index.html` contiene la estructura y el contenido de la página; `style.css`, los estilos y ajustes responsive; e `index.js`, la navegación, el mapa y las animaciones. `README.md` documenta el proyecto.

## Uso local

Descarga o clona el repositorio y abre `index.html` en un navegador. No es necesario instalar dependencias para ver la página, pero se requiere conexión a Internet para cargar las imágenes, fuentes y bibliotecas externas.

## Alcance y personalización

El formulario de contacto es visual: su acción está vacía y el botón no está conectado a un servicio de envío. Para recibir mensajes habría que implementar esa integración. El mapa usa Google Maps; en la demo aparece un aviso de carga, por lo que conviene revisar la configuración y la clave de la API.

Para adaptar el proyecto, edita los textos y enlaces en `index.html`, los colores y la distribución en `style.css`, y las interacciones o coordenadas del mapa en `index.js`. Sustituye las imágenes externas si quieres utilizar recursos propios.

La portada del sitio menciona a ThemeWagon como distribuidor de la plantilla.
