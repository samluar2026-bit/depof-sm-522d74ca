# Guías de webs

Bienvenido a tu espacio de depof. Aquí tienes una guía rápida para crear tu web.

## Archivos principales
- `index.html`: la página de inicio de tu web. Edítalo para cambiar lo que se ve.
- `style.css`: los estilos (colores, tamaños, fuentes). Enlázalo con `<link rel="stylesheet" href="style.css">`.
- `script.js`: la lógica de la web. Enlázalo con `<script src="script.js"></script>`.
- `save/`: carpeta para guardar archivos de tus webs (copias, imágenes, versiones, recursos).

## Formatos que puedes usar
- HTML, CSS y JavaScript (con paquetes npm en `<script type="module">`, por ejemplo `import * as THREE from "three"`)
- TypeScript (`.ts`) y proyectos estilo Vite (`index.html` + `src/main.ts`)
- React 19 (`.jsx` / `.tsx`), Vue 3.5 (`.vue`), Svelte 5 (`.svelte`), Preact y Lit
- SCSS / Sass (`.scss`, `.sass`) y Less (`.less`)
- Tailwind CSS 3 y 4 (`@import "tailwindcss"`), Bootstrap 5.3, Bulma, Pico, Alpine.js y htmx 2
- Python (`.py`, con numpy, pandas…) y Ruby 3.4 (`.rb`) en el navegador
- PHP 8 (`.php`, `index.php` como página), Lua 5.4 (`.lua`), SQL con SQLite (`.sql`) y CoffeeScript (`.coffee`)
- Markdown (`.md`) con diagramas Mermaid, y visor de JSON, CSV y texto
- Next.js (con `package.json` y la carpeta `pages/` o `app/`)

## Webs grandes
- Divide tu web en varias páginas (`about.html`, `tienda/index.html`): cada una tiene su propia URL en la vista previa.
- Pon las piezas repetidas en `components/` y las secciones en `pages/` (Depof App Kit las carga solas).
- Separa estilos y lógica en varios archivos dentro de carpetas (`css/`, `js/`, `src/`).
- Para proyectos con servidor, inicios de sesión y API usa Next.js y **Publicar con servidor**.

## IA con GenerateDepofai (sin API key)

Tus webs pueden responder con IA usando `GenerateDepofai`. Funciona en tu espacio, en los de colaboradores aprobados, en los públicos y en la web publicada; Depof gestiona los modelos y ya tiene CORS abierto.

```html
<p id="saludo">…</p>
<script>
  GenerateDepofai.text("Escribe un saludo corto para mi web").then((t) => saludo.textContent = t);
</script>
```

Comandos:
- `GenerateDepofai.text(prompt)`: una respuesta de texto.
- `GenerateDepofai.chat(mensaje)`: conversación que recuerda los mensajes anteriores.
- `GenerateDepofai.json(prompt)`: devuelve un objeto JSON.
- `GenerateDepofai.image(prompt)`: devuelve la URL de una imagen.
- `GenerateDepofai.configure({ ... })`, `.config()`, `.reset()` y `.models()`.
- Sin código: `<p data-generatedepofai="Escribe un eslogan"></p>`.

Pruébalo aquí mismo: en la vista previa de este readme sale el botón **Probar**.

```generatedepofai
return await GenerateDepofai.text("Dime hola en una frase");
```

### Configuración automática
No tienes que configurar nada: `GenerateDepofai` consulta su configuración en Supabase Depof, que responde con **Gemini** usando la `GEMINI_API_KEY` de Depof (tú no ves ni necesitas ninguna clave). Si Gemini está ocupado, Depof usa otro modelo gratis. Puedes verla en **Depof models › GenerateDepofai**.

- `GenerateDepofai.config()`: muestra la configuración que está usando.
- `GenerateDepofai.configure({ tono: "divertido" })`: cambio puntual desde tu código (opcional).
- Fuera de Depof: `<script src="https://depof.lovable.app/api/public/generatedepofai"></script>`.

## Consejos
1. Empieza por `index.html` y mira la vista previa.
2. Usa la IA de depof para pedir cambios y revisa antes de aceptarlos.
3. Guarda copias importantes en la carpeta `save/`.
4. Cuando esté lista, pulsa **Publicar** para tener tu enlace.
5. Invita colaboradores si quieres trabajar en equipo.

## Guías útiles
- HTML: https://developer.mozilla.org/es/docs/Web/HTML
- CSS: https://developer.mozilla.org/es/docs/Web/CSS
- JavaScript: https://developer.mozilla.org/es/docs/Web/JavaScript
- React: https://es.react.dev/learn
- Next.js: https://nextjs.org/docs
