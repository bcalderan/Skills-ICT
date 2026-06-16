---
name: ict-relative-equal-highs-lows
description: >
  Usar cuando se necesite identificar Relative Equal Highs (REH) y Relative
  Equal Lows (REL) — niveles donde una falla de swing indica acumulación de
  stops. Son targets primarios de Liquidity Sweeps en los modelos ICT 2024.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Páginas 146, 149-150)
version: 1.0
dependencies: [ict-buy-sell-liquidity]
---

# ICT Relative Equal Highs & Lows

## Definición

### Relative Equal High (REH)
Un HIGH que tiene un SWING HIGH MENOR en su LADO DERECHO.
- Formado por una FALLA de swing (swing failure)
- Señala un POTENTIAL REVERSAL
- El high previo que no pudo ser superado = zona de Buy Side Liquidity
  → Buy stops descansan SOBRE el REH

### Relative Equal Low (REL)
Un LOW que tiene un SWING LOW MAYOR en su LADO DERECHO.
- Formado por una falla de swing
- El low previo que no pudo ser superado = zona de Sell Side Liquidity
  → Sell stops descansan BAJO el REL

## Por Qué Son Importantes
Los REH y REL son zonas de LIQUIDEZ CONCENTRADA porque:
- Retail traders que vendieron en el REH → tienen buy stops SOBRE él
- Retail traders que compraron en el REL → tienen sell stops BAJO él
- ICT Algorithm TARGET estos niveles para barrer la liquidez

## Uso en los Modelos 2024

### En el 08:00 AM Model:
1. Después de 08:00 AM NY: buscar REH o REL en el 1-minute chart
2. Esperar que precio BARRE el REH (bearish scenario) o REL (bullish scenario)
3. Post-sweep: ejecutar el modelo → skill: `ict-08am-model`

### En el 07:00 AM Model:
1. A las 07:00 AM NY: buscar REH o REL en 5-min o 1-min
2. Esperar que precio BARRE el REH o REL
3. Post-sweep: ejecutar el modelo → skill: `ict-07am-model`

## Identificación Visual
- REH: dos highs aproximadamente al mismo nivel, el segundo ligeramente MENOR
- REL: dos lows aproximadamente al mismo nivel, el segundo ligeramente MAYOR
- No necesitan ser exactamente iguales — "relativamente iguales"

## Checklist
- [ ] Identificar zona de potencial REH o REL (dos niveles "relativamente iguales")
- [ ] Confirmar: el segundo high/low es menor/mayor → falla de swing
- [ ] Marcar la zona de liquidez sobre/bajo el REH/REL → skill: `ict-buy-sell-liquidity`
- [ ] Esperar que precio BARRE el REH (BSL) o REL (SSL)
- [ ] Post-sweep: ejecutar el modelo apropiado (07am o 08am)

## Skills Relacionadas
- ict-buy-sell-liquidity (REH/REL son BSL/SSL zones)
- ict-liquidity-sweep (el sweep de REH/REL = señal de entrada)
- ict-08am-model (usa REH/REL como trigggers)
- ict-07am-model (usa REH/REL como triggers)
