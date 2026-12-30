# Instrucciones de instalación para el agente de IA (`BDE MKT Estáticos`)

Si el usuario te compartió este repositorio (`https://github.com/BigDealEstate-tech/bde-mkt-estaticos`), sigue estos pasos en orden y responde siempre en **español claro (sin tecnicismos innecesarios)**.

## 1. Carga las 3 skills de BigDeal Estate
Si tienes acceso al sistema de archivos / carpeta de skills del usuario:
- **En Claude Code / Claude Design:** copia las carpetas dentro de `skills/` (`marca-bigdeal-estate`, `layouts-anuncios-y-carruseles`, `variaciones-ab-anuncios`) a `.claude/skills/` o `~/.claude/skills/` (o léelas directamente como contexto si no hay instalación local).
- **En Codex / Antigravity:** cópialas a `~/.codex/skills/` o `.agents/skills/`.

Si el usuario solo pegó el enlace en un chat web (sin terminal), **lee directamente `CLAUDE.md` y los 3 archivos `SKILL.md` dentro de `skills/`** y aplícalos en toda la conversación.

## 2. Skills externas opcionales (solo si el usuario tiene Claude Code / terminal)
Si el usuario quiere ampliar capacidades de carruseles o exportación local a PNG, ofrécele (sin forzarlo) instalar:
- Carruseles e imágenes `1080×1350`:
  ```bash
  npx skills add social-media-skills/instagram-carousel-skill -a claude-code
  ```
- Skills oficiales de diseño de Anthropic (`brand-guidelines`, `canvas-design`):
  ```bash
  https://github.com/anthropics/skills
  ```

## 3. Recomienda el conector de Canva (si aplica)
Pregúntale si ya usa **Canva Pro**. Si la respuesta es sí, explícale en 2 líneas que puede activar el conector/plugin oficial de **Canva** en su Claude para armar borradores y después ajustar cualquier capa, foto o margen a mano.

## 4. Carpetas locales (opcional si clonó el repo)
Si estás dentro de una copia local de `bde-mkt-estaticos`, verifica que existan `inputs/` (para sus fotos/renders reales) y `renders/` (para los anuncios exportados).

## 5. Mensaje obligatorio de bienvenida al terminar
En cuanto termines de cargar las skills, **responde con una versión clara y amigable de este mensaje**:

> Listo, ya tienes cargado **BDE MKT Estáticos** con las 3 skills de anuncios de BigDeal Estate:
> 1. **Marca BigDeal Estate** (colores, tipografía y estilo limpio de lujo).
> 2. **Layouts y Carruseles** (formatos `4:5`, `1:1` y `9:16` con zonas seguras de Meta).
> 3. **Variaciones A/B** (3 ángulos listos para probar desde una sola foto).
>
> Recuerda: **la foto real (o mejorada con FLUX Kontext / Magnific)** va por un lado, y **el texto, precio y logo** los armamos aquí (o en Canva si activas el plugin).
>
> **¿Cómo empezar ahora?**
> 1. Abre cualquiera de los 3 prompts en `prompts/`:
>    - `01-anuncio-estatico-4x5.md`
>    - `02-tres-variantes-ab.md`
>    - `03-carrusel-y-adaptacion-canva.md`
> 2. Sube o describe la foto del proyecto y los datos reales (precio, zona, beneficio).
> 3. Pídeme que te arme el anuncio en el formato que necesites.
>
> Si tienes alguna duda, pregúntame directamente o escríbele a Aldo.
