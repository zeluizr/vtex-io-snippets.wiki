# Generación y build

**Casi todo lo publicado es generado, nunca editado a mano.** Los generadores son
deterministas: misma entrada, mismos bytes. Esa propiedad es la que permite que la CI falle
cuando lo commiteado no coincide con lo que produce el script.

## Qué sale de dónde

| fuente | generador | salida | ¿publicada? |
|---|---|---|---|
| `data/blocks.json` | `scripts/generate-schema.js` | `schemas/vtex-blocks.schema.json`, `snippets/vtex-io.code-snippets` | sí |
| `data/icons.json` + `scripts/icon-shapes.js` | `scripts/build-icon-theme.js` | `icons/*.svg`, `themes/puelche-icon-theme.json` | sí |
| `data/product-icons.json` + `scripts/product-shapes-{a,b}.js` | `scripts/build-product-font.js` | `themes/puelche-product-icons.json`, `themes/puelche-product.woff` | sí |
| a mano | — | `themes/puelche-color-theme.json` | sí |

Lo único de la capa visual que se escribe a mano es el tema de color. Lo demás sale de un
script.

## Comandos

```bash
npm test                                  # node:test (todos los *.test.js)
node --check extension.js                 # sanity de sintaxis
node scripts/generate-schema.js           # regenera schemas/ y snippets/
npm run icons:build                       # regenera icons/*.svg + el icon theme
npm run icons:check                       # build + git diff --exit-code
npm run product:build                     # regenera el .woff + el product icon theme
npm run product:check                     # build + git diff --exit-code
npm run preview                           # regenera images/preview.png del Marketplace
node scripts/contact-sheet.js <dir>       # hojas de contacto en 16 / 24 / 32px

npx --yes @vscode/vsce package --no-dependencies   # genera el .vsix
```

`F5` en VS Code abre una ventana de desarrollo con la extensión cargada.

## El icon theme

Fuente: `data/icons.json` — el mapa `id → forma / papel / ext / names / langs`, más `roles` y
`rolesDeep` — y `scripts/icon-shapes.js`, la geometría en una rejilla de 24x24.

Dentro de las formas, dos tokens: `@c` es el color de la capa y `@d` el tono oscuro dentro de
la placa. **La pintura vive sólo en `build-icon-theme.js`**: ninguna forma declara `stroke`
ni `stroke-width`.

- Las formas lineales se declaran con `decl()` / `p()` y pasan por `stroke-outline.js`.
- Las de área usan `furado()` cuando llevan hueco.

`rolesDeep` es cada papel mezclado **al 70% con `#131F29`**, y el generador **rechaza**
cualquier otro valor. No es una convención, es una comprobación.

### El escape de la marca

`markShape()` busca `SHAPES[nombre + 'Badge']` para la carpeta y `SHAPES[nombre + 'Mark']`
para el archivo, y cae en `SHAPES[nombre]` cuando no existe ninguno. A 8px una forma
centralmente simétrica se convierte en burbuja: el badge es la variante asimétrica, de dos
elementos como mucho. `data/icons.json` no cambia en ninguno de los dos casos.

`MARK_SPAN` es el vano de contenido de las formas (20) y es el denominador de la escala.
**El techo es proporción, no escala**: la marca ocupa alrededor del 78% del vano libre del
cuerpo. Por encima del 85% la tinta toca la pared y la carpeta deja de leerse como carpeta.

### Añadir un icono

1. La forma, en `scripts/icon-shapes.js`.
2. El mapeo, en `data/icons.json`.
3. `npm run icons:build`.

**Nunca** edites `themes/puelche-icon-theme.json` ni los SVG a mano. Recuerda la precedencia
de VS Code: `fileNames` > `fileExtensions` > `languageIds`.

## La fuente de iconos de interfaz

La cadena es `SVG 16x16 → svgicons2svgfont → svg2ttf → ttf2woff`, y el detalle de por qué el
dibujo se declara en primitivas está en [Iconos de la interfaz](Iconos-de-interfaz).

Es determinista **hasta el sha256**: `svg2ttf` recibe un `ts` fijo, porque sin eso estampa
`new Date()` en la tabla `head`.

Los SVG de `icons/product/**` son material de trabajo: `.gitignore` y fuera del `.vsix`.

## Las dos cosas que rompen a usuarios ya instalados

- **`data/product-codepoints.json` es append-only.** Reordenar o borrar una entrada reasigna
  el número a otro dibujo, y cada usuario con la fuente en caché vería el icono equivocado.
- **Si tocas un icono, míralo a 16px reales.** Es el tamaño al que el explorador lo dibuja y
  es el único juez: una hoja de contacto a 32px aprueba dibujos que a 16 son un borrón.
  `node scripts/contact-sheet.js <dir>` muestra los tres tamaños lado a lado; para juzgar
  legibilidad, renderiza a 16 y amplía con `kernel: 'nearest'`, sin suavizar.

## La CI

`.github/workflows/test.yml`, en cada push y PR contra `main`:

1. Regenera el esquema y los snippets con `node scripts/generate-schema.js`.
2. **Falla si `git diff` encuentra deriva** en `schemas/` o `snippets/`.
3. Corre `node --test`.

Para los iconos, ese mismo control son `icons:check` y `product:check`, que hoy se corren en
local.

## Qué se empaqueta

`.vscodeignore` deja fuera del `.vsix`: `test/`, `scripts/`, `data/`, `docs/`, `.github/`,
`.claude/**`, `CLAUDE.md`, `AGENTS.md`, `.guilda/**`, `.DS_Store` y `package-lock.json`.

**`assets/`, `lib/`, `themes/` e `icons/` sí se publican.** El default de tokens, el código y
toda la capa de tema tienen que ir dentro.
