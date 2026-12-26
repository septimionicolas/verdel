# Carta impresa con zócalo blanco

Se imprime una sola vez: cada precio va en un rectángulo blanco para escribir con fibra o pegar un sticker.

| Pieza | Zócalo | Cantidad |
|---|---|---|
| A4 tapa | 40 × 16 mm | 11 |
| A4 dorso | 27 × 11 mm | 29 |
| A3, panel de promos y cervezas | 37 × 17 mm | 11 |
| A3, panel de la carta | 26 × 13 mm | 29 |

- `*-en-blanco.pdf`: sin ningún importe (tampoco «Ahorrás»), para escribir a mano.
- `*-con-precio.pdf`: con el precio de `web/menu.js` impreso en oscuro sobre el blanco.
- La A3 lleva 3 mm de sangrado; la A4 va a medida final, sin sangrado, igual que las piezas de siempre.

Los HTML salen de `node docs/carta-impresa/build.mjs`; cada PDF se imprime desde su HTML con Chrome (`--headless --no-pdf-header-footer --virtual-time-budget=10000 --print-to-pdf`).
