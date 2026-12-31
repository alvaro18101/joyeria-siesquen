# Joyería Siesquén

Web catálogo de una joyería de Chancay y Huaral (Perú). Sitio estático, en español, sin backend ni pago en línea: el cliente ve el producto y contacta por WhatsApp. Producción: https://joyeria-siesquen.netlify.app/

## Commits

- **No añadir coautoría de Claude**: nada de `Co-Authored-By: Claude ...` ni otra atribución a Claude o a IA en los mensajes de commit.
- Mensajes en inglés, en imperativo, con mayúscula inicial y sin prefijos tipo `feat:`. Ej.: `Fix hrefs in catalog`, `Add new category: bracelets`.
- Las altas de productos usan siempre `Add product images and update JSON`.
- Se trabaja directamente sobre `main`.

## Comandos

- `npm run dev`: servidor local en `localhost:4321`
- `npm run build`: genera `dist/` (ignorado por git)
- `npm run preview`: sirve el build

No hay tests, linter ni `astro check` configurados; `npm run build` no comprueba tipos.

**No ejecutar `npm run build` con `npm run dev` abierto**: comparten la caché `node_modules/.vite` y las páginas de producto se quedan en blanco (`jsxDEV is not a function`). Se arregla reiniciando el servidor y vaciando la caché del navegador.

## Stack

Astro 5 (salida estática), React 19 solo para partes interactivas, Tailwind CSS 4 mediante `@tailwindcss/vite` (sin `tailwind.config`) y `astro-icon` con iconos Lucide (`<Icon name="lucide:gem" />`). TypeScript en modo strict.

## Estructura

- `src/pages/`: rutas en inglés (`/catalog`, `/catalog/[category]`, `/products/[id]`, `/collections`, `/collections/[collection]`, `/contact`)
- `src/layouts/Layout.astro`: head, SEO, Header y Footer; acepta `title`, `description`, `image`, `url`
- `src/components/cards/`: tarjetas; `sections/<página>/`: secciones; `sections/layout/`: Header y Footer; `pages/` e `icons/`: componentes React
- `src/data/`: `products.json`, `categories.json` y `collections.json`, la única fuente de datos
- `src/styles/global.css`: fuente y colores del tema
- `public/products/`: imágenes de productos que usa la web. Las de `src/assets/images/products/` son copias antiguas sin uso.

## Datos

### Añadir un producto

1. Guardar la imagen en `public/products/<id>.jpg`.
2. Añadir el objeto **al final** de `src/data/products.json` con el siguiente `id` correlativo:

```json
{
    "id": 86,
    "image": "/products/86.jpg",
    "name": "Nombre",
    "price": 129.0,
    "offer_price": null,
    "category": "Anillos",
    "subcategory": null,
    "description": "...",
    "material": "Plata de ley 925",
    "stock": null,
    "date": "2026-08-21"
}
```

- Los `id` deben ser consecutivos y seguir el orden del array: `products/[id].astro` toma título y descripción con `productsList[productId - 1]`.
- `price` es un número (se usa `.toFixed(2)`); se muestra en soles, `S/ 129.00`.
- Los campos vacíos van como `null`, **nunca `""`**: es el formato de todo el JSON.
- `category` debe coincidir exactamente con un `name` de `categories.json`.

### Añadir una categoría

Añadirla a `categories.json` (`name` en español, `slug` en inglés) crea su página, pero hay que agregarla a mano en `src/pages/catalog/index.astro` y `src/components/sections/home/OurCategories.astro`.

### Añadir una colección

Basta con añadirla a `src/data/collections.json`: genera su página y su tarjeta en `/collections`.

- `products`: lista de `id` de productos, en el orden en que se muestran. Un producto puede estar en varias colecciones.
- `featured`: `true` la muestra en "Colecciones Destacadas"; `false`, en "Más colecciones".
- `name` en español, `slug` en inglés, `image` es la portada.
- El nombre no debe prometer materiales que las piezas no tienen (p. ej. oro rosa o esmeraldas).

## Estilo de código

- Textos visibles en español; nombres de archivos, variables, props y slugs en inglés. Comentarios en español.
- Componentes en PascalCase, un componente por archivo. Imports con el alias `@/` (→ `src/`).
- Preferir `.astro`; usar `.tsx` con `client:load` solo si hace falta interactividad.
- Indentación de 4 espacios en la mayoría de componentes; al editar, respetar la del archivo.
- Tailwind en el marcado. `<style>` solo para lo que resulta incómodo con utilidades (hover, media queries propias).
- Usar los colores del tema: `gold-1`, `gold-2`, `pearl-1`, `pearl-2`, `light-gray`, `dark-gray`. Fuente: `font-heading` (Playfair Display).
- Mobile first: base en una columna y luego `md:` / `lg:`. Patrón habitual: `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8`.
- Las tarjetas de producto (`ProductCard`, y `ProductCard2` sin categoría) reciben solo el `id` y buscan el producto en el JSON.
- El código comentado (carrito, buscador, filtros, cantidad) son funciones aplazadas: no borrarlo sin preguntar.

## Estado actual

- **Carrito desactivado**: `CartButton` abre WhatsApp, aunque sigue guardando en `localStorage` (`productCart`). Los comentarios del archivo indican qué cambiar para reactivarlo.
- `Header.tsx` (con carrito y buscador) no se usa; el activo es `Header.astro`.

## Problemas conocidos (a fecha 2026-12-30)

- SEO: `lang="en"` en una web en español, la URL canónica de todas las páginas apunta a la portada y `/og-image.png` no existe.
- Las imágenes de producto se sirven sin optimizar (unos 51 MB en total, algunas de 3120x4160) y las tarjetas tienen `alt=""`.
- `ProductProps` (`src/utils/Props.ts`) no coincide con el JSON: `price` figura como `string` y falta `material`.
