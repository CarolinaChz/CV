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
