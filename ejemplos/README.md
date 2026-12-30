# Ejemplos de Anuncios Estáticos (`4:5` · `1080×1350 px`)

> **Nota importante:** Estos dos anuncios son **ejemplos de referencia** creados siguiendo las skills de este repositorio. Para campañas reales, sustituye la foto base por la **foto o render real** de tu proyecto y confirma los datos antes de publicar.

---

## Ejemplo 1 — *Hero Foto + Dato* (`01-hero-preventa-paraguay.png`)

![Ejemplo 1 — Preventa Paraguay](./01-hero-preventa-paraguay.png)

- **Archivo:** `01-hero-preventa-paraguay.png`
- **Formato:** `4:5` (`1080 × 1350 px`) — principal para Meta / Instagram Feed.
- **Estructura (skill):** *Hero Foto + Dato* (`marca-bigdeal-estate` + `layouts-anuncios-y-carruseles`).
- **Colores y tipografía:** `#0B1A30` (marino), `#D4AF5A` (dorado), `#FFFFFF` / `#E2E8F0`, fuente `Montserrat` y logo oficial en dorado.

### Con qué se hizo (flujo en 2 pasos)
1. **Paso 1 — Foto base sin texto:** generada con IA fotorrealista (sin texto, sin logo, sin marcas de agua) para demostrar el acabado ideal. *En producción real, aquí va la foto/render del proyecto mejorada con **FLUX Kontext** (cielo/luz golden hour) o **Magnific Precision Mode** (si viene en baja resolución).*
2. **Paso 2 — Diseño y texto exacto:** capa editorial armada en HTML/CSS con `Montserrat` local, degradado marino inferior y logo oficial superpuesto, exportada a PNG `1080×1350` con Chromium/Playwright. *Es el mismo resultado exacto que puedes armar en **Claude Design** o pasar a **Canva Pro** para ajustar capas a mano.*

### Prompt exacto de la foto base (Paso 1)
```text
Editorial architectural photograph of a sleek luxury modern residential apartment tower in Asunción, Paraguay during warm golden-hour sunset. Floor-to-ceiling glass balconies, warm architectural exterior lighting, lush tropical greenery at the base, deep twilight-blue sky above transitioning to warm golden amber at the horizon. Vertical 4:5 portrait framing with clean open sky at the top and deeper shadows at the bottom third. Shot on 35mm architectural lens, photorealistic, high dynamic range. Strictly NO text, NO logos, NO typography, NO watermarks, NO badges.
```

### Prompt exacto del anuncio / diseño (Paso 2 — para Claude)
```text
Usa las skills de BDE MKT Estáticos (marca-bigdeal-estate y layouts-anuncios-y-carruseles).

Quiero un anuncio estático 4:5 (1080×1350 px) con estructura "Hero Foto + Dato".

Base visual:
- Usa la foto de fondo a pantalla completa (object-fit: cover).
- Viñeta superior sutil en rgba(11,26,48,0.65) hacia transparente.
- Degradado inferior en azul marino #0B1A30 (0% al 42%, 82% al 68%, 96% al 100%) para máxima lectura.

Elementos y texto exacto:
- Barra superior: logo BigDeal Estate dorado a la izquierda + etiqueta en cápsula "PREVENTA · PARAGUAY" a la derecha.
- Bloque inferior:
  - Línea dorada + eyebrow: "ETAPA FAMILY & FRIENDS"
  - Titular (Montserrat Bold, 2 líneas): "Invierte antes de" (blanco) / "salir al mercado." (dorado #D4AF5A)
  - Subtítulo: "Condiciones preferenciales negociadas para nuestra comunidad de inversores."
  - Pie separado por línea fina dorada: botón cápsula dorado "SOLICITAR DOSSIER →" a la izquierda + dato "+5.000 inversores en comunidad" a la derecha.

Mantén márgenes mínimos de 72 px, alto contraste, estética de lujo limpia y sin elementos saturados. Exporta en PNG 1080×1350.
```

---

## Ejemplo 2 — *Split Editorial* (`02-split-editorial-laguna.png`)

