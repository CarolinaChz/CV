# Sesión 11. css/generated.css

```
2d58244 Falla 4: Corrección de colorimetria de texto
4909cad Falla 4:Corrección de texto en contraste con el fondo
21f93c4 Falla 3: margenes de Perfil y Proyectos al paso de 8 px
ecf789e Falla 3: margen inferior de los titulos de seccion fuera del paso de 4x8
5c18441 Falla 1: Corrección de falla 1.
6bc00cf Corrección de falla 1: El texto menos importante de la página era el cuarto más grande.
81f6865 Falla 2: interlineado de titular aplicado a texto corrido.
072dc9e Falla 1: Desajuste de rediseño entre lo que declaraba el archivo y lo que reportaba font-size.
b362d57 Agrega el rediseño de opencode, tal como lo generó
```

## Falla 1. Jerarquía

- **Principio:** jerarquía.
- **Línea:** `css/generated.css:36` (selector `main > section > h2`), `css/generated.css:24` (`.top-bar p`), `css/generated.css:37` (tamaño del `h2`).
- **Qué falla:** el `h2` medía 42.4 px en vez de los 36 px que declaraba el archivo; el eyebrow «Mi CV en HTML» salía a 14 px, más grande que el `nav` (11.2 px) y que el `footer` (12.48 px); y el `h2` se quedaba fijo en 36 px de 1280 a 640 px, hasta casi empatar con el `h1` (relación 1.29).
- **Por qué:** `main h2` (0,0,2) pierde contra `main > section > h2` (0,0,3), así que el valor nunca se aplicaba; y el texto menos importante de la página acababa siendo el cuarto más grande.
- **Cómo la corregí:** el selector pasa a `main > section > h2`, el eyebrow de `0.875rem` a `0.68rem` y el `h2` fijo a `clamp(1.9rem, 3.4vw, 2.25rem)`. Medido en Calculado: 36 px, 10.88 px y relación `h1`/`h2` entre 1.53 y 2.27.

## Falla 2. Tipografía

- **Principio:** tipografía.
- **Línea:** `css/generated.css:59-61` (`main p, main li`).
- **Qué falla:** los párrafos y las listas quedaban con una caja de 17.6 px para 16 px de letra, así que dos renglones seguidos se tocaban.
- **Por qué:** `line-height: 1.1` es interlineado de titular y se estaba aplicando a texto corrido.
- **Cómo la corregí:** `1.1` → `1.6`, el mismo valor con el que la hoja ya compone `#projects p` y `#certifications p`. Medido: `#about` p 25.6 px, `#experience li` 26.1 px, `#education li` 25.1 px, `#skills li` 17.4 px.

## Falla 3. Espacio

- **Principio:** espacio.
- **Línea:** `css/generated.css:51-53` (`.row > h2`), `css/styles.css:246` y `:276` (Perfil), `css/styles.css:397-398` y `:403` (Proyectos).
- **Qué falla:** Experiencia, Educación y Certificaciones dejaban el título a 64 px de su contenido mientras Perfil y Proyectos iban a 24/32 px; y en esas dos el margen era de 4/12 px con un `row-gap` de 20 px.
- **Por qué:** 64 px duplica el paso de `2rem` (32 px = 4×8) con el que la hoja separa cada `h2` de su contenido; y 4, 12 y 20 no son múltiplos de 8, así que el paso solo se cumplía por compensación entre dos valores fuera de escala.
- **Cómo la corregí:** `margin-bottom` 64 → 32 px; en Perfil 8 px de margen con `row-gap` de 16 px y en Proyectos 16 px con `row-gap` de 16 px. Medido: los huecos siguen en 24 y 32 px, ahora con todos los sumandos múltiplos de 8.

## Falla 4. Color

- **Principio:** color.
- **Línea:** `css/generated.css:26` (`.top-bar p`), `css/styles.css:152` (`nav a`), `css/styles.css:223` (`main > section > h2::before`).
- **Qué falla:** el eyebrow daba 2.03:1, los enlaces del `nav` 3.94:1 y los números de sección 2.32:1 sobre el fondo claro.
- **Por qué:** ningún texto pequeño llega al 4.5:1; el `nav` había heredado el fondo `#EAE6DC` que puso el rediseño, y los números usaban el oro decorativo, pensado para líneas y puntos, no para letras.
- **Cómo la corregí:** eyebrow `#A8A29A` → `#67635E` (4.78:1), `nav a` `--muted` → `#5D665F` (4.77:1) y los números `--gold` → `#7B6335` (5.47:1). Medido con la fórmula de luminancia relativa de WCAG sobre el color de fondo resuelto.

