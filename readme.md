# Tienda Online Responsive - Arquitectura SASS

Este proyecto es una plataforma de e-commerce desarrollada con un enfoque en el rendimiento visual y la mantenibilidad del codigo. Se ha utilizado SASS (SCSS) para la gestion de estilos, permitiendo una arquitectura escalable y un diseño completamente responsive.

## Caracteristicas del Proyecto

* **Diseño Responsive Progresivo:** Adaptacion fluida a moviles, tablets y escritorios mediante Media Queries.
* **Arquitectura de Estilos Modular:** Organizacion de estilos mediante parciales de SASS para separar variables, mixins y componentes, evitando archivos CSS excesivamente largos.
* **Galeria de Productos:** Presentacion de articulos mediante un sistema de rejilla (CSS Grid), optimizando la alineacion y el espaciado de los elementos.
* **Interfaz Completa:** Incluye menu de navegacion con branding, carrito de compra integrado en el header y botones de accion en cada producto.
* **Filtros por Categoria:** Navegacion estructurada para facilitar la busqueda de productos segun su tipologia.

## Tecnologias Utilizadas

* **HTML5:** Marcado semantico para mejorar la estructura y accesibilidad del sitio.
* **SASS (SCSS):** Uso de variables para la gestion de colores y tipografias, mixins para la reutilizacion de codigo y anidamiento de selectores.
* **CSS Grid y Flexbox:** Tecnicas modernas para el control total del layout y la distribucion de elementos.
* **Google Fonts:** Integracion de fuentes personalizadas para una estetica cuidada.

## Estructura de Archivos SASS (SCSS)

El proyecto sigue una estructura organizada de archivos parciales para facilitar el mantenimiento:

* `_variables.scss`: Definicion de la paleta de colores, tamaños de fuente y espaciados.
* `_mixins.scss`: Bloques de codigo reutilizables para responsive design y efectos visuales.
* `_layout.scss`: Estilos globales que definen el esqueleto del sitio (Header, Footer, Main).
* `_components.scss`: Estilos especificos para elementos individuales como botones, tarjetas de producto y el diseño del carrito.
* `estilos.scss`: Archivo principal que importa todos los parciales anteriores.

## Instrucciones de Visualizacion

1. Descargar o clonar el repositorio.
2. Si se desea realizar modificaciones en los estilos, se recomienda utilizar un compilador de SASS (como la extension Live Sass Compiler para VS Code) para generar el archivo CSS final.
3. Abrir el archivo `index.html` en cualquier navegador moderno para ver el resultado final.
4. Utilizar las herramientas de desarrollador (F12) para comprobar la adaptabilidad del diseño en diferentes resoluciones.

---
Proyecto desarrollado para la asignatura de Diseño de Interfaces Web, enfocado en la maquetacion avanzada con preprocesadores y diseño responsive.