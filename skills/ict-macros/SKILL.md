---
name: ict-macros
description: >
  Usar cuando se necesite identificar los ICT Macro times — ventanas de
  tiempo cortas dentro de cada hora donde el algoritmo ICT busca liquidez
  o balancea Fair Value Gaps. Añaden confluencia a setups existentes.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 134-135)
version: 1.0
dependencies: [ict-fair-value-gap, ict-buy-sell-liquidity]
---

# ICT Macros

## Definición
"A macro is a short order of instructions that creates an event in price
delivery" — ICT (Michael Huddleston)

ICT Macro times = intervalos cortos donde el algoritmo busca liquidez
o rebalancea Fair Value Gaps. Basados en la teoría de Tiempo y Precio ICT.

## Regla del Macro por Hora (2024 Mentorship)
"El ICT Macro ocurre en CADA HORA, conteniendo:
- Los ÚLTIMOS 10 minutos del cierre de la hora
- Los PRIMEROS 10 minutos de apertura de la nueva hora"
(con algunas excepciones)

## Last Hour Rule (2024 Mentorship)
"La última hora tiene 4 macros" → un macro ocurre cada 15 minutos
en la última hora de la sesión.

## Qué Hace el Algoritmo Durante un Macro
1. Busca liquidez (sell-side o buy-side) → skill: `ict-buy-sell-liquidity`
2. Balancea imbalances (Fair Value Gaps) → skill: `ict-fair-value-gap`

## Cómo Usar en Trading
- El setup puede formarse ANTES del macro time
- Los macros añaden VOLATILIDAD = movimiento rápido hacia la liquidez
- A veces el setup se forma DURANTE el macro y también alcanza el target
- Usar los macros como CONFLUENCIA, no como señal única

## Macro Times (EST & GMT)
[Nota para Claude Code: crear una tabla con los macro times EST y GMT
según el patrón: last 10 min de cada hora + first 10 min de cada hora.
La "última hora" tiene 4 macros a los :00, :15, :30, :45]

### Formato de la Tabla:
| Descripción | EST | GMT |
|-------------|-----|-----|
| 1:50 - 2:10 AM | 1:50 AM - 2:10 AM EST | 6:50 AM - 7:10 AM GMT |
| 2:50 - 3:10 AM | (etc.) | (etc.) |
[Continuar con todos los macros...]

## Checklist
- [ ] Identificar setup de alta probabilidad (OB, FVG, etc.)
- [ ] Verificar si el setup está cerca de un Macro time
- [ ] Usar el Macro time como confluencia adicional
- [ ] Si setup forma ANTES del macro → esperar el macro para volatilidad
- [ ] Si setup forma DURANTE el macro → el movimiento puede ser inmediato

## Skills Relacionadas
- ict-fair-value-gap (el macro puede balancear FVGs)
- ict-buy-sell-liquidity (el macro puede buscar liquidez)
- ict-silver-bullet (Silver Bullet usa Macro windows)
- ict-kill-zones (los macros ocurren dentro de los kill zones)
