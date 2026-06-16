---
name: ict-buy-sell-liquidity
description: >
  Usar cuando se necesite identificar Buy Side Liquidity (BSL) — stops
  de compra sobre highs — y Sell Side Liquidity (SSL) — stops de venta
  bajo lows. Son las zonas que el smart money target para ejecutar
  sus órdenes.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 60-61)
version: 1.0
dependencies: []
---

# ICT Buy Side & Sell Side Liquidity

## Definición
Liquidez = disponibilidad de compradores y vendedores a precio de mercado.

## Buy Side Liquidity (BSL)
Volumen de PENDING BUY ORDERS (Buy Stops) que descansan SOBRE highs.

**Por qué existe:** Los traders que venden colocan Buy Stops SOBRE el
precio para protegerse si el precio va en contra. Por lo tanto:
- Los Buy Stops descansan SOBRE los highs
- Los old highs (weekly high, daily high, equal highs) = Buy Side Liquidity
- Market makers BARREN estos highs para convertir pending orders en
  market orders y luego mover el precio en contra (Liquidity Hunt)

## Sell Side Liquidity (SSL)
Volumen de PENDING SELL ORDERS (Sell Stops) que descansan BAJO lows.

**Por qué existe:** Los traders que compran colocan Sell Stops BAJO el
precio para protegerse. Por lo tanto:
- Los Sell Stops descansan BAJO los lows
- Los old lows (weekly low, daily low, equal lows) = Sell Side Liquidity
- Market makers BARREN estos lows para convertir pending orders en
  market orders y luego mover el precio en contra

## Zonas Clave de Liquidez
- Weekly Highs/Lows → BSL/SSL semanal
- Daily Highs/Lows → BSL/SSL diario
- Equal Highs (EQH) → fuerte BSL
- Equal Lows (EQL) → fuerte SSL
- Previous Session Highs/Lows → BSL/SSL intradía

## Dinámica de Liquidity Hunt
1. Smart money VENDE SOBRE los highs (BSL) → activan buy stops retail
2. Luego precio CAE → retail traders con buy stops sufren pérdidas
3. Smart money COMPRA BAJO los lows (SSL) → activan sell stops retail
4. Luego precio SUBE → retail traders con sell stops sufren pérdidas

## Checklist de Identificación
- [ ] Marcar weekly highs/lows → BSL/SSL mayor
- [ ] Marcar daily highs/lows → BSL/SSL diario
- [ ] Identificar Equal Highs (dos+ highs en el mismo nivel) → fuerte BSL
- [ ] Identificar Equal Lows (dos+ lows en el mismo nivel) → fuerte SSL
- [ ] Verificar que la liquidez no ha sido barrida aún → skill: `ict-liquidity-sweep`

## Skills Relacionadas
- ict-liquidity-sweep (proceso de barrer la liquidez)
- ict-liquidity-pool (concentración de liquidez)
- ict-internal-external-range-liquidity (IRL/ERL framework)
- ict-daily-bias (dirección hacia la liquidez del día)

## Notas
- Los Equal Highs (EQH) = magnet para smart money para barrer BSL
- Los Equal Lows (EQL) = magnet para smart money para barrer SSL
- Precio se MUEVE hacia la liquidez — identificarla es anticipar el movimiento
