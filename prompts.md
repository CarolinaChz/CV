**Modelo:** DeepSeek V4.1 Flash Free

<!-- prompts.md · tu bitácora de prompts de hoy. Vive en tu carpeta cv, junto a index.html. La lección te dice qué encabezados lleva y qué va debajo de cada uno. -->

## AGENTS.md

## Prompt vago

La sección ya está implementada; este es el plan que se aplicó:
1. Navegación — Agregar <li><a href="#certifications">Certificaciones</a></li> en index.html.
2. Contenido — Insertar una sección id="certifications" entre Educación y Habilidades, con título y lista de certificaciones.
3. Estilos — Añadir #certifications { grid-column: 1 / -1; } en css/styles.css para que ocupe el ancho completo.
4. Verificación — Abrir index.html y comprobar que el enlace navega a la sección y que el diseño se mantiene en escritorio y móvil.
Estado actual: los pasos 1–3 están hechos. Falta reemplazar el texto de ejemplo:
Nombre de la certificación — Institución, año
Si me pasas los nombres, instituciones y años reales, los sustituyo.

## Prompt preciso

Listo. La sección quedó ubicada después de #skills, dentro de <main>:
<section class="row" id="certifications">
  <h2>Cursos y certificaciones</h2>
  <ul>
    <li>
      <h3>Curso de GitHub</h3>
      <p>GitHub · <time datetime="AAAA-MM">AAAA-MM</time></p>
    </li>
    <li>
      <h3>CCNA: Introducción a las redes</h3>
      <p>Cisco Networking Academy · <time datetime="AAAA-MM">AAAA-MM</time></p>
    </li>
    <li>
      <h3>CCNA: Conmutación, enrutamiento y redes inalámbricas esenciales</h3>
      <p>Cisco Networking Academy · <time datetime="AAAA-MM">AAAA-MM</time></p>
    </li>
  </ul>
</section>
También moví el enlace Certificaciones al final del <nav>. La regla #certifications { grid-column: 1 / -1; } ya estaba en css/styles.css y no modifiqué las demás.
Dejé AAAA-MM como marcador porque no me diste las fechas. Pásamelas (por ejemplo 2026-05) y las reemplazo en los tres <time>.

## Qué cambió

Mejoró y agrego la parte de cursos y certificaciones.

## Elementos de mi CV

**Modelo:** DeepSeek V4.1 Flash Free

**Prompt:** «En Elementos de mi CV, compara en Calculado el tamaño de `<h1>` con el de un `<h2>`, font-size dice cuánto mide de verdad, después de todas las reglas. La corriges a mano: cambia en css/generated.css, guárdala y recarga el navegador.»

**Medido (pestaña Calculado, ventana de 1280 px):** `h1` = 81.6 px y `h2` = 42.4 px.

Lo raro: `css/generated.css` decía `main h2 { font-size: 2.25rem }` (36 px), pero el `h2` medía 42.4 px, el clamp de `styles.css`. Motivo: `main h2` tiene especificidad (0,0,2) y `main > section > h2` tiene (0,0,3), así que la regla generada nunca ganaba. En pantallas medianas el `h2` se quedaba en 42.4 px mientras el `h1` bajaba a 46.4 px: los dos niveles casi empataban.

**Corrección en `css/generated.css`** (dos pasos de la escala que ya usa la hoja, sin números inventados):

```css
main > section > h2 {
  font-size: 2.25rem;
  letter-spacing: -0.01em;
}

@media (max-width: 620px) {
  main > section > h2 {
    font-size: 1.85rem;
  }
}
```

Ahora el `h2` sí obedece al archivo generado: 36 px en escritorio y 29.6 px en móvil, siempre por debajo del `h1` (relación 1.29–2.27). Verificado de 390 a 1600 px de ancho y con recarga en el navegador.

## Interlineado de párrafos y listas

**Modelo:** DeepSeek V4.1 Flash Free

**Prompt:** «Seguimos buscando errores pero ahora de interlineado. Puedes revisar en la página del cv en Calculado font-family y line-height de los párrafos y de las listas y también a mano puedes corregir, guardar y recargar como lo hiciste en lo anterior, encuentra la falla en css/generated.css de tipografía y corrígela.»

**Medido (pestaña Calculado, ventana de 1280 px):** la `font-family` estaba bien (Fraunces en titulares, Inter en texto), pero el `line-height` no:

| Elemento | Antes | Relación |
|---|---|---|
| `body` | 26.4 px (1.65) | referencia correcta |
| `#about` p (derecha) | 17.6 px (1.1) | caja más chica que la letra + aire |
| `#experience lu li` | 17.95 px (1.1) | renglones pegados |
| `#education li` | 17.25 px (1.1) | renglones pegados |
| `#skills > ol li` | 11.97 px (1.1) | casi sin aire entre líneas |

La falla: `main p, main li { line-height: 1.1 }` en `css/generated.css`. El 1.1 es interlineado de titular y se estaba aplicando a texto corrido. Con `main p` (0,0,2) ganaba a todo lo que no tuviera un selector más específico, así que solo se salvaban `#projects p` y `#certifications p`, que ya traen 1.6 en `styles.css`.

**Corrección en `css/generated.css`:**

```css
main p,
main li {
  line-height: 1.6;
}
```

1.6 es el valor con el que la hoja ya compone `#projects p` y `#certifications p`, así que el texto corrido queda parejo en todas las secciones. Después del cambio: `#about` p derecha 25.6 px, `#experience li` 26.1 px, `#education li` 25.1 px, `#skills li` 17.4 px. Guardado, verificado con captura y recargado en el navegador.

## Jerarquía del eyebrow del encabezado

**Modelo:** DeepSeek V4.1 Flash Free

**Prompt:** «Sin tocar la parte de interlineado que acabas de hacer, busca la falla de jerarquía en css/generated.css y la vuelves a corregir a mano, guárdala y recarga el navegador y dime qué hiciste.»

**Medido (pestaña Calculado, ventana de 1280 px), de mayor a menor:**

| Texto | Tamaño | Papel |
|---|---|---|
| `h1` Carolina Chavez | 80.77 px | titular |
| `h2` secciones | 36 px | sección |
| `h3` tarjetas | 20 / 18.88 px | subtítulo |
| `#about` p lead | 20.19 px | entradilla |
| `#about` p cuerpo | 16 px | lectura |
| `#projects` p | 14.72 px | lectura |
| **`.top-bar` p «MI CV EN HTML»** | **14 px** | etiqueta decorativa |
| `footer` p | 12.48 px | nota |
| `nav a` | 11.2 px | navegación |
| `#certifications` p / chips | 10.88 px | metadato |

La falla: el texto **menos importante de la página era el cuarto más grande**, y encima superaba al `nav` y al `footer`. Venía de `css/generated.css`: `.top-bar p { font-size: 0.875rem }`. Esa regla empata en especificidad (0,1,1) con `.top-bar > p` de `styles.css`, que pedía `0.68rem` (10.88 px), y gana por cargarse después.

**Corrección en `css/generated.css`:**

```css
.top-bar p {
  margin: 0;
  color: #A8A29A;
  font-size: 0.68rem;
}
```

El eyebrow vuelve a 10.88 px, por debajo del `nav` (11.2 px), del `footer` (12.48 px) y del cuerpo de las tarjetas (14.72 px). No toqué la regla de interlineado (`main p, main li { line-height: 1.6 }`): verificado después del cambio, sigue en 1.6.

## Escala de los encabezados

**Modelo:** DeepSeek V4.1 Flash Free

