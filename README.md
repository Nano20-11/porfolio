# Portafolio personal con etiquetas HTML

Proyecto de práctica para crear una página web de portafolio personal utilizando etiquetas HTML semánticas. La página debe presentar al estudiante, sus habilidades, proyectos, experiencia y formas de contacto.

## Objetivo

Crear un portafolio claro, accesible y fácil de navegar, donde el contenido esté organizado con elementos HTML adecuados.

## Contenido requerido

### Encabezado y navegación

- Nombre o logotipo del estudiante.
- Menú con enlaces internos a las secciones:
  - Sobre mí
  - Proyectos
  - Habilidades
  - Contacto

### Introducción

- Breve presentación personal.
- Uso de párrafos y, si se desea, citas destacadas.
- Imagen de perfil opcional.

### Habilidades e información personal

- Lista de habilidades, tecnologías o conocimientos.
- Información adicional que el estudiante considere relevante.

### Proyectos

Incluir al menos tres proyectos. Cada proyecto debe estar dentro de un elemento `<article>` y contener:

- Título.
- Descripción breve o indicación de que será un proyecto futuro.
- Enlace a la demo o al código fuente, si está disponible.
- Imagen opcional dentro de `<figure>`, acompañada de `<figcaption>`.

### Experiencia

- Enumerar empleos, prácticas o actividades relevantes mediante listas.
- Incluir responsabilidades, tareas o logros.
- Para testimonios, usar citas y mencionar la fuente o el nombre de la persona.

### Contacto

- Formulario HTML sencillo con campos de nombre, correo electrónico y mensaje.
- Enlaces a redes sociales, con texto o iconos.
- Pie de página con información adicional.

## Requisitos técnicos

- Usar etiquetas HTML semánticas como `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<figcaption>`, `<footer>` y `<blockquote>`.
- Utilizar al menos tres elementos `<article>` para los proyectos.
- Crear navegación interna mediante enlaces con anclas.
- Asociar cada enlace del menú con el `id` correspondiente a su sección.
- Añadir texto alternativo (`alt`) a las imágenes.
- Utilizar listas (`<ul>`, `<ol>` o `<li>`) para habilidades y experiencia.
- Mantener una estructura válida y una jerarquía correcta de títulos.

## Estructura sugerida

```text
porfolio/
├── pagweb.html
├── style.css
├── img.img
└── README.md
```

La estructura puede ampliarse con imágenes, archivos CSS adicionales o enlaces externos.

## Cómo visualizar el proyecto

1. Clonar o descargar este repositorio.
2. Abrir `pagweb.html` en un navegador.
3. Consultar las secciones mediante el menú de navegación.

También se puede usar una extensión de servidor local en el editor para visualizar la página con recarga automática.

## Lista de comprobación

- [ ] Encabezado con nombre o logotipo.
- [ ] Menú de navegación con enlaces internos.
- [ ] Sección de presentación con texto e imagen opcional.
- [ ] Lista de habilidades y tecnologías.
- [ ] Tres proyectos dentro de elementos `<article>`.
- [ ] Enlaces a demos o código fuente cuando existan.
- [ ] Experiencia y responsabilidades en listas.
- [ ] Testimonios con cita y fuente.
- [ ] Formulario de contacto.
- [ ] Enlaces a redes sociales.
- [ ] Imágenes con texto alternativo.
- [ ] HTML revisado y con estructura semántica.

## Autor

Proyecto creado como práctica de desarrollo web con HTML.
