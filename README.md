# BDE MKT Estáticos — Anuncios Estáticos y Carruseles (BigDeal Estate)

Repositorio listo para **copiar y pegar en Claude** (Claude Design / Claude Code), Codex o Antigravity. Está pensado para el equipo de marketing y diseño: **sin tecnicismos**.

> **Cómo cargarlo en 10 segundos:** copia esta liga (`https://github.com/BigDealEstate-tech/bde-mkt-estaticos`), pégala en tu Claude y dile:
>
> *"Lee este repositorio y sigue las instrucciones de `INSTALAR.md` para dejar listas las skills de anuncios estáticos de BigDeal Estate."*

---

## Ejemplos creados con este repositorio

| Hero Foto + Dato (`4:5`) | Split Editorial (`4:5`) |
| :---: | :---: |
| ![Ejemplo 1 — Preventa Paraguay](ejemplos/01-hero-preventa-paraguay.png) | ![Ejemplo 2 — Últimas unidades con laguna](ejemplos/02-split-editorial-laguna.png) |
| Preventa Family & Friends (Paraguay) | Complejo en operación · 2 unidades |

👉 Ver **con qué se hizo cada uno y copiar los prompts exactos** (foto base + diseño) en **[`ejemplos/README.md`](ejemplos/README.md)**.

---

## La regla de oro (no confundir foto con diseño)

Un anuncio estático se compone de **2 partes distintas**:

| Parte | Qué es | Herramienta recomendada |
| :--- | :--- | :--- |
| **1. La FOTO** | El edificio, interior, alberca, cielo, luz o *staging* | **Render/foto real** + **FLUX Kontext** (luz/cielo/extender a `9:16` sin deformar) o **Magnific Precision Mode** (si viene en baja resolución) |
| **2. El ANUNCIO** | Esa foto + texto exacto en español + precio/KPI + logo + CTA | **Claude Design** + **Canva Pro (plugin/MCP)** para mover capas a mano si hace falta |

> **Qué NO necesitas para anuncios estáticos:** Remotion, HyperFrames, herramientas de video ni generadores tipo AdCreative.ai (suelen verse genéricos y bajar la percepción de lujo).

---

## Qué incluye este repositorio

### 3 skills listas en español (`skills/`)
1. **[`marca-bigdeal-estate`](skills/marca-bigdeal-estate/SKILL.md)** — Colores exactos (`#0B1A30`, `#D4AF5A`, `#F7F5F0`), tipografía, jerarquía limpia y reglas visuales de inmobiliaria de lujo.
2. **[`layouts-anuncios-y-carruseles`](skills/layouts-anuncios-y-carruseles/SKILL.md)** — Medidas y zonas seguras de Meta Ads (`4:5`, `1:1`, `9:16`), estructura de carruseles y reglas de exportación sin texto cortado.
3. **[`variaciones-ab-anuncios`](skills/variaciones-ab-anuncios/SKILL.md)** — A partir de una foto o proyecto, saca **3 ángulos distintos** (rentabilidad/números, escasez/preventa y prueba social) listos para probar en Meta.

### 3 prompts listos para copiar y pegar (`prompts/`)
- [`01-anuncio-estatico-4x5.md`](prompts/01-anuncio-estatico-4x5.md) — Crear un anuncio estático limpio en `4:5` (`1080×1350`).
- [`02-tres-variantes-ab.md`](prompts/02-tres-variantes-ab.md) — Sacar 3 variantes A/B desde la misma foto del proyecto.
- [`03-carrusel-y-adaptacion-canva.md`](prompts/03-carrusel-y-adaptacion-canva.md) — Armar un carrusel de 5 slides o adaptar a `4:5`, `1:1` y `9:16` con Canva.

---

## Recomendaciones rápidas para el día a día

- **Plugin / conector de Canva en Claude:** si ya pagan **Canva Pro**, actívalo. Claude te deja el borrador armado y tú puedes mover cualquier texto, logo o foto a mano en segundos (y usar *Magic Resize* para sacar los 3 formatos).
- **Si usas IA para retocar la foto del proyecto:**
  - **FLUX Kontext:** ideal para cielo, luz (*golden hour*), quitar objetos o estirar una foto a vertical `9:16` **sin deformar la arquitectura real**.
  - **Magnific (Precision Mode):** ideal si una foto real viene borrosa o pequeña. Evita el modo *Creative* alto para no inventar ventanas o balcones.
- **No uses generadores de imagen para escribir el logo o precios finales:** el texto y el logo siempre se montan encima en Claude Design / Canva / Figma para que queden 100% exactos en español.

---

## Repositorios de referencia (por si quieres explorar más)
- `anthropics/skills` — Skills oficiales de diseño y marca (`brand-guidelines`, `canvas-design`).
- `social-media-skills/instagram-carousel-skill` — Carruseles y posts `1080×1350` con Claude Code / Codex / Cursor.
- **Canva MCP** (oficial) — Para crear y adaptar piezas directamente dentro de Canva.

> ¿Dudas? Pregúntale directo a tu agente o escríbele a **Aldo**.
