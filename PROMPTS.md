# Documentación de uso de IA — Plus B

A continuación, documento los prompts reales utilizados durante el desarrollo de la landing page de **Valhalla**, detallando el objetivo de cada consulta, la técnica aplicada, lo que respondió la IA y los ajustes manuales realizados.

---

### Prompt 1: Estructura base del proyecto y flujo de trabajo en Git/GitHub
- **Objetivo:** Definir cómo organizar las ramas, con qué frecuencia hacer commits (por tiempo o por sección/archivo) y en qué momento crear los Pull Requests para mantener un historial profesional.
- **Prompt exacto:** "Voy a desarrollar una landing page por fases (estructura HTML, estilos mobile-first con Tailwind, diseño responsive y documentación) haciendo commits consecutivos para mantener un historial ordenado. ¿Cuántas ramas me recomiendas crear? ¿Cada cuánto debería hacer commit (por tiempo o por sección) y en qué momento debería abrir los Pull Requests para que el flujo en GitHub sea profesional sin ser exagerado?"
- **Técnica aplicada:** Contexto (Desarrollo frontend por fases), Tarea (Estrategia de ramas, commits y PRs), Restricciones (Historial ordenado y profesional sin sobrecargar de PRs).
- **Resumen de respuesta:** La IA explicó que hacer un PR por cada commit es una mala práctica y recomendó agrupar el trabajo en 4 ramas por funcionalidad/fase (`feature/structure`, `feature/styling`, `feature/responsive` y `feature/docs`), hacer commits atómicos por cada sección completada en lugar de por tiempo, y abrir un Pull Request al finalizar cada fase para fusionarla con `main`.
- **Qué conservé/cambié:** Conservé la estructura de 4 ramas (`feature/structure`, `feature/styling`, `feature/responsive` y `feature/docs`) y el criterio de commits por sección. Al llevarlo a la práctica en GitHub, ajusté el flujo sincronizando `main` localmente con `git pull origin main` después de cada merge antes de crear la siguiente rama.

---

### Prompt 2: Maquetación del carrusel de testimonios sin JavaScript
- **Objetivo:** Completar el carrusel horizontal de testimonios en móvil/tablet usando Tailwind CSS (`scroll-snap`) y convertirlo en una grilla de 3 columnas en escritorio, ya que era la sección más compleja y la que menos había practicado.
- **Prompt exacto:** "Necesito ayuda para completar la sección de testimonios de mi landing page usando Tailwind CSS sin JavaScript. Quiero que en móvil y tablet funcione como un carrusel horizontal con scroll-snap y puntos de navegación inferiores que lleven a cada tarjeta, y que en escritorio (lg) pase a ser una grilla de 3 columnas."
- **Técnica aplicada:** Contexto (Landing page en Tailwind CSS con tokens personalizados), Tarea (Implementar carrusel responsive sin JS), Restricciones (Sin JavaScript, transición de carrusel en móvil/tablet a grid en desktop).
- **Resumen de respuesta:** La IA propuso un contenedor flexible con `overflow-x-auto snap-x snap-mandatory scroll-smooth` para el desplazamiento táctil, tarjetas con `snap-center shrink-0` y anclas (`<a href="#testimonial-1">`, etc.) como indicadores circulares inferiores ocultos en escritorio mediante `lg:hidden`.
- **Qué conservé/cambié:** Conservé la lógica de `snap-x snap-mandatory` y las anclas de navegación por ID (`#testimonial-1`, `#testimonial-2`, `#testimonial-3`). Ajusté manualmente los anchos de cada tarjeta (`w-[85vw] md:w-[45vw] lg:w-auto`), apliqué mis propios tokens de diseño (`bg-val-surface`, `bg-val-bg`, `text-val-accent`, `rounded-val-card`, `rounded-val-pill`) y añadí estados de foco accesible (`focus-visible:ring-2 focus-visible:ring-val-accent`) y `aria-label` en cada indicador.

---

### Prompt 3: Redacción y estructura del archivo README.md
- **Objetivo:** Documentar de forma clara el propósito del proyecto, la estructura de carpetas, las decisiones técnicas y el enlace de despliegue en GitHub Pages.
- **Prompt exacto:** "Ayúdame a estructurar y redactar un README.md claro y profesional para mi proyecto 'valhalla-landing-danilo-tangarife', una landing page de auditoría de software construida con HTML5 semántico, Tailwind CSS v3.4.17 por CDN (con preflight desactivado), diseño mobile-first responsive sin JavaScript y desplegada en GitHub Pages."
- **Técnica aplicada:** Contexto (Stack y restricciones técnicas del proyecto Valhalla), Tarea (Generar documentación técnica en Markdown), Restricciones (Claridad, estructura profesional y fidelidad a las tecnologías usadas).
- **Resumen de respuesta:** La IA entregó una plantilla organizada con descripción del proyecto, tecnologías utilizadas, estructura de directorios, decisiones técnicas (HTML semántico, Tailwind sin preflight, carrusel CSS) y sección para el enlace en vivo.
- **Qué conservé/cambié:** Conservé la organización general de las secciones y personalicé los comandos de instalación/ejecución, los detalles reales de mis ramas y commits, y el enlace final de publicación en GitHub Pages.

---

### Reflexión Final: Criterio de uso de IA y validación manual

Durante este proyecto utilicé la IA como apoyo puntual para resolver dudas de flujo de trabajo y desbloquear una sección específica en lugar de delegar todo el desarrollo:

- **En qué aportó valor:** Me permitió establecer desde el inicio una estrategia limpia de ramas y Pull Requests en GitHub, desbloquear la implementación del carrusel responsive con `scroll-snap` y anclas HTML sin JavaScript, y organizar la documentación final en `README.md`.
- **Qué validé y ajusté manualmente:** En el carrusel de testimonios fue necesario revisar el comportamiento visual en distintos anchos de pantalla para calibrar el tamaño de las tarjetas (`w-[85vw]` en móvil y `md:w-[45vw]` en tablet), integrar los tokens de color y bordes propios de Valhalla (`val-*`) y asegurar que los indicadores inferiores contaran con `aria-label` y estilos de enfoque visibles (`focus-visible`) para accesibilidad con teclado.