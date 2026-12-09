# Plantillas Examen DIW

Guía rápida y estructura base para el examen de Diseño de Interfaces Web (DIW).

---

## 🚀 Para comenzar (descargar el material en el examen en Windows)

El día del examen en un ordenador con **Windows**, tienes dos formas rápidas de bajar todo este material desde GitHub (si el repositorio es público **ni siquiera necesitas iniciar sesión**):

### Opción A — Descargar ZIP desde el navegador *(recomendada, no necesita Git)*

1. Abre el repositorio en el navegador: https://github.com/PabloCB98/ExamenDIW
2. Pulsa el botón verde **`<> Code`** (arriba a la derecha de los archivos) y haz clic en **`Download ZIP`**.
3. Abre el Explorador de Windows (**`Win + E`**) → entra en **Descargas**.
4. Haz clic derecho sobre `ExamenDIW-main.zip` → **`Extraer todo...`** → **`Extraer`**.
   > ⚠️ **Importante:** descomprime siempre el `.zip` antes de trabajar. Si abres archivos desde dentro del `.zip` sin extraerlo, las rutas de `img/` y `style.css` fallarán.
5. Entra en la carpeta extraída, **copia `01-plantilla-base`** al **Escritorio** y renómbrala con el nombre de tu entrega (por ejemplo `examen-diw`).
6. Abre **VS Code** → **`Archivo` → `Abrir carpeta...`** (`Ctrl + K` y luego `Ctrl + O`) y selecciona la carpeta de tu examen.

### Opción B — Clonar con `git clone` *(si Windows tiene Git instalado)*

1. Abre el Explorador en el **Escritorio**, haz clic en la barra de dirección de arriba, escribe **`cmd`** y pulsa **`Enter`** (así abres la terminal ya colocada en el Escritorio sin pelearte con rutas de OneDrive).
2. Ejecuta:
   ```cmd
   git clone https://github.com/PabloCB98/ExamenDIW.git
   ```
3. Duplica `01-plantilla-base` para tu entrega y ábrela en VS Code (puedes abrir la carpeta desde la misma terminal con `code ExamenDIW`).

### Primeros pasos en VS Code (2 minutos)

- **Arrancar vista previa:** clic derecho en `index.html` → **`Open with Live Server`** (o botón **Go Live** abajo a la derecha). Si no está instalado, haz doble clic en `index.html` desde el Explorador y recarga el navegador con **`Ctrl + Shift + R`**.
- **Tener tus chuletas a mano:** abre `ExamenDIW` en una segunda ventana de VS Code y abre **`02-fragmentos/catalogo-visual.html`** en el navegador para ver todas las plantillas de encabezados, tarjetas y componentes en directo; consulta también `03-webs-replicadas/` (`apple/`, `genius/`, `booking/` y `spotify/`) mientras trabajas en tu copia limpia del examen.
- **Si no funciona internet / CDN de Bootstrap:** descomenta en `index.html` las líneas locales `css/bootstrap.min.css` y `js/bootstrap.bundle.min.js`.

---

## ⏱️ Tiempos por fase (referencia orientativa)

| Fase                            |  Tiempo aprox.  | Objetivo clave                                                                                                                                   |
| :------------------------------ | :-------------: | :----------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Análisis y estructura**    | **10 – 15 min** | Inspeccionar la web objetivo, anotar colores, fuentes, secciones y breakpoints. Copiar `01-plantilla-base/` y definir variables en `:root`.      |
| **2. Maquetación HTML + Grid**  | **30 – 40 min** | Estructura semántica (`header`, `main`, `section`, `footer`), `container` / `row` / `col-*` de Bootstrap y contenido real (textos e imágenes).   |
| **3. Estilos CSS y tipografía** | **35 – 45 min** | Tamaños de fuente, pesos, espaciados (`padding`/`margin`), colores, bordes, sombras y fondos. Ajustar detalle visual sobre los bloques.          |
| **4. Responsive y estados**     | **20 – 25 min** | Probar móvil (`375px`), tablet (`768px`) y escritorio (`1280px+`). Revisar `:hover`, `:focus`, menú hamburguesa y que no haya scroll horizontal. |
| **5. Revisión final**           | **10 – 15 min** | Comprobar rutas relativas (`img/`, `fonts/`), enlaces rotos, consola sin errores y empaquetar/subir la entrega.                                  |

