# Bloques y snippets

El catálogo trae **385 snippets** de bloques nativos del Store Framework, de **62 apps**
de VTEX. De los 393 bloques que la base conoce, **258 tienen props documentadas** con su
tipo y, cuando el bloque lo define, con los valores del enum.

## Dónde funciona

En archivos `.json` y `.jsonc` que estén bajo una carpeta `store/`. Eso cubre
`store/blocks/**`, `store/blocks.jsonc`, `store/home.jsonc` y cualquier subcarpeta.

Quedan fuera, a propósito, los archivos de `store/` que **no declaran bloques** y sólo
ensuciarían el índice con definiciones falsas:

```
interfaces.json   routes.json      manifest.json    widgets.json
content-types.json   content-schemas.json   sender.json   plugins.json
```

## Sugerencias sensibles al contexto

Ésta es la diferencia con un pack de snippets normal. `contributes.snippets` de VS Code no
tiene noción de contexto: un snippet declarado para `json` se ofrece en **cualquier** punto
del archivo, así que dentro de `"props": { ... }` el editor te proponía los 385 bloques
enteros, donde sólo caben propiedades. Aquí los bloques los sirve un proveedor propio, que
mira dónde está el cursor y decide.

| dónde está el cursor | qué se ofrece |
|---|---|
| raíz del archivo | el **bloque entero**, con sus props y placeholders |
| dentro de `children`, `blocks`, `before`, `after`, `around` | el **id** de un bloque ya definido en tu tema |
| dentro de `props` | nada de la extensión: ahí manda el JSON Schema, con las propiedades del bloque |

El lector de contexto tolera JSON incompleto o inválido después del cursor, porque ése es
el caso normal mientras escribes: nunca lee más allá de la posición del cursor.

### Bloque entero, en la raíz

Escribe el nombre del bloque, o el mismo nombre con el prefijo `v-` si prefieres que no se
mezcle con otras sugerencias. Aceptar el snippet inserta la definición completa:

```jsonc
"accepted-payment-methods#${1:id}": {
  "props": {
    "paymentMethods": "${2|mastercard,visa,diners club|}",
    "showInColor": ${3|true,false|}
  }
}
```

Las props con enum llegan como una lista de opciones: `Tab` te lleva de un placeholder al
siguiente y las flechas eligen el valor, sin salir del editor a buscar la documentación.

### Id de bloque, dentro de un array

Dentro de `children` y sus hermanos, lo que cabe no es el cuerpo de un bloque sino el id de
uno que **ya existe en tu tema**. Eso se saca del índice del workspace, no del catálogo, así
que las sugerencias incluyen tus propios bloques y muestran en qué archivo están definidos.

## Navegación

Sobre cualquier id de bloque de tu tema:

| acción | atajo | qué hace |
|---|---|---|
| **Go to Definition** | `Cmd/Ctrl + clic`, o `F12` | salta de la referencia a donde el bloque está definido |
| **Find All References** | `Shift + F12` | lista todos los usos del bloque en el tema |
| **Hover** | pasar el ratón | muestra el archivo y la línea donde está definido, y cuántas referencias tiene |

El rango que se resalta es el **token completo**, no la palabra bajo el cursor. Importa
porque el rango de palabra de VS Code rompe en `.`, `#` y `-`, y sin esto el enlace de
`Cmd + clic` cubriría sólo `context` dentro de
`list-context.image-list#hero-banner`.

El hover pide que el bloque tenga al menos una referencia además de la definición. Es lo
que evita que aparezca un hover sobre nombres de prop como `blockClass` o `label`.

### Cómo se construye el índice

Al primer uso, la extensión recorre `**/store/**/*.{json,jsonc}` del workspace, ignorando
`node_modules`, y guarda un mapa `id → { definiciones, referencias }`. El índice se cachea y
se invalida cuando un archivo de tema se crea, cambia, se borra o se edita en el editor. No
hay que recargar la ventana.

Un id cuenta como **definición** cuando aparece como clave de un objeto — `"id": { ... }` —
y como **referencia** cuando aparece citado dentro de un array de bloques. Las claves
estructurales del propio formato se descartan: `props`, `children`, `blocks`, `before`,
`after`, `around`, `title`, `then`, `else`, `component`, `context`, `content`.

## Validación de JSON

El esquema `schemas/vtex-blocks.schema.json` se aplica solo a:

```
blocks.json                blocks.jsonc
**/store/blocks/**/*.json  **/store/**/*.jsonc   **/store/*.jsonc
```

Valida el nombre del bloque, el tipo de cada prop y los valores permitidos de los enums.
El esquema es **generado** desde `data/blocks.json`; ver [Generación y build](Generacion-y-build).

## Qué cubre el catálogo

La cobertura se mide contra el `store/interfaces.json` real de cada app de VTEX, traído del
repositorio público, no contra la documentación:

| métrica | valor |
|---|---|
| apps analizados | 65 |
| bloques exigidos | 393 |
| bloques cubiertos | 381 |
| **cobertura global** | **97%** |

Lo que falta está listado, app por app, en
[`docs/coverage-report.md`](https://github.com/zeluizr/vtex-io-snippets/blob/main/docs/coverage-report.md).
Los bloques deprecados, los de sólo contexto y los abstractos (`unstable--`, `__fold__`,
wrappers) se cuentan aparte y no se exigen.
