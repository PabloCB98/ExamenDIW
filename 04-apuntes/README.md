# Chuleta de CSS y Maquetación (Problemas Frecuentes)

Guía rápida de **problema → solución** para consultar durante el examen.

> 👁️ **Ver este archivo bonito y clickable en VS Code (Vista previa Markdown):** pulsa **`Ctrl + Shift + V`** en Windows o **`Cmd + Shift + V`** en Mac.
>
> 💡 **Buscar rápido en VS Code:** pulsa **`Ctrl + F`** (`Cmd + F` en Mac) y escribe el número del punto (ej. `## 22.`) o una palabra clave (`svg`, `hover`, `carrusel`) para saltar al instante.

---

## 🧭 Índice por problema (elige qué te está fallando)

### 🎨 Iconos `.svg` e imágenes
- **No se ve un `.svg` copiado desde DevTools en `<img>` (`xmlns`)** → [Ir al punto 22](#22-un-icono-svg-copiado-desde-devtools-no-se-ve-en-img-xmlns)
- **Quiero poner en blanco o cambiar el color de un `.svg`** → [Ir al punto 2](#2-cambiar-el-color-de-iconos-svg)
- **Un logo `.svg` bicolor (como IMDbPro) sale negro en `<img>` y `filter` borra su otro color** → [Ir al punto 30](#30-logo-svg-con-dos-colores-donde-una-parte-sale-negra-en-img-caso-imdbpro)
- **Un icono o foto desaparece al añadirle `padding` (`box-sizing: border-box`)** → [Ir al punto 23](#23-un-icono-o-imagen-desaparece-al-añadirle-padding-box-sizing-border-box)
- **Imágenes deformadas o aplastadas en tarjetas Flex (y trampa de `h-100` + `margin`)** → [Ir al punto 13](#13-imágenes-deformadas-o-aplastadas-en-tarjetas-flex-y-trampa-de-h-100--margin)
- **Foto de fondo (`background-image`) con degradado oscuro para leer texto encima** → [Ir al punto 15](#15-background-image-en-tarjetas--difuminado-oscuro-para-leer-texto-encima)
- **Texto y bandera/icono dentro de un `<h1>` o `<p>` salen en líneas distintas** → [Ir al punto 16](#16-texto--imagenbandera-dentro-de-un-h1-o-p-salen-en-líneas-distintas)
- **Fotos circulares de artistas/avatares que salen ovaladas o cortan cabezas** → [Ir al punto 27](#27-fotos-circulares-de-artistas-o-avatares-sin-cortar-caras-aspect-ratio--object-position)
- **Tarjeta con portada inclinada recortada en una esquina (géneros de Spotify)** → [Ir al punto 29](#29-tarjeta-con-foto-inclinada-recortada-en-una-esquina-estilo-géneros-de-spotify)

### 🧭 Header, Navbar, Buscadores y Responsive
- **Los enlaces o botones "saltan" / se mueven al pasar el ratón (`:hover`)** → [Ir al punto 1](#1-al-hacer-hover-los-enlaces-o-botones-se-desplazan-saltan)
- **El header / menú se amontona o se desborda en móvil** → [Ir al punto 3](#3-los-elementos-del-header--menú-se-amontonan-o-se-salen-en-pantallas-pequeñas)
- **Al poner `align-items: center` en `<header>` desaparecen elementos por arriba** → [Ir al punto 24](#24-al-poner-align-items-center-en-header-desaparecen-elementos-por-arriba)
- **Pasar una barra horizontal (buscador o cabecera) a vertical en móvil** → [Ir al punto 21](#21-convertir-una-barra-horizontal-buscador-o-cabecera-a-vertical-en-móvil)
- **Quitar fondo, borde y brillo azul a un `<input>` de buscador + `:focus-within`** → [Ir al punto 25](#25-quitar-la-decoración-a-un-input-dentro-de-un-buscador-personalizado-estilo-spotify)

### 📐 Bootstrap, `.container`, Columnas y Alineación
- **El texto dentro de tarjetas/botones queda descentrado o se sale (margen de Bootstrap)** → [Ir al punto 4](#4-el-texto-dentro-de-tarjetasrecuadros-se-sale-o-queda-descentrado-clásico-de-bootstrap)
- **`.container`, `max-width`, `margin: auto` o `gap` no funcionan en un elemento** → [Ir al punto 8](#8-container-max-width-margin-auto-o-gap-no-funcionan-en-un-elemento)
- **Dos bloques con `.container` quedan desalineados por unos `12px`** → [Ir al punto 9](#9-bloques-con-container-quedan-desalineados-por-unos-12px)
- **Alinear toda la página al mismo ancho máximo con `.container`** → [Ir al punto 10](#10-alinear-toda-la-página-al-mismo-ancho-con-container)
- **Separar columnas en Bootstrap 5 sin que se bajen de fila (`g-*`, nunca `gap` en `.row`)** → [Ir al punto 11](#11-columnas-con-separación-gap-en-bootstrap-5)
- **Organizar varias secciones con distintos repartos de columnas en `<main>`** → [Ir al punto 14](#14-cómo-organizar-varios-bloquessecciones-dentro-de-main-en-bootstrap)
- **Layout tipo app en 2 paneles (sidebar sticky izquierda + catálogo) + barra fija abajo** → [Ir al punto 28](#28-layout-tipo-app-en-2-paneles-sidebar-sticky-izquierda--catálogo-derecha-y-barra-fija-abajo)
- **Encajar 3 tarjetas en una columna lateral a la misma altura exacta que un carrusel/foto** → [Ir al punto 33](#33-encajar-3-tarjetas-en-una-columna-lateral-a-la-misma-altura-exacta-que-un-carruselfoto)

### 🃏 Tarjetas, Botones, Badges y Formularios
- **Estilizar un `<button>` correctamente (quitar borde por defecto)** → [Ir al punto 6](#6-estilizar-un-button-correctamente)
- **Añadir un checkbox clickable con texto y color propio** → [Ir al punto 7](#7-añadir-una-casilla-de-verificación-checkbox)
- **Un botón se estira al 100 % dentro de `flex-direction: column`** → [Ir al punto 12](#12-botón-que-se-estira-al-100-dentro-de-un-flex-direction-column)
- **Colocar badges, etiquetas o botones de favorito encima de una foto** → [Ir al punto 18](#18-colocar-badges-etiquetas-o-corazones-encima-de-una-imagen)
- **Hacer círculos o formas decorativas recortadas en un banner (`::before` + `overflow: hidden`)** → [Ir al punto 20](#20-formas-decorativas-círculosfondos-dentro-de-un-banner-sin-añadir-imágenes)
- **Botón flotante (Play) que aparece subiendo al pasar el ratón por la tarjeta** → [Ir al punto 26](#26-botón-flotante-que-aparece-subiendo-al-pasar-el-ratón-estilo-botón-play-de-spotify)

### 🎠 Carruseles y Componentes Interactivos (sin JS propio)
- **Carrusel / fila con scroll horizontal de tarjetas con CSS puro (Booking / Spotify)** → [Ir al punto 17](#17-carrusel--scroll-horizontal-de-tarjetas-estilo-booking-sin-js)
- **Pestañas / filtros interactivos que cambian contenido al clicar (Bootstrap `nav-pills`)** → [Ir al punto 19](#19-pestañas--filtros-interactivos-sin-escribir-javascript-propio)
- **Carrusel Bootstrap: bordes redondeados + carátula y texto superpuestos (IMDb)** → [Ir al punto 32](#32-carrusel-bootstrap-esquinas-redondeadas--carátula-y-texto-superpuestos-estilo-imdb)

### 🐛 Errores silenciosos ("mi CSS no hace caso") y Fuentes
- **Una regla de CSS no se aplica aunque esté escrita debajo (Especificidad)** → [Ir al punto 5](#5-una-regla-de-css-no-hace-caso-especificidad)
- **Una clase HTML no se aplica porque hay dos atributos `class="..."` en la misma etiqueta** → [Ir al punto 31](#31-nunca-pongas-dos-atributos-class-en-la-misma-etiqueta-html)
- **Cargar fuentes con `@font-face`: cuándo usar `font-weight: 100 900` (variable) vs estática** → [Ir al punto 34](#34-cargar-fuentes-con-font-face-fuente-variable-100-900-vs-fuente-estática)

---

## 1. Al hacer `:hover` los enlaces o botones se desplazan ("saltan")

**Causa:** Estás añadiendo `padding`, `border` o cambiando el `font-weight` únicamente dentro de `:hover`. Eso hace que la caja crezca de golpe y empuje a los elementos vecinos.

**Solución:** Define el `padding`, `border-radius` y un **borde transparente** en el estado normal, y en `:hover` cambia solo los colores.

```css
.menu a {
  padding: 11px 16px;
  border-radius: 50px;
  border: 1px solid transparent; /* reserva el espacio del borde */
}

.menu a:hover {
  border-color: white;
  background-color: rgba(255, 255, 255, 0.17);
}
```

---

## 2. Cambiar el color de iconos `.svg`

Si el SVG está insertado con `<img src="icono.svg">`, las propiedades `color` y `fill` de CSS **no le afectan**.

### Opción A: Poner un SVG negro en blanco rápidamente (sin tocar el archivo)
```css
.icono-img {
  filter: brightness(0) invert(1);
}
```

### Opción B: Color fijo editando el archivo `.svg`
Abre el `.svg` y añade `fill="white"` (o el color hex) en la etiqueta `<svg>`:
```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="white">
```

### Opción C: Controlar el color desde CSS (incluso en `:hover`)
Pega el código `<svg>...</svg>` directamente en el HTML (en vez de `<img>`) con `fill="currentColor"`. Heredará automáticamente el `color` del texto de su elemento padre (`a`, `button`, etc.).

---

## 3. Los elementos del header / menú se amontonan o se salen en pantallas pequeñas

### A. Un contenedor con altura fija se desborda y pisa lo de abajo
**Causa:** Usar `height: 124px;` fijo en contenedores cuyo contenido puede crecer o bajar de línea en móvil.

**Solución:** Usa `min-height` (o quita la altura fija y deja que manden el `padding` y el `gap`):
```css
.nav-superior {
  min-height: 124px;
  padding: 16px 0;
  gap: 16px;
}
```

### B. Barra con muchos botones/categorías (estilo Booking)
Tienes dos formas limpias de resolverlo:

**1. Scroll horizontal en móvil (recomendado para barras de categorías):**
```css
.seleccion {
  display: flex;
  gap: 8px;
  overflow-x: auto;       /* permite deslizar horizontalmente */
  scrollbar-width: none;  /* oculta la barra en Firefox */
}

.seleccion::-webkit-scrollbar {
  display: none;          /* oculta la barra en Chrome/Safari */
}

.seleccion a {
  white-space: nowrap;    /* el texto no se parte en 2 líneas */
  flex-shrink: 0;         /* el botón no se aplasta */
}
```

**2. Que bajen a varias filas:**
```css
.seleccion {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.seleccion a {
  white-space: nowrap;
}
```

### C. Logo y acciones de perfil chocan en móvil
- Añade `flex-wrap: wrap; gap: 12px;` a la barra superior y a su contenedor de enlaces.
- Si usas **Bootstrap**, oculta elementos secundarios en móvil con clases de utilidad:
  - `d-none d-md-inline` (oculto en móvil, visible desde `768px` como inline)
  - `d-none d-md-flex` (oculto en móvil, visible desde `768px` como flex)

---

## 4. El texto dentro de tarjetas/recuadros se sale o queda descentrado (clásico de Bootstrap)

**Causa:**
1. Bootstrap añade `margin-bottom` por defecto a `<p>` (`1rem` / `16px`) y a `<h1>–<h6>` (`0.5rem` / `8px`). Dentro de una caja pequeña eso empuja el texto y lo descentra.
2. Usar `max-height` o `height` fijo impide que el recuadro crezca si el texto pasa a dos líneas.
3. Un hijo de `display: flex` con `flex: 1` no se encoge por debajo del tamaño de su texto si no lleva `min-width: 0`.

**Solución:** Resetea el `margin` de `h1–h6` y `p` dentro del componente, usa `min-height` + `padding` en vez de `max-height`, y añade `min-width: 0` en los flex items.

```css
.recuadro {
  display: flex;
  align-items: center;
  flex: 1;
  min-width: 0;      /* permite encogerse en flex */
  min-height: 52px;  /* en vez de max-height fijo */
  padding: 8px 12px;
}

.recuadro h5,
.recuadro p {
  margin: 0;         /* quita el margin-bottom de Bootstrap */
  line-height: 1.2;
}
```

### Extra: cortar texto largo en 1 línea con `...` (ellipsis)
En el contenedor de texto pon `min-width: 0; width: 100%;` y en el `<p>` / `<h5>`:
```css
.texto-corto {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

---

## 5. Una regla de CSS "no hace caso" (Especificidad)

**Causa:** Hay otra regla más arriba con **mayor especificidad** que está pisando la tuya, aunque la tuya esté escrita después.
- Ejemplo: `.buscador > a` tiene especificidad `(0, 1, 1)` (1 clase + 1 etiqueta) y gana a `.buscar` `(0, 1, 0)` (solo 1 clase).
- Otro clásico: `.buscador p { color: black; }` gana al `color: white;` del padre.

**Solución:**
- Haz el selector igual o más específico: `.buscador > a.buscar` o `.buscador > .buscar p`.
- O evita meter elementos innecesarios (por ejemplo, no pongas un `<p>` dentro de un `<button>`).

---

## 6. Estilizar un `<button>` correctamente

- `<button>` **no lleva `href`** y **no necesita un `<p>` dentro** (`<button type="button" class="buscar">Buscar</button>`).
- Si cambias un `<a>` por `<button>`, acuérdate de actualizar el selector en CSS (si ponía `a.buscar` dejará de aplicarse).
- Los `<button>` traen borde por defecto del navegador; resetea siempre:

```css
.buscar {
  border: none;
  cursor: pointer;
}
```

---

## 7. Añadir una casilla de verificación (checkbox)

Envuelve el `<input type="checkbox">` en un `<label>` para que también se marque al clicar el texto:

```html
<label class="casilla">
  <input type="checkbox" />
  Viajo por trabajo
</label>
```

```css
.casilla {
  display: inline-flex; /* o display: flex si lleva .container */
  align-items: center;
  gap: 8px;
  cursor: pointer;
}

.casilla input[type="checkbox"] {
  width: 18px;
  height: 18px;
  accent-color: var(--color-azul); /* cambia el color al marcar */
  cursor: pointer;
}
```
*(Con Bootstrap también puedes usar `<div class="form-check">` con `form-check-input` y `form-check-label`.)*

---

## 8. `.container`, `max-width`, `margin: auto` o `gap` no funcionan en un elemento

**Causa:** El elemento es `inline` o `inline-block` por defecto (como `<label>`, `<span>` o `<a>`). Los elementos `inline` / `inline-block` **no se centran con `margin: auto`** (que es como funciona `.container`), y `gap` / `align-items` no hacen nada sin `display: flex` o `display: grid`.

**Solución:** Añade `display: block;` o `display: flex;` al elemento, o envuélvelo en un `<div class="container">`.

---

## 9. Bloques con `.container` quedan desalineados por unos `12px`

**Causa:** `.container` de Bootstrap trae **`padding-left: 12px; padding-right: 12px;`** por defecto. Si en un bloque sobreescribes el padding (por ejemplo `padding: 0` o `padding: 3px`) y en otro (como `<main class="container">`) lo dejas sin tocar, uno empieza en `0px` y el otro `12px` más a la derecha.

**Solución:** Usa el mismo padding lateral en todos los contenedores que quieras alinear:
- **Opción A:** Añade la clase `px-0` de Bootstrap (o `padding-left: 0; padding-right: 0;`) a `<main class="main container px-0">` para que arranque a `0px` igual que `.click` y `.buscador`. *(Nota: dentro de `.row` + `.col-12` el margen negativo `-12px` y el padding `+12px` se cancelan entre sí, quedando en `0px`.)*
- **Opción B (más estándar en Bootstrap):** No sobreescribas el padding de `.container`; envuelve tu caja dentro de un `<div class="container">` y aplica los estilos (fondo, `padding: 3px`, etc.) al hijo interior.

---

## 10. Alinear toda la página al mismo ancho con `.container`

En vez de repetir `max-width: 1108px` en cada sección, defínelo **una sola vez**:

```css
.container {
  max-width: 1108px;
}
```

- **Regla de oro:** No pongas `.container` directamente en elementos a los que les vayas a cambiar el `padding` (como un buscador con `padding: 3px` o un `<label>`). Envuélvelos dentro de un `<section class="container">` o `<div class="container">` para que toda la página arranque exactamente en la misma línea vertical.

---

## 11. Columnas con separación (gap) en Bootstrap 5

- **Nunca uses `gap` de CSS en `.row`** con `col-6` + `col-6` (`50% + 50% + gap > 100%` y la segunda columna se baja).
- **Las clases `col-*` van SIEMPRE en el hijo directo de `.row`**, nunca dentro de la tarjeta.
- **Los estilos de la tarjeta** (fondo, borde, padding, `h-100`) van en un `<div>` hijo dentro de la columna.

```html
<div class="row g-3"> <!-- g-2 (8px), g-3 (16px), g-4 (24px), gx-*, gy-* -->
  <div class="col-12 col-md-6">
    <div class="tarjeta h-100">Tarjeta 1</div>
  </div>
  <div class="col-12 col-md-6">
    <div class="tarjeta h-100">Tarjeta 2</div>
  </div>
</div>
```
*(Con `col-12 col-md-6` se apilan en móvil y se ponen en 2 columnas desde `768px`; `h-100` iguala la altura de ambas tarjetas.)*

---

## 12. Botón que se estira al 100% dentro de un `flex-direction: column`

**Causa:** En un contenedor flex en columna, `align-items` es `stretch` por defecto, así que los hijos (como `<button>`) se estiran a todo el ancho.

**Solución:** Usa `width: fit-content;` (ojo: va en `width`, **no** en `box-sizing`) o `align-self: flex-start;`:

```css
.tarjeta button {
  width: fit-content; /* se ajusta exacto al texto + padding */
  padding: 8px 12px;
}
```

---

## 13. Imágenes deformadas o aplastadas en tarjetas Flex (y trampa de `h-100` + `margin`)

- **Imagen en una tarjeta flex:** añade siempre estas 3 propiedades para que no se aplaste ni se deforme:
  ```css
  .tarjeta img {
    width: 106px;
    height: 106px;
    flex-shrink: 0;      /* evita que flex la aplaste si hay mucho texto */
    object-fit: cover;   /* recorta sin deformar la foto */
    align-self: center;  /* la centra verticalmente */
  }
  ```
- **No pongas `margin-bottom` a una tarjeta que tenga `h-100`**: el margen se suma o desborda la columna. El espacio inferior entre secciones se pone en la `<section>` o en la `.row` (`mb-5`).

---

## 14. Cómo organizar varios bloques/secciones dentro de `<main>` en Bootstrap

Dentro de `<main class="container">`, crea **un `<section class="mb-5">` por cada bloque** (Ofertas, Tipos de alojamiento, Destinos, etc.), y dentro de cada `<section>`, su propio `<div class="row g-3">`:

```html
<main class="container">
  <!-- Bloque 1: título + 2 tarjetas (6+6) -->
  <section class="mb-5">
    <div class="row g-3">
      <div class="col-12"><h2>Ofertas</h2></div>
      <div class="col-12 col-md-6"><div class="tarjeta h-100">...</div></div>
      <div class="col-12 col-md-6"><div class="tarjeta h-100">...</div></div>
    </div>
  </section>

  <!-- Bloque 2: título + 3 tarjetas (4+4+4) -->
  <section class="mb-5">
    <div class="row g-3">
      <div class="col-12"><h2>Explora España</h2></div>
      <div class="col-12 col-md-4"><div class="tarjeta h-100">...</div></div>
      <div class="col-12 col-md-4"><div class="tarjeta h-100">...</div></div>
      <div class="col-12 col-md-4"><div class="tarjeta h-100">...</div></div>
    </div>
  </section>
</main>
```

---

## 15. `background-image` en tarjetas + difuminado oscuro para leer texto encima

Para que una imagen de fondo se vea bien y el texto blanco sea legible encima, combina un `linear-gradient` con `url("...")` (separados por coma) y pon siempre `min-height`:

```css
.tarjeta-destino {
  background-image:
    linear-gradient(to bottom, rgba(0, 0, 0, 0.55), rgba(0, 0, 0, 0)),
    url("img/madrid.jpg");
  background-size: cover;       /* llena la caja sin deformar */
  background-position: center;  /* centra la foto */
  background-repeat: no-repeat;
  min-height: 270px;            /* obligatorio si hay poco texto dentro */
  padding: 16px;
  border-radius: 10px;
  color: white;
}
```
*(Si una imagen no carga: comprueba que la ruta es relativa al archivo `.css` y que el nombre de la clase en el HTML coincide exactamente con el del CSS.)*

---

## 16. Texto + imagen/bandera dentro de un `<h1>` o `<p>` salen en líneas distintas

**Causa:** El reset CSS suele llevar `img { display: block; }`, lo que fuerza un salto de línea antes y después de la imagen.

**Solución:** Convierte el título en contenedor flex para alinear texto e imagen en la misma línea:

```css
.tarjeta-destino h1 {
  display: flex;
  align-items: center;
  gap: 8px;
}
```

---

## 17. Carrusel / Scroll horizontal de tarjetas (estilo Booking, sin JS)

Para hacer una fila de tarjetas con foto arriba y texto abajo que se pasan haciendo scroll horizontal (como *"Busca por tipo de alojamiento"*):

- En el contenedor (`.carrusel`): `display: flex`, `overflow-x: auto`, `scroll-snap-type: x mandatory` y ocultar la barra con `scrollbar-width: none`.
- En cada tarjeta (`.card-carrusel`): **`flex: 0 0 260px;`** (el segundo `0` es `flex-shrink: 0`, imprescindible para que no se aplasten) y `scroll-snap-align: start;`.
- En la foto (`.card-carrusel img`): `width: 100%; height: 200px; object-fit: cover;`.

*(Plantilla HTML y CSS lista para copiar en `02-fragmentos/bloques-html.html` bloque **5A** y `02-fragmentos/chuleta-css.css` bloque **9**.)*

---

## 18. Colocar badges, etiquetas o corazones encima de una imagen

Para poner una etiqueta (`Genius`, `-20 %`, `Nuevo`) o un botón circular de favorito encima de la foto de una tarjeta:

1. Pon **`position: relative;`** en el contenedor de la imagen (el "marco").
2. Pon **`position: absolute;`** + `top`/`left` o `top`/`right` en la etiqueta o botón.

```css
.media-alojamiento {
  position: relative;   /* Referencia para los elementos absolutos interiores */
  overflow: hidden;
}

.etiqueta-genius {
  position: absolute;
  top: 10px;
  left: 10px;
}

.btn-favorito {
  position: absolute;
  top: 10px;
  right: 10px;
}
```
*(Plantilla completa en `02-fragmentos/bloques-html.html` bloque **3D** y `03-webs-replicadas/booking/` Zona 8.)*

---

## 19. Pestañas / filtros interactivos sin escribir JavaScript propio

Con **Bootstrap 5** (`bootstrap.bundle.min.js`), puedes cambiar paneles de contenido al clicar botones o chips usando solo atributos HTML:

- En cada botón: `data-bs-toggle="pill"` y `data-bs-target="#id-del-panel"`.
- En el panel correspondiente: `id="id-del-panel"` dentro de `<div class="tab-content">`.
- Solo la primera pestaña y su panel llevan `active` (y `show active` en el panel).

*(Plantilla lista en `02-fragmentos/bloques-html.html` bloque **5C** y `03-webs-replicadas/booking/` Zonas 7 y 11.)*

---

## 20. Formas decorativas (círculos/fondos) dentro de un banner sin añadir imágenes

Si un banner lleva un círculo o forma geométrica recortada en un lateral (como el banner azul de Booking):

- Pon `position: relative; overflow: hidden;` en el contenedor del banner.
- Crea el círculo con `::before` en `position: absolute; z-index: 0; border-radius: 50%;`.
- Pon `position: relative; z-index: 1;` al contenido de texto e imagen para que queden **encima** del círculo.

*(Plantilla lista en `02-fragmentos/bloques-html.html` bloque **6A** y `03-webs-replicadas/booking/` Zona 10B.)*

---

## 21. Convertir una barra horizontal (buscador o cabecera) a vertical en móvil

Si en escritorio tienes una fila de varios bloques con `display: flex;` (como `.buscador` de Booking), en tablet/móvil se aplastará si no cambias la dirección:

```css
@media (max-width: 991.98px) {
  .buscador {
    flex-direction: column;
  }
  .buscador > .buscar {
    width: 100%;
  }
}
```
*(Ver también los breakpoints de Bootstrap 5.3 al final de `02-fragmentos/chuleta-css.css`.)*

---

## 22. Un icono `.svg` copiado desde DevTools no se ve en `<img>` (`xmlns`)

**Causa:** Cuando copias un `<svg>` desde el inspector de Chrome (`Elements` → copiar elemento) y lo guardas como un archivo `.svg` independiente para usarlo con `<img src="img/icono.svg">`, suele venir **sin el atributo `xmlns`**. Dentro de un HTML inline el navegador lo dibuja igual, pero **como archivo `.svg` externo es obligatorio**; sin él sale invisible o roto.

### ¿Cuándo se añade?
- **SIEMPRE** que guardes un `<svg>` en un archivo `.svg` aparte y lo cargues con `<img src="img/...">` o `background-image: url(...)`.
- Si pegas el `<svg>...</svg>` directamente dentro de tu `index.html`, no es obligatorio (aunque tampoco estorba).

### ¿Dónde y cómo se añade?
Justo en la etiqueta de apertura `<svg ...>`, añadiendo **siempre esta URL fija del estándar W3C** (no es el dominio de Spotify ni de la web que estás copiando; es siempre exactamente `http://www.w3.org/2000/svg`):

**Antes (copiado de DevTools — NO se ve en `<img>`):**
```xml
<svg viewBox="0 0 24 24" class="icono-web" style="--color-web: var(--base);">
  <path d="M12 ..."></path>
</svg>
```

**Después (arreglado — SÍ se ve en `<img>`):**
```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="24" height="24" fill="#ffffff">
  <path d="M12 ..."></path>
</svg>
```

### Checklist rápida si sigue sin verse:
1. **`xmlns="http://www.w3.org/2000/svg"`** puesto en la etiqueta `<svg>`.
2. **Color (`fill`):** si el `<svg>` no lleva `fill`, se pinta **negro por defecto** (invisible sobre fondo oscuro). Añade `fill="#ffffff"` (o el color que quieras) en `<svg>`, o usa `filter: brightness(0) invert(1);` en CSS (ver punto **2**).
3. **Tamaño:** deja siempre el `viewBox` original y añade `width="24" height="24"` (o dale tamaño en CSS).
4. **Limpieza:** borra `style="--..."` con variables de la web original y comprueba que el archivo `.svg` no se haya guardado vacío (`0 bytes`).

---

## 23. Un icono o imagen desaparece al añadirle `padding` (`box-sizing: border-box`)

**Causa:** Con `box-sizing: border-box`, el `padding` se resta **hacia adentro** del `width` y `height`. Si pones `width: 24px; height: 24px;` a un `<img>` y luego le añades `padding: 17px;` (`17 × 2 = 34px`), el relleno se come todo el tamaño (`24 - 34 ≤ 0px`) y el icono queda reducido a `0 × 0` (solo se ve el círculo de fondo).

**Solución A (recomendada — botón envolvente):** envuelve el `<img>` en un `<a class="btn-icono">` o `<button>` con el tamaño total del círculo y centra la imagen con Flexbox:
```html
<a href="#" class="btn-home">
  <img src="img/iconoHome.svg" alt="Inicio" />
</a>
```
```css
.btn-home {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background-color: #1f1f1f;
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-home img {
  width: 24px;
  height: 24px;
}
```

**Solución B (directamente en el `<img>`):** dale a `width` y `height` el **tamaño total** (icono + padding × 2):
```css
.home {
  width: 48px;
  height: 48px;
  padding: 12px; /* 48 - 24 = 24px libres para el icono */
  border-radius: 50%;
}
```

---

## 24. Al poner `align-items: center` en `<header>` desaparecen elementos por arriba

**Causa:** Si `<header>` tiene una **altura fija pequeña** (ej. `height: 64px;`) + `display: flex; align-items: center;`, pero alguno de sus hijos directos todavía **no tiene `display: flex`** y está apilado en vertical (midiendo 200 px de alto), Flexbox centra ese bloque alto en mitad de los `64px` y empuja su parte superior **por encima del borde superior de la pantalla (`y < 0`)**.

**Solución:**
1. Usa `min-height: 64px;` en vez de `height: 64px;` fijo mientras maquetas.
2. Pon `display: flex; align-items: center;` también a los contenedores hijos que van en fila horizontal (por ejemplo `.buscador`, `.buscar`, `.botones-derecha`).
3. Resetea `margin: 0;` en los `<p>` dentro de `header` para que el `margin-bottom` de Bootstrap no engorde la altura.

```css
header {
  min-height: 64px;
  display: flex;
  align-items: center;
}

.buscador,
.buscar,
.botones-derecha {
  display: flex;
  align-items: center;
}

header p {
  margin: 0;
}
```

---

## 25. Quitar la decoración a un `<input>` dentro de un buscador personalizado (estilo Spotify)

**Causa:** La clase `form-control` de Bootstrap y los estilos por defecto del navegador añaden fondo, borde, un resplandor azul al hacer `:focus` (`box-shadow`) y una `X` en `type="search"`.

**Solución:** Quita `form-control` del `<input>` (si ya le das diseño al contenedor padre `.buscar`) o anula sus estilos apuntando directamente al `<input>`:

```css
.buscar input {
  background-color: transparent; /* quita el fondo */
  border: none;                  /* quita el borde */
  outline: none;                 /* quita el contorno al clicar */
  box-shadow: none;              /* quita el resplandor azul de Bootstrap en :focus */
  color: white;
  width: 100%;
}

.buscar input:focus {
  background-color: transparent;
  outline: none;
  box-shadow: none;
}

/* Color del texto de ejemplo (placeholder) */
.buscar input::placeholder {
  color: #b3b3b3;
}

/* Opcional: oculta la "X" de borrar en Chrome/Safari para type="search" */
.buscar input::-webkit-search-cancel-button {
  -webkit-appearance: none;
}
```

### Extra: iluminar todo el buscador al clicar dentro (`:focus-within`)
Para que al escribir se marque el borde de toda la píldora `.buscar` (como en Spotify):
```css
.buscar:focus-within {
  outline: 2px solid white;
}
```

---

## 26. Botón flotante que aparece subiendo al pasar el ratón (estilo botón Play de Spotify)

Para ocultar un botón sobre una portada y que aparezca con animación suave al hacer `:hover` en toda la tarjeta:

1. Contenedor de la imagen con `position: relative;`.
2. Botón con `position: absolute; opacity: 0; transform: translateY(8px);` y `transition`.
3. Al hacer `:hover` en la **tarjeta padre** (`.card-spotify:hover .btn-play`), lo haces visible y lo subes a `translateY(0)`:

```css
.marco-img {
  position: relative;
}

.btn-play {
  position: absolute;
  bottom: 8px;
  right: 8px;
  opacity: 0;
  transform: translateY(8px);
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.card-spotify:hover .btn-play {
  opacity: 1;
  transform: translateY(0);
}
```
*(Ejemplo completo en `03-webs-replicadas/spotify/` Zona 3.)*

---

## 27. Fotos circulares de artistas o avatares sin cortar caras (`aspect-ratio` + `object-position`)

Si haces una foto redonda con `border-radius: 50%` sobre una imagen vertical o rectangular, sale ovalada o corta la cabeza del artista. Usa siempre estas 4 líneas juntas:

```css
.artista img {
  width: 100%;
  aspect-ratio: 1 / 1;   /* asegura cuadrado perfecto antes de redondear */
  border-radius: 50%;    /* lo convierte en círculo exacto */
  object-fit: cover;     /* rellena sin estirar ni deformar */
  object-position: top;  /* prioriza la parte superior (la cara) al recortar */
}
```
*(Ejemplo en `03-webs-replicadas/spotify/` Zona 4.)*

---

## 28. Layout tipo app en 2 paneles (sidebar sticky izquierda + catálogo derecha) y barra fija abajo

Muy típico de apps web como Spotify, YouTube o paneles de administración:

- Usa `<main class="container-fluid px-2">` + `<div class="row g-2">`.
- Columna izquierda `col-12 col-lg-3` con un hijo `.panel-izquierdo` (`position: sticky; top: 72px;` en escritorio, y `position: static;` en `< 992px`).
- Columna derecha `col-12 col-lg-9` con un hijo `.panel-derecho`.
- **Nunca pongas `background-color` ni `border-radius` directamente en `col-lg-3` / `col-lg-9`**: ponlos en los `<div>` hijos para que `g-2` deje la separación limpia entre paneles.
- Para una barra inferior promocional o reproductor que acompañe el scroll sin tapar el final de la página, usa `position: sticky; bottom: 0; z-index: 90;`.

*(Ejemplo completo en `03-webs-replicadas/spotify/` Zonas 2 y 9.)*

---

## 29. Tarjeta con foto inclinada recortada en una esquina (estilo géneros de Spotify)

Para lograr las tarjetas de colores con una carátula rotada asomando abajo a la derecha:

```css
.card-genero {
  position: relative;
  overflow: hidden; /* recorta lo que sobresalga de la esquina */
  min-height: 152px;
  border-radius: 8px;
}

.card-genero img {
  position: absolute;
  right: -14px;
  bottom: -8px;
  width: 92px;
  height: 92px;
  object-fit: cover;
  transform: rotate(25deg); /* inclinación característica */
}
```
*(Ejemplo completo en `03-webs-replicadas/spotify/` Zona 7.)*

---

## 30. Logo `.svg` con dos colores donde una parte sale negra en `<img>` (caso IMDbPro)

**Causa:** Un `.svg` cargado con `<img src="logo.svg">` queda aislado del CSS de la página y **no hereda `color: white`**, así que si una parte del logo tiene `fill="currentColor"` se pinta **negra**. Si aplicas `filter: brightness(0) invert(1)` para arreglarlo, borrarás también los otros colores del logo (como el azul de *"Pro"*).

**Solución:** Abre el `.svg` en VS Code como **Editor de texto** (clic derecho → *Abrir con... → Editor de texto*) y sustituye únicamente `fill="currentColor"` por `fill="#ffffff"`, dejando los demás colores intactos:

```xml
<!-- Antes: "IMDb" sale negro -->
<g fill="currentColor">...</g>
<g fill="#00ABD2">...</g>

<!-- Después: "IMDb" blanco y "Pro" azul -->
<g fill="#ffffff">...</g>
<g fill="#00ABD2">...</g>
```

---

## 31. Nunca pongas dos atributos `class="..."` en la misma etiqueta HTML

**Causa:** Si escribes `<img class="lupa" src="..." class="icono" />`, el navegador **ignora por completo el segundo `class`** (así que `.icono` nunca se aplica).

**Solución:** Pon siempre todas las clases en **un único atributo `class`**, separadas por espacios:
```html
<img class="lupa icono" src="img/iconoLupa.svg" alt="Buscar" />
```

---

## 32. Carrusel Bootstrap: esquinas redondeadas + carátula y texto superpuestos (estilo IMDb)

- **Esquinas redondeadas:** pon `border-radius` + `overflow: hidden` en **`.carousel-inner`** (NO en `.carousel`), y fija altura uniforme en `.carousel-item img { height: 500px; object-fit: cover; }`.
- **Carátula + título encima de cada slide:** mete un `<div class="info-slide">` dentro de `.carousel-item` con `position: absolute; bottom: 0; left: 0; right: 0;` y un `linear-gradient(to top, rgba(0,0,0,0.92), transparent)` para que el texto blanco siempre contraste.

*(Plantilla lista en `02-fragmentos/bloques-html.html` bloque **2D** y `03-webs-replicadas/imdb/` Zona 2A.)*

---

## 33. Encajar 3 tarjetas en una columna lateral a la misma altura exacta que un carrusel/foto

Para que una columna lateral (como *"Próximamente"* en IMDb) mida exactamente igual que el carrusel de al lado y reparta sus 3 tarjetas sin desbordarse:

1. Fija la **misma `height`** en ambos en escritorio (ej. `height: 500px;`, y en `@media (max-width: 991.98px)` cámbiala a `height: auto;`). *(Evita mezclar `max-height` con `height: auto`, porque `height: auto` no anula `max-height`.)*
2. En el contenedor de la lista (`.series`) y en cada tarjeta (`.tarjeta-serie`), pon **`flex: 1; min-height: 0;`** en `flex-direction: column`.
3. Usa el selector hijo directo **`.tarjeta-serie > img`** para estilizar solo el póster sin agrandar los iconos pequeños de play o me gusta que haya dentro.

```css
.proximamente { height: 500px; display: flex; flex-direction: column; gap: 12px; }
.series { flex: 1; min-height: 0; display: flex; flex-direction: column; gap: 12px; }
.tarjeta-serie { flex: 1; min-height: 0; display: flex; gap: 12px; }
.tarjeta-serie > img { width: 82px; height: 100%; object-fit: cover; flex-shrink: 0; }
```
*(Plantilla lista en `02-fragmentos/bloques-html.html` bloque **2D** y `03-webs-replicadas/imdb/` Zona 2B.)*

---

## 34. Cargar fuentes con `@font-face`: fuente variable (`100 900`) vs fuente estática

- **Fuente variable (*Variable Font*):** un único archivo `.woff2` trae todos los grosores dentro (en DevTools → **Network → Font** solo aparece 1 archivo, a veces con `var` o `vf` en el nombre). Usa un solo `@font-face` con **`font-weight: 100 900;`**:
  ```css
  @font-face {
    font-family: 'MiFuente';
    src: url('fonts/MiFuente-Variable.woff2') format('woff2');
    font-weight: 100 900;
    font-style: normal;
    font-display: swap;
  }
  ```
- **Fuente estática (1 archivo por grosor):** declara un `@font-face` para Regular (`font-weight: 400;`) y otro para Bold (`font-weight: 700;`).
- **Trampa clave:** si tu archivo **NO es variable** y solo tienes 1 archivo Regular, **no** pongas `font-weight: 100 900;` (los títulos en negrita saldrán finos); pon `font-weight: 400;` para que el navegador simule la negrita en `700`.
- **Ojo a la ruta:** en `01-plantilla-base/`, `style.css` está junto a `fonts/`, así que la ruta es **`url('fonts/...')`** (sin `../`). Solo lleva `../fonts/` si tu CSS está dentro de una subcarpeta `css/`.
