# La spec de dibujo

El documento normativo es
[`docs/traco-puelche.md`](https://github.com/zeluizr/vtex-io-snippets/blob/main/docs/traco-puelche.md).
Manda sobre las dos rejillas — la de 24x24 de los iconos de archivo y la de 16x16 de los
glifos de interfaz — y **se lee antes de dibujar**, no después. Esta página es el resumen.

## Las constantes

| | rejilla 24 | rejilla 16 |
|---|---|---|
| grosor de marca, en la declaración | 3.7 | 1.35 |
| radio de esquina | 2 | 1.35 |
| caja de contenido | 2 a 22 | 1.5 a 14.5 |

El 3.7 declarado da alrededor de 2 en pantalla, después de la escala. Punta y junta
**redondas**.

La regla que amarra todo: **radio de esquina = grosor del trazo**.

El hueco tiene su propio piso: **1.6u** en la rejilla de 24. Y un disco por debajo de radio
3.4 desaparece a 16px.

## Los techos

- **Como mucho 3 elementos por marca** en la spec general, y **2 en la marca de archivo**,
  cobrado por prueba.
- **3 elementos visuales por glifo** de interfaz. A 16px nada más se lee.

Contar etiquetas ya no mide nada, porque una forma declarada en primitivas sale como **un
solo `<path>`**. Quien responde es `PRIM_COUNT`, que rellena `decl()` en
`scripts/icon-shapes.js`. Cuando primitiva y elemento visual divergen — la «T» son dos líneas
y una sola letra — `decl()` recibe la cuenta explícita.

## Archivo y carpeta son dos capas, y las dos son área

La placa (`plate`, `folder`, `folderOpen`) es una silueta sólida con `fill` en el color del
papel. La marca inscrita se rellena encima, en el **tono oscuro** del mismo papel.

Mancha se lee a 16px; un trazo de 1.33px no. Vale para la placa y vale para la marca.

**Nada en el conjunto declara `stroke`.** Una forma lineal se declara en primitivas de trazo y
sale como contorno relleno por `scripts/stroke-outline.js`, el mismo camino que los glifos de
producto. El detalle interno es un **hueco** con `fill-rule="evenodd"`, nunca un segundo
color.

**La placa ocupa 0.5..23.5, no la caja de contenido 2..22.** La caja es la regla del trazo; la
placa es área y no la obedece. VS Code clava el icono en 16px, y después de eso cuánto de la
caja de 24 ocupa el dibujo es la única palanca de tamaño que queda.

**La marca de archivo no puede llevar marco**, porque el marco pasó a ser la placa. Por eso
`javascript`, `typescript` e `image` perdieron su rectángulo de 19x19, y `doc` y `markdown`
perdieron la página.

## Las dos excepciones

1. **Las marcas de terceros son sólidas.** `claude`, `npm`, `yarn`, `prettier`, `eslint`,
   `docker`, `git`, `github`, `vtex`. Declaran `fill="@c" stroke="none"` en un único `<path>`,
   con `fill-rule="evenodd"` si llevan hueco. Un logo en monoline a 8px se convierte en
   telaraña. Es también la razón de que `CLAUDE.md` lleve el sunburst siendo un `.md`: manda
   `fileNames`.
2. **Los glifos de producto no se trazan.** Ver [Iconos de la interfaz](Iconos-de-interfaz).

## De dónde viene la paleta

La paleta es **de la casa**, y es la misma para el tema de color y para los iconos. Cinco
anclas dadas con el hex intacto — `#FF6E61`, `#FFB84D`, `#FCE2A1`, `#4EB7AC`, `#3C9CD7` — y lo
que falta se deriva en los dos arcos de tono que ellas dejan vacíos: 96° de verde y 136° de
morado y rosa, en LCh, con L\* y croma en la franja de las anclas.

Cada derivada tiene coordenada; ninguna se eligió a ojo. Dos quedan fuera del arco por ser
neutro, `papel` y `dim`, y la razón está escrita en la spec.

El fondo también es derivado: el ancla azul a croma bajo da `#131F29`. El acento `#F6C92D`
**no** lo es, porque es marca de inmmerce y no un tono de sintaxis.

Los nombres de papel son el nombre del tono: `coral`, `teal`, `azul`, `mint`, `verde`,
`lilas`, `indigo`, `creme`, `ambar`, `papel`, `dim`. Son **11**, con un piso de ΔE76 10 entre
ellos; el par más cercano es `lilas` contra `indigo`, a 11.4.
