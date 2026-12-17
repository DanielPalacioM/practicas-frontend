# Apuntes — Módulo 1: HTML

Qué es cada cosa y para qué sirve. Se va actualizando con cada tema.

## 1. Estructura de un documento

| Etiqueta | Descripción | Función |
|---|---|---|
| `<!DOCTYPE html>` | Primera línea del archivo | Le dice al navegador que use HTML moderno. No puede haber texto antes |
| `<html lang="es">` | Envuelve toda la página | `lang` indica el idioma (lectores de pantalla y traductores) |
| `<head>` | Información sobre la página, no se ve | Guarda `meta`, `title` y los enlaces al CSS |
| `<meta charset="UTF-8">` | Codificación de caracteres | Muestra bien tildes y ñ |
| `<meta name="viewport" ...>` | Ajuste para celular | Sin ella, el celular encoge la página y todo se ve diminuto |
| `<title>` | Título del documento | Texto de la pestaña |
| `<body>` | Cuerpo | Todo lo que se ve |

## 2. Etiquetas semánticas (dicen qué es cada parte)

| Etiqueta | Función |
|---|---|
| `<header>` | Cabecera de la página o de una sección |
| `<nav>` | Bloque de enlaces de navegación. Uno solo para el menú principal |
| `<main>` | Contenido principal. Solo uno, y no va dentro de `header` ni `footer` |
| `<section>` | Grupo de un mismo tema, con su título |
| `<article>` | Contenido que se entiende solo, aunque lo saques de la página |
| `<aside>` | Contenido complementario |
| `<footer>` | Pie de página |
| `<div>` | Caja sin significado. Solo para agrupar cuando ninguna otra sirve |

## 3. Texto, listas y enlaces

| Etiqueta | Función |
|---|---|
| `<h1>` a `<h6>` | Títulos. Un solo `h1` y sin saltar niveles |
| `<p>` | Párrafo. No puede ir dentro de un título |
| `<ul>` / `<ol>` | Lista sin orden / con orden |
| `<li>` | Ítem de una lista. Una sublista va **dentro** de un `li` |
| `<a href="...">texto</a>` | Enlace. Solo lo que está entre las etiquetas es clicable |

Tipos de `href`:
- `#seccion`: salta al elemento con `id="seccion"`. Deben escribirse idénticos (mayúsculas incluidas).
- `mailto:correo@ejemplo.com`: abre el programa de correo.
- `tel:+573001234567`: abre el marcador.

## 4. Imágenes

| Elemento | Función |
|---|---|
| `<img>` | Muestra una imagen. No lleva etiqueta de cierre |
| `src` | Ruta del archivo, relativa al HTML (no rutas `C:\...`) |
| `alt` | Describe la imagen: lo lee el lector de pantalla y aparece si no carga |
| `width` / `height` | Tamaño, solo el número (sin `px`) |
| `<figure>` | Marco que agrupa la imagen con su pie |
| `<figcaption>` | Pie de foto. Aporta contexto, no repite el `alt` |

## 5. Tablas (solo para datos, nunca para maquetar)

Orden: tabla → grupo → fila → celda.

| Etiqueta | Función |
|---|---|
| `<table>` | La tabla |
| `<caption>` | Título de la tabla |
| `<thead>` / `<tbody>` | Grupo de encabezados / grupo de datos |
| `<tr>` | Fila |
| `<th scope="col">` | Celda de encabezado de una columna |
| `<td>` | Celda de dato |

## 6. Formularios

| Elemento | Descripción | Función |
|---|---|---|
| `<form>` | Contenedor | Agrupa los campos. El botón solo valida lo que está dentro |
| `<label for="x">` | Etiqueta de un campo | Dice qué pide. Al hacer clic, enfoca el campo con `id="x"` |
| `<input>` | Casilla de entrada | Cambia según su `type` |
| `type="text"` | Texto corto | Nombre, ciudad |
| `type="email"` | Correo | Revisa que tenga formato de correo |
| `type="tel"` | Teléfono | En celular muestra teclado numérico |
| `type="checkbox"` | Casilla de marcar | Sí/no, aceptar condiciones. El `label` va después |
| `<select>` + `<option>` | Lista desplegable | Elegir una opción. Con `value=""` en la primera, `required` obliga a elegir |
| `<textarea>` | Caja de texto grande | Mensajes largos |
| `<button type="submit">` | Botón | Envía el formulario. Uno solo, al final |
| `<fieldset>` | Grupo de campos | Junta campos relacionados |
| `<legend>` | Título del grupo | Nombra el `fieldset` |

Atributos:

| Atributo | Función |
|---|---|
| `id` | Nombre único del elemento en la página |
| `name` | Nombre con que se envía el dato |
| `required` | Campo obligatorio (se escribe solo, sin valor) |
| `minlength` / `maxlength` | Mínimo / máximo de caracteres |
| `placeholder` | Texto de ejemplo. No reemplaza al `label` |

## 7. Accesibilidad y herramientas

- **Accesibilidad:** `alt` en imágenes, `label` en campos, títulos en orden, poder usar la página con `Tab`.
- **Live Server:** abre la página y la recarga al guardar. Si mueves un archivo, ábrelo de nuevo.
- **Lighthouse** (DevTools): puntúa la accesibilidad.
- **[validator.w3.org](https://validator.w3.org/#validate_by_input):** revisa errores de HTML.
- **Git:** `git add .` prepara los cambios, `git commit -m "mensaje"` los guarda, `git push` los sube a GitHub.

---

# CSS (Día 4)

## 8. Cómo se conecta y cómo se escribe

El CSS va en un archivo aparte y se enlaza dentro del `<head>`:

```html
<link rel="stylesheet" href="estilos.css">
```

Una regla tiene tres partes:

```css
h1 {
  color: navy;
}
```

| Parte | Ejemplo | Función |
|---|---|---|
| Selector | `h1` | A quién se lo digo |
| Propiedad | `color` | Qué quiero cambiar |
| Valor | `navy` | Cómo lo quiero |

Reglas de escritura: `propiedad: valor;`, todo entre llaves `{ }`, y cada línea termina en `;`.

## 9. Selectores

| Selector | Se lee | Ejemplo |
|---|---|---|
| `h1` | Todas las etiquetas de ese tipo | `h1 { ... }` |
| `.destacado` | Los elementos con `class="destacado"` (con punto). Reutilizable | `.destacado { ... }` |
| `#perfil` | El elemento con `id="perfil"`. Solo uno | `#perfil { ... }` |
| `nav a` | Los `a` que están **dentro** de un `nav` (espacio) | `nav a { ... }` |
| `h2, h3` | `h2` **y** `h3` (coma) | `h2, h3 { ... }` |
| `*` | Todos los elementos | `* { box-sizing: border-box; }` |

Error que cometí: `nav , a` (coma) afecta al `nav` y a **todos** los `a` de la página; `nav a` (espacio) afecta solo a los `a` del menú. **Coma = "y", espacio = "dentro de".**

Otro error: `nav { color: ... }` no cambia los enlaces, porque los `a` traen su propio color. Hay que seleccionar el `a`.

## 10. Cascada y especificidad

Cuando dos reglas chocan, gana la más específica: **etiqueta < clase < id**. Si tienen la misma fuerza, gana la que está más abajo en el archivo.

## 11. Modelo de caja

Todo elemento es una caja. De adentro hacia afuera:

| Capa | Propiedad | Función |
|---|---|---|
| Contenido | `width`, `height` | El texto o la imagen |
| Padding | `padding` | Espacio **dentro** del borde: separa el contenido del borde |
| Borde | `border` | La línea alrededor |
| Margin | `margin` | Espacio **fuera** del borde: separa la caja de las demás |

- El fondo (`background`) se pinta en el contenido y el padding, **no** en el margin.
- `box-sizing: border-box` hace que el `width` incluya el padding y el borde. Se pone con `* { box-sizing: border-box; }`.
- Abreviaturas: `padding: 1rem;` (4 lados), `padding: 1rem 2rem;` (arriba/abajo y lados), `padding-top`, `margin-left`, etc.
- `margin: 0 auto;` centra una caja que tiene un ancho definido (`max-width`).

## 12. Propiedades vistas

| Propiedad | Función |
|---|---|
| `color` | Color del texto |
| `background` | Color o imagen de fondo |
| `font-size` | Tamaño de letra |
| `font-style` | Cursiva (`italic`) |
| `text-align` | Alineación del texto |
| `text-decoration` | Subrayado (`none` lo quita) |
| `border` | Borde: grosor, estilo y color (`2px solid gray`) |
| `padding`, `margin` | Espacios interior y exterior |
| `max-width` | Ancho máximo de una caja |

## 13. Unidades y colores

- `px`: fija. `rem`: se escala con el tamaño de letra del navegador, mejor para textos y espacios. `%`: relativa al contenedor.
- Colores: nombre (`navy`), hexadecimal (`#4037BE`), `rgb(124, 124, 250)` (rojo, verde y azul de 0 a 255).
- Conviene elegir una paleta de 2 o 3 colores y repetirla en toda la página.

## 14. Herramientas

- **DevTools → Inspeccionar → Computed:** muestra el padding, el borde y el margin de cada elemento al pasar el mouse.

---

# CSS (Día 5)

## 15. Especificidad (quién gana cuando dos reglas chocan)

| Selector | Fuerza |
|---|---|
| `p` (etiqueta) | Baja |
| `.clase` | Media |
| `#id` | Alta |

- Gana la regla con **más fuerza**, sin importar el orden en el archivo.
- Si tienen la **misma fuerza**, gana la que está **más abajo**.
- Ejemplo: un `<p class="x" id="y">` con reglas `p`, `.x` y `#y` se pinta con el color de `#y`.

## 16. Variables CSS

Guardan un valor con un nombre para reutilizarlo. Se cambian en un solo lugar y se actualiza toda la página.

```css
:root {
  --morado: #4037BE;
  --naranja: #FFB84F;
}
button {
  background: var(--morado);
}
```

| Parte | Función |
|---|---|
| `:root` | La raíz de la página: las variables funcionan en todo el archivo |
| `--nombre: valor;` | Define la variable. Lleva dos puntos, como cualquier propiedad |
| `var(--nombre)` | Usa la variable |

Error común: escribir `--morado #4037BE;` sin los dos puntos. El navegador ignora la línea.

## 17. Estados (pseudoclases)

| Pseudoclase | Cuándo se aplica | Para qué se usa |
|---|---|---|
| `:hover` | El mouse está encima | Mostrar que el elemento es interactivo |
| `:focus` | El elemento está seleccionado, por ejemplo con `Tab` | Accesibilidad: que quien navega con teclado vea dónde está |

Regla práctica: una regla por estado.
- `button` lleva el estilo normal.
- `button:hover` solo lo que cambia con el mouse.
- `button:focus` solo el contorno.

Si todo el estilo se pone dentro de `button:focus`, el botón solo se ve así cuando está seleccionado.

## 18. Propiedades nuevas

| Propiedad | Función |
|---|---|
| `font-family` | Fuente. La lista va en orden de preferencia, la última es de respaldo |
| `line-height` | Espacio entre líneas. Cerca de `1.6` se lee cómodo |
| `font-weight` | Grosor de la letra: `400` normal, `700` negrita |
| `outline` | Contorno por fuera del borde. Orden: grosor, estilo y color. Sin color, toma el del texto y puede no verse |
| `outline-offset` | Espacio entre el borde y el contorno |
| `border-radius` | Esquinas redondeadas |
| `cursor: pointer` | El mouse cambia a manita |
| `transition` | Cambios suaves, por ejemplo `background 0.2s` |

## 19. Centrar una imagen

Una imagen es un elemento en línea (`inline`): se comporta como una letra dentro de un texto.

| Camino | Cómo |
|---|---|
| Como texto | `text-align: center` en la caja que la contiene, no en la imagen |
| Como caja | `display: block` y `margin: 0 auto` en la imagen |

## 20. Detalles del reto

| Tema | Regla |
|---|---|
| `<title>` | Va solo en `head` (nombre de la pestaña). El título visible es `h1` |
| `button:hover` | Sin espacio. `button :hover` significa "lo que está dentro del botón" |
| `var(--x)` | La variable debe existir en `:root`; si no, la propiedad no se aplica |
| Decimales | Con punto: `1.5rem` |
| Teléfono | `type="tel"` |
| `textarea` | Lo escrito entre las etiquetas es el valor real. El texto gris de ejemplo es el atributo `placeholder` |
