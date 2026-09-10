# Iconos de archivo y carpeta

51 iconos de archivo y 42 de carpeta, coloreados con el mismo esquema de papeles que el
tema, así que el explorador y el editor hablan el mismo idioma visual.

Actívalos desde la paleta de comandos (`Cmd/Ctrl + Shift + P`) con
**`Preferences: File Icon Theme`** → **Puelche**.

## Dos capas, y las dos son mancha

Cada icono son dos capas: una **silueta sólida** — la carpeta, o la hoja de papel — con el
color del papel semántico, y encima la **marca** de lo que contiene, también sólida, en un
tono oscuro del mismo color.

La razón es el tamaño real. En el explorador el icono se dibuja a **16px**, y ahí un trazo
de 1.33px se pierde sobre el fondo oscuro mientras que una mancha se lee de un vistazo. Eso
vale para la silueta y vale para la marca: en todo el conjunto no queda un solo `stroke`.
Lo que antes era una línea encima ahora es un **hueco calado**, con `fill-rule="evenodd"`,
nunca un segundo color.

Cuidado con la comparación fácil: el Material Icon Theme **no** usa trazo en ninguna parte,
y su contraste interno entre silueta y motivo va de 1.70:1 a 2.94:1, por debajo del piso de
3:1 de esta casa. De ahí se tomó el relleno, no el piso.

### El tono oscuro no se elige

Es el mismo color del papel **mezclado al 70% con el fondo del editor** (`#131F29`), y el
generador rechaza cualquier otro valor. El peor caso medido del conjunto queda en **3.25:1**
entre silueta y marca, por encima del mínimo de 3:1 para elemento gráfico, y está clavado en
`test/icons.test.js`.

El sistema tiene además un **piso de luminancia**: una silueta demasiado oscura no deja
espacio para la marca. Eso fue lo que descartó el primer `dim`, `#7D8A99`, que pasaba
raspando a 3.05:1.

## Una color por familia

El papel no se elige caso a caso: es la **familia** a la que pertenece la entrada. Es lo que
hace que el árbol se lea como bloques y no como un mosaico. La tabla vive en
`test/icons.test.js` y una asignación suelta en `data/icons.json` falla la prueba.

Son **11 papeles**, con un piso de ΔE76 10 entre ellos. El par más cercano es `lilas` contra
`indigo`, a 11.4.

| papel | color | familia |
|---|---|---|
| `lilas` | `#AA91E0` | VTEX: `store`, `blocks`, `templates`, `messages`, `pixel`, `admin`, `checkout`, `masterdata`, `sitemap`, y los archivos `manifest`, `routes`, `blocks`, `style` |
| `indigo` | `#8C98E9` | vitrina: `home`, `product`, `search`, `landing`, `header`, `footer`, `cart`, `account` |
| `coral` | `#FF6E61` | frontend: `react`, `components`, `.tsx`, `.html` |
| `teal` | `#4EB7AC` | backend: `node`, `graphql`, `clients`, `hooks`, `.js`, `.jsx`, `.sh`, `.py` |
| `azul` | `#3C9CD7` | código compartido: `src`, `types`, `schemas`, `snippets`, `data`, `utils`, `.json`, `.ts`, `.sql`, `.yaml` |
| `mint` | `#4EC59A` | herramienta: `scripts`, y los archivos de configuración de build |
| `creme` | `#FCE2A1` | estilo: `styles`, `.css`, `.sass` |
| `ambar` | `#FFB84D` | recurso: `assets`, `images`, `fonts`, `iconpacks`, imagen, vector, fuente, archivo comprimido, vídeo, audio |
| `papel` | `#C9BFA8` | documento: `docs`, `.md`, README, CHANGELOG, LICENSE, `.txt`, `.pdf` |
| `verde` | `#7DBB69` | prueba: `test`, `.vue`, `.svelte` |
| `dim` | `#8592A1` | generado y oculto: `dist`, `node_modules`, `config`, `.github`, `.gitignore`, lockfiles, `.env` |

La excepción declarada son las marcas de terceros, que llevan el papel más cercano al color
de la propia marca.

## Cubre la estructura real de VTEX IO

Lo que los diferencia de un pack genérico es que la cobertura sigue **los builders de VTEX
IO**, no una lista genérica de lenguajes. Tienen carpeta propia:

```
store   react   node    graphql   messages   styles   admin   pixel
assets  docs    checkout-ui-custom   sitemap   masterdata   configuration
```

Más la estructura de dentro del tema — `store/blocks`, `store/templates`,
`styles/iconpacks` — y las páginas de la tienda: `home`, `product`, `search`, `header`,
`footer`, `landing`, `cart`, `account`. Y los archivos `manifest.json`, `routes.json`,
`blocks.json`, `interfaces.json`, `style.json` y `.vtexignore`.

En total: **80 extensiones, 79 nombres de archivo, 117 nombres de carpeta y 26
`languageIds`**, sobre 138 definiciones de icono.

## Marcas de terceros

Los nombres conocidos llevan marca propia aunque la extensión diga otra cosa, porque en
VS Code la precedencia es **`fileNames` > `fileExtensions` > `languageIds`**. Por eso
`CLAUDE.md` y `AGENTS.md` llevan el *sunburst* de Claude y no el icono de Markdown. Igual
con npm, yarn, Prettier, ESLint, Docker, Git, GitHub y VTEX.

Estas marcas son la segunda excepción de la spec: se dibujan **sólidas**, en un solo
`<path>` con `fill` y sin `stroke`, porque un logo en monoline a 8px se convierte en telaraña.

Son reinterpretaciones redibujadas para los 16px del explorador, no el asset oficial: a ese
tamaño la fidelidad se pierde y lo que queda es la silueta.

## Se generan, no se editan

`themes/puelche-icon-theme.json` y los SVG de `icons/` son **salida de un generador**. No los
edites a mano. La fuente es `data/icons.json` más `scripts/icon-shapes.js`, y el detalle está
en [Generación y build](Generacion-y-build) y en [la spec de dibujo](Spec-de-dibujo).
