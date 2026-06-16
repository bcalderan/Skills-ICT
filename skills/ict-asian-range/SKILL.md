---
name: ict-asian-range
description: >
  Usar cuando se necesite identificar el Asian Range (07:00 PM - 12:00 AM NY)
  y anticipar el Liquidity Sweep sobre el high o bajo el low del rango
  para operar el movimiento post-sweep con el Daily Bias.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 132-133)
version: 1.0
dependencies: [ict-daily-bias, ict-market-structure-shift, ict-cisd, ict-kill-zones]
---

# ICT Asian Range

## Definición
ICT Asian Range es el RANGO de la sesión asiática:
- Start: 07:00 PM (New York Local Time)
- End: 12:00 AM (midnight NY time)

Con un directional bias del HTF, se puede usar el Asian Range para
anticipar el movimiento de precio posterior.

## Señal Clave: Tight Consolidation
Una consolidación TIGHT (estrecha) dentro del Asian Range señala
un cambio inminente a algoritmo trending, lo que significa:
- El mercado PROBABLEMENTE barrirá la liquidez sobre o bajo el Asian Range
- Este liquidity sweep trampa a retail traders en la dirección equivocada
- Precio REVIERTE después del sweep

## Cómo Operar el Asian Range

### Requisito Previo
Tener un directional bias (Daily Bias) → skill: `ict-daily-bias`

### Pasos:
1. Marcar el HIGH y LOW del Asian Range (07:00 PM - 12:00 AM NY)
2. Esperar el LIQUIDITY SWEEP: precio barre sobre el high O bajo el low
3. **Si el Asian LOW es tomado:**
   - Esperar CISD o MSS en TF menor → skills: `ict-cisd`, `ict-market-structure-shift`
   - Confirmar que el bias es bullish → BUY trade
4. **Si el Asian HIGH es tomado:**
   - Esperar CISD o MSS en TF menor → skills: `ict-cisd`, `ict-market-structure-shift`
   - Confirmar que el bias es bearish → SELL trade

## New York Session Post-Asian
Si precio ya tomó la liquidez en la sesión London y se movió:
- NY session puede ver RETROCESO y luego continuación del movimiento London
- Dibujar Fibonacci desde el low de London hasta el high antes del retroceso NY
- Esperar que precio toque los niveles ICT OTE
- Ejecutar en dirección de la entrega London con MSS en 1-Minute como confirmación

## Checklist
- [ ] Tener Daily Bias definido → skill: `ict-daily-bias`
- [ ] Marcar High y Low del Asian Range (07:00 PM - 12:00 AM NY)
- [ ] Verificar si la consolidación del Asian Range es tight (estrecha)
- [ ] Esperar el Liquidity Sweep (sobre high o bajo low)
- [ ] Post-sweep: buscar CISD o MSS en TF menor → skills: `ict-cisd`, `ict-market-structure-shift`
- [ ] Confirmar alineación con Daily Bias antes de entrada

## Skills Relacionadas
- ict-daily-bias (necesario para alinear la entrada)
- ict-cisd (confirmación post-sweep)
- ict-market-structure-shift (confirmación post-sweep)
- ict-kill-zones (Asian Kill Zone context)
- ict-intraday-profiles (Asian Range es parte del intraday profile)
- ict-amd-pattern (Asian = Accumulation Phase del AMD)
