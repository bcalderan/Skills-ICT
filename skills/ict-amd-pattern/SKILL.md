---
name: ict-amd-pattern
description: >
  Usar cuando se necesite identificar las tres fases del AMD —
  Accumulation (rango), Manipulation (falso breakout) y Distribution
  (movimiento real). Patrón que se repite en todos los timeframes.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 123-124)
version: 1.0
dependencies: [ict-market-structure-shift, ict-buy-sell-liquidity]
---

# ICT AMD Pattern — Accumulation, Manipulation, Distribution

## Definición
AMD son las tres fases principales de un movimiento de precio potencial.
Se repite en TODOS los timeframes.

## FASE I: Accumulation (Acumulación)
- Al abrir el día, mercado RANGO cerca del precio de apertura
- Smart money ACUMULA posiciones en esta área
- Se identifica como área de precio "atrapado" en rango horizontal
- Retail traders: compran en soporte horizontal, venden en resistencia
- Sus stops: sobre el high y bajo el low del rango

## FASE II: Manipulation (Manipulación)
- Smart money mueve el mercado en DIRECCIÓN OPUESTA a la distribución
- En bearish day: manipulan a retail HACIA el buy-side
- En bullish day: manipulan a retail HACIA el sell-side
- Cómo: precio rompe SOBRE o BAJO la Accumulation Phase
- Este breakout es FALSO → Manipulation = False Breakout del rango

**Breakout al upside:**
- Los sell stops de los shorts se activan
- Los breakout buyers entran en longs
→ Smart money los usó para liquidez

**Breakout al downside:**
- Los buy stops de los longs se activan
- Los breakout sellers entran en shorts
→ Smart money los usó para liquidez

## FASE III: Distribution (Distribución)
- El movimiento REAL ocurre en la dirección OPUESTA a la Manipulation
- En bullish AMD: precio sube (distribución al upside) después de
  haber barrido la liquidez del downside
- En bearish AMD: precio baja después de haber barrido la del upside

## Checklist de Identificación
- [ ] Identificar fase de Accumulation (rango horizontal horizontal cerca de open)
- [ ] Identificar Manipulation: falso breakout del rango (con barrida de liquidez)
  → skill: `ict-buy-sell-liquidity`
- [ ] Esperar Market Structure Shift en dirección de Distribution
  → skill: `ict-market-structure-shift`
- [ ] Entrar en la Distribution phase con el bias correcto

## Skills Relacionadas
- ict-buy-sell-liquidity (liquidez barrida en Manipulation)
- ict-market-structure-shift (confirma inicio de Distribution)
- ict-judas-swing (la Manipulation phase = Judas Swing)
- ict-daily-bias (determina si es bullish o bearish AMD)
- ict-kill-zones (Accumulation: Asian; Manipulation: London; Distribution: NY)

## Notas
- En macroescala: Asian = Accumulation, London = Manipulation, NY = Distribution
- El AMD es la esencia del por qué ICT opera la sesión de NY post-London
- Judas Swing = Manipulation Phase del AMD → skill: `ict-judas-swing`
