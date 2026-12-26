# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Tetris en JavaScript vanilla con Canvas 2D (`index.html`, `style.css`, `game.js`). Sin dependencias, `package.json`, build, linter ni tests. La interfaz y el README están en español.

## Comandos

```powershell
start index.html               # abrir directamente
python -m http.server 8000     # o servirlo en http://localhost:8000 (también: npx serve .)
node --check game.js           # comprobación de sintaxis (única verificación automática posible)
```

El comportamiento se verifica jugando en el navegador.

## Arquitectura de `game.js`

- Es un script clásico (no módulo) con estado global mutable (`board`, `current`, `next`, `score`, `dropAccum`, `animId`, etc.). `init()` lo reinicia todo y sirve tanto para el arranque como para el botón de reinicio: cualquier estado nuevo debe reiniciarse ahí.
- El índice de tipo de pieza (1–7) es a la vez el valor de las celdas en `PIECES`, lo que se guarda en `board` y el índice en `COLORS`; `0` es vacío. Añadir o cambiar piezas implica mantener `PIECES` y `COLORS` alineados y ajustar el rango en `randomPiece()`.
- `collide()` es la única comprobación de validez (movimiento, rotación con wall kicks, pieza fantasma, gravedad y game over).
- Flujo de fijado: `lockPiece()` → `merge()` → `clearLines()` (puntuación, nivel, `dropInterval`) → `spawn()` → `endGame()` si la nueva pieza colisiona. Lo disparan la gravedad en `loop()`, `softDrop()` y `hardDrop()`.
- El bucle usa `requestAnimationFrame`; pausa y game over lo detienen con `cancelAnimationFrame(animId)`, y reanudar reinicia `lastTime` para no acumular el tiempo en pausa.
- El HUD (DOM) no se redibuja en `draw()`: hay que llamar a `updateHUD()` al cambiar puntuación, líneas o nivel.

## Acoplamientos entre archivos

- El tamaño de `<canvas id="board">` en `index.html` debe ser `COLS × BLOCK` por `ROWS × BLOCK`.
- `drawNext()` asume un canvas `next-canvas` de 4×4 celdas de 30 px (120×120).
- `game.js` obtiene los elementos del DOM por `id`, y el overlay (pausa y game over comparten el mismo) se muestra u oculta con la clase `hidden`.
- Los controles se listan en `index.html` y en el README; actualizar ambos si cambian.