## Lo que encontró opencode:

Revisión de `css/generated.css` contra los cuatro principios, después de las cuatro fallas. Se leyó cada declaración junto con la regla de `styles.css` a la que pisa, porque en este archivo lo que decide si algo se ve es la cascada.

**Jerarquía**

- Cumple: el `clamp(1.9rem, 3.4vw, 2.25rem)` (`css/generated.css:37`) y el eyebrow de `0.68rem` devuelven la escalera `h1` → `h2` → `h3`, y el selector `main > section > h2` hace que el valor por fin se aplique.
- **Dos botones hermanos con formas distintas.** `.primary-btn { border-radius: 4px }` (`css/generated.css:69-71`) solo toca el primero; `#toggle-details` comparte la regla base (`.primary-btn, #toggle-details`, `css/styles.css:306`) y conserva `border-radius: 999px`. Quedan un rectángulo y una píldora, uno al lado del otro, en Perfil.
- **El borde de 4 px verde del `header`** (`css/generated.css:11`) es el elemento más oscuro y pesado de la página, más que el propio `h1`: compite con el titular en vez de separarlo.
- El eyebrow (10.88 px) y el `nav` (11.2 px) quedan a 0.32 px de diferencia: la jerarquía entre ellos se sostiene solo por color y `letter-spacing`, no por tamaño.

**Tipografía**

- Cumple: `main p, main li { line-height: 1.6 }` (`css/generated.css:59-62`) arregla el texto corrido y es coherente con lo que ya hacían `#projects p` y `#certifications p`.
- **El eyebrow dejó de encogerse en móvil.** `.top-bar p` (0,1,1) empata con `.top-bar > p` de `css/styles.css:88` y gana por orden de carga, así que el ajuste de `css/styles.css:743` (`0.6rem` a ≤620 px) nunca entra: en móvil se queda en 10.88 px.
- `letter-spacing: -0.01em` (`css/generated.css:38`) pisa el `-0.025em` de la hoja. No es un error, pero el `h2` ya no usa el tracking del sistema.

**Espacio**

- Cumple: `.row > h2 { margin-bottom: 32px }` (`css/generated.css:51-53`) y los 24/16 px del `header` están en el paso de 8.
- **El `padding: 8px 16px` de `.top-bar`** (`css/generated.css:16`) borra el `padding-bottom: 2.1rem` (33.6 px) de `css/styles.css:84`, porque es un shorthand y gana por orden. El `nav` queda a 8 px de la raya inferior: el hueco más apretado de la página.
- **El `header` no alinea con el `main`.** `padding: 24px 16px` (`css/generated.css:10`) más los 16 px del `.top-bar` dan 32 px de sangría, mientras las secciones usan `1.5rem` (24 px): el eyebrow, el `h1` y el `nav` quedan 8 px a la derecha de todo lo demás.
- **Ese mismo `padding` del `header` anula el ajuste móvil** de `css/styles.css:735` (`1.75rem 1.15rem 0`), porque no está dentro de una media query.
- **`section { padding: 24px }`** (`css/generated.css:64-67`) es código muerto: `main > section { padding: 0 }` (`css/styles.css:194`) tiene más especificidad y gana. El `border-radius: 8px` sí entra, pero no se ve porque la sección no tiene fondo ni borde.
- **4 px y 8 px fuera de escala:** el borde del `header`, el radio del botón y el radio de `section` ignoran el token `--radius: 6px` (`css/styles.css:18`), y el 4 px no es múltiplo de 8 en un archivo que precisamente defiende el paso de 4×8.

**Color**

