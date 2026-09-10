# Instalación

La extensión se distribuye sólo por el **VS Code Marketplace**. No hay otra fuente oficial;
el `.vsix` que se adjunta a cada Release de GitHub es el mismo artefacto, publicado ahí
para quien necesita instalar sin conexión al Marketplace.

## Desde VS Code

Busca **«VTEXIO Snippets by commente.me»** en la vista de extensiones, o instálala desde Quick Open
(`Cmd/Ctrl + P`):

```
ext install commenteme.vtex-io-intellisense
```

## Desde el terminal

```bash
code --install-extension commenteme.vtex-io-intellisense
```

## Sin conexión, desde el .vsix

Descarga el `.vsix` de la
[Release](https://github.com/zeluizr/vtex-io-snippets/releases) que quieras y:

```bash
code --install-extension vtex-io-intellisense-4.1.0.vsix
```

## Requisitos

VS Code **1.60** o superior. No hay dependencias de runtime: la extensión usa sólo la API
`vscode` y `fs` / `path` de Node, así que no instala nada más en tu máquina.

## Qué se activa solo, y qué no

Se activa solo:

- Los snippets de bloque, la navegación y la validación de JSON, al abrir un `.json` o
  `.jsonc`. La extensión activa además las sugerencias dentro de strings para esos dos
  lenguajes, que VS Code trae apagadas por defecto y sin las cuales el autocompletado de
  bloques no dispararía nunca.
- El autocompletado de variables CSS, al abrir un `css`, `scss`, `less` o `postcss`.

No se activa solo, porque cambiar el aspecto del editor de quien instala es invasivo:

- **El tema de color.** `Cmd/Ctrl + K` seguido de `Cmd/Ctrl + T` y elige **Puelche**.
- **Los iconos de archivo.** Paleta de comandos → `Preferences: File Icon Theme` → **Puelche**.
- **Los iconos de la interfaz.** Paleta de comandos → `Preferences: Product Icon Theme` → **Puelche**.

Los tres de una vez, más la fuente y el respiro de lectura, con el comando
`VTEX: Aplicar ajustes de conforto do Puelche`. Ver [Comandos](Comandos).

## Comprobar que funciona

1. Abre un tema de VTEX IO Store Framework — cualquier repo con una carpeta `store/`.
2. Abre `store/blocks/home.jsonc` (o el archivo de bloques que tengas).
3. En la raíz del archivo escribe una comilla y empieza a teclear `rich-text`.

Debería aparecer el snippet del bloque con su descripción y una vista previa del cuerpo.
Si no aparece nada, ve a [Solución de problemas](Solucion-de-problemas).
