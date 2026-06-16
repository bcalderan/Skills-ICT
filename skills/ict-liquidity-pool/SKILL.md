---
name: ict-liquidity-pool
description: >
  Usar cuando se necesite identificar Liquidity Pools — concentraciones
  de órdenes (stops) de retail traders sobre old highs (buy stops) o bajo
  old lows (sell stops) que el smart money target.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 68)
version: 1.0
dependencies: [ict-buy-sell-liquidity]
---

# ICT Liquidity Pool

## Definición
Un Liquidity Pool es una concentración de STOP ORDERS que descansan
sobre old highs o bajo old lows.

## Dinámica de Retail Traders
Smart money compra BAJO el precio de mercado y vende SOBRE el precio
de mercado. Los retail traders operan de forma diferente:

- **Retail comprando SOBRE old high** (breakout trade): esperan que
  el breakout continúe
- **Retail vendiendo BAJO old low** (breakout trade): esperan que
  la ruptura continúe
- **Retail con posición abierta**: colocan stops protectores
  - Compraron → sell stop bajo el old low
  - Vendieron → buy stop sobre el old high

## Tipos de Liquidity Pools
**BSL Pool (Buy Side Liquidity Pool):**
- Old highs con buy stops SOBRE ellos (willingbuyers + stop losses de sellers)
- Equal Highs (EQH) = Liquidity Pool fuerte

**SSL Pool (Sell Side Liquidity Pool):**
- Old lows con sell stops BAJO ellos (willing sellers + stop losses de buyers)
- Equal Lows (EQL) = Liquidity Pool fuerte

## Cómo Usar
1. Marcar old highs → identificar BSL pools
2. Marcar old lows → identificar SSL pools
3. Identificar EQUAL HIGHS/LOWS → mayor concentración de liquidez
4. Smart money se moverá HACIA estos pools para barrer las órdenes

## Skills Relacionadas
- ict-buy-sell-liquidity (concepto base)
- ict-liquidity-sweep (proceso de barrer el pool)
- ict-daily-bias (dirección hacia el pool del día)
- ict-weekly-profiles (qué pool se target en la semana)
