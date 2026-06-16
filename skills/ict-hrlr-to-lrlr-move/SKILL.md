---
name: ict-hrlr-to-lrlr-move
description: >
  Usar cuando se necesite anticipar el movimiento de precio desde una
  High Resistance Liquidity Run (HRLR — difícil de barrer, slow) hacia una
  Low Resistance Liquidity Run (LRLR — fácil, rápida) en ambas direcciones.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 118)
version: 1.0
dependencies: [ict-hrlr-lrlr, ict-buy-sell-liquidity]
---

# ICT HRLR to LRLR Move

## Concepto Core
Similar al ciclo ERL/IRL, el precio también cicla entre:
- **HRLR (High Resistance Liquidity Run):** old highs/lows con múltiples
  defensores — precio los toma lentamente
- **LRLR (Low Resistance Liquidity Run):** short-term highs/lows sin
  defensores — precio los toma rápidamente

## El Ciclo HRLR → LRLR → HRLR
→ ver definición de HRLR/LRLR en skill: `ict-hrlr-lrlr`

## En Tendencia BULLISH
1. Precio sube para tomar un HRLR (old high con múltiples swing highs defensores)
2. Después de tomar el HRLR, precio RETROCEDE para tomar un LRLR
   (short-term lows creados en el movimiento bullish previo)
3. Desde el LRLR, precio sube nuevamente hacia el próximo HRLR

## En Tendencia BEARISH
1. Precio baja para tomar un HRLR (old low con múltiples defensores)
2. Después, precio SUBE para tomar un LRLR (short-term highs del movimiento bearish)
3. Desde el LRLR, precio baja nuevamente

## Aplicación Práctica
- Los LRLR (short-term highs/lows) son zonas de entrada en el ciclo
- Después de que precio toma un HRLR → buscar entry en el LRLR
  para la siguiente leg hacia el próximo HRLR

## Checklist
- [ ] Identificar HRLR reciente tomado (old high/low con múltiples defensores)
  → skill: `ict-hrlr-lrlr`
- [ ] Identificar los LRLR (short-term highs/lows sin defensores)
- [ ] Esperar retroceso al LRLR
- [ ] Confirmar con Daily Bias → skill: `ict-daily-bias`
- [ ] Entrar en el LRLR en dirección del próximo HRLR

## Skills Relacionadas
- ict-hrlr-lrlr (definición de HRLR y LRLR)
- ict-buy-sell-liquidity (BSL/SSL en los niveles)
- ict-erl-to-irl-move (ciclo similar pero con IRL/ERL)
- ict-daily-bias (dirección del ciclo)
