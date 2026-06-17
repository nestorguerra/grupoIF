# Grupo IF 2030 · El banco orquestador regulado

Informe narrativo (escenario superforecast + Monte Carlo, 2026–2030) sobre IA, agentes y automatización de decisiones en la División Bancaria del Grupo IF en Latinoamérica.

Página web estática, autocontenida y 100% responsive. No necesita compilación, servidor ni dependencias externas: todo —incluida la tipografía ET Book— va embebido en `index.html`.

## Archivos

| Archivo        | Para qué sirve                                                        |
|----------------|----------------------------------------------------------------------|
| `index.html`   | La web completa. Es lo único imprescindible.                         |
| `favicon.svg`  | Icono de la pestaña del navegador.                                   |
| `404.html`     | Página de error para enlaces rotos (GitHub Pages la usa sola).       |
| `robots.txt`   | Permite la indexación por buscadores.                                |
| `.nojekyll`    | Le dice a GitHub que no procese el sitio con Jekyll (buena práctica).|

> El archivo `.nojekyll` empieza por punto, así que puede aparecer **oculto** al descomprimir. Si tu sistema no lo muestra, no pasa nada: con esta web Jekyll no rompe nada. Aun así, conviene subirlo.

## Cómo publicarlo en GitHub Pages

1. Crea un repositorio nuevo en GitHub (público).
2. Sube **todos los archivos de esta carpeta a la raíz del repositorio** (no la carpeta en sí, sino su contenido: `index.html` debe quedar en la raíz).
   - Vía web: en el repo, botón **Add file → Upload files**, arrastra los archivos y haz commit.
   - O por terminal:
     ```bash
     git init
     git add .
     git commit -m "Grupo IF 2030"
     git branch -M main
     git remote add origin https://github.com/TU-USUARIO/TU-REPO.git
     git push -u origin main
     ```
3. En el repo: **Settings → Pages**.
4. En **Build and deployment → Source**, elige **Deploy from a branch**.
5. Selecciona la rama **main** y la carpeta **/ (root)**. Guarda.
6. Espera 1–2 minutos. La web quedará en:

   ```
   https://TU-USUARIO.github.io/TU-REPO/
   ```

## Que la web esté en la raíz del dominio (sin /TU-REPO)

Si quieres la URL `https://TU-USUARIO.github.io/` (sin el nombre del repo al final), crea el repositorio con el nombre exacto:

```
TU-USUARIO.github.io
```

y sube los mismos archivos. GitHub Pages lo sirve automáticamente en la raíz.

## Dominio propio (opcional)

Si más adelante quieres un dominio propio (p. ej. `informe.ncompany.es`), añade en **Settings → Pages → Custom domain** y crea un archivo `CNAME` con tu dominio dentro. Configura el DNS según las instrucciones de GitHub.

## Ver en local

Abre `index.html` con doble clic en cualquier navegador. Funciona sin servidor.
