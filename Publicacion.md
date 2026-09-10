# Publicación

**Publicar es empujar una tag.** No hay ningún paso manual en el Marketplace.

`.github/workflows/publish.yml` dispara con cada tag `v*` y hace tres cosas:

1. Empaqueta el `.vsix` con `@vscode/vsce package`.
2. Publica en el VS Code Marketplace con el secret `VSCE_PAT`, del publisher `commenteme`.
3. Adjunta el `.vsix` a la Release de GitHub.

**Commitear y hacer push no publica nada.** Sin tag no pasa nada.

## El orden importa

Quien decide la versión publicada es **`package.json`**, no la tag. Hay que subir la versión
y cerrar el `CHANGELOG.md` **antes** de marcar, o el Marketplace rechaza la versión repetida.

```bash
# 1. bump en package.json y cierre del CHANGELOG, commiteados
npm test
npm run icons:check
npm run product:check

# 2. la tag, después
git tag v4.1.0
git push origin v4.1.0
```

## El PAT, y la trampa que cuesta tres corridas de CI

El secret `VSCE_PAT` es un Personal Access Token de Azure DevOps. Al crearlo, **dos opciones
poco obvias son obligatorias**:

- **Organization: «All accessible organizations»**, no la organización concreta.
- **Scopes → Show all scopes → Marketplace → Manage.** El scope de Marketplace no aparece en
  la lista corta.

Si falta cualquiera de las dos, la CI falla con `TF400813: The user 'aaaaaaaa-…' is not
authorized`. Ese identificador todo ceros es la identidad anónima de Azure DevOps: significa
que el token no resolvió a nadie con derechos sobre el publisher.

Valida el token **antes** de guardarlo como secret:

```bash
npx @vscode/vsce verify-pat commenteme
```

**El PAT caduca solo, y el síntoma es el mismo `TF400813`.** Azure DevOps le pone fecha de
vencimiento a todo token, así que un secret que funcionaba deja de funcionar sin que nadie
toque nada. Pasó el 2026-09-10 con la tag `v4.1.0`: el código estaba bien, el empaquetado
salió bien y el publish murió ahí. No hace falta borrar ni rehacer la tag; se guarda el token
nuevo y se repite la misma corrida:

```bash
gh secret set VSCE_PAT
gh run rerun <id de la corrida que fallo>
```

Un aviso al guardarlo: cuidado con `pbpaste | gh secret set`. Si copias el propio comando
desde una conversación, sobrescribes el token en el portapapeles y grabas basura en el secret
sin ningún error.

## Publicación manual

Salta la CI y el secret:

```bash
npx @vscode/vsce login commenteme          # prompt oculto
npx @vscode/vsce publish --packagePath ./vtex-io-intellisense-4.1.0.vsix
```

Empaquetar sin publicar:

```bash
npx --yes @vscode/vsce package --no-dependencies
```

## Dónde vive la distribución

El **VS Code Marketplace** es el único canal oficial. El `.vsix` adjunto a cada Release es el
mismo artefacto, para instalación sin conexión.
