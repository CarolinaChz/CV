# audit.md · Fallas encontradas en el CV

Bitácora de errores de tipografía y jerarquía detectados en `css/generated.css` (el archivo del rediseño, enlazado después de `css/styles.css`).

**Cómo se midió:** pestaña **Calculado** de DevTools sobre `index.html`, ventana de 1280 px salvo que se indique otro ancho. Todas las correcciones se hicieron **solo** en `css/generated.css`; `index.html` y `css/styles.css` quedaron intactos.

**Modelo:** DeepSeek V4.1 Flash Free

## Resumen

| # | Tema | Regla original en `css/generated.css` | Síntoma medido | Corrección |
|---|---|---|---|---|
| 1 | Jerarquía de encabezados | `main h2 { font-size: 2.25rem }` | el `h2` medía 42.4 px, no 36 px | selector a `main > section > h2` |
| 2 | Tipografía / interlineado | `main p, main li { line-height: 1.1 }` | 17.6 px de caja para 16 px de letra | `line-height: 1.6` |
| 3 | Jerarquía del eyebrow | `.top-bar p { font-size: 0.875rem }` | 14 px: más grande que el `nav` (11.2 px) | `font-size: 0.68rem` |
| 4 | Escala de encabezados | `main > section > h2 { font-size: 2.25rem }` | el `h2` dejaba de escalar: 36 px fijos de 1280 a 640 px | `clamp(1.9rem, 3.4vw, 2.25rem)` |

---

## Falla 1 · Jerarquía de encabezados: el `h2` medía más de lo que declaraba el archivo

**Prompt:** «En Elementos de mi CV, compara en Calculado el tamaño de `<h1>` con el de un `<h2>`, font-size dice cuánto mide de verdad, después de todas las reglas. La corriges a mano: cambia en css/generated.css, guárdala y recarga el navegador.»

**Qué decía Calculado (1280 px):**

| Elemento | `font-size` real | Regla que gana |
|---|---|---|
| `h1` Carolina Chavez | 81.6 px | `.top-bar h1` → `clamp(2.9rem, 6.4vw, 5.1rem)` de `styles.css` |
| `h2` Perfil, Proyectos… | **42.4 px** | `main > section > h2` → `clamp(1.9rem, 3.4vw, 2.65rem)` de `styles.css` |

**Causa:** el archivo del rediseño declaraba `main h2 { font-size: 2.25rem }` (36 px), pero esa regla nunca se aplicó. `main h2` tiene especificidad (0,0,2) y `main > section > h2` tiene (0,0,3): al competir por la misma propiedad gana la de mayor especificidad, sin importar el orden de los archivos. El `h2` seguía midiendo el tope del clamp de `styles.css`.

**Corrección:** se subió el selector al mismo del que perdía, para que el valor del archivo generado sí aplique.

**Verificación:** `h2` pasó de 42.4 px a 36 px en escritorio.

---

## Falla 2 · Tipografía: interlineado de titular aplicado a texto corrido

**Prompt:** «Seguimos buscando errores pero ahora de interlineado. Puedes revisar en la página del cv en Calculado font-family y line-height de los párrafos y de las listas y también a mano puedes corregir, guardar y recargar como lo hiciste en lo anterior, encuentra la falla en css/generated.css de tipografía y corrígela.»

**Qué decía Calculado:** la `font-family` estaba bien en todo el documento (Fraunces en titulares, Inter en texto y listas). La falla estaba solo en `line-height`:

| Elemento | Antes | Relación | Después |
|---|---|---|---|
| `body` (referencia) | 26.4 px | 1.65 | 26.4 px |
| `#about` p (columna derecha) | **17.6 px** | 1.1 | 25.6 px |
| `#experience lu li` | **17.95 px** | 1.1 | 26.1 px |
| `#education li` | **17.25 px** | 1.1 | 25.1 px |
| `#skills > ol li` | **11.97 px** | 1.1 | 17.4 px |
| `#projects p` | 23.55 px | 1.6 | 23.55 px |
| `#certifications p` | 17.41 px | 1.6 | 17.41 px |

**Causa:** `main p, main li { line-height: 1.1 }`. El `1.1` es interlineado de titular (sirve para 80 px de Fraunces) y se estaba aplicando a párrafos y listas. Como `main p` y `main li` (0,0,2) le ganan a casi todo, solo se salvaban `#projects p` y `#certifications p`, que ya traen `1.6` con selector de ID.

**Corrección:** `line-height: 1.6`, el mismo valor con el que la hoja ya compone `#projects p` y `#certifications p`.

**Verificación:** los párrafos de dos y tres renglones (Perfil, Experiencia, Educación) ya no quedan pegados y los chips de Habilidades tienen aire.

---

## Falla 3 · Jerarquía del eyebrow: el texto menos importante era el cuarto más grande

**Prompt:** «Sin tocar la parte de interlineado que acabas de hacer, busca la falla de jerarquía en css/generated.css y la vuelves a corregir a mano, guárdala y recarga el navegador y dime que hiciste.»

**Qué decía Calculado (de mayor a menor):**