> **Regla de oro:** No te atasques más de 5 minutos en un detalle pequeño; termina primero toda la página al 80 % y pule detalles al final.

---

## 🛠️ Atajos rápidos de DevTools (Chrome / Edge / Firefox)

| Acción                                                 | Windows / Linux            | macOS              |
| :----------------------------------------------------- | :------------------------- | :----------------- |
| Abrir DevTools                                         | `F12` o `Ctrl + Shift + I` | `Cmd + Option + I` |
| **Selector de elementos** (inspeccionar al hacer clic) | `Ctrl + Shift + C`         | `Cmd + Shift + C`  |
| **Modo Responsive** (Device Toolbar)                   | `Ctrl + Shift + M`         | `Cmd + Shift + M`  |
| Buscar en el DOM (dentro de Elements)                  | `Ctrl + F`                 | `Cmd + F`          |
| Recargar sin caché                                     | `Ctrl + Shift + R`         | `Cmd + Shift + R`  |

### 🔍 Pestañas clave al replicar una web

1. **Pestaña `Computed` (Calculado):**
   - Muestra el **valor real final** aplicado al elemento (sin tener que buscar entre decenas de reglas sobreescritas).
   - Úsala para sacar en segundos: `font-family`, `font-size`, `font-weight`, `line-height`, `color`, `background-color`, `padding`, `margin` y `border-radius`.
   - En la parte superior tienes el **Box Model** interactivo (`margin`, `border`, `padding`, tamaño exacto en px).
   - En Chrome, baja hasta **Rendered Fonts** al final de `Computed` para ver qué fuente se está renderizando realmente.

2. **Botón `:hov` (Force element state):**
   - Está arriba a la derecha en la pestaña **Styles** (junto a `.cls`).
   - Permite fijar estados sin mantener el ratón encima: **`:hover`**, **`:active`**, **`:focus`**, **`:focus-visible`**, **`:visited`**.
   - Imprescindible para copiar los colores, subrayados, sombras o transformaciones exactas de botones, enlaces y tarjetas al pasar el cursor.

3. **Truco rápido de colores y fuentes:**
   - Haz clic en cualquier cuadradito de color en **Styles** para abrir el cuentagotas y copiar el código `#HEX` o `rgb()`.
   - Si falla el CDN de Bootstrap en el examen, descomenta las líneas locales en `01-plantilla-base/index.html` (`css/bootstrap.min.css` y `js/bootstrap.bundle.min.js`).

---

## ⌨️ Traductor rápido de teclado: Mac → Windows (teclado español)

> **Regla clave:**
>
> - Tu tecla **`Cmd (⌘)`** de Mac en Windows es **`Ctrl`** (abajo a la izquierda).
> - Para escribir **símbolos especiales (`{ } [ ] # @ \ | ~`)**, en Windows NO sirve el `Alt` izquierdo: usa **`Alt Gr`** (la tecla a la **derecha** de la barra espaciadora).

### 🔤 Símbolos de HTML y CSS en Windows (teclado ES)

