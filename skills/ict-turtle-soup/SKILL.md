---
name: ict-turtle-soup
description: >
  Usar cuando se necesite identificar el patrón Turtle Soup — falso
  breakout de soporte/resistencia clave donde precio brevemente viola
  el nivel, activa stops de retail y luego revierte. Efectivo en mercados
  en rango.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 127)
version: 1.0
dependencies: [ict-liquidity-sweep, ict-buy-sell-liquidity]
---

# ICT Turtle Soup Pattern

## Definición
ICT Turtle Soup se basa en CAZAR los stop orders de traders sobre un
nivel clave de resistencia o bajo un nivel clave de soporte.

## Contexto de Uso
Particularmente efectivo en mercados EN RANGO donde precio oscila
entre highs y lows establecidos.

## Lógica Core
- Retail traders marcan el breakout de soporte/resistencia como continuación
- ICT lo marca como una CORRIDA DE STOPS de los traders en el nivel
- Precio se mueve por 2 razones:
  1. Para balancear desequilibrio
  2. Para cazar liquidez

## Cómo Funciona
1. Precio barre un nivel clave (soporte o resistencia)
2. Falso breakout → precio NO continúa en esa dirección
3. Resultado: Liquidity Sweep → skill: `ict-liquidity-sweep`
4. Precio revierte y va en la dirección OPUESTA

## Identificación
- **Bullish Turtle Soup:** precio viola brevemente un low importante
  (SSL), activa sell stops, luego revierte al alza
- **Bearish Turtle Soup:** precio viola brevemente un high importante
  (BSL), activa buy stops, luego revierte a la baja

## Checklist
- [ ] Identificar nivel clave de soporte o resistencia
- [ ] Verificar que está en mercado en rango u oscilante
- [ ] Observar breakout FALSO del nivel (no cierra convincentemente)
- [ ] Confirmar Liquidity Sweep (barrer stops) → skill: `ict-liquidity-sweep`
- [ ] Buscar Market Structure Shift post-sweep → skill: `ict-market-structure-shift`
- [ ] Entrar en la dirección OPUESTA al falso breakout

## Skills Relacionadas
- ict-liquidity-sweep (el mecanismo del Turtle Soup)
- ict-buy-sell-liquidity (stops que fueron activados)
- ict-market-structure-shift (confirmación post-sweep)
- ict-amd-pattern (Turtle Soup = Manipulation Phase del AMD)

## Notas
- En ranging markets: los lows y highs del rango son zonas de Turtle Soup
- La clave es el FALSO breakout — no un cierre convincente del nivel
- Similar al "stop hunt" que precede las entradas ICT de alta probabilidad
