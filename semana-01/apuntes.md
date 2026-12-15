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
