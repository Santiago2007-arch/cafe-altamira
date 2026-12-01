# Reto · Página de catas `eventos.html` (5.0)

Café Altamira organiza catas de café y necesita una página para anunciarlas e inscribir a los asistentes. Este reto se desarrolla en `eventos.html` reutilizando `css/estilos.css`.

## Contenido implementado

- Navegación entre inicio y eventos, con indicación de página actual.
- Encabezado, contenido principal y pie de página semánticos.
- Tres artículos de catas con fecha, precio y cupos.
- Formulario con nombre, correo, selección de cata y autorización de tratamiento de datos.
- Imágenes informativas y decorativas con texto alternativo adecuado.

## Mi lista de verificación

### Verificaciones del código

- [x] Dado que entro a `eventos.html`, cuando reviso la estructura HTML, entonces encuentro un `header`, un único `main` y un `footer`.
- [x] Dado que reviso los títulos de la página, cuando compruebo su jerarquía, entonces encuentro un solo `h1` y títulos `h2` y `h3` en orden.
- [x] Dado que consulto las catas, cuando reviso sus artículos, entonces encuentro tres `article`, cada uno con `h3`, `time`, cupos y precio.
- [x] Dado que reviso el formulario, cuando observo nombre y correo, entonces ambos campos tienen etiquetas asociadas y son obligatorios.
- [x] Dado que elijo una cata, cuando reviso las opciones, entonces están agrupadas en `fieldset` con `legend` y controles de tipo radio.
- [x] Dado que reviso el consentimiento, cuando encuentro la casilla, entonces tiene `label` y es obligatoria.
- [x] Dado que reviso las imágenes, cuando compruebo sus atributos `alt`, entonces la imagen informativa tiene una descripción y la decorativa tiene `alt=""`.
- [x] Dado que comparo los menús de las dos páginas, cuando abro la navegación, entonces las dos incluyen enlaces entre `index.html` y `eventos.html`.

### Verificaciones pendientes de ejecutar en el navegador

- [ ] Dado que uso solo el teclado, cuando presiono Tab y Shift+Tab, entonces puedo recorrer el menú, los campos, las opciones y el botón, con foco visible.
- [ ] Dado que dejo vacío un campo obligatorio, cuando intento enviar el formulario, entonces el navegador evita el envío y muestra su validación.
- [x] Dado que abro `eventos.html` en Chrome o Edge, cuando ejecuto Lighthouse en Accesibilidad, entonces obtengo una puntuación de 90 o más y guardo la captura en `evidencias/lighthouse-eventos.png`.
- [x] Dado que ejecuto `node verificar.js` en la carpeta del proyecto, cuando reviso el resumen, entonces obtengo 40/40.

> **Nota:** estas últimas pruebas deben comprobarse de verdad antes de marcarlas. La página es una demostración académica: no hay un sistema de registro conectado a un servidor.

## Evidencias

Resultados comprobados: verificador 40/40 y Lighthouse Accesibilidad 100/100. [Captura de Lighthouse](evidencias/lighthouse-eventos.png). El verificador `verificar.js` solo revisa la página principal y los estilos.
