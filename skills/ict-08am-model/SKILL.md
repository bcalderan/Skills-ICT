---
name: ict-08am-model
description: >
  Usar cuando se necesite ejecutar el ICT 08:00 AM Trading Model — la
  estrategia intradía que opera desde 08:00 AM NY time usando los
  timeframes 15min, 5min y 1min. Basado en Relative Equal Highs/Lows,
  MSS, Order Block, SIBI/BISI y Breaker Block.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Páginas 146-149)
version: 1.0
dependencies: [ict-order-block, ict-breaker-block, ict-sibi-bisi, ict-market-structure-shift, ict-relative-equal-highs-lows, ict-buy-sell-liquidity, ict-kill-zones]
---

# ICT 08:00 AM Trading Model

## Resumen del Modelo
- **Hora de inicio:** 08:00 AM (o preferiblemente antes) New York Local Time
- **Post 08:30 AM:** según 2024 mentorship (sentarse preferiblemente a las 08:00 AM)
- **Timeframes:** 15 min (bias y niveles) + 5 min y 1 min (ejecución)

## Key Elements del Modelo
1. **Relative Equal Highs (REH)** → skill: `ict-relative-equal-highs-lows`
   High con swing high menor a la derecha — zona de Buy Side Liquidity
2. **Relative Equal Lows (REL)** → skill: `ict-relative-equal-highs-lows`
   Low con swing low mayor a la derecha — zona de Sell Side Liquidity
3. **Displacement** → skill: `ict-displacement`
   Movimiento contra la tendencia pre-sesión
4. **ICT Order Block** → skill: `ict-order-block`
5. **Breaker Block** → skill: `ict-breaker-block`
6. **SIBI** (down-closed FVG) → skill: `ict-sibi-bisi`
7. **BISI** (up-closed FVG) → skill: `ict-sibi-bisi`
8. **Market Structure Shift (MSS)** → skill: `ict-market-structure-shift`

## Setup — BEARISH SCENARIO (Short Trade)
**Cuando precio forma y barre los Relative Equal HIGHS:**

1. A las 08:00 AM: estar en el gráfico (preferiblemente)
2. En 1-minute: buscar formación de REH (Relative Equal Highs)
   → skill: `ict-relative-equal-highs-lows`
3. Esperar que precio BARRE los REH (toma el Buy Side Liquidity)
   → skill: `ict-buy-sell-liquidity`
4. Precio regresa al rango y CIERRA BAJO el swing low → MSS bearish
   → skill: `ict-market-structure-shift`
5. Marcar las 3 PD Arrays en el movimiento bajista:
   - **Bearish Order Block** → skill: `ict-order-block`
   - **SIBI** (down-closed FVG del dropping move) → skill: `ict-sibi-bisi`
   - **Bearish Breaker Block** → skill: `ict-breaker-block`
6. Cuando precio RETRACE a cualquiera de estos PD Arrays → ejecutar SELL trade
7. **Target:** próximo draw on liquidity (REL / low de sesión previa)
   → skill: `ict-buy-sell-liquidity`

## Setup — BULLISH SCENARIO (Long Trade)
**Cuando precio forma y barre los Relative Equal LOWS:**

1. A las 08:00 AM: estar en el gráfico
2. En 1-minute: buscar formación de REL → skill: `ict-relative-equal-highs-lows`
3. Esperar que precio BARRE los REL (toma el Sell Side Liquidity)
   → skill: `ict-buy-sell-liquidity`
4. Precio regresa al rango y CIERRA SOBRE el swing high → MSS bullish
   → skill: `ict-market-structure-shift`
5. Marcar las 3 PD Arrays en el movimiento alcista:
   - **Bullish Order Block** → skill: `ict-order-block`
   - **BISI** (up-closed FVG del rising move) → skill: `ict-sibi-bisi`
   - **Bullish Breaker Block** → skill: `ict-breaker-block`
6. Cuando precio RETRACE a cualquiera de estos PD Arrays → ejecutar BUY trade
7. **Target:** próximo draw on liquidity (REH / high de sesión previa)

## Checklist Completo — 08:00 AM Model
- [ ] Sentarse al computador a las 08:00 AM (o 08:30 AM como mínimo) NY time
- [ ] Abrir 15-min chart → identificar inefficiencies y draw on liquidity como bias
- [ ] En 1-minute: buscar formación de REH o REL → skill: `ict-relative-equal-highs-lows`
- [ ] Esperar que precio BARRE los REH (bearish) o REL (bullish)
  → skill: `ict-buy-sell-liquidity`

**Para BEARISH:**
- [ ] Precio cierra BAJO el swing low (MSS) → skill: `ict-market-structure-shift`
- [ ] Marcar Bearish OB del dropping move → skill: `ict-order-block`
- [ ] Marcar SIBI del dropping move → skill: `ict-sibi-bisi`
- [ ] Marcar Bearish Breaker Block post-MSS → skill: `ict-breaker-block`
- [ ] Esperar retrace a OB/SIBI/Breaker → SELL trade
- [ ] Target: REL o low de sesión previa → skill: `ict-buy-sell-liquidity`

**Para BULLISH:**
- [ ] Precio cierra SOBRE el swing high (MSS) → skill: `ict-market-structure-shift`
- [ ] Marcar Bullish OB del rising move → skill: `ict-order-block`
- [ ] Marcar BISI del rising move → skill: `ict-sibi-bisi`
- [ ] Marcar Bullish Breaker Block post-MSS → skill: `ict-breaker-block`
- [ ] Esperar retrace a OB/BISI/Breaker → BUY trade
- [ ] Target: REH o high de sesión previa → skill: `ict-buy-sell-liquidity`

## Timeframe Stack
| TF | Uso |
|----|-----|
| 15 min | Bias del día, niveles clave, inefficiencies, draw on liquidity |
| 5 min | Confirmación del MSS, identificar PD Arrays |
| 1 min | REH/REL, entrada precisa, MSS de ejecución |

## Skills Relacionadas
- ict-relative-equal-highs-lows (trigger principal del modelo)
- ict-market-structure-shift (confirmación del modelo)
- ict-order-block (zona de entrada opción 1)
- ict-sibi-bisi (zona de entrada opción 2)
- ict-breaker-block (zona de entrada opción 3)
- ict-buy-sell-liquidity (targets del modelo)
- ict-kill-zones (NY Kill Zone — ventana del modelo)
- ict-displacement (movimiento que confirma el MSS)
