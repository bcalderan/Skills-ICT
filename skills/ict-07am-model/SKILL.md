---
name: ict-07am-model
description: >
  Usar cuando se necesite ejecutar el ICT 07:00 AM Trading Model —
  estrategia que opera desde 07:00 AM NY usando Inverse FVG (IFVG) y
  Breaker Block como entradas precisas al nivel Consequent Encroachment.
  Usa 15min, 5min, 1min y 15 segundos.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Páginas 149-152)
version: 1.0
dependencies: [ict-inverse-fvg, ict-breaker-block, ict-market-structure-shift, ict-relative-equal-highs-lows, ict-consequent-encroachment, ict-kill-zones, ict-fractal]
---

# ICT 07:00 AM Trading Model

## Resumen del Modelo
- **Hora de inicio:** 07:00 AM New York Local Time
- **Horas clave:** 07:00 AM, 08:00 AM, 09:00 AM NY
- **Regla para nuevos:** No ver nada ANTES de las 07:00 AM
- **Con experiencia:** puedes ver London high/low para draw on liquidity
- **Timeframes:** 15 min + 5 min + 1 min + 15 segundos

## Key Elements del Modelo (2024 Mentorship)
1. **SIBI** (down-closed FVG) → skill: `ict-sibi-bisi`
2. **BISI** (up-closed FVG) → skill: `ict-sibi-bisi`
3. **IFVG** (Inverse Fair Value Gap) → skill: `ict-inverse-fvg`
4. **Breaker Block** → skill: `ict-breaker-block`
5. **Relative Equal High** → skill: `ict-relative-equal-highs-lows`
6. **Relative Equal Low** → skill: `ict-relative-equal-highs-lows`
7. **Fractal** → skill: `ict-fractal`
8. **Specific Rule:** El PRIMER FVG antes del stop-hunt = el IFVG más sensible
9. **Consequent Encroachment (CE):** nivel 50% del IFVG → skill: `ict-consequent-encroachment`
10. **Fibonacci Inputs:** 0, 0.5, 1, -2 y -2.5

## Regla Primera (07:00 AM Characterística)
"A las 07:00 AM, la PRIMERA y PRINCIPAL característica es que precio
RETRACE al rango de la sesión London"
→ El precio vuelve al rango establecido en la sesión London

## Setup — BEARISH SCENARIO
**Pre 07:00 AM (solo si tienes experiencia):**
- Revisar London high y low para draw on liquidity

**A 07:00 AM:**
1. Estar en 5-min o 1-min
2. Buscar formación de Relative Equal HIGHS → skill: `ict-relative-equal-highs-lows`
3. Esperar que precio BARRE los REH (stop hunt)
4. Precio regresa al rango y CIERRA BAJO el swing low (MSS bearish)
   → skill: `ict-market-structure-shift`
5. Identificar el MUY PRIMER FVG formado ANTES del stop-hunt → ese es el IFVG
   → skill: `ict-inverse-fvg`
6. Marcar el Bearish Breaker Block formado post-break del swing low
   → skill: `ict-breaker-block`
7. **ENTRADA PRIMARIA:** cuando precio retrace al CE del IFVG
   → skill: `ict-consequent-encroachment`
8. **ENTRADA ALTERNATIVA:** si no hay IFVG → ejecutar en el Bearish Breaker Block

## Setup — BULLISH SCENARIO
**A 07:00 AM:**
1. Buscar formación de Relative Equal LOWS → skill: `ict-relative-equal-highs-lows`
2. Esperar que precio BARRE los REL (stop hunt)
3. Precio regresa al rango y CIERRA SOBRE el swing high (MSS bullish)
   → skill: `ict-market-structure-shift`
4. Identificar el MUY PRIMER FVG formado ANTES del stop-hunt → ese es el IFVG
   → skill: `ict-inverse-fvg`
5. Marcar el Bullish Breaker Block post-break del swing high
   → skill: `ict-breaker-block`
6. **ENTRADA PRIMARIA:** cuando precio retrace al CE del IFVG
7. **ENTRADA ALTERNATIVA:** si no hay IFVG → ejecutar en el Bullish Breaker Block

## NOTA IMPORTANTE — Post 07:00 AM, 08:00 AM y 09:00 AM
"En los primeros 30 minutos de cada una de estas horas (Pre-Session range),
esperar algo OPUESTO (movimiento contrario al trend relativo o al
REH/REL). Esto es el pre-session manipulation."

## Checklist Completo — 07:00 AM Model
- [ ] A las 07:00 AM: estar en el gráfico (5-min o 1-min)
- [ ] Con experiencia: revisar London high/low como draw on liquidity
- [ ] En 5-min o 1-min: buscar REH o REL → skill: `ict-relative-equal-highs-lows`
- [ ] Esperar barrida del REH (bearish) o REL (bullish)

**Para BEARISH:**
- [ ] Precio cierra BAJO el swing low (MSS) → skill: `ict-market-structure-shift`
- [ ] Identificar el PRIMER FVG previo al stop-hunt → marcar como IFVG
  → skill: `ict-inverse-fvg`
- [ ] Marcar Bearish Breaker Block post-MSS → skill: `ict-breaker-block`
- [ ] Esperar retrace al CE del IFVG → skill: `ict-consequent-encroachment`
- [ ] Si no hay IFVG → entry en Bearish Breaker Block
- [ ] Target: London low o próximo draw on liquidity

**Para BULLISH:**
- [ ] Precio cierra SOBRE el swing high (MSS) → skill: `ict-market-structure-shift`
- [ ] Identificar el PRIMER FVG previo al stop-hunt → IFVG
  → skill: `ict-inverse-fvg`
- [ ] Marcar Bullish Breaker Block post-MSS → skill: `ict-breaker-block`
- [ ] Esperar retrace al CE del IFVG → skill: `ict-consequent-encroachment`
- [ ] Si no hay IFVG → entry en Bullish Breaker Block
- [ ] Target: London high o próximo draw on liquidity

## Timeframe Stack
| TF | Uso |
|----|-----|
| 15 min | Bias y contexto macro |
| 5 min | Identificar REH/REL, IFVG y Breaker Block |
| 1 min | MSS, confirmación de entrada |
| 15 seg | Entradas de máxima precisión |

## Diferencia con 08:00 AM Model
| Elemento | 07:00 AM Model | 08:00 AM Model |
|----------|----------------|----------------|
| Hora | 07:00 AM NY | 08:00 AM NY |
| Entrada primaria | CE del IFVG | OB, SIBI, Breaker |
| TF adicional | 15 segundos | No necesario |
| IFVG | Componente principal | No mencionado |

## Skills Relacionadas
- ict-relative-equal-highs-lows (trigger del modelo)
- ict-inverse-fvg (entrada primaria del modelo)
- ict-consequent-encroachment (nivel de entrada del IFVG)
- ict-breaker-block (entrada alternativa)
- ict-market-structure-shift (confirmación del modelo)
- ict-kill-zones (NY Kill Zone — ventana del modelo)
- ict-fractal (concepto de multi-TF del modelo)
- ict-sibi-bisi (FVGs en el modelo)
