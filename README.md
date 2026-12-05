<div align="center">

# Ingeniería de Software 2027

https://andresfelipeoq.github.io/Ingenieria-software-2027

**Una guía interactiva para entender cómo se construye el software hoy y cómo se llegó hasta aquí.**

Frontend · Backend · Bases de datos · Lenguajes · DevOps · Inteligencia artificial

</div>

---

## Descripción

Sitio web estático y dinámico que reúne en un solo lugar los temas centrales de la ingeniería de software. Cada tema es un botón: al hacer clic, el contenido se despliega con una animación suave. Incluye un recorrido por los lenguajes de programación del **pasado** y del **presente**, con filtro por época.

> No requiere instalación, servidores ni dependencias. Solo HTML, CSS y JavaScript puro.

## Contenido

| Sección | Qué encontrarás |
|---|---|
| Panorama 2027 | Tendencias y ciclo de vida del software |
| Frontend | HTML, CSS, JavaScript, TypeScript, frameworks, rendimiento |
| Backend | Lenguajes, frameworks, APIs, arquitectura y seguridad |
| Bases de datos | Relacionales, NoSQL, vectoriales y conceptos esenciales |
| Lenguajes | Línea histórica desde FORTRAN (1957) hasta Rust y Zig |
| Móvil | Nativo y multiplataforma |
| DevOps y nube | Git, CI/CD, contenedores, infraestructura como código |
| Datos e IA | Aprendizaje automático, LLM, ingeniería de datos |
| Pruebas y calidad | Unitarias, integración, TDD, revisión de código |
| Metodologías | Scrum, Kanban, SOLID, patrones, arquitectura limpia |
| Ruta de estudio | Ocho pasos para formarse de forma progresiva |

## Funciones interactivas

- Botones laterales que despliegan y pliegan cada tema.
- Filtro de época (Todos, Pasado, Presente) en la sección de lenguajes.
- Buscador que filtra tecnologías y abre solo las secciones con coincidencias.
- Botones para abrir o cerrar todo.
- Modo claro y oscuro automático según el sistema.
- Diseño adaptable a celular, navegación por teclado y respeto por la preferencia de movimiento reducido.

## Estructura del proyecto

```text
ingenieria-software-2027/
├── index.html     Estructura de la página
├── styles.css     Diseño, tema claro y oscuro, animaciones
├── script.js      Contenido (objeto DATA) y comportamiento
└── README.md      Este documento
```

## Cómo usarlo

1. Descarga los cuatro archivos en una misma carpeta.
2. Abre `index.html` con doble clic en cualquier navegador moderno.
3. Para publicarlo, sube la carpeta a GitHub Pages, Netlify o Vercel.

## Cómo editar el contenido

Todo el texto vive en el arreglo `DATA` de `script.js`. Para agregar un tema nuevo, añade un objeto con esta forma y aparecerá su botón automáticamente:

```js
{
  id: "seguridad",
  t: "Ciberseguridad",
  i: "Introducción del tema.",
  s: [["Subtítulo", [L("Nombre", "Descripción")]]]
}
```

## Tecnologías

HTML5 semántico, CSS3 con variables, Grid y transiciones, y JavaScript moderno sin librerías. Las tipografías (Bricolage Grotesque, IBM Plex) se cargan desde Google Fonts y tienen alternativas locales si no hay conexión.

## Autoría

Material de apoyo académico preparado para la **Universidad de Caldas**, Colombia.

---

<div align="center">

*Aprender el pasado de la programación es la mejor manera de elegir bien las herramientas del futuro.*

</div>
