---
name: ict-sibi-bisi
description: >
  Usar cuando se necesite clasificar un FVG como SIBI (Sell-side Imbalance,
  Buy-side Inefficiency — down-closed FVG) o BISI (Buy-side Imbalance,
  Sell-side Inefficiency — up-closed FVG). Terminología del ICT 2024
  Mentorship para los modelos de trading.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 147-149)
version: 1.0
dependencies: [ict-fair-value-gap]
---

# ICT SIBI & BISI (2024 Mentorship Terminology)

## Definición
Son clasificaciones específicas de Fair Value Gaps según la dirección
de las velas que los crean. Terminología del ICT 2024 Mentorship.

## SIBI — Sell-side Imbalance, Buy-side Inefficiency
**Es un FVG DOWN-CLOSED** (vela bajista grande en el centro)
- Creado por un movimiento BEARISH fuerte
- Las tres velas del FVG muestran movimiento hacia abajo
- La vela central es DOWN-CLOSED (bearish)
- Sinónimo: "Bearish FVG" en terminología clásica
- Actúa como RESISTENCIA → zona para SHORT trades
- Referenciado en el 08:00 AM Model como zona de entrada para sell trades
  → skill: `ict-08am-model`

## BISI — Buy-side Imbalance, Sell-side Inefficiency
**Es un FVG UP-CLOSED** (vela alcista grande en el centro)
- Creado por un movimiento BULLISH fuerte
- Las tres velas del FVG muestran movimiento hacia arriba
- La vela central es UP-CLOSED (bullish)
- Sinónimo: "Bullish FVG" en terminología clásica
- Actúa como SOPORTE → zona para LONG trades
- Referenciado en el 08:00 AM Model como zona de entrada para buy trades
  → skill: `ict-08am-model`

## Aplicación en el 08:00 AM Model

### Escenario Bearish:
1. Precio forma Equal Highs → los barre (Liquidity Sweep)
2. Precio regresa al rango y CIERRA BAJO el swing low (MSS)
3. Marcar: SIBI (down-closed FVG) formado en el movimiento bajista
4. Marcar: Bearish Order Block → skill: `ict-order-block`
5. Marcar: Bearish Breaker Block → skill: `ict-breaker-block`
6. Cuando precio retrace al SIBI, OB o Breaker → SHORT trade

### Escenario Bullish:
1. Precio forma Equal Lows → los barre
2. Precio regresa y CIERRA SOBRE el swing high (MSS)
3. Marcar: BISI (up-closed FVG) formado en el movimiento alcista
4. Marcar: Bullish Order Block y Bullish Breaker Block
5. Cuando precio retrace al BISI, OB o Breaker → LONG trade

## Checklist
- [ ] Identificar FVG → skill: `ict-fair-value-gap`
- [ ] Clasificar: ¿vela central es down-closed? → SIBI
- [ ] Clasificar: ¿vela central es up-closed? → BISI
- [ ] SIBI: zona de resistencia para short trades
- [ ] BISI: zona de soporte para long trades
- [ ] Verificar contexto del modelo (08:00 AM, 07:00 AM) para entrada

## Skills Relacionadas
- ict-fair-value-gap (base del SIBI/BISI)
- ict-08am-model (usa SIBI/BISI como entradas)
- ict-order-block (se usa junto con SIBI/BISI en los modelos)
- ict-breaker-block (se usa junto con SIBI/BISI en los modelos)
