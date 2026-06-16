---
name: ict-erl-to-irl-move
description: >
  Usar cuando se necesite anticipar el ciclo de precio entre External Range
  Liquidity (ERL = swing highs/lows) e Internal Range Liquidity (IRL = FVGs).
  El precio siempre cicla entre external e internal — es el movimiento
  fundamental del sistema ICT.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 117)
version: 1.0
dependencies: [ict-internal-external-range-liquidity, ict-fair-value-gap, ict-buy-sell-liquidity]
---

# ICT ERL to IRL Move (External ↔ Internal Range Liquidity)

## Concepto Core
Precio se mueve fundamentalmente de:
- **External** → **Internal** → **External** (ciclo continuo)

**External Range Liquidity (ERL)** = Swing Highs y Swing Lows (fuera del dealing range)
**Internal Range Liquidity (IRL)** = Fair Value Gaps (dentro del dealing range)
→ ver skill: `ict-internal-external-range-liquidity`

## El Ciclo ERL → IRL → ERL
1. Precio toma la ERL (barre el swing high o swing low)
2. Precio se mueve hacia la IRL (balancea el FVG dentro del dealing range)
3. Precio toma la nueva ERL (nuevo swing high o low)
4. Ciclo se REPITE

## En Tendencia BULLISH
1. Precio SUBE para tomar la ERL (barre Buy Side Liquidity = old high)
   → skill: `ict-buy-sell-liquidity`
2. Después de tomar la ERL, precio BAJA para balancear la IRL (FVG)
   → skill: `ict-fair-value-gap`
3. Desde la IRL, precio SUBE nuevamente para tomar la siguiente ERL

## En Tendencia BEARISH
1. Precio BAJA para tomar la ERL (barre Sell Side Liquidity = old low)
2. Después, precio SUBE para balancear la IRL (FVG)
3. Desde la IRL, precio BAJA nuevamente hacia la siguiente ERL

## Aplicación Práctica
- Cuando precio tomó la ERL → buscar entry en la IRL (FVG) para la
  siguiente leg hacia la próxima ERL
- La IRL (FVG) = zona de entrada de alta probabilidad en el ciclo

## Checklist
- [ ] Identificar si precio acaba de tomar una ERL (swing high/low)
  → skill: `ict-buy-sell-liquidity`
- [ ] Identificar la IRL más cercana (FVG en el rango) → skill: `ict-fair-value-gap`
- [ ] Esperar que precio retroceda a la IRL (FVG)
- [ ] Confirmar con Daily Bias → skill: `ict-daily-bias`
- [ ] Entrar en la IRL en dirección del ciclo hacia la próxima ERL

## Skills Relacionadas
- ict-internal-external-range-liquidity (definición de IRL/ERL)
- ict-fair-value-gap (el único IRL válido)
- ict-buy-sell-liquidity (la ERL = BSL/SSL)
- ict-daily-bias (dirección del ciclo)
