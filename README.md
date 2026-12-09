# Valhalla — Landing Page de Auditoría de Software

**Nombre completo:** Danilo Tangarife Bustamante
**Clan:** Turing
**Cohorte:** Cohorte 8

## 🔗 Enlaces del Proyecto
- **Repositorio de GitHub:** https://github.com/DaniloTangarife/valhalla-landing-danilo-tangarife.git
- **Sitio en vivo (GitHub Pages):** https://danilotangarife.github.io/valhalla-landing-danilo-tangarife/

---

## 🧠 Decisiones Técnicas

1. **HTML Semántico y Accesibilidad:**
   Utilicé etiquetas semánticas de HTML5 como `<header>`, `<main>`, `<section>`, `<article>` y `<footer>` para estructurar cada bloque de la página según su función (por ejemplo, `<article>` para cada testimonio y plan de precios al ser unidades de contenido independientes). Para el acordeón de preguntas frecuentes implementé `<details>` y `<summary>` nativos, logrando interactividad sin JavaScript. Además, incorporé atributos `aria-label`, `aria-controls`, `aria-describedby`, `aria-hidden` y `aria-live="polite"` para asegurar una navegación accesible con teclado y lectores de pantalla.
2. **Estilización Exclusiva con Tailwind CSS (Sin Mezcla de Tecnologías):**
   Trabajé la totalidad de los estilos y el diseño responsive utilizando exclusivamente **Tailwind CSS v3.4.17** mediante utilidades y tokens personalizados (`val-bg`, `val-surface`, `val-footer`, `val-accent`, `val-text`, `val-muted`, `val-on-accent`, `val-error`, `val-pill` y `val-card`). Tomé esta decisión para mantener un código ordenado y emular un entorno profesional real, evitando mezclar hojas de estilo externas o tecnologías adicionales cuando no es necesario ni obligatorio.
3. **Layout con Grid y Flexbox:**
   Aplicado mediante clases utilitarias de Tailwind: utilicé **CSS Grid** (`grid`, `grid-cols-1`, `md:grid-cols-2`, `lg:grid-cols-3`) en "Nosotros", "Servicios", "Preguntas frecuentes" y "Precios" para controlar distribuciones bidimensionales y breakpoints con precisión; y **Flexbox** (`flex`, `flex-col`, `md:flex-row`) en el encabezado, los formularios de suscripción, el carrusel móvil de testimonios y el pie de página.
4. **Interactividad Pura con CSS/Tailwind (Menú Móvil, Carrusel y Validación):**
   - **Menú hamburguesa:** Implementado mediante un `<input type="checkbox" id="menu-toggle" class="peer sr-only">` como hermano directo del `<nav>`, desplegando el menú en móvil con `hidden peer-checked:block` y mostrándolo horizontal en escritorio (`lg:flex`).
   - **Carrusel de testimonios:** Resuelto en móvil y tablet con desplazamiento táctil horizontal (`overflow-x-auto snap-x snap-mandatory scroll-smooth`) y anclas por ID (`#testimonial-1`, `#testimonial-2`, `#testimonial-3`), transformándose en grilla de 3 columnas en escritorio (`lg:grid lg:grid-cols-3`).
   - **Validación de correo sin JS:** Configurada con `:user-invalid`, `:invalid:not(:placeholder-shown)` y `:has()` junto a `@apply` en el bloque `<style type="text/tailwindcss">` para mostrar bordes y mensajes de error solo tras la interacción del usuario.

## 🌟 Plus Realizados

- **Plus A · Framework CSS:** Elegí **Tailwind CSS v3.4.17** por su velocidad de maquetación, consistencia visual mediante design tokens y manejo limpio de breakpoints (`md:`, `lg:`). Siguiendo los lineamientos del proyecto, cargué la versión fija desde CDN con `corePlugins: { preflight: false }` para mantener el control total sobre los estilos base sin alterar la jerarquía semántica por defecto.
- **Plus B · IA:** Utilicé IA como apoyo puntual para estructurar el flujo de trabajo en Git/GitHub, resolver el carrusel responsive sin JavaScript y organizar la documentación. Todo el proceso está detallado en el archivo `PROMPTS.md`.

## 🚧 Retos Encontrados y Soluciones

- **Reto:** Al desactivar `preflight` en Tailwind CSS (`corePlugins: { preflight: false }`), los elementos perdían el reset base de márgenes, bordes (`border-width`) y tipografía heredada en `input` y `button`.
  **Solución:** Añadí un bloque controlado de reset base dentro de `<style type="text/tailwindcss">` (`box-sizing: border-box`, `border-width: 0`, `border-style: solid` y `font: inherit` para controles de formulario), conservando la coherencia visual en todo el sitio sin depender de archivos CSS externos.
- **Reto:** Mantener el carrusel de testimonios usable y fluido en pantallas pequeñas sin recurrir a JavaScript, logrando además que cambiara limpiamente a una grilla de 3 columnas en escritorio.
  **Solución:** Combiné utilidades de `scroll-snap` (`snap-x snap-mandatory`, `snap-center`, `shrink-0`) con anchos adaptables (`w-[85vw] md:w-[45vw] lg:w-auto`), indicadores inferiores enlazados por `href="#testimonial-N"` ocultos en desktop (`lg:hidden`) y `lg:grid lg:grid-cols-3` para resoluciones grandes.