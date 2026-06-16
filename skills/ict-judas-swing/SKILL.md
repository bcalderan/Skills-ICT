---
name: ict-judas-swing
description: >
  Usar cuando se necesite identificar el Judas Swing — movimiento falso
  que ocurre entre medianoche y 05:00 AM New York time durante la apertura
  de la sesión London. Trampa a retail traders antes del movimiento real.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 114-116)
version: 1.0
dependencies: [ict-liquidity-sweep, ict-market-structure-shift, ict-buy-sell-liquidity]
---

# ICT Judas Swing

## Definición
Judas Swing es un MOVIMIENTO FALSO que trampa a los retail traders
haciéndoles creer que el mercado continuará en una dirección, para luego
revertir. Analogía: Judas Goat = cabra que lleva otras cabras al matadero
y regresa — el Judas Swing hace lo mismo con los traders.

## Timing del Judas Swing
- Ocurre entre: New York Midnight Open y 05:00 AM New York time
- Principalmente: 03:00 AM (apertura London) hasta 05:00 AM NY time
- → skill: `ict-kill-zones` (London Kill Zone)

## Judas Swing en Mercado BULLISH
- Es un movimiento BEARISH FUERTE Y RÁPIDO bajo el precio de apertura
- Hace creer a los traders que el mercado continuará bajando
- Smart money barre los stop losses de quienes compraron al precio de apertura
- Los short sellers entran creyendo continuación bajista
- LUEGO: precio revierte al ALZA
- Nuevo round: precio barre los stop losses de quienes vendieron creyendo
  en el falso movimiento bearish

## Judas Swing en Mercado BEARISH
- Es un movimiento BULLISH FUERTE Y RÁPIDO sobre el precio de apertura
- Smart money barre stops de quienes vendieron al precio de apertura
- Los compradores entran creyendo continuación alcista
- LUEGO: precio revierte a la BAJA
- Precio barre los stops de quienes compraron creyendo en el falso bullish

## Cómo Identificar
1. Verificar el Daily Bias del día → skill: `ict-daily-bias`
2. Entre 00:00 - 05:00 AM NY time (especialmente 03:00 - 05:00 AM)
3. Buscar movimiento fuerte OPUESTO al Daily Bias
4. Ese movimiento = Judas Swing (Manipulation Phase del AMD)
5. Post-Judas: buscar MSS en dirección del Daily Bias → skill: `ict-market-structure-shift`

## Relación con AMD Pattern
Judas Swing = MANIPULATION PHASE del AMD
→ skill: `ict-amd-pattern`

## Checklist
- [ ] Confirmar Daily Bias (bullish o bearish) → skill: `ict-daily-bias`
- [ ] Estar en análisis entre 00:00 - 05:00 AM NY time
- [ ] Identificar movimiento fuerte CONTRA el Daily Bias
- [ ] Confirmar Liquidity Sweep en el movimiento falso → skill: `ict-liquidity-sweep`
- [ ] Esperar MSS de regreso al Daily Bias → skill: `ict-market-structure-shift`
- [ ] Entrar en la dirección del Daily Bias post-Judas

## Skills Relacionadas
- ict-daily-bias (el Judas siempre va CONTRA el Daily Bias)
- ict-liquidity-sweep (el Judas barre la liquidez)
- ict-market-structure-shift (señal post-Judas para entrada)
- ict-amd-pattern (Judas = Manipulation Phase)
- ict-intraday-profiles (Judas es la protracción del intraday profile)
- ict-kill-zones (Judas ocurre en London Kill Zone)
