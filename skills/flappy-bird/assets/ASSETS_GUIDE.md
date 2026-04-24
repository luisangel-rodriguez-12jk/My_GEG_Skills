# Flappy Bird — Assets Guide

El juego funciona **completamente sin imágenes** (todo se dibuja con Canvas API).  
Si quieres sprites personalizados, coloca los archivos PNG en esta misma carpeta (`assets/`) con los nombres exactos indicados abajo.

---

## Archivos opcionales

### `bird.png`
La imagen del pájaro. El juego la dibuja centrada y la rota según la velocidad vertical.

| Parámetro | Valor recomendado |
|-----------|-------------------|
| **Formato** | PNG con fondo transparente (RGBA) |
| **Tamaño** | **68 × 48 px** |
| **Orientación** | Pico apuntando a la **derecha** |
| **Contenido sugerido** | Pájaro amarillo/naranja estilo retro, con ojo y pico visibles |

---

### `pipe.png`
Textura del cuerpo de las tuberías. El juego la estira/tile verticalmente y voltea la imagen para la tubería de arriba.

| Parámetro | Valor recomendado |
|-----------|-------------------|
| **Formato** | PNG (puede tener transparencia) |
| **Tamaño** | **52 × 320 px** |
| **Orientación** | La boca (abertura) de la tubería debe quedar en la parte **inferior** de la imagen |
| **Contenido sugerido** | Tubería verde estilo arcade con brillo en el lado izquierdo |

---

### `bg.png`
Imagen de fondo del cielo. Se estira para llenar todo el canvas.

| Parámetro | Valor recomendado |
|-----------|-------------------|
| **Formato** | PNG o JPG |
| **Tamaño** | **320 × 568 px** (proporción 9:16) |
| **Contenido sugerido** | Cielo azul con nubes blancas, sin horizonte marcado para que el suelo se superponga bien |

---

### `ground.png`
Textura del suelo que se repite horizontalmente y hace scroll.

| Parámetro | Valor recomendado |
|-----------|-------------------|
| **Formato** | PNG |
| **Tamaño** | **40 × 60 px** (tile repetible) |
| **Contenido sugerido** | Franja de tierra marrón con una franja de pasto verde en la parte superior. El borde derecho e izquierdo deben coincidir para que el tiling sea fluido |

---

## Notas de implementación

- Si un archivo no existe, el juego **ignora el error** silenciosamente y usa los gráficos dibujados por código.
- Los archivos deben estar en la misma carpeta `assets/` que `game.html`.
- No hay límite de tamaño técnico, pero imágenes pequeñas cargan más rápido en el webview.
- Para sprites de pájaro con animación (flap): por ahora el juego solo usa un frame. Si quieres animación deberías modificar `game.html`.
