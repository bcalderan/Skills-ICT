---
name: ict-liquidity-sweep
description: >
  Usar cuando se necesite identificar un Liquidity Sweep (precio barre
  highs/lows y revierte) o un Liquidity Run (precio barre y continúa).
  Son movimientos clave del smart money para activar stops de retail.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 70-71)
version: 1.0
dependencies: [ict-buy-sell-liquidity]
---

# ICT Liquidity Sweep & Liquidity Run

## ICT Liquidity Sweep
Movimiento de precio diseñado para CAPTURAR LIQUIDEZ antes de REVERTIR.

**Ejemplo Bearish Sweep:**
- Precio apunta a Equal Highs (BSL)
- Pasa momentáneamente SOBRE esos highs pero NO CIERRA sobre ellos
- O cierra sobre ellos brevemente pero revierte rápido con fuerte momentum vendedor

**Clave:** El precio barre la liquidez y luego REVIERTE la dirección.

**Uso:** Señal de que el smart money usó esa liquidez para ejecutar
órdenes en la dirección OPUESTA.

## ICT Liquidity Run
Precio se mueve en la dirección de la tendencia, apunta a liquidez
y CONTINÚA moviéndose (no revierte).

**Ejemplo Bullish:**
- Mercado alcista: precio apunta a un high previo
- Captura la liquidez ahí
- CONTINÚA subiendo hasta el siguiente high

→ Opuesto al Liquidity Sweep: aquí el precio CONTINÚA tras tomar la liquidez.

## ¿Sweep o Run? — Cómo Distinguirlos
- **Sweep:** precio toma la liquidez y REVIERTE → esperar trade en contra
- **Run:** precio toma la liquidez y CONTINÚA → esperar entry en pullback

## Checklist
- [ ] Identificar la zona de liquidez (BSL/SSL) → skill: `ict-buy-sell-liquidity`
- [ ] Observar si precio supera brevemente el nivel y revierte → SWEEP
- [ ] Observar si precio supera el nivel y continúa → RUN
- [ ] Post-sweep: buscar Market Structure Shift → skill: `ict-market-structure-shift`
- [ ] Post-run: buscar pullback para entry en dirección del run

## Skills Relacionadas
- ict-buy-sell-liquidity (liquidez que se barre)
- ict-market-structure-shift (señal post-sweep de reversal)
- ict-breaker-block (formado después del sweep)
- ict-rejection-block (mechas de rechazo del sweep)
- ict-turtle-soup (estrategia basada en sweeps de rangos)

## Notas
- Liquidity Sweep = base para múltiples conceptos ICT (Breaker, Rejection Block, CISD)
- La distinción entre Sweep y Run es CRÍTICA para la dirección del trade
