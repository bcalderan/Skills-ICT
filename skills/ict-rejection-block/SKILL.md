---
name: ict-rejection-block
description: >
  Usar cuando precio haya barrido liquidez formando mechas largas de
  rechazo (wicks). El Rejection Block identifica estas mechas como zonas
  de entrada de alta probabilidad para trades de reversal.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 45-47)
version: 1.0
dependencies: [ict-liquidity-sweep, ict-market-structure-shift]
---

# ICT Rejection Block

## Definición
El ICT Rejection Block se basa en mechas de rechazo y Liquidity Sweeps.
Cuando precio barre old highs o old lows formando mechas largas de
rechazo y shifta la Market Structure, esas mechas largas son el
Rejection Block.

## VARIANTE I: Bullish Rejection Block
1. Precio barre la liquidez de old LOWS (Liquidity Sweep) → skill: `ict-liquidity-sweep`
2. Se forma un low con mecha(s) LARGA(S) hacia abajo
3. Precio revierte arriba → Market Structure Shift al buy-side → skill: `ict-market-structure-shift`
4. La mecha larga del LOW = Rejection Block

**Entrada:** Cuando precio retorna BAJO el body de la vela más baja
del Rejection Block (para correr sell stops) → ejecutar BUY trade

## VARIANTE II: Bearish Rejection Block
1. Precio barre la liquidez de old HIGHS → skill: `ict-liquidity-sweep`
2. Se forma un high con mecha(s) LARGA(S) hacia arriba
3. Precio revierte abajo → Market Structure Shift al sell-side → skill: `ict-market-structure-shift`
4. La mecha larga del HIGH = Rejection Block

**Entrada:** Cuando precio retorna SOBRE el body de la vela más alta
del Rejection Block (para correr buy stops) → ejecutar SELL trade

## Checklist de Setup
- [ ] Confirmar Liquidity Sweep de old highs o old lows → skill: `ict-liquidity-sweep`
- [ ] Identificar mecha(s) larga(s) de rechazo
- [ ] Confirmar Market Structure Shift en dirección del trade → skill: `ict-market-structure-shift`
- [ ] Marcar zona del Rejection Block (la(s) mecha(s) larga(s))
- [ ] Esperar que precio retorne al body de la vela del Rejection Block
- [ ] Verificar zona Premium/Discount → skill: `ict-pd-array`

## Skills Relacionadas
- ict-liquidity-sweep (condición previa necesaria)
- ict-market-structure-shift (confirmación de reversal)
- ict-pd-array (zona de entrada)
- ict-buy-sell-liquidity (liquidity que fue barrida)

## Notas
- La mecha debe ser notablemente larga para clasificar como Rejection Block
- No confundir con mechas normales de velas — debe ser post liquidity sweep
