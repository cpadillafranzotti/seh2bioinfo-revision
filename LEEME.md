# Versión de revisión de la web de SEH²Bioinfo (en tu GitHub personal)

Esta carpeta sirve para mostrar la web a quienes la tienen que evaluar, **antes** de tocar el repositorio del simposio.
No aparece en Google: tiene `robots.txt` y la etiqueta `noindex`.

## Subirla una sola vez
1. Entrá a https://github.com con tu cuenta personal.
2. Arriba a la derecha tocá **+ → New repository**.
   - **Repository name:** `seh2bioinfo-revision`
   - Marcá **Public**. GitHub Pages es gratis solo en repositorios públicos.
   - No marques «Add a README».
   - Tocá **Create repository**.
3. En la página que aparece, tocá el enlace **uploading an existing file**.
4. Arrastrá **los archivos de adentro** de esta carpeta, no la carpeta entera:
   `index.html`, `404.html`, `favicon.png`, `og.png`, `robots.txt`, `_headers`.
   (Este `LEEME.md` no hace falta subirlo.)
5. Abajo tocá **Commit changes**.
6. Andá a **Settings → Pages**, en el menú de la izquierda.
   - En **Source** elegí **Deploy from a branch**.
   - En **Branch** elegí `main` y la carpeta `/ (root)`, y tocá **Save**.
7. Esperá 1 o 2 minutos y recargá esa misma página: arriba aparece el enlace.
   Va a ser así: **https://TU-USUARIO.github.io/seh2bioinfo-revision/**
   Ese es el enlace para compartir con quienes evalúan.

## Cada vez que haya una corrección
1. En el repositorio `seh2bioinfo-revision`, tocá **Add file → Upload files**.
2. Arrastrá el `index.html` nuevo. Reemplaza al anterior.
3. Tocá **Commit changes**. A los 1 o 2 minutos el enlace muestra la versión nueva.
   Si no la ves, recargá forzando: Ctrl+Shift+R, o Cmd+Shift+R en Mac.

## Cuando todos estén de acuerdo
Recién ahí se usa la otra carpeta, `web-nueva`, siguiendo su `LEEME.md`. Esos pasos suben la web al repositorio del simposio, primero en una rama de prueba.
Después podés borrar `seh2bioinfo-revision` en **Settings → Danger Zone → Delete this repository**, o dejarlo archivado.

## A tener en cuenta
- El repositorio es público: cualquiera con el enlace puede ver el código. No tiene datos privados; los correos del comité no están.
- Las redirecciones de direcciones viejas (`/cc`, `/mentoreo`…) solo funcionan en Netlify. En la versión de revisión no hacen falta.
- El formulario «Súmate al mapa» y los «me gusta» de Divulgación usan Google. Si los probás desde la revisión, después borrá las filas de prueba de la planilla.
