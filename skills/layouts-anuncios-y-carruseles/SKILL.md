---
name: layouts-anuncios-y-carruseles
description: Medidas, zonas seguras, estructuras y reglas de carruseles para anuncios estáticos de Meta Ads (Instagram y Facebook).
---

# Layouts de Anuncios y Carruseles (Meta Ads)

Aplica esta skill cuando el usuario pida armar un anuncio estático, adaptarlo a varios formatos o crear un carrusel.

## Formatos estándar
| Formato | Medidas | Uso principal |
| :--- | :--- | :--- |
| **Vertical Feed** (`4:5`) | `1080 × 1350 px` | Principal para feed de Instagram y Facebook (ocupa más pantalla). |
| **Cuadrado** (`1:1`) | `1080 × 1080 px` | Complemento universal y carruseles clásicos. |
| **Stories / Reels** (`9:16`) | `1080 × 1920 px` | Pantalla completa vertical (cuidar zonas seguras). |

## Zonas seguras obligatorias
- En **`4:5` y `1:1`:** deja al menos **60–80 px** libres en los cuatro bordes.
- En **`9:16`:** deja **250 px libres arriba** (foto de perfil/barra) y **340–420 px libres abajo** (botón y copy de Meta). Todo texto, precio y logo debe vivir en el centro.

## 3 estructuras probadas (sin saturar)
1. **Hero Foto + Dato:**
   - Foto real ocupando 100% del fondo.
   - Degradado oscuro sutil en el tercio inferior (o superior).
   - Titular corto + 1 dato fuerte + logo discreto + CTA corto.
2. **Split Editorial (Foto + Bloque Limpio):**
   - Mitad o 65% superior: foto real sin texto encima.
   - Mitad o 35% inferior: bloque `#0B1A30` o `#F7F5F0` con titular, 1 línea de valor y CTA.
3. **Tarjeta de Dato / Prueba Social:**
   - Fondo `#0B1A30` o `#F7F5F0`.
   - 1 número protagonista en `#D4AF5A` + 1 frase corta + foto enmarcada limpia + logo.

## Estructura de carrusel (5 slides)
- **Slide 1 (Portada):** gancho visual + titular corto (máx. 6–8 palabras).
- **Slide 2 (Contexto / Problema):** 1 sola idea clara.
- **Slide 3 (Oportunidad / Dato):** el número o diferencial principal.
- **Slide 4 (Prueba / Detalle):** qué incluye o por qué es distinto (máx. 3 bullets cortos).
- **Slide 5 (CTA):** acción única y clara (ej. *"Agenda tu llamada"* o *"Recibe el dossier"*).

## Exportación y entrega con Canva
- Exportar siempre en **PNG** de alta nitidez (sin compresión borrosa).
- Si el usuario tiene **Canva Pro** conectado por plugin/MCP: entregar primero la estructura en Canva para que pueda ajustar foto, márgenes o texto a mano, y usar *Magic Resize* para generar `4:5`, `1:1` y `9:16`.