|      Símbolo      | Para qué lo usas                                  | En **Windows (ES)**                             | En **Mac (ES)**                          |
| :---------------: | :------------------------------------------------ | :---------------------------------------------- | :--------------------------------------- |
| **`{`** / **`}`** | Llaves de CSS                                     | `Alt Gr + ´` / `Alt Gr + ç`                     | `Option + ´` / `Option + ç`              |
| **`[`** / **`]`** | Corchetes (atributos CSS `[type="text"]`)         | `Alt Gr` + `` ` `` / `Alt Gr + +`               | `Option` + `` ` `` / `Option + +`        |
| **`<`** / **`>`** | Etiquetas HTML (`<div>`)                          | Tecla izq. de `Z` / `Shift` + tecla izq. de `Z` | Igual (izq. de `Z`)                      |
|      **`"`**      | Comillas dobles (`class="..."`)                   | `Shift + 2`                                     | `Shift + 2`                              |
|      **`'`**      | Comilla simple (`'Programme'`)                    | Tecla a la derecha del `0`                      | Tecla a la derecha del `0`               |
|    **`` ` ``**    | Comilla invertida / backtick                      | Tecla a la derecha de la `P` + `Espacio`        | Tecla a la derecha de la `P` + `Espacio` |
|      **`´`**      | **Tildes** (`á é í ó ú`)                          | Tecla a la derecha de la `Ñ` + vocal            | Igual (derecha de `Ñ`)                   |
|      **`/`**      | Barra (rutas `img/logo.svg`, comentarios `/* */`) | `Shift + 7`                                     | `Shift + 7`                              |
|      **`\`**      | Barra invertida (rutas Windows / escape)          | `Alt Gr + º` (izq. del `1`)                     | `Option + º`                             |
|     **`\|`**      | Barra vertical (pipe)                             | `Alt Gr + 1`                                    | `Option + 1`                             |
|      **`#`**      | Almohadilla (IDs `#charts` y colores `#000`)      | `Alt Gr + 3`                                    | `Option + 3`                             |
|      **`@`**      | Arroba (`@media`, `@font-face`)                   | `Alt Gr + 2`                                    | `Option + 2`                             |
|      **`~`**      | Virgulilla (selector CSS `~`)                     | `Alt Gr + 4` (+ `Espacio`)                      | `Option + Ñ`                             |
|      **`*`**      | Asterisco (selector `*` y comentarios `/* */`)    | `Shift + +` (dos teclas a la der. de `P`)       | `Shift + +`                              |
| **`:`** / **`;`** | Dos puntos y punto y coma en CSS                  | `Shift + .` / `Shift + ,`                       | Igual                                    |
| **`-`** / **`_`** | Guion medio (clases `.nav-amarilla`) y bajo       | Tecla izq. de `Shift` derecho / con `Shift`     | Igual                                    |
|      **`=`**      | Igual (`href="..."`)                              | `Shift + 0`                                     | `Shift + 0`                              |
| **`!`** / **`&`** | `!important` y entidades `&copy;`                 | `Shift + 1` / `Shift + 6`                       | `Shift + 1` / `Shift + 6`                |
| **`$`** / **`%`** | Dólar y porcentaje (`100%`)                       | `Shift + 4` / `Shift + 5`                       | `Shift + 4` / `Shift + 5`                |

### 💻 Atajos de Windows y VS Code (Mac → Windows)

