# VTEXIO Snippets by commente.me

**Tema, iconos, snippets e IntelliSense para quien construye en VTEX.**

Extensión de VS Code con todo lo que necesita un tema de **VTEX IO Store Framework**:
snippets de bloques y props con enums y validación en `store/blocks`, rutas y
contentSchemas; validación de JSON; autocompletado de las variables CSS del VTEX Style; y
un tema de color con sus iconos de archivo y de interfaz.

[![marketplace](https://badgen.net/vs-marketplace/v/commenteme.vtex-io-intellisense?label=marketplace&color=F71963)](https://marketplace.visualstudio.com/items?itemName=commenteme.vtex-io-intellisense)
[![instalaciones](https://badgen.net/vs-marketplace/i/commenteme.vtex-io-intellisense?label=instalaciones)](https://marketplace.visualstudio.com/items?itemName=commenteme.vtex-io-intellisense)
[![licencia](https://badgen.net/github/license/zeluizr/vtex-io-snippets?label=licencia)](https://github.com/zeluizr/vtex-io-snippets/blob/main/LICENSE)

Se instala desde el [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=commenteme.vtex-io-intellisense).
Ese es el único lugar de distribución; esta wiki es la documentación completa.

## Qué trae

| | |
|---|---|
| **385 snippets** de bloques del Store Framework, con enums en las props | [Bloques y snippets](Bloques-y-snippets) |
| Go to Definition, Find All References y Hover sobre los ids de bloque del tema | [Bloques y snippets](Bloques-y-snippets) |
| Validación de JSON contra el esquema de bloques | [Bloques y snippets](Bloques-y-snippets) |
| Autocompletado de `var(--...)` a partir de tu JSON de tokens | [Variables CSS del VTEX Style](Variables-CSS) |
| Tema de color oscuro **Puelche**, 9 papeles semánticos | [El tema Puelche](Tema-Puelche) |
| 51 iconos de archivo y 42 de carpeta, con la estructura real de VTEX IO | [Iconos de archivo y carpeta](Iconos-de-archivo) |
| 58 glifos propios para la interfaz de VS Code | [Iconos de la interfaz](Iconos-de-interfaz) |
| Tres comandos: tokens.css y el preset de confort | [Comandos](Comandos) |

## Por dónde empezar

1. [Instalación](Instalacion) — instalar, activar los tres temas y el primer autocompletado.
2. [Bloques y snippets](Bloques-y-snippets) — lo que la extensión hace en un tema de verdad.
3. [Solución de problemas](Solucion-de-problemas) — si algo no aparece, empieza por aquí.

## Para quien toca el código

La extensión es JavaScript puro, sin TypeScript y sin build step, y **casi todo lo
publicado es generado, nunca editado a mano**.

- [Arquitectura](Arquitectura) — qué vive en `lib/`, qué vive en `extension.js` y por qué.
- [Generación y build](Generacion-y-build) — de dónde salen los snippets, el esquema, los iconos y la fuente.
- [La spec de dibujo](Spec-de-dibujo) — el trazo Puelche: grosor, radio, caja, badge.
- [Pruebas](Pruebas) — 149 asertos, y qué cobra cada archivo.
- [Contribuir](Contribuir) — convenciones de la casa.
- [Publicación](Publicacion) — cómo sale una versión al Marketplace.

---

_Hecho con amor y café por [zeluizr](https://github.com/zeluizr) y con la ayuda de [Claude](https://claude.ai/referral/Cz_UimA0NQ) ☕_
