---
name: ict-cisd
description: >
  Usar cuando se necesite identificar un CISD (Change in State of Delivery) —
  señal de cambio en la dirección de entrega del precio, confirmada por
  cierre de vela sobre el open de entrega bearish o bajo el open de
  entrega bullish.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 126)
version: 1.0
dependencies: [ict-market-structure-shift]
---

# ICT CISD — Change in State of Delivery

## Definición
ICT CISD (Change in State of Delivery) significa el cambio en la DIRECCIÓN
de la entrega de precio. Ejemplo: si el precio se estaba entregando al
buy-side, tras un CISD se va a entregar al sell-side.

## Identificación del CISD
El CISD se indica por:
- Cierre de precio SOBRE el OPENING PRICE de la entrega bajista (bearish delivery)
  → Señal: cambio a bullish
- Cierre de precio BAJO el OPENING PRICE de la entrega alcista (bullish delivery)
  → Señal: cambio a bearish

## Uso en la Asian Range Strategy
En el trading de Asian Range:
- Si el Asian LOW es tomado → esperar CISD o MSS en TF menor para BUY
- Si el Asian HIGH es tomado → esperar CISD o MSS en TF menor para SELL
→ skill: `ict-asian-range`

## Diferencia con MSS
- MSS: ruptura de swing high/low con displacement
- CISD: cierre de precio contra el opening de la entrega anterior
  (puede ser un señal más temprana que el MSS)

## Checklist
- [ ] Identificar la dirección actual de entrega del precio (bullish/bearish)
- [ ] Para Bullish CISD: buscar vela que cierre SOBRE el opening de la
  entrega bearish previa
- [ ] Para Bearish CISD: buscar vela que cierre BAJO el opening de la
  entrega bullish previa
- [ ] Confirmar con contexto de → skill: `ict-daily-bias`
- [ ] Usar como señal de entrada post liquidity sweep

## Skills Relacionadas
- ict-market-structure-shift (señal relacionada más conocida)
- ict-asian-range (usa CISD como confirmación)
- ict-daily-bias (contexto del CISD)
- ict-liquidity-sweep (precede frecuentemente al CISD)