| Acción                                           | En **Windows**                                 | En **Mac**                        |
| :----------------------------------------------- | :--------------------------------------------- | :-------------------------------- |
| Copiar / Cortar / Pegar                          | `Ctrl + C` / `Ctrl + X` / `Ctrl + V`           | `Cmd + C` / `Cmd + X` / `Cmd + V` |
| Deshacer / Rehacer                               | `Ctrl + Z` / `Ctrl + Y` (o `Ctrl + Shift + Z`) | `Cmd + Z` / `Cmd + Shift + Z`     |
| Guardar archivo                                  | `Ctrl + S`                                     | `Cmd + S`                         |
| Buscar / Reemplazar en archivo                   | `Ctrl + F` / `Ctrl + H`                        | `Cmd + F` / `Cmd + Option + F`    |
| **Comentar / descomentar línea (VS Code)**       | `Ctrl + }` (o `Ctrl + K` luego `Ctrl + C`)     | `Cmd + }` (o `Cmd + /`)           |
| **Formatear código (Prettier / VS Code)**        | `Shift + Alt + F`                              | `Shift + Option + F`              |
| Duplicar línea hacia abajo (VS Code)             | `Shift + Alt + ↓`                              | `Shift + Option + ↓`              |
| Mover línea arriba / abajo (VS Code)             | `Alt + ↑` / `Alt + ↓`                          | `Option + ↑` / `Option + ↓`       |
| Seleccionar siguiente coincidencia (multicursor) | `Ctrl + D`                                     | `Cmd + D`                         |
| Borrar línea entera (VS Code)                    | `Ctrl + Shift + K`                             | `Cmd + Shift + K`                 |
| Abrir paleta de comandos (VS Code)               | `Ctrl + Shift + P`                             | `Cmd + Shift + P`                 |
| Abrir / cerrar terminal (VS Code)                | `Ctrl + Ñ` (o `` Ctrl + ` ``)                  | `` Ctrl + ` ``                    |
| Cambiar de ventana (navegador ↔ VS Code)         | `Alt + Tab`                                    | `Cmd + Tab`                       |
| Captura de pantalla (recorte)                    | `Win + Shift + S`                              | `Cmd + Shift + 4`                 |

---

## 🧩 Catálogo de plantillas y webs replicadas (qué mirar en el examen)

### 1. Webs completas replicadas y comentadas zona por zona (`03-webs-replicadas/`)

| Web replicada | Ideal si el examen pide... | Técnicas clave que incluye comentadas |
| :--- | :--- | :--- |
| **`spotify/`** *(9 zonas)* | App web oscura en 2 paneles (sidebar fijo izquierda + catálogo derecha), buscador en píldora, tarjetas con botón Play flotante en `:hover`, retratos circulares y banner fijo inferior | Modo oscuro (`data-bs-theme="dark"`), buscador sin decoración Bootstrap + `:focus-within`, layout `col-lg-3` sticky + `col-lg-9`, carrusel CSS sin JS con botón verde Play animado, artistas circulares (`object-position: top`), portadas Chart con degradados CSS, géneros con foto rotada `25deg` y barra inferior `position: sticky; bottom: 0` |
| **`booking/`** *(12 zonas)* | Portal de viajes / reservas, header 2 pisos, buscador flotante, ofertas, destinos, hoteles con nota y precio, filtros por pestañas y footer de 5 columnas | Header azul 2 pisos + buscador amarillo con `margin-top` negativo, tarjetas horizontales, grid asimétrico `2 + 3`, carrusel horizontal CSS sin JS (`scroll-snap`), pestañas Bootstrap `nav-pills`, tarjetas con corazón/badge/nota/precio, banner con círculo `::before`, footer 5 columnas |
| **`apple/`** *(7 zonas)* | Landing minimalista de producto, navbar fija efecto cristal, secciones Hero a pantalla completa y grid limpio de 2 columnas | `position: sticky` + `backdrop-filter: blur()`, botones tipo píldora reutilizables, posicionamiento con `calc(50% + 40px)`, grid `col-6` con separación blanca, carrusel Bootstrap con captions, footer legal |
| **`genius/`** *(7 zonas)* | Revista digital / portal de noticias, ranking musical (Charts), banda oscura a ancho completo y tabla/ranking de comunidad | Navbar sticky amarilla con buscador, noticia destacada con `order-md-*`, separadores verticales, lista ranking horizontal, banda negra full-width, cuadrícula de noticias y footer oscuro con redes y barra A–Z |

### 2. Fragmentos listos para copiar y pegar (`02-fragmentos/`)

> 💡 **Truco visual para el examen:** abre **`02-fragmentos/catalogo-visual.html`** en el navegador para ver **todas las plantillas renderizadas** con su código (`1A`, `3D`, `5C`, etc.) y copiar el HTML exacto de `bloques-html.html` + sus estilos de `chuleta-css.css`.

| Grupo | Códigos en `bloques-html.html` | Qué plantillas incluye |
| :--- | :---: | :--- |
| **1. Encabezados / Headers** | **`1A` – `1D`** | Navbar clásica responsive Bootstrap (`1A`), Header minimalista cristal estilo Apple (`1B`), Header 2 pisos + buscador flotante estilo Booking (`1C`), Header corporativo con topbar superior (`1D`) |
| **2. Heroes / Portadas** | **`2A` – `2C`** | Hero 2 columnas texto + foto (`2A`), Hero con imagen de fondo y overlay oscuro (`2B`), Hero centrado oscuro con formulario/suscripción (`2C`) |
| **3. Tarjetas (7 tipos)** | **`3A` – `3G`** | Tarjeta vertical estándar con `h-100` (`3A`), Tarjeta horizontal oferta (`3B`), Tarjeta con foto de fondo + degradado (`3C`), Tarjeta producto/alojamiento con corazón + badge + nota + precio (`3D`), Tarjetas de ventajas con icono (`3E`), Tarjetas de precios / Pricing (`3F`), Tarjeta de testimonio / reseña (`3G`) |
| **4. Grids y Listados** | **`4A` – `4C`** | Grid asimétrico `2 + 3` (`4A`), Lista / Ranking horizontal numerado (`4B`), Mosaico Bento Grid en CSS Grid (`4C`) |
| **5. Interactivos (sin JS propio)** | **`5A` – `5F`** | Carrusel horizontal CSS puro sin JS (`5A`), Carrusel Bootstrap (`5B`), Pestañas / chips interactivos (`5C`), Acordeón FAQ (`5D`), Modal emergente (`5E`), Offcanvas menú lateral / carrito (`5F`) |
| **6. Banners, Forms y Footers** | **`6A` – `6D`** | Banner promocional con círculo decorativo (`6A`), Formulario responsive (`6B`), Footer oscuro multicolumna con newsletter (`6C`), Footer claro 5 columnas estilo Booking (`6D`) |

---

## 📁 Estructura del repositorio

```text
├── 01-plantilla-base/        # Base lista para duplicar al empezar el examen
│   ├── index.html            # HTML5 + Bootstrap 5.3.3 CDN (con respaldo local comentado)
│   ├── style.css             # :root, @font-face, reset base y media queries
│   ├── css/
│   │   └── bootstrap.min.css
│   ├── js/
│   │   └── bootstrap.bundle.min.js
│   ├── img/                  # Imágenes del proyecto (.gitkeep)
│   └── fonts/                # Fuentes locales (.gitkeep)
├── 02-fragmentos/            # Biblioteca de 27 plantillas listas para copiar y pegar
│   ├── catalogo-visual.html  # Vista previa visual en navegador con índice y códigos de cada bloque
│   ├── bloques-html.html     # Headers (1A-1D), Heroes (2A-2C), 7 Tarjetas (3A-3G), Grids, Tabs, Modal, Footers
│   └── chuleta-css.css       # Estilos de todas las plantillas + utilidades (Flex/Grid, overlays, hovers, clamp)
├── 03-webs-replicadas/       # Proyectos completos de práctica comentados zona por zona
│   ├── genius/               # Réplica completa y comentada (7 zonas: index.html, style.css, img/)
│   ├── apple/                # Réplica completa y comentada (7 zonas: index.html, style.css, img/)
│   ├── booking/              # Réplica completa y comentada (12 zonas: index.html, style.css, img/)
│   └── spotify/              # Réplica completa y comentada (9 zonas: index.html, style.css, img/)
├── 04-apuntes/               # Chuleta de 29 problemas frecuentes → soluciones CSS/Bootstrap (README.md)
└── README.md                 # Esta guía rápida y mapa de plantillas
```
