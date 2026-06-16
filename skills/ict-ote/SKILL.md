---
name: ict-ote
description: >
  Usar cuando se necesite encontrar el Optimal Trade Entry (OTE) — la zona
  de entrada de mayor probabilidad usando Fibonacci retracement entre 61.8%
  y 79%. Es el "sweet-spot" de entrada ICT usado en el Daily Bias y los
  Intraday Profiles.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Páginas 18, 90-93)
version: 1.0
dependencies: [ict-pd-array, ict-daily-bias]
---

# ICT OTE — Optimal Trade Entry

## Definición
Optimal Trade Entry (OTE) = la zona SWEET-SPOT de entrada de alta
probabilidad usando Fibonacci retracement entre 61.8% y 79%.

Es la alternativa al encontrar un PD Array específico cuando se desea
una entrada más general en la zona óptima.

## Fibonacci Inputs para OTE
- 0 = nivel de inicio
- 0.5 = equilibrium (mitad)
- 1 = nivel de fin
- Zona OTE: entre el 0.618 (61.8%) y el 0.79 (79%)

## Cómo Usar el OTE

### En Daily Bias Bullish:
1. Identificar Daily Bias bullish → skill: `ict-daily-bias`
2. Identificar el swing (High → Low del retroceso)
3. Plotear Fibonacci desde el High hasta el Low
4. La zona OTE (61.8% - 79%) = Sweet Spot para entrar LONG

### En Daily Bias Bearish:
1. Identificar Daily Bias bearish → skill: `ict-daily-bias`
2. Identificar el swing (Low → High del retroceso)
3. Plotear Fibonacci desde el Low hasta el High
4. La zona OTE (61.8% - 79%) = Sweet Spot para entrar SHORT

### Para New York Session (post-London):
Fibonacci desde London session low hasta el High previo al retrace NY.
Esperar precio en los niveles ICT OTE para entrada.

## Relación con Discount/Premium
- OTE en Discount = zona para COMPRAR (61.8%-79% del retroceso en discount)
- OTE en Premium = zona para VENDER (61.8%-79% del retroceso en premium)
→ skill: `ict-pd-array`

## Checklist
- [ ] Identificar Daily Bias → skill: `ict-daily-bias`
- [ ] Identificar el swing relevante (impulso + retroceso)
- [ ] Plotear Fibonacci (0, 0.5, 1 con extensiones si se necesita)
- [ ] Marcar la zona OTE: 61.8% - 79%
- [ ] Verificar si la zona OTE está en Discount (buy) o Premium (sell)
  → skill: `ict-pd-array`
- [ ] Esperar que precio llegue a la zona OTE para entrada

## Skills Relacionadas
- ict-pd-array (OTE está dentro de Premium/Discount)
- ict-daily-bias (el OTE se usa para operar el Daily Bias)
- ict-intraday-profiles (OTE como alternativa al PD Array específico)
- ict-consequent-encroachment (CE = nivel 50% dentro del OTE range)
