# houseofcosmic.com

Sitio de House of Cosmic. Durante la campaña del Cowboy Cosmic Ball el sitio está dedicado casi por completo al ball.

Diseño moderno: tipografía Geist Mono (la de aprilcosmic.com, licencia libre OFL), secciones negras y claras, esquinas suaves. Los dos actos: cromo y bola disco de Renaissance; rojo, mezclilla y blanco hueso de Cowboy Carter. La navegación es una cápsula flotante abajo con la cuenta regresiva en miniatura.

HTML plano, sin build. Se publica tal cual en GitHub Pages.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Inicio: cuenta regresiva, lo esencial, casas, categorías, talento |
| `el-ball.html` | Concepto, sí es / no es, tres ideas, apertura, orden de la noche, créditos |
| `casas.html` | House of Cosmic, House of L'éclair, Ballroom Navojoa, aliades |
| `categorias.html` | Las 8 categorías en orden, registro de lipsync, reglas |
| `talento.html` | Jueces (borradores), MC y DJ |
| `tienda.html` | Paquete Cosmic, boletos por fase, merch, cómo funciona la compra |
| `preguntas.html` | Preguntas frecuentes |
| `house-of-cosmic.html` | La casa, sus balls, la trilogía, integrantes |
| `gracias.html` | A donde regresa Stripe después de pagar |
| `404.html` | Página no encontrada |
| `assets/css/sitio.css` | Todo el diseño |
| `assets/js/sitio.js` | Fecha del ball, cuenta regresiva, menú en celular, carrusel |

## La fecha

La fecha del ball vive en un solo lugar: arriba de `assets/js/sitio.js` (`BALL.inicio`, `fechaLarga`, `fechaCorta`). Cámbiala ahí y se actualiza la cuenta regresiva y los textos con fecha.

## Tienda y pagos

Los precios y las ligas de pago se pegan arriba de `assets/js/sitio.js`, en el bloque `TIENDA`. Si el precio está vacío, se ve "Muy pronto". Cada botón se activa solo cuando su liga está puesta; mientras esté vacía dice "Próximamente". Después del pago, la liga debe redirigir a `https://houseofcosmic.com/gracias.html`.

## Identidad gráfica del ball

`assets/css/identidad.css` se carga después de `sitio.css` y aplica la identidad del Cowboy Cosmic Ball: rojo, azul rey y carbón con grano, todo en degradados; Anton para títulos y Geist Mono para texto; estrellas de cinco picos y estrellas fugaces (`assets/img/identidad/`) como máscaras que se pintan con cualquier degradado. Las estrellas decorativas son los `div.decor` de cada cabecera; la franja roja antes del pie es `div.franja`.

## Cielo de estrellas

Todos los fondos negros (portada, cabeceras, secciones negras, paquetes, cierre y pie) llevan un cielo de estrellas que dibuja `sitio.js` al final del archivo. Para quitarlo de una sección, saca su clase de la lista `hosts`. Si la persona tiene activado "reducir movimiento" en su equipo, las estrellas se quedan quietas.

## Pendientes del sitio

El sitio ya no lleva notas internas en el código. Lo que falta:

- Precio de los dos paquetes y de las playeras de Más merch.
- Ligas de pago de cada producto.
- Fotos: integrantes de la casa, Kaia, Queenmi, April, playeras, abanicos y camiseta Jutonio. Mientras no hay foto, se ven las iniciales.
- Resto del panel de jueces (solo Kaia es pública).
- Liga al registro del lipsync.
- Sede: en el sitio dice "por revelar" hasta tener contrato firmado.
- Aliades y patrocinadores: la sección se quitó; se agrega cuando haya confirmados.
- Fecha del ball: sábado 20 de marzo de 2027.

## Antes de lanzar

- Listo: el sitio ya se puede indexar (solo gracias.html y 404.html llevan noindex).

_Última actualización: 9 de noviembre de 2026._

## Versión interna (/interno)

`houseofcosmic.com/interno/` es la versión completa del sitio, con lo que todavía no se revela (por ahora, dos de las tres juezas). No está enlazada desde el sitio público y lleva `noindex`, pero el repo es público: no es secreta, solo está escondida.

- Las páginas públicas de la raíz son la fuente. Lo que no se revela va marcado con `<!-- revelar:nombre --> ... <!-- /revelar -->`.
- La versión completa de cada bloque vive en `interno/_bloques/nombre.html`. Las fotos que no son públicas van en `interno/img/`.
- Después de cualquier cambio en la raíz: `python3 herramientas/generar_interno.py`.
- Para revelar algo: copia el contenido del bloque a la página pública en lugar de la marca, mueve sus fotos a `assets/` y vuelve a generar.

## Lenguaje visual de la campaña (dic 2026)

`assets/css/cartel.css` se carga después de `identidad.css` y aplica el lenguaje del póster: fondo oscuro, rojo para los títulos, azul para el monte y los bloques, estrellas siempre blancas, semitono y bandas de fecha. Mismas tipografías. Quitar el archivo regresa al diseño anterior.

## Etapas de revelación

En la fase 1 (teaser, 21 dic 2026) la portada pública solo muestra título, fecha, ciudad, cuenta regresiva, las tres casas y la Preventa Vaquere (15 boletos). La portada completa vive en `interno/_bloques/inicio-secciones.html`, la barra en `inicio-barra.html` y el pie en `inicio-pie.html`. Las marcas pueden ir anidadas. Cuando se agote la Vaquere, `agotado: true` en `TIENDA.vaquere` (arriba de `sitio.js`).
