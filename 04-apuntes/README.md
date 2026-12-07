# Chuleta de CSS y Maquetación (Problemas Frecuentes)

Guía rápida de **problema → solución** para consultar durante el examen.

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