- Cumple: los tres textos que fallaban ya pasan (4.78:1, 4.77:1 y 5.47:1). No queda ningún texto por debajo de 4.5:1 en lo que este archivo controla.
- **Tres colores fuera de la paleta.** El archivo introduce `#FBFAF6` (fondo), `#EAE6DC` (banda) y `#0F5C3D` (borde) como literales. La hoja ya tiene `--paper: #f5f1e8`, `--surface: #fbf8f1`, `--forest: #0d3b2e` y `--forest-soft: #175342`; `#0F5C3D` no es ninguno de los dos verdes declarados, y el `body` queda con un papel más frío que el token que sigue usando el texto sobre verde.
- **Las tarjetas perdieron su fondo.** `--surface` (`#fbf8f1`) sobre el `#FBFAF6` del `body` da 1.02:1: las tarjetas de Proyectos y los chips de Habilidades ya no se distinguen del fondo por color, solo por su borde de 1 px.
- La banda `#EAE6DC` sobre la página da 1.19:1. Funciona como separador, pero es tan tenue que el bloque del `header` se apoya casi todo en el borde de 4 px.

**En resumen:** el archivo ya cumple en lo que se le corrigió (escala del `h2`, interlineado, margen de 32 px y contraste), pero sigue debiendo cuatro cosas: el `padding` del `.top-bar` que aplasta el `nav`, la sangría de 32 px que desalinea el `header`, el botón cuadrado junto a la píldora, y los tres colores sueltos que dejaron las tarjetas sin fondo visible.

### Verificación de los señalamientos

Cada señalamiento se volvió a medir contra el archivo y contra la cascada real (`styles.css` y luego `generated.css`, que es el orden en que los enlaza `index.html:15-16`). Resultado: 12 correctos, 1 incorrecto y 1 parcial.

| Señalamiento | Medición | Veredicto |
|---|---|---|
| Dos botones con formas distintas | `.primary-btn` 4 px contra `#toggle-details` 999 px: el selector de ID le gana a la clase | Correcto |
| El borde de 4 px es «el más oscuro y pesado, más que el `h1`» | `#0F5C3D` tiene luminancia 0.0809; el `h1` (`--forest`, 0.0341) y el fondo de Perfil (0.0259) son más oscuros | **Incorrecto:** solo es la línea más contrastada contra el papel (7.68:1), no el elemento más oscuro |
| 0.32 px de diferencia entre eyebrow y `nav` | `0.68rem` = 10.88 px y `0.7rem` = 11.2 px | Correcto |
| El eyebrow ya no encoge en móvil | `.top-bar p` (0,1,1) gana por orden a `.top-bar > p` (0,1,1) de la media query: 10.88 px en vez de 9.6 px | Correcto |
| `letter-spacing` del `h2` pisado | A 36 px, `-0.025em` = −0.90 px y `-0.01em` = −0.36 px: 0.54 px de diferencia | Correcto, aunque sin efecto perceptible |
| El `padding` del `.top-bar` borra el `padding-bottom: 2.1rem` | El shorthand deja las cuatro caras en 8/16 px: el inferior pasa de 33.6 px a 8 px | Correcto |
| El `header` no alinea con el `main` | 16 px del `header` + 16 px del `.top-bar` = 32 px, contra los 24 px (`1.5rem`) del `main` | Correcto |
| El `padding` del `header` anula el ajuste móvil | `header` (0,0,1) del archivo posterior gana a `header` (0,0,1) de `styles.css:735` | Correcto |
| `section { padding: 24px }` es código muerto | `main > section` (0,0,2) fija `padding: 0`; el `border-radius: 8px` solo se vería con fondo, y en Perfil ni entra porque `#about` (1,0,0) pide 6 px | Correcto |
| 4 px y 8 px fuera del paso y del token | `--radius` es 6 px; el borde y el botón usan 4 px, y `section` 8 px | Correcto |
| Tres literales fuera de la paleta | `#FBFAF6`, `#EAE6DC` y `#0F5C3D` no coinciden con ningún token de `:root` | Correcto |
| Las tarjetas perdieron su fondo | `#fbf8f1` sobre `#FBFAF6` = 1.02:1 | Correcto |
| La banda del `header` es tenue | `#EAE6DC` sobre `#FBFAF6` = 1.19:1 | Correcto |
| «Ningún texto por debajo de 4.5:1» | Nominal sí: eyebrow 4.78, `nav` 4.77 y los cuatro textos en `--muted` entre 4.63 y 4.70 | **Parcial:** con el tinte del degradado del `body` esos cuatro bajan a 4.23–4.36, así que el margen no es real |
