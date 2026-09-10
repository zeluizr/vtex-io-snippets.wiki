# Arquitectura

**JavaScript puro, sin TypeScript y sin build step.** El `main` es `extension.js` en la raíz,
tipado con JSDoc y `// @ts-check`. CommonJS, 2 espacios, sin punto y coma, comillas simples.
Sin dependencias de runtime: sólo la API `vscode` y `fs` / `path` de Node.

## El corte que ordena todo

```
lib/*.js        lógica pura, sin la API vscode  →  se prueba con node:test
extension.js    providers, comandos y el cableado que sí necesita vscode
```

Todo lo que se puede decidir mirando texto y offsets vive en `lib/`. Todo lo que necesita
`Location`, `Range`, `positionAt` o `window.show…` vive en `extension.js`. Ese corte es lo
que permite tener 149 asertos sin arrancar una instancia de VS Code.

```
extension.js          activate()/deactivate() + todos los providers y comandos
lib/blocks.js         regex y heurística de ids de bloque y archivos de tema
lib/context.js        contexto JSON bajo el cursor: define / referencia / none
lib/snippets.js       lectura del catálogo .code-snippets (usa fs)
lib/tokens.js         generador de CSS custom properties del VTEX Style
lib/comfort.js        preset de confort: fuente, ligadura, respiro
assets/tokens.json    tokens del VTEX Style por defecto (fallback embebido)
snippets/             catálogo de bloques (.code-snippets) — fuente única
schemas/              JSON Schema de los bloques (generado)
themes/               tema de color (a mano) + icon theme y product icon theme (generados)
icons/                SVGs del icon theme (generados y commiteados)
data/, scripts/       las fuentes y los generadores
test/*.test.js        node:test
```

## `lib/blocks.js`

Clasifica cada ocurrencia de un id como **definición** (`"id": { ... }`) o **referencia**
(id citado dentro de un array de bloques), decide qué archivo es indexable y reconoce las
claves estructurales.

- `TOKEN_RE` — el token de un id de bloque, incluyendo `.`, `#` y `-`. Es lo que hace que
  `Cmd + clic` cubra `list-context.image-list#hero-banner` entero en vez de sólo `context`.
- `isThemeBlockFilePath` — bajo `/store/` y fuera de la denylist de archivos que no declaran
  bloques.
- `scanOccurrences` — devuelve `{ id, isDef, index }`, con `index` apuntando a la comilla de
  apertura.

## `lib/context.js`

Recorre el texto desde 0 hasta el cursor manteniendo la **pila de contenedores JSON
abiertos**, y decide qué cabe en esa posición. Nunca lee más allá del cursor, que es lo que
le permite tolerar el JSON roto que hay siempre a mitad de una edición.

Devuelve el tipo de contexto — definición de bloque, referencia a bloque, o ninguno —, si el
cursor está dentro de una string y dónde empieza esa string.

Existe por un bug concreto: `contributes.snippets` no tiene noción de contexto, así que
dentro de `"props": { ... }` el editor ofrecía los 385 bloques enteros. Como no hay API para
filtrar una contribución estática, los bloques pasaron a servirse desde un
`CompletionItemProvider` y este módulo es quien decide dónde tiene sentido un bloque.

## `lib/snippets.js`

Lee `snippets/vtex-io.code-snippets`, que sigue siendo la fuente única de los bloques pero
ya **no** se declara en `contributes.snippets`. Trae `stripJsonComments` propio, porque el
catálogo tiene una cabecera comentada y `JSON.parse` no acepta comentarios.

Normaliza cada entrada a `{ name, prefixes, body, description }`.

## `lib/tokens.js`

`generateTokens(tokens)` recibe el JSON **ya parseado** — quien lee el archivo es
`extension.js` — y devuelve `[{ name, value, isColor }]`. Función pura, con las reglas de
nombre calcadas de lo que genera VTEX. Están en
[Variables CSS del VTEX Style](Variables-CSS).

## `lib/comfort.js`

Módulo puro: no conoce `vscode` ni toca el disco. Recibe lo que ya se leyó y devuelve lo que
hay que escribir.

- `AJUSTES` — el preset.
- `FONTE` — nombre, patrón de archivo, cask de Homebrew y URL.
- `fonteInstalada(archivos)` — recibe los nombres ya leídos de las carpetas de fuentes.
- `planejar(actual)` — qué cambia de verdad, con `de` y `para`.
- `restaurar(guardado)` — el camino de vuelta.
- `descrever(cambio)` — la línea `valor actual → valor nuevo` que ve el usuario.

## Qué hace `extension.js`

**Providers**, todos registrados en `activate()` vía `context.subscriptions.push(...)`:

| provider | lenguajes | detalle |
|---|---|---|
| Definition | `json`, `jsonc` | devuelve `LocationLink` con el token entero como origen |
| Reference | `json`, `jsonc` | incluye la declaración si el contexto lo pide |
| Hover | `json`, `jsonc` | Markdown de confianza, con enlaces `command:vscode.open` |
| Completion de bloques | `json`, `jsonc` | trigger `"` |
| Completion de tokens CSS | `css`, `scss`, `less`, `postcss` | triggers `-` y `(` |

**El índice** `id → { defs, refs }` se construye una vez, se cachea en una promesa y se
invalida con un `FileSystemWatcher` sobre `**/store/**/*.{json,jsonc}` más
`onDidChangeTextDocument`.

**Los tokens** se cargan en `activate()` con `resolveTokensSource()` y se recargan con un
watcher sobre `**/tokens.json`. Un parse inválido nunca tumba la extensión ni borra los
tokens anteriores.

**Un detalle del rango de reemplazo** que se ve poco: dentro de una string, la sugerencia
tiene que cubrir **las comillas enteras**, porque el cuerpo del snippet ya empieza con `"`.
Sin eso, aceptar la sugerencia produce `""rich-text#id": {`. Por lo mismo, el `filterText`
incluye la comilla de apertura: si no, el filtro de VS Code no casa y la lista aparece vacía.

## Al añadir una feature

- La lógica testable va a `lib/`, sin `vscode`.
- El provider o comando se registra en `activate()` con `context.subscriptions.push(...)`.
- Se actualiza `package.json` (`activationEvents`, `contributes.*`) **sin quitar** lo que ya
  hay, más `CHANGELOG.md`, `README.md` y el bump de versión en SemVer.
- **Sin dependencias de runtime nuevas**: sólo la API `vscode` y `fs` / `path` de Node.
