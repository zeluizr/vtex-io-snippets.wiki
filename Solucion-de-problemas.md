# Solución de problemas

## No aparece ninguna sugerencia de bloque

Tres condiciones tienen que cumplirse a la vez:

1. **El archivo está bajo `store/`.** Fuera de ahí la extensión no ofrece bloques.
2. **El archivo no es de la lista excluida.** `interfaces.json`, `routes.json`,
   `manifest.json`, `widgets.json`, `content-types.json`, `content-schemas.json`,
   `sender.json` y `plugins.json` se ignoran a propósito: no declaran bloques.
3. **El cursor está en la raíz del archivo.** El bloque entero sólo se ofrece donde de
   verdad se define.

## Dentro de `props` no sale nada

Es intencional. Ahí sólo caben propiedades, y quien completa es el JSON Schema, con las
props del bloque concreto. Si tampoco ves las props, comprueba que el archivo case con uno
de los patrones del esquema: `blocks.json`, `blocks.jsonc`, `**/store/blocks/**/*.json`,
`**/store/**/*.jsonc` o `**/store/*.jsonc`.

## `Ctrl + Espacio` no abre las sugerencias en macOS

macOS se queda con ese atajo para *Seleccionar la fuente de entrada anterior*, así que nunca
llega a VS Code. Dos salidas:

- Usa **`Cmd + I`**, que también dispara las sugerencias en VS Code.
- O libera el atajo en **Ajustes del Sistema → Teclado → Atajos de teclado → Fuentes de
  entrada** y desmarca *Seleccionar la fuente de entrada anterior*.

## Go to Definition no salta

El índice se construye recorriendo `**/store/**/*.{json,jsonc}` del workspace, ignorando
`node_modules`. Si el bloque está definido fuera de esa ruta — en otra carpeta del
repositorio, o en otro repositorio abierto en otra ventana — no está en el índice.

El índice se invalida solo cuando un archivo de tema se crea, cambia, se borra o se edita.
No hace falta recargar la ventana.

## El hover no aparece sobre un id

El hover pide que el bloque tenga **definición y al menos una referencia**. Sin esa
condición, aparecería también sobre nombres de prop como `blockClass` o `label`, que son
strings con la misma forma que un id.

## El autocompletado de `var(--...)` no ofrece mis tokens

Comprueba en qué orden busca la extensión:

1. `styles/configs/tokens.json`
2. `tokens.json` en la raíz del workspace
3. el `assets/tokens.json` embebido

Se queda con **el primero que exista**. Si tienes los dos, gana el de `styles/configs/`.

Si tu JSON tiene un error de sintaxis, la extensión **conserva los tokens anteriores** en
vez de vaciarse, así que puede que estés viendo la lista buena de hace un momento. Corrige
el JSON y se recarga solo al guardar.

## Apliqué el preset de confort y el editor se ve igual

Casi siempre es la fuente. Si **Google Sans Code** no está en el disco, VS Code cae al
fallback en silencio. El comando avisa antes de aplicar y ofrece copiar el comando de
instalación:

```bash
brew install --cask font-google-sans-code
```

Después de instalarla, reinicia VS Code y vuelve a lanzar el comando.

## Los iconos no cambian después de activar el tema

Los tres temas se activan por separado y ninguno se enciende solo:

- Color: `Cmd/Ctrl + K`, `Cmd/Ctrl + T` → **Puelche**.
- Archivos: `Preferences: File Icon Theme` → **Puelche**.
- Interfaz: `Preferences: Product Icon Theme` → **Puelche**.

## Un icono de la interfaz se ve como el de VS Code

Es lo esperado. La cobertura del product icon theme es parcial a propósito: los 58 glifos
propios cubren lo más visible, y todo lo demás cae en el codicon nativo, que siempre se verá
mejor que un dibujo forzado. Las métricas de la fuente están igualadas al codicon para que
la mezcla no cante.

## Un archivo tiene el icono de Claude y es un `.md`

Es la precedencia de VS Code: **`fileNames` gana a `fileExtensions`**. `CLAUDE.md` y
`AGENTS.md` llevan marca propia por nombre, no por extensión.

## Nada de esto lo explica

Abre un [issue](https://github.com/zeluizr/vtex-io-snippets/issues) con la versión de la
extensión, la de VS Code, el sistema operativo y, si aplica, un trozo del archivo donde
falla.
