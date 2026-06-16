---
name: ict-silver-bullet
description: >
  Usar cuando se necesite ejecutar el ICT Silver Bullet Strategy — modelo
  de trading algorítmico basado en Liquidez y FVG que se repite 3 veces
  al día en ventanas de 1 hora. Puede generar 20-30 pips de manera
  consistente.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 136-137)
version: 1.0
dependencies: [ict-fair-value-gap, ict-liquidity-sweep, ict-market-structure-shift, ict-kill-zones, ict-buy-sell-liquidity, ict-pd-array]
---

# ICT Silver Bullet Strategy

## Definición
ICT Silver Bullet es un modelo de trading algorítmico basado en TIEMPO
que usa Liquidez y Fair Value Gaps. Ocurre en una ventana de 1 hora,
tres veces al día. 
"Para dejar tu trabajo, necesitas algo que se repita todos los días y
genere cinco handles." — ICT Huddleston
Puede generar 20-30 pips por operación.

## Las 3 Ventanas del Silver Bullet

### Silver Bullet Times (EST & GMT)
| Session | EST | GMT |
|---------|-----|-----|
| London Silver Bullet | 03:00 AM - 04:00 AM EST | 08:00 AM - 09:00 AM GMT |
| NY AM Silver Bullet | 10:00 AM - 11:00 AM EST | 15:00 PM - 16:00 PM GMT |
| NY PM Silver Bullet | 02:00 PM - 03:00 PM EST | 19:00 PM - 20:00 PM GMT |

## Cómo Funciona el Silver Bullet

### Principio Base
El precio se mueve por 2 razones:
1. Balancear desequilibrios (FVGs) → skill: `ict-fair-value-gap`
2. Tomar la liquidez → skill: `ict-buy-sell-liquidity`

### Preparación (ANTES de la ventana):
- Marcar la Buy Side Liquidity y Sell Side Liquidity más cercanas
  en el gráfico de 15 minutos → skill: `ict-buy-sell-liquidity`

### Durante la ventana Silver Bullet:

**Escenario 1 — Liquidity Swept:**
Si precio barrió la liquidez de UN LADO, puede moverse al otro lado.

**Escenario 2 — Liquidity Run:**
Si precio corrió SOBRE/BAJO la liquidez, puede continuar en esa
dirección para tomar la próxima liquidez.

### Señal de Entrada:
Después del inicio de la ventana Silver Bullet:
1. Observar si precio barrió o rompió la liquidez
2. Buscar ICT Market Structure Shift en TF menor (1-min o 3-min)
   en dirección del NEXT DRAW ON LIQUIDITY → skill: `ict-market-structure-shift`
3. Después del MSS: buscar cualquier ICT FAIR VALUE GAP en esa dirección
   → skill: `ict-fair-value-gap`
4. Usar ICT Premium & Discount para encontrar el mejor FVG
   → skill: `ict-pd-array`
5. Cuando precio retrocede al FVG: ejecutar SCALP TRADE

### Toma de Ganancia
- Target: siguiente draw on liquidity (BSL o SSL más cercano)

## Checklist Completo
- [ ] Estar en una de las 3 ventanas del Silver Bullet
- [ ] Marcar BSL y SSL más cercanos en 15-min → skill: `ict-buy-sell-liquidity`
- [ ] Observar si precio barrió la liquidez de un lado (sweep o run)
- [ ] Identificar el NEXT DRAW ON LIQUIDITY → skill: `ict-buy-sell-liquidity`
- [ ] Buscar MSS en 1-3 min en dirección del draw → skill: `ict-market-structure-shift`
- [ ] Identificar FVG post-MSS → skill: `ict-fair-value-gap`
- [ ] Verificar Premium/Discount del FVG → skill: `ict-pd-array`
- [ ] Cuando precio retrace al FVG: ejecutar el scalp trade
- [ ] Target: próxima zona de liquidez BSL/SSL

## Skills Relacionadas
- ict-fair-value-gap (zona de entrada del Silver Bullet)
- ict-liquidity-sweep (evento que precede el Silver Bullet)
- ict-market-structure-shift (señal de entrada del Silver Bullet)
- ict-kill-zones (las 3 ventanas están dentro de Kill Zones)
- ict-buy-sell-liquidity (targets del Silver Bullet)
- ict-pd-array (Premium/Discount para el mejor FVG)
- ict-macros (los Macros añaden confluencia al Silver Bullet)