| Texto | Antes | Después | Papel |
|---|---|---|---|
| `h1` Carolina Chavez | 80.77 px | 80.77 px | titular |
| `h2` secciones | 36 px | 36 px | sección |
| `h3` tarjetas | 20 / 18.88 px | 20 / 18.88 px | subtítulo |
| `#about` p entradilla | 20.19 px | 20.19 px | entradilla |
| cuerpo (`#about`, tarjetas) | 16 / 14.72 px | 16 / 14.72 px | lectura |
| **`.top-bar` p «MI CV EN HTML»** | **14 px** | **10.88 px** | etiqueta decorativa |
| `footer` p | 12.48 px | 12.48 px | nota |
| `nav a` | 11.2 px | 11.2 px | navegación |
| metadatos y chips | 10.88 px | 10.88 px | mínimo |

**Causa:** `.top-bar p { font-size: 0.875rem }`. Aquí no hay diferencia de especificidad: empata (0,1,1) con `.top-bar > p` de `styles.css`, que pedía `0.68rem` (10.88 px), y gana por cargarse después. Esa etiqueta es texto decorativo y quedaba por encima del `nav`, del `footer` y de los metadatos.

**Corrección:** `font-size: 0.68rem`, el paso de la escala que ya usa la hoja.

**Verificación:** el eyebrow mide 10.88 px y queda por debajo del `nav` (11.2 px), del `footer` (12.48 px) y del cuerpo de las tarjetas (14.72 px). La regla de interlineado no se tocó: sigue dando 25.6 / 26.1 / 25.1 / 17.4 px.

---

## Falla 4 · Escala: el `h2` dejó de escalar con la ventana

**Prompt:** «Primero confirma la diferencia entre los tamaños reales y localiza qué regla de css/generated.css participa en el resultado. En DevTools, abre Elementos, selecciona el h1 y luego un h2, y compara font-size en Calculado; revisa también si el tamaño cambia al probar una ventana más angosta. Después busca en css/generated.css las reglas que asignan font-size a esos encabezados y compáralas con la escala que ya está usando la hoja. Solo edita esa parte, guárdala y recarga la página del cv.»

**Qué decía Calculado:** el `h1` cambiaba con el ancho de la ventana (80.77 → 56.45 px); el `h2` se quedaba en 36 px de 1280 a 640 px y solo bajaba a 29.6 px al cruzar los 620 px:

| Ventana | `h1` | `h2` antes | Relación antes | `h2` después | Relación después |
|---|---|---|---|---|---|
| 1440 px | 81.6 px | 36 px | 2.27 | 36 px | 2.27 |
| 1280 px | 80.77 px | 36 px | 2.24 | 36 px | 2.24 |
| 1000 px | 62.85 px | 36 px | 1.75 | 33.39 px | 1.88 |
| 900 px | 56.45 px | 36 px | 1.57 | 30.4 px | 1.86 |
| 800 px | 50.05 px | 36 px | 1.39 | 30.4 px | 1.65 |
| 700 px | 46.4 px | 36 px | **1.29** | 30.4 px | **1.53** |
| 620 px | 49.6 px | 29.6 px | 1.68 | 29.6 px | 1.68 |

**Regla que participaba:** `main > section > h2 { font-size: 2.25rem }` más su media query de `1.85rem`. El `h1` no tiene ninguna regla en `css/generated.css`: su tamaño viene entero de `styles.css`.

**Causa:** `styles.css` compone el `h2` con una escalera —`clamp(1.9rem, 3.4vw, 2.65rem)`— y el rediseño la sustituyó por un valor fijo. Al no escalar, a 700 px el `h2` de 36 px se acercaba al `h1` de 46.4 px y los dos niveles casi empataban.

**Corrección:** se conservan el mínimo (`1.9rem`) y la pendiente (`3.4vw`) de la hoja y solo baja el techo al paso `2.25rem` del rediseño, manteniendo el paso móvil de `1.85rem`:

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

**Verificación:** relación `h1`/`h2` entre 1.53 y 2.27 en todo el rango (antes bajaba a 1.29). Interlineado sin cambios.

---

## Estado final de las reglas corregidas

```css
.top-bar p { font-size: 0.68rem; }              /* línea 25 */

main > section > h2 {                           /* líneas 34-37 */
  font-size: clamp(1.9rem, 3.4vw, 2.25rem);
  letter-spacing: -0.01em;
}

@media (max-width: 620px) {                     /* líneas 40-44 */
  main > section > h2 { font-size: 1.85rem; }
}

main p,
main li { line-height: 1.6; }                   /* líneas 54-57 */
```

Escala resultante, de mayor a menor: `h1` 80.77 px → `h2` 36 px → `h3` 20 px → entradilla 20.19 px → cuerpo 16 px → tarjetas 14.72 px → `footer` 12.48 px → `nav` 11.2 px → eyebrow / chips / metadatos 10.88 px.

## Observaciones pendientes (no corregidas)

- El eyebrow usa `color: #A8A29A` sobre `#EAE6DC`: contraste cercano a 2:1, por debajo del 4.5:1 recomendado para texto pequeño. Es un problema de contraste, no de jerarquía.
- No se tocaron los problemas de estructura ya conocidos del HTML (el `<lu>` en `#experience`, las etiquetas «Perfil» repetidas en el `nav` y las imágenes que apuntan a `/publico/img/muestras/` y `foto.jpg`, que no están en el repo).
