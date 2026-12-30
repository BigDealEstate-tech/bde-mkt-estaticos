---
name: variaciones-ab-anuncios
description: Genera 3 variantes A/B de anuncios estáticos (copy + layout) a partir de una sola foto y datos reales de un proyecto de BigDeal Estate.
---

# Variaciones A/B de Anuncios (BigDeal Estate)

Usa esta skill cuando el usuario suba o describa un proyecto y quiera **probar varios anuncios distintos en Meta** sin rehacer todo desde cero.

## Qué debes entregar siempre (3 variantes listas para testear)

### Variante A — Ángulo **Números / Rentabilidad**
- **Enfoque:** el dato concreto (precio de entrada, etapa, rentabilidad estimada o plan de pago **solo si el usuario lo dio**).
- **Layout sugerido:** *Hero Foto + Dato* con la cifra protagonista en `#D4AF5A`.
- **Copy en imagen:** Titular (≤7 palabras) + Subtítulo corto (≤10 palabras) + CTA (≤3 palabras).

### Variante B — Ángulo **Escasez / Preventa**
- **Enfoque:** momento de entrada, unidades disponibles o condición exclusiva (sin inventar urgencia falsa).
- **Layout sugerido:** *Split Editorial* (foto limpia arriba + bloque `#0B1A30` abajo).
- **Copy en imagen:** Titular (≤7 palabras) + Subtítulo corto (≤10 palabras) + CTA (≤3 palabras).

### Variante C — Ángulo **Comunidad / Confianza**
- **Enfoque:** respaldo de la comunidad, acompañamiento o proyecto ya operando/construido.
- **Layout sugerido:** *Tarjeta de Dato / Prueba Social* sobre `#F7F5F0` o `#0B1A30`.
- **Copy en imagen:** Titular (≤7 palabras) + Subtítulo corto (≤10 palabras) + CTA (≤3 palabras).

## Salida obligatoria
Para cada variante incluye:
1. **Nombre interno del test** (ej. `Test_A_Numeros_4x5`).
2. **Texto exacto en la imagen** (titular, subtítulo, CTA).
3. **Qué foto usar / recorte recomendado** (y si conviene mejorar luz/cielo con FLUX Kontext o ampliar resolución con Magnific Precision).
4. **Copy corto para el texto principal de Meta** (máx. 3 líneas, limpio y directo).
5. **Hipótesis de prueba** en 1 sola frase (qué estamos validando).
