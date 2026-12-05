# Plantillas Examen DIW

Guía rápida y estructura base para el examen de Diseño de Interfaces Web (DIW).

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
├── 02-fragmentos/            # Bloques limpios para copiar y pegar
│   ├── bloques-html.html     # Navbar, Hero, Cards, Charts, Carrusel, Acordeón, Form, Footer
│   └── chuleta-css.css       # Flex/Grid, overlays, object-fit, hovers, line-clamp, glassmorphism
├── 03-webs-replicadas/       # Proyectos completos de práctica
│   ├── genius/               # Réplica completa y comentada (index.html, style.css, img/)
│   ├── apple/
│   └── booking/
├── 04-apuntes/               # PDFs de clase (Bootstrap, CSS, Flexbox/Grid)
└── README.md                 # Esta guía rápida
```
