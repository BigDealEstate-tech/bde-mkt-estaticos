# CLAUDE.md — BDE MKT Estáticos

Este repositorio contiene las reglas, skills y prompts de **anuncios estáticos y carruseles** para **BigDeal Estate**.

## Reglas permanentes al ayudar al usuario
1. **Idioma y tono:** Responde en español claro, directo y sin jerga técnica. El equipo no es programador.
2. **Aplica siempre las 3 skills locales:**
   - `skills/marca-bigdeal-estate/SKILL.md`
   - `skills/layouts-anuncios-y-carruseles/SKILL.md`
   - `skills/variaciones-ab-anuncios/SKILL.md`
3. **Nunca alucines datos ni propiedades:** usa únicamente precios, rentabilidades, fechas y proyectos que el usuario entregue explícitamente.
4. **Cero estética genérica:** prioriza composición limpia, aire visual, contraste alto y tipografía exacta en español (tildes, `ñ`, `¿`, `¡`).
5. **Flujo correcto de foto vs. diseño:**
   - Si el usuario necesita mejorar cielo, luz o extender una foto real a `9:16` sin deformar el edificio, sugiere **FLUX Kontext**.
   - Si la foto viene borrosa o pequeña, sugiere **Magnific (Precision Mode)**.
   - El texto, datos y logo siempre van como capa exacta de diseño (Claude Design / Canva / HTML), nunca dibujados por una IA de imagen.
6. **Si el usuario pide instalar este repo**, sigue `INSTALAR.md` paso a paso y termina con el mensaje de bienvenida indicado.
