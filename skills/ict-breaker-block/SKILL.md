---
name: ict-breaker-block
description: >
  Usar cuando un Order Block haya fallado tras un Liquidity Sweep o Market
  Structure Shift. El Breaker Block es un OB fallido que actúa como
  soporte o resistencia en la dirección opuesta.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 29-32)
version: 1.0
dependencies: [ict-order-block, ict-liquidity-sweep, ict-market-structure-shift]
---

# ICT Breaker Block

## Definición
Un Breaker Block es un Order Block FALLIDO identificado después de un
Liquidity Sweep o Market Structure Shift. Cuando un OB se forma en
contra de la tendencia predominante, tiene alta probabilidad de fallar.

## VARIANTE I: Bullish Breaker Block
Cuando precio ROMPE un OB bearish (cierra SOBRE el high del OB bearish),
ese OB fallido actúa como SOPORTE y empuja precios más alto.

ICT refiere las velas consecutivas UP-CLOSED antes del swing high
(que barrió liquidez y luego fue roto) como Bullish Breaker Block.
La ÚLTIMA vela up-closed es la más sensible.

### Reglas de Identificación — Bullish Breaker Block:
1. Liquidity Sweep (precio barre old lows) → usar skill: `ict-liquidity-sweep`
2. Un OB bearish válido debe estar presente → usar skill: `ict-order-block`
3. Precio cierra SOBRE el HIGH del OB bearish
4. Market Structure Shift al UPSIDE → usar skill: `ict-market-structure-shift`

## VARIANTE II: Bearish Breaker Block
Cuando precio rompe BAJO un OB bullish (cierra BAJO el low del OB bullish),
ese OB fallido actúa como RESISTENCIA y empuja precios más bajo.

### Reglas de Identificación — Bearish Breaker Block:
1. Liquidity Sweep (precio barre old highs) → usar skill: `ict-liquidity-sweep`
2. Un OB bullish válido debe estar presente → usar skill: `ict-order-block`
3. Precio cierra BAJO el LOW del OB bullish
4. Market Structure Shift al DOWNSIDE → usar skill: `ict-market-structure-shift`

## Checklist de Setup Completo
- [ ] Confirmar Liquidity Sweep previo → skill: `ict-liquidity-sweep`
- [ ] Identificar el OB válido que fue barrido → skill: `ict-order-block`
- [ ] Confirmar precio cerró SOBRE (bullish) o BAJO (bearish) el OB
- [ ] Confirmar Market Structure Shift en dirección del breaker → skill: `ict-market-structure-shift`
- [ ] Esperar que precio RETRACE al Breaker Block para entrada

## Skills Relacionadas
- ict-order-block (base del concepto — OB que falló)
- ict-liquidity-sweep (condición previa necesaria)
- ict-market-structure-shift (confirmación de cambio)
- ict-pd-array (para ubicar el BB en Premium/Discount)

## Notas
- El Breaker Block es la zona donde las velas consecutive up/down closed
  se formaron antes de que precio rompiera la liquidez
- La vela FINAL (más sensible) es la que ICT usa como el BB exacto
- Si el precio no retornó aún al BB, es una oportunidad latente
