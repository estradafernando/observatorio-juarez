# Observatorio Juárez

Calendario mensual de guías de observación astronómica y astrofotografía para Ciudad Juárez, Chihuahua, México.

## Sitio

Una vez habilitado **Settings → Pages → Deploy from a branch → main → /(root)**, el sitio estará disponible en:

https://estradafernando.github.io/observatorio-juarez/

## Guías disponibles

- 2026-11-27 — Saturno, Luna y Júpiter.
- 2026-11-28 — Saturno, Pléyades y Luna.

## Agregar una guía

1. Crear `guias/AAAA/MM/DD.json` siguiendo el formato de las guías existentes.
2. Agregar su entrada resumida a `guias/index.json`.
3. Hacer commit en `main`. GitHub Pages actualiza la web automáticamente si está habilitado.

El calendario navega por cualquier mes y solo marca fechas presentes en `guias/index.json`.

## Actualizaciones semanales

La tarea de ChatGPT «Weekend Stargazing Guide» es independiente de GitHub Pages. **No hay integración automática de publicación configurada todavía.** Para automatizarla se necesitará un flujo adicional que escriba los JSON en el repositorio. No se deben publicar pronósticos inventados ni confundir previsiones con observaciones medidas.

## Tecnología

HTML, CSS, JavaScript sin dependencias y archivos JSON estáticos. No requiere servidor ni base de datos.

## Coordenadas astronómicas

Las guías detalladas muestran acimut y altura por objetivo, calculados aproximadamente para Ciudad Juárez (31.6904° N, 106.4245° O) y una hora local específica mediante Swiss Ephemeris. El acimut usa norte=0°, este=90°, sur=180° y oeste=270°. La altura se mide desde el horizonte ideal. Estas coordenadas no sustituyen el ajuste de una montura con planetario local.

Los reportes incluyen meteorología histórica pronosticada, recomendaciones de captura con SV305 e iPhone 16, regiones lunares y un programa horario. Nuevas guías deben incorporar los campos `posicion`, `condiciones`, `equipo` y `posiciones` siguiendo los ejemplos.

## Ajustes para iPhone 18 Pro

Cada objetivo de las guías incluye una sección con ajustes iniciales de la Cámara nativa y, separadamente, parámetros orientativos para apps con control manual (ISO, obturación, enfoque y balance de blancos). No todas las opciones de la app nativa son controles manuales directos. Los ajustes dependen de la luz, el objetivo y la forma de acoplar el teléfono al telescopio.

## Dos equipos para cada toma

Todas las observaciones muestran dos paneles: SV305 (exposición, ganancia, formato, montaje y procesamiento) e iPhone 18 Pro (cámara nativa, app manual y accesorios). Si una toma no es viable con la óptica propuesta, se muestra **N/A** y el motivo. El cúmulo M45 completo en una sola toma de SV305 y Celestron 114 figura como N/A, pero se indican posibles capturas parciales.

## Fotografías por sesión
Cada guía incluye una galería y el enlace **Subir fotografías en GitHub**. El enlace abre el cargador oficial de GitHub para la carpeta `fotos/AAAA/MM/DD/` de la sesión. GitHub realiza la autenticación. El sitio no almacena tokens. Las imágenes JPG, JPEG, PNG, WebP o GIF aparecen en la galería luego de hacer commit en main. Las fotos son públicas. Quita datos GPS y comprime imágenes grandes. Para fechas nuevas debe crearse primero la carpeta (por ejemplo con `.gitkeep`) antes de usar el enlace.


## Navegación por objeto

Desde la página principal se abre `objetos.html` y luego `objeto.html?objeto=luna`, por ejemplo. Se muestran fotografías de ese objeto agrupadas por fecha. La galería lee el árbol público del repositorio mediante la API de GitHub, sin base de datos.

Para clasificar fotografías, súbelas a `fotos/AAAA/MM/DD/` con el nombre `objeto__descripcion.jpg` (dos guiones bajos). Identificadores reconocidos: `luna`, `saturno`, `jupiter`, `marte`, `venus`, `pleyades`, `orion`, `via-lactea`, `otros`. Por ejemplo `saturno__anillos-01.jpg` o `pleyades__m45.jpg`. Archivos sin prefijo se mostrarán en «Sin clasificar»; los prefijos desconocidos, en «Otros».

La lectura pública está sujeta a límites de la API de GitHub. El sitio no introduce imágenes de muestra; las categorías permanecen vacías hasta que se suban fotografías reales.

## Fondo lunar

El fondo global utiliza una versión optimizada y reducida de la fotografía lunar aportada por el propietario (`assets/luna-fondo.jpg`). Se coloca en CSS sobre todas las páginas con una superposición oscura y paneles semitransparentes para mantener contraste. La imagen original no se ha incorporado íntegra debido a las necesidades de optimización; el fondo conserva el encuadre y la composición de la foto entregada.

## Silueta y fondo lunar

Se añadió `assets/observador-telescopio.svg`, una silueta vectorial de una persona con telescopio situada a la derecha del fondo. El CSS la adapta a pantallas pequeñas y conserva la legibilidad mediante paneles oscuros. La fotografía lunar de fondo actual sigue siendo `assets/luna-fondo.jpg` (miniatura de baja resolución). La composición panorámica generada con mayor resolución deberá cargarse como archivo binario a `assets/` antes de poder activarla en todas las páginas.

## Configuración de AstroShader para iOS

Cada objetivo ahora muestra ajustes de **AstroShader para iOS** dentro del panel iPhone 18 Pro: ISO, exposición, tomas apiladas, enfoque, WB y cámara. El uso planetario de alta resolución está marcado N/A; la Luna es condicional a la exposición mínima admitida. Los valores son recomendaciones iniciales y deben ajustarse al equipo y cielo. Funciones verificadas en https://apps.apple.com/mx/app/astroshader/id6444631986.