**Prompt:** «Primero confirma la diferencia entre los tamaños reales y localiza qué regla de css/generated.css participa en el resultado. En DevTools, abre Elementos, selecciona el h1 y luego un h2, y compara font-size en Calculado; revisa también si el tamaño cambia al probar una ventana más angosta. Después busca en css/generated.css las reglas que asignan font-size a esos encabezados y compáralas con la escala que ya está usando la hoja. Solo edita esa parte, guárdala y recarga la página del cv.»

**Confirmado en Calculado:**

| Ventana | `h1` | `h2` | Relación |
|---|---|---|---|
| 1280 px | 80.77 px | 36 px | 2.24 |
| 900 px | 56.45 px | 36 px | 1.57 |
| 700 px | 46.4 px | 36 px | 1.29 |
| 620 px | 49.6 px | 29.6 px | 1.68 |

El `h1` sí cambia al angostar la ventana (clamp), el `h2` se quedaba en 36 px de 1280 a 640 px: dejaba de escalar y a 700 px casi empataba con el `h1`.

**Regla de `css/generated.css` que participaba:** `main > section > h2 { font-size: 2.25rem }` más su media query de `1.85rem`. El `h1` no tiene ninguna regla en ese archivo.

**Comparación con la escala de la hoja:** `styles.css` compone el `h2` con `clamp(1.9rem, 3.4vw, 2.65rem)`, es decir mínimo 1.9rem y pendiente 3.4vw. El rediseño había sustituido todo por un valor fijo y rompía esa escalera.

**Corrección en `css/generated.css`** (solo esta parte):

```css
main > section > h2 {
  font-size: clamp(1.9rem, 3.4vw, 2.25rem);
  letter-spacing: -0.01em;
}

@media (max-width: 620px) {
  main > section > h2 {
    font-size: 1.85rem;
  }
}
```

Se conservan el mínimo (1.9rem) y la pendiente (3.4vw) de la hoja y solo baja el techo al paso 2.25rem del rediseño. Resultado: 36 px en escritorio ancho, 33.4 px a 1000 px, 30.4 px por debajo de 880 px, 29.6 px en móvil; relación con el `h1` entre 1.53 y 2.27 (antes 1.29 en el punto más apretado). Interlineado sin cambios: 25.6 / 26.1 / 25.1 / 17.4 px.

## Márgenes de Perfil y Proyectos en el paso de 8

**Modelo:** DeepSeek V4.1 Flash Free

**Prompt:** «@css/styles.css En Perfil y Proyectos el `h2` lleva `margin-bottom` de `0.25rem` (4px) y `0.75rem` (12px), y el `row-gap` de esas dos retículas es `1.25rem` (20px): ninguno de esos valores es múltiplo de 8. Ajusta el margen y el `row-gap` de cada sección para que los dos caigan en el paso de 8 px, sin que cambie el hueco visible entre el título y su contenido (24 px en Perfil, 32 px en Proyectos) y sin tocar el resto de la página.»

**Lo que quedaba mal:** la corrección de `.row > h2` (64 px → 32 px) arregló Experiencia, Educación y Certificaciones, pero Perfil y Proyectos seguían con `0.25rem` (4 px) y `0.75rem` (12 px) de margen, y con `row-gap: 1.25rem` (20 px) en la retícula. El hueco total daba 24/32 px, que sí cae en la escala, pero solo porque un valor fuera de paso compensaba al otro.

**Corrección en `css/styles.css`:**

```css
#about {
  row-gap: 16px;
}

#about h2 {
  margin-bottom: 8px;
}

#projects {
  column-gap: 1.25rem;
  row-gap: 16px;
}

#projects > h2 {
  margin-bottom: 16px;
}
```

El hueco visible no cambió: Perfil sigue en 8 + 16 = 24 px y Proyectos en 16 + 16 = 32 px. En `#about` el `row-gap` solo separa el título de las dos columnas. En `#projects`, a ≤940 px (2 columnas) y ≤620 px (1 columna) el `row-gap` también separa las tarjetas, que quedan 4 px más juntas que antes (16 px en lugar de 20 px); es el único efecto fuera del hueco título-contenido.






