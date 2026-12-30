# BDE MKT Estáticos — Guía y Herramientas para Anuncios Estáticos (BigDeal Estate)

> **Nota rápida:** No conozco a detalle tu flujo de trabajo actual, así que esto es lo que te puedo recomendar para mejorar anuncios estáticos en BigDeal Estate. Tómalo como base, quédate con lo que te sirva y adáptalo a tu estilo. **Tu creatividad es el límite.**

---

## Ejemplos de referencia (`4:5` · `1080×1350 px`)

| Hero Foto + Dato | Split Editorial |
| :---: | :---: |
| ![Ejemplo 1 — Preventa Paraguay](ejemplos/01-hero-preventa-paraguay.png) | ![Ejemplo 2 — Últimas unidades con laguna](ejemplos/02-split-editorial-laguna.png) |
| Preventa Family & Friends (Paraguay) | Complejo en operación · 2 unidades |

👉 Ver **con qué se hizo cada uno y copiar los prompts exactos** (foto base + diseño): **[`ejemplos/README.md`](ejemplos/README.md)**.

---

## Qué herramientas te recomiendo (y por qué)

En un anuncio estático hay **2 partes distintas**: la **foto** y el **diseño armado** (texto + logo + precio). No existe una sola IA que haga todo perfecto para inmobiliaria de lujo, por eso conviene separar así:

### 1. Para mejorar la **FOTO** (sin deformar el edificio real)

| Herramienta | Costo aprox. | Por qué te la recomiendo | Casos de uso |
| :--- | :--- | :--- | :--- |
| **FLUX Kontext** | `~$0.04 / imagen` | Mantiene intacta la arquitectura real del proyecto (otras IAs te inventan ventanas o cambian la fachada). | Mejorar luz (*golden hour*), cambiar cielo nublado, quitar objetos o personas, y estirar una foto horizontal a `9:16` sin recortar el edificio. |
| **Magnific (Precision Mode)** | `$14.50–$20 / mes` | Sube la nitidez respetando la foto original. *Evita subir el modo Creative alto.* | Rescatar fotos o renders reales que llegan pequeños, comprimidos o borrosos antes de meterlos al anuncio. |

### 2. Para **ARMAR EL ANUNCIO** (texto exacto, logo y cambios rápidos)

| Herramienta | Costo aprox. | Por qué te la recomiendo | Casos de uso |
| :--- | :--- | :--- | :--- |
| **Claude Design** *(ya lo usas)* | Incluido en Claude Pro (`$17–$20 / mes`) | No inventa texto ni comete faltas en español (tildes, `ñ`, cifras, símbolos `€`/`$`). Respeta colores exactos (`#0B1A30`, `#D4AF5A`, `#F7F5F0`). | Proponer layouts limpios, sacar 3 ángulos A/B desde un solo proyecto y armar borradores rápidos con las reglas de marca. |
| **Canva Pro + Plugin de Canva en Claude** | `$12–$18 / mes` | Te deja editar a mano en 5 segundos cualquier capa, foto o margen sin tocar código. | Pasar el borrador de Claude a Canva, ajustar al gusto y usar *Magic Resize* para sacar **`4:5`**, **`1:1`** y **`9:16`** rápido. |

---

## Qué **NO** te recomiendo usar (para ahorrar tiempo y dinero)

- **AdCreative.ai** (`$39–$249/mes`) — Estética muy genérica de plantilla IA; le quita nivel a una inmobiliaria de lujo.
- **Midjourney** (`$10–$60/mes`) — Inventa edificios que no existen y arruina texto en español y logos (solo sirve para moodboards abstractos).
- **Remotion / herramientas de video** — Son para video animado, no para anuncios estáticos.

---

## Forma sencilla de trabajar (3 pasos)

1. **Foto real del proyecto** → si le falta luz, cielo o nitidez, pásala por **FLUX Kontext** o **Magnific Precision**.
2. **Claude Design** (con este repo cargado) → pídele **3 ideas/ángulos** usando tu foto y tus datos reales.
3. **Canva Pro** (con el plugin de Canva) → ajústalo a mano si hace falta y exporta **`4:5` (`1080×1350`)**, **`1:1` (`1080×1080`)** y **`9:16` (`1080×1920`)**.

---

## Cómo cargarlo en tu Claude (10 segundos)

Copia esta liga (`https://github.com/BigDealEstate-tech/bde-mkt-estaticos`), pégala en tu Claude y dile:

> *"Lee este repositorio y sigue `INSTALAR.md` para cargar las reglas de anuncios estáticos de BigDeal Estate."*

### Qué trae adentro
- **`skills/` (reglas fijas, sin datos de proyectos):**
  - [`marca-bigdeal-estate`](skills/marca-bigdeal-estate/SKILL.md) — Colores, tipografía `Montserrat` y estilo limpio de lujo.
  - [`layouts-anuncios-y-carruseles`](skills/layouts-anuncios-y-carruseles/SKILL.md) — Medidas y zonas seguras de Meta Ads (`4:5`, `1:1`, `9:16`) y carruseles de 5 slides.
  - [`variaciones-ab-anuncios`](skills/variaciones-ab-anuncios/SKILL.md) — Para sacar 3 ángulos A/B (números, escasez y comunidad) desde una sola foto.
- **`prompts/` (listos para copiar y pegar):**
  - [`01-anuncio-estatico-4x5.md`](prompts/01-anuncio-estatico-4x5.md)
  - [`02-tres-variantes-ab.md`](prompts/02-tres-variantes-ab.md)
  - [`03-carrusel-y-adaptacion-canva.md`](prompts/03-carrusel-y-adaptacion-canva.md)
- **`ejemplos/`:** las 2 muestras visuales con sus prompts exactos.

> Cualquier duda o si quieres probar alguna herramienta en conjunto, escríbeme y lo vemos.
