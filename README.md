# Portafolio con carita interactiva (boceto)

Plantilla visual de portafolio de una sola página: `index.html`, sin dependencias ni build.
Solo la tipografía se carga desde Google Fonts (si falla, usa la fuente del sistema).
Todo el texto es de ejemplo: cámbialo por el tuyo. Nada es funcional salvo la carita, el tema claro/oscuro y el reloj.

## Publicar en GitHub Pages
1. Crea un repositorio público (por ejemplo `clon-repo`).
2. Sube `index.html`, `README.md` y `.nojekyll`.
3. Settings → Pages → Branch `main` / `(root)` → Save.
4. Tu sitio queda en `https://TU-USUARIO.github.io/clon-repo/`.

## Cómo funciona la carita
Es un SVG (`#avatar`) controlado por ~100 líneas de JavaScript, sin librerías.
Busca en `index.html` el bloque `CONFIGURACIÓN DE LA CARITA` para ajustar tiempos y frases.

| Comportamiento | Cómo se hace |
|---|---|
| **Los ojos siguen al mouse** | En `mousemove` se calcula la distancia del cursor al centro de la cara, se normaliza entre -1 y 1 y se mueve la pupila con `translate()`. Un `lerp` en `requestAnimationFrame` suaviza el movimiento. |
| **La cabeza se inclina** | Misma distancia horizontal × `tiltMax` grados, aplicada con `rotate()` al grupo `#head`. |
| **Parpadea solo** | Temporizador aleatorio entre `blinkMin` y `blinkMax`. Se escala el eje Y de los ojos con una curva `sin`. 15 % de las veces parpadea dos veces. |
| **Sonríe al pasar el mouse** | `pointerenter` con un retraso de 175 ms cambia la expresión a `friendly`. |
| **Reacciona al clic** | Un clic la pone feliz y muestra un globo con una frase. |
| **Se molesta y se enoja** | Varios clics seguidos (4 → molesta, 7 → enojada). Enojada cambia de color y tiembla. Si dejas de hacer clic 4 s, se calma sola. |
| **Se duerme** | Sin actividad (mouse, teclado, scroll) 45 s → con sueño; 54 s → dormida con "zzz". Cualquier movimiento la despierta. |
| **Accesibilidad** | Se activa con Enter o Espacio. Con `prefers-reduced-motion` se desactivan parpadeo, temblor y seguimiento. |

### Expresiones
El objeto `EXPRESSIONS` define cada estado con tres datos: la forma de la boca (un `path` SVG), qué tan abiertos están los ojos (0 a 1) y el color de la cara.
Para añadir una emoción nueva, agrega una entrada ahí y decide en `refresh()` cuándo se activa.

### Cambiar el dibujo
Todo el rostro está en el bloque `<!-- LA CARITA -->`. Para otro personaje, cambia las formas SVG y conserva:
- los elementos con `data-pupil` (pupilas),
- los grupos `#eyeL` / `#eyeR` con `data-cx` y `data-cy` (centro de cada ojo),
- el grupo `#head` (es el que se inclina).

## Buscador y ventana de nota
- **Buscador (paleta de comandos):** `Ctrl/⌘ + K` o clic en la barra de abajo. Escribe para filtrar (ignora tildes y mayúsculas), `↑ ↓` para moverte, `Enter` para ejecutar, `Esc` para cerrar. Los comandos están en la función `getItems()` del script: añade o quita líneas ahí.
- **Enlaces de redes:** tienen `openLink('#')`; cambia `'#'` por tu URL y se abrirá en otra pestaña.
- **Ícono del mensaje:** abre la ventana "Enviar una nota". Es solo visual: no envía nada. Cambia `tu@correo.com` (variable `EMAIL` y el enlace `mailto:`) por tu correo.
- **Calendario ("Llamada rápida"):** se abre con el ícono del calendario o con "Agendar una reunión" en el buscador. Es solo visual: puedes cambiar de mes, elegir un día y una hora y alternar 12 h / 24 h, pero no agenda nada. Los horarios de ejemplo (9:00–18:00 cada 15 min, lunes a viernes) están en la constante `WORK` del script.
- **Posición de las ventanas:** el buscador y la nota aparecen abajo, donde estaba la barra, y la barra se esconde mientras están abiertas. Se cierran con `Esc`, con la X o haciendo clic fuera.