![Ejemplo 2 — Últimas unidades con laguna](./02-split-editorial-laguna.png)

- **Archivo:** `02-split-editorial-laguna.png`
- **Formato:** `4:5` (`1080 × 1350 px`) — principal para Meta / Instagram Feed.
- **Estructura (skill):** *Split Editorial* (foto limpia arriba + bloque editorial marino abajo).
- **Colores y tipografía:** `#0B1A30`, `#D4AF5A`, `#FFFFFF` / `#CBD5E1`, fuente `Montserrat` y logo oficial en dorado.

### Con qué se hizo (flujo en 2 pasos)
1. **Paso 1 — Foto base sin texto:** generada con IA fotorrealista horizontal para encajar en el bloque superior (`1080×760 px`) dejando completamente despejada la arquitectura y la laguna. *En producción real, sustitúyela por la foto real del complejo (mejorada con **FLUX Kontext** o **Magnific Precision** solo si hace falta).*
2. **Paso 2 — Diseño y texto exacto:** capa editorial HTML/CSS con línea divisoria arquitectónica dorada de `3 px`, bloque inferior en `#0B1A30`, grid de 2 columnas para las unidades y CTA limpio, exportada a PNG `1080×1350` con Chromium/Playwright (equivalente a **Claude Design** o **Canva Pro**).

### Prompt exacto de la foto base (Paso 1)
```text
Editorial real-estate architectural photograph of an upscale modern residential condominium complex already built and operating, overlooking a crystal-clear turquoise resort lagoon with white-sand promenade, palm trees, and sun loungers in warm late-afternoon sunlight. Clean architectural facade, vibrant natural lighting, clear blue sky. Horizontal/landscape framing so the buildings and turquoise lagoon sit cleanly in the center. Photorealistic architectural photography, 35mm lens. Strictly NO text, NO logos, NO typography, NO watermarks.
```

### Prompt exacto del anuncio / diseño (Paso 2 — para Claude)
```text
Usa las skills de BDE MKT Estáticos (marca-bigdeal-estate y layouts-anuncios-y-carruseles).

Quiero un anuncio estático 4:5 (1080×1350 px) con estructura "Split Editorial".

Distribución:
- Mitad superior (1080×760 px): foto del complejo frente a la laguna completamente limpia, sin ningún texto encima, con una línea horizontal dorada (#D4AF5A) de 3 px en el borde inferior.
- Mitad inferior (1080×590 px): fondo sólido azul marino #0B1A30 con márgenes generosos (48 px arriba, 72 px lados, 60 px abajo).

Elementos y texto exacto en el bloque inferior:
- Cabecera:
  - Eyebrow dorado: "PROYECTO EN OPERACIÓN · ÚLTIMAS UNIDADES"
  - Titular blanco (Montserrat Bold, 2 líneas): "Solo 2 unidades / disponibles."
  - Logo BigDeal Estate dorado a la derecha.
- Franja central en 2 columnas entre líneas finas doradas:
  - "01" (dorado) + "Penthouse disponible" + "Vista directa al complejo y laguna"
  - "02" (dorado) + "Unidad de 3 habitaciones" + "Entrega lista · Resto 100% vendido"
- Fila final:
  - Botón cápsula dorado "AGENDA TU LLAMADA →" a la izquierda.
  - Micro-texto discreto "Sin reventas activas" a la derecha.

Cero ruido visual, cero óvalos flotantes, ortografía exacta en español. Exporta en PNG 1080×1350.
```

---

## Cómo replicarlo con tus propios proyectos
1. Prepara la foto real (y solo si le falta luz, cielo o nitidez, pásala por **FLUX Kontext** o **Magnific Precision**).
2. Copia cualquiera de los dos prompts del Paso 2 en tu Claude (Claude Design o Claude Code) o pídele que te lo arme para terminarlo en **Canva Pro**.
3. Si necesitas los 3 ángulos A/B desde la misma foto, usa [`../prompts/02-tres-variantes-ab.md`](../prompts/02-tres-variantes-ab.md).
