# Módulo 1 — HTML semántico y CSS básico

**Fechas:** viernes 11 al jueves 17 de diciembre (domingo 13 de descanso) · **4 h al día, desde las 9:00** (ver [PLAN.md](../PLAN.md))
**Entrega:** Portafolio v1 en HTML y CSS (sin responsive todavía; eso es la semana 2).
**Meta:** escribir la estructura HTML de una página completa sin mirar ejemplos y explicar la diferencia entre `margin` y `padding`.

Aquí no hay soluciones: tú escribes todo. Cada día tiene qué estudiar, qué construir y cómo comprobar que lo lograste.

**Apuntes de lo visto:** [apuntes.md](apuntes.md)

## Estructura de carpetas (la vas creando tú)

```
semana-01/
├── 01-hoja-de-vida/      index.html  (día 1 y 2)  → estilos.css (día 4)
├── 02-formulario/        index.html  (día 3)
├── 03-boton/             index.html + estilos.css (día 5)
├── portafolio/           index.html + estilos.css (días 5 y 6)
└── diario.md             tus 3 líneas de cierre de cada día
```

---

## Día 1 — viernes 11 (hoy): entorno, estructura y etiquetas semánticas

**Bloque 1 (teoría)**
- Primeros 30 min, preparar el entorno:
  - [ ] VS Code con la extensión **Live Server** para ver los cambios al guardar.
  - [ ] Repositorio `practicas-frontend` en GitHub conectado a esta carpeta (`git init`, `git remote add origin ...`, primer commit con `PLAN.md`).
  - [ ] Autocompletado de IA apagado en VS Code mientras estudias (Copilot u otro). Emmet sí, pero solo cuando ya sepas escribir a mano lo que genera.
  - [ ] En favoritos: [MDN HTML](https://developer.mozilla.org/es/docs/Web/HTML) y [MDN CSS](https://developer.mozilla.org/es/docs/Web/CSS).
- Partes de un documento: `<!DOCTYPE html>`, `<html lang>`, `<head>`, `<meta charset>`, `<meta name="viewport">`, `<title>`, `<body>`.
- Etiquetas semánticas: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`. Para cada una, escribe en una línea **cuándo** se usa.
- Texto: `h1`–`h6` (un solo `h1`, sin saltar niveles), `p`, `strong`, `em`. Listas: `ul`, `ol`, `li`. Enlaces: `a`, `href`, enlaces internos con `#id`, `target="_blank"` con `rel="noopener"`.
- Lectura: [Elementos HTML en MDN](https://developer.mozilla.org/es/docs/Web/HTML/Element).

**Bloque 2 (práctica) — Ejercicio 1, parte A: tu hoja de vida en HTML puro**
- Pseudocódigo primero: escribe qué secciones tendrá y qué etiqueta va en cada una.
- Sin CSS. Encabezado con tu nombre, menú de navegación a las secciones, perfil, experiencia, educación, habilidades, contacto.
- Usa listas donde haya listas y enlaces internos en el menú.

**Comprueba**
- [ ] ¿La página tiene un solo `h1` y los títulos bajan en orden?
- [ ] ¿Los enlaces del menú llevan a cada sección?
- [ ] ¿Podrías explicar por qué usaste `section` y no `div`?

---

## Día 2 — sábado 12: imágenes, tablas y accesibilidad

**Bloque 1 (teoría)**
- Imágenes: `img`, `src`, `alt` (cuándo describir y cuándo `alt=""`), `width`/`height`, `figure` y `figcaption`.
- Tablas: `table`, `thead`, `tbody`, `tr`, `th` (con `scope`), `td`, `caption`. Úsalas solo para datos, nunca para maquetar.
- Accesibilidad básica: orden lógico de títulos, texto de enlaces que tenga sentido solo ("Ver proyecto", no "clic aquí"), navegar con `Tab`.

**Bloque 2 (práctica) — Ejercicio 1, parte B**
- Agrega a tu hoja de vida una foto con `figure` y un buen `alt`.
- Agrega una tabla (por ejemplo: educación con institución, título y año, o habilidades con nivel).
- Recorre la página solo con el teclado (`Tab`) y corrige lo que no se pueda alcanzar.

**Comprueba**
- [ ] Abre DevTools → Lighthouse → Accesibilidad. Anota el puntaje en `diario.md`.
- [ ] Valida tu HTML en [validator.w3.org](https://validator.w3.org/#validate_by_input) y corrige los errores.

---

## Domingo 13 — descanso

Sin estudio. Si quieres, 30 min para releer tu `diario.md`.

---

## Día 3 — lunes 14: formularios

**Bloque 1 (teoría)**
- `form`, `label` con `for` + `id`, `input` y sus tipos (`text`, `email`, `tel`, `number`, `date`, `checkbox`, `radio`), `textarea`, `select`, `button type="submit"`.
- Validación nativa: `required`, `type="email"`, `minlength`, `maxlength`, `min`, `max`, `pattern`, `placeholder` (y por qué **no** reemplaza al `label`).
- Agrupar con `fieldset` y `legend`.

**Bloque 2 (práctica) — Ejercicio 2: formulario de contacto**
- Pseudocódigo: qué datos pides, cuáles son obligatorios y qué regla tiene cada uno.
- Campos: nombre (obligatorio), correo (obligatorio y tipo email), teléfono (opcional), motivo (`select` o `radio`), mensaje (`textarea`, mínimo 20 caracteres), casilla de aceptar tratamiento de datos (obligatoria).

**Comprueba**
- [ ] Intenta enviarlo vacío, con un correo mal escrito y con un mensaje corto: el navegador debe bloquearlo.
- [ ] Al hacer clic en cada `label`, el cursor debe ir a su campo.

---

## Día 4 — martes 15: cómo funciona el CSS y el modelo de caja

**Bloque 1 (teoría)**
- Cómo se enlaza: `<link rel="stylesheet">` (y por qué no usar estilos en línea).
- Selectores: etiqueta, clase, id, descendiente, agrupación.
- Cascada y especificidad: quién gana cuando dos reglas chocan. Haz la prueba tú mismo con un mismo elemento y tres reglas.
- Modelo de caja: `content`, `padding`, `border`, `margin`; `box-sizing: border-box`. Inspecciónalo en DevTools → Elements → Computed.
- Unidades: `px`, `rem`, `%`. Por qué `rem` para textos y espacios.
- Lectura: [El modelo de caja en MDN](https://developer.mozilla.org/es/docs/Learn/CSS/Building_blocks/The_box_model).

**Bloque 2 (práctica) — Ejercicio 3, parte A: estilo a tu hoja de vida**
- Crea `estilos.css` y enlázalo. Empieza por un reset mínimo escrito por ti (`box-sizing`, márgenes del `body`).
- Ancho máximo de lectura centrado, espaciado consistente entre secciones usando `rem`.

**Comprueba**
- [ ] Explica en `diario.md`, con tus palabras, la diferencia entre `margin` y `padding`.
- [ ] Explica por qué una regla con `#id` le gana a una con `.clase`.

---

## Día 5 — miércoles 16: tipografía, color, display, estados y variables

**Bloque 1 (teoría)**
- Tipografía: `font-family` (y Google Fonts), `font-size`, `font-weight`, `line-height`, `letter-spacing`.
- Color: hex, `rgb`, contraste suficiente para leer.
- `display`: `block`, `inline`, `inline-block`, `none`.
- Pseudoclases: `:hover`, `:focus`, `:focus-visible`, `:active`.
- Variables CSS en `:root` y `var()`.

**Bloque 2 (práctica)**
- **Ejercicio 3, parte B:** termina el estilo de la hoja de vida con tipografía y colores propios.
- **Ejercicio 4: botón con tres estados** (normal, hover y focus) usando variables. Usa los colores de MyAnimalog (`#4037BE` morado y `#FFB84F` naranja) o los de tu Branding. El foco debe verse claramente al llegar con `Tab`.
- Empieza la carpeta `portafolio/`: solo el esqueleto HTML.

**Comprueba**
- [ ] Revisa el contraste de tu botón en DevTools (al inspeccionar el color te muestra la relación de contraste).
- [ ] ¿Cambiar una variable en `:root` cambia todo el sitio?

---

## Día 6 — jueves 17: reto sin IA y Portafolio v1 (3 h)

**Reto sin IA (9:00 – 11:00)**, sin abrir ejemplos de días anteriores:
- Escribe desde cero el `index.html` de tu portafolio: portada, sobre mí, proyectos (MyAnimalog y tus diseños gráficos), contacto (reutiliza tu formulario) y pie de página.
- Dale estilo con variables, tipografía y un botón con estados.
- Anota en `diario.md` qué lograste solo y qué tuviste que buscar.

**Repaso (11:30 – 12:30)**
- Lighthouse al portafolio: anota el puntaje de accesibilidad (meta del módulo 2: 90 o más).
- Commit final del módulo: `Portafolio v1`.

---

## Después del reto

El viernes 18 empieza el módulo 2 (Flexbox, Grid y responsive). Esa tarde, si te sobra curiosidad, juega [Flexbox Froggy](https://flexboxfroggy.com/#es).

---

## Lista de cierre del módulo

- [ ] Escribo la estructura de una página completa sin mirar ejemplos.
- [ ] Sé qué etiqueta semántica usar en cada parte y por qué.
- [ ] Hago un formulario accesible con validación nativa.
- [ ] Explico `margin` vs `padding`, `box-sizing` y cómo gana una regla por especificidad.
- [ ] Uso variables CSS y estados `:hover` / `:focus`.
- [ ] Portafolio v1 en GitHub con al menos 6 commits (uno por día).

## Cuando te trabes

1. Lee el error o revisa el elemento en DevTools → Elements.
2. Busca en MDN.
3. Pasados 25 min, pide una pista a la IA, por ejemplo:
   > "Estoy aprendiendo el modelo de caja. Este es mi HTML y mi CSS. No me des el código corregido: dime dónde mirar y hazme una pregunta que me ayude a encontrarlo."
