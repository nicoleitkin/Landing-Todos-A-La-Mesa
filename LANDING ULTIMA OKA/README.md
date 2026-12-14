# Todos a la Mesa · Caso de proyecto

Landing del caso de **Todos a la Mesa**, un club gastronómico y cultural que reúne a las comunidades italiana, armenia, judía y coreana de Buenos Aires para recuperar, transmitir y compartir sus saberes de cocina.

Grupo 18 · LAB VIII · Itkin-Pereyra-Schnaider · 2026

## Qué hay en esta carpeta

| Archivo o carpeta | Para qué sirve |
|---|---|
| `index.html` | La página completa: textos, dibujos y animaciones de scroll. |
| `logo.svg`, `isologo.png` | Logotipo e isologo. |
| `est/` | Estampillas de ingredientes del Atlas. |
| `sellos/` | Estampillas con papel, para el kit de identidad. |
| `fotos/` | Fotos con marco de estampilla. |
| `letras/` | Palabras escritas a mano (descubrí, aprendé, adquirí, atlas). |
| `docs/` | Isométrica, perspectivas de cocina y comedor, y la pieza editorial. |
| `sobremesa.mp3` | Sonido ambiente; se activa con el botón "Sobremesa". |
| `thumb.jpg` | Miniatura para compartir. |
| `video/` | Acá va el audiovisual cuando esté listo (ver abajo). |
| `.nojekyll` | Le indica a GitHub Pages que publique los archivos tal cual. |

## Cómo publicarla con GitHub Pages

1. Entrá a github.com y usá tu repositorio `Landing-Todos-A-La-Mesa` (o creá uno nuevo). Puede ser público.
2. Para actualizar, en el repositorio tocá **Add file → Upload files** y arrastrá **todo el contenido de esta carpeta** (no la carpeta en sí: `index.html` tiene que quedar en la raíz). Si no ves `.nojekyll` al arrastrar, no pasa nada.
3. Tocá **Commit changes**.
4. Andá a **Settings → Pages**. En **Source** elegí **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guardá.
5. En uno o dos minutos la página queda en `https://nicoleitkin.github.io/Landing-Todos-A-La-Mesa/`. Ese es el link para el QR.

## Cuando tengas el audiovisual

Exportalo como MP4 (H.264), llamalo `trailer.mp4` y subilo dentro de la carpeta `video/`. La página lo detecta sola y lo muestra en el bloque "La historia, en movimiento"; mientras no exista, se ve el cartel "Próximamente".

## Para probarla en tu compu

Abrir `index.html` con doble clic funciona, pero algunas cosas (como detectar el video) andan mejor con un servidor local. Desde la carpeta, en la terminal:

```
python3 -m http.server
```

y abrí `http://localhost:8000`.

## Notas

- Las tipografías (Inter y DM Sans) se cargan desde Google Fonts, así que la página necesita internet para verse con su letra.
- El link "Entrá a la web" apunta a la web del proyecto. Si cambia la dirección, buscá `Entrá a la web` dentro de `index.html` y reemplazá el `href`.
