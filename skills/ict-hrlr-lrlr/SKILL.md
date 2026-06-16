---
name: ict-hrlr-lrlr
description: >
  Usar cuando se necesite distinguir entre High Resistance Liquidity Runs
  (HRLR — difícil de barrer) y Low Resistance Liquidity Runs (LRLR — fácil
  de barrer), para anticipar la velocidad y facilidad del movimiento.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 62-63)
version: 1.0
dependencies: [ict-buy-sell-liquidity]
---

# ICT High & Low Resistance Liquidity (HRLR / LRLR)

## Concepto Base
No toda la liquidez es igual de fácil de barrer. ICT distingue entre:

## HRLR — High Resistance Liquidity Run
Un old high/low con MÚLTIPLES swing highs/lows defendiéndolo.
- La liquidez tarda mucho en ser barrida
- Múltiples niveles de resistencia (short-term highs y lows) protegen el nivel
- El precio "lucha" para alcanzar esa liquidez → movimiento LENTO

**Ejemplo:** Old high con 4+ swing highs menores formados entre ese
high y el precio actual = HRLR

## LRLR — Low Resistance Liquidity Run
Los short-term swing highs y lows que se forman ENTRE un old high y old low.
- Son fáciles de barrer → poca resistencia entre precio y ese nivel
- Se asocian con aceleración brusca del precio
- Frecuentemente dejan FVGs o Liquidity Voids → skill: `ict-liquidity-void`
- Movimiento RÁPIDO con escasos obstáculos

**Contraste:** Mientras HRLR es lento y resistido, LRLR es rápido y agresivo.

## Aplicación en Trading
- HRLR: anticipa movimiento lento; dar más tiempo al trade
- LRLR: anticipa movimiento rápido con gaps; ajustar targets más cercanos
- El mercado tiende a moverse de HRLR → LRLR → HRLR (ciclo)
  → ver skill: `ict-hrlr-to-lrlr-move`

## Checklist
- [ ] Identificar el nivel de liquidez → skill: `ict-buy-sell-liquidity`
- [ ] Contar swing highs/lows que defienden el nivel
- [ ] Varios defensores → HRLR
- [ ] Sin o pocos defensores → LRLR
- [ ] Ajustar expectativa de velocidad del movimiento

## Skills Relacionadas
- ict-buy-sell-liquidity (la liquidez que se clasifica)
- ict-hrlr-to-lrlr-move (movimiento de HRLR a LRLR)
- ict-liquidity-void (consecuencia de LRLR)
- ict-fair-value-gap (FVGs dejados durante LRLR)

## Notas
- LRLR move: precio acelera dejando FVGs o Liquidity Voids
- HRLR move: precio se mueve lentamente con estructura más definida
