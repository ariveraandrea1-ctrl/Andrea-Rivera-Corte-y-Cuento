# Corte y Cuento

Proyecto personal para probar herramientas de IA generativa de video, Google Flow y Gemini, haciendo piezas publicitarias cortas. Lo trabajé con el mismo método que uso en QA: cada vez que algo salía mal, anotaba qué pasó, por qué pasaba y cómo lo resolví.

El resultado son siete videos verticales para redes, cada uno con su caso de estudio. Seis usan marcas ficticias y se presentan como conceptos.

Los videos y los casos están en la página: https://ariveraandrea1-ctrl.github.io/Andrea-Rivera-Corte-y-Cuento/

## Fallos que encontré y cómo los resolví

| Fallo | Cómo lo resolví |
| --- | --- |
| Los textos y logos generados salen deformes | Los agrego en edición en lugar de pedírselos a la IA |
| Los personajes y productos cambian de una toma a otra | Los diseño primero como imagen de referencia y la uso en todas las escenas |
| Un clip de 4 segundos con varias acciones trae saltos de cámara | Una sola acción por clip |
| El diálogo se corta al final del clip | Una sola frase continua que termine antes del segundo 3 |
| Algunos clips salen horizontales aunque pida vertical | Reviso el formato 9:16 de cada clip antes de editar y regenero los que no cumplen |
| En clips largos, Gemini cambia el fondo, repite palabras o hace desaparecer objetos | Fondos más simples, cada frase pedida una sola vez y corte antes del error |
| La IA dibuja lugares genéricos (una calle de Medellín salió como un barrio chino de Nueva York) | Prompts con detalles concretos del lugar: casas de ladrillo, cables, mesas afuera |
| Aparecen logos de marcas reales en equipos o ropa | Regenero pidiendo objetos sin marca y reviso cada toma |

## Cómo trabajo cada video

1. Escribo el guion por escenas.
2. Creo personajes, productos y lugares como imágenes de referencia.
3. Genero las escenas con diálogo y personajes en Google Flow, y las de apoyo en Gemini.
4. Reviso cada clip: formato, continuidad de personajes y objetos, y que no haya cortes a mitad de una acción.
5. En edición pongo textos, logos, pantallas de apps, música y sonido.
6. Antes de cerrar, se lo muestro a alguien que no lo ha visto y ajusto lo que le parece brusco o confuso.

## Los videos

- Rocío: sérum facial. El reto era que el frasco se viera igual en todas las tomas.
- Casa Nube: recorrido por un apartamento para turistas. Los cuatro espacios tenían que parecer del mismo lugar.
- La Fonda de Doña Gloria: restaurante de comida paisa, con dos personajes y la comida como protagonista.
- Callejón: ropa urbana. La misma modelo con la misma chaqueta en cuatro lugares.
- Elyx, "Luz de neón": anuncio de un concierto, con multitud, efectos de escenario y cortes al ritmo de la música.
- La vaca: sketch con diálogo para una app de ahorro, con tres personajes y la pantalla de la app agregada en edición.
- Happy, "Ven, ven, ven": promoción de una fiesta en Club Oráculo, Medellín.

Herramientas: Google Flow, Gemini, CapCut y Claude.

## Cómo está hecha la página

Es una página estática en HTML, CSS y JavaScript, publicada con GitHub Pages. Los videos están comprimidos para que carguen rápido y solo se descargan cuando alguien les da play.

```
index.html      contenido de la página
styles.css      estilos
script.js       pausa los otros videos cuando uno empieza y envía el formulario
assets/videos   videos y portadas
assets/casos    imágenes de antes y después
```
