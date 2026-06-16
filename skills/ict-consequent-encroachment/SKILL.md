---
name: ict-consequent-encroachment
description: >
  Usar cuando se necesite encontrar el nivel exacto del 50% (mitad) de
  cualquier ICT PD Array (FVG, Order Block, etc.) — llamado Consequent
  Encroachment (CE). Es el nivel de entrada más preciso dentro de un
  PD Array.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Páginas 39, 150)
version: 1.0
dependencies: [ict-pd-array, ict-fair-value-gap]
---

# ICT Consequent Encroachment (CE)

## Definición
Consequent Encroachment (CE) = el nivel de RETRACEMENT AL 50%
(mitad) de cualquier ICT PD Array.

Representa el punto CENTRAL de un PD Array y es la zona de entrada
más precisa dentro de ese PD Array.

## Aplicación por PD Array

### CE en Fair Value Gap:
- Es el 50% entre el HIGH de la vela 1 y el LOW de la vela 3
- → skill: `ict-fair-value-gap`
- La entrada más precisa en un FVG es al nivel CE

### CE en Order Block:
- Es el 50% entre el OPEN y CLOSE de la vela del OB
- → skill: `ict-order-block`

### CE en Implied FVG:
- Se calcula usando Fibonacci para encontrar el 50% de las mechas
- → skill: `ict-implied-fvg`

## Uso en el 07:00 AM Model
En el 07:00 AM Model:
- Entrada: al Consequent Encroachment del IFVG (Inverse FVG)
- Si no hay IFVG disponible → usar el Bearish/Bullish Breaker Block
- → skill: `ict-07am-model`

## Cómo Calcular
Usando la herramienta Fibonacci:
- Input 0 = inicio del PD Array
- Input 0.5 = nivel CE (50%)
- Input 1 = final del PD Array

O simplemente: CE = (High + Low) / 2 del PD Array

## Checklist
- [ ] Identificar el PD Array (FVG, OB, etc.) → skill: `ict-pd-array`
- [ ] Calcular el nivel 50% (CE) del PD Array
- [ ] Marcar el CE como nivel de entrada precisión
- [ ] Cuando precio alcance el CE → verificar confluencias para entrada
- [ ] Confirmar con MSS si aplica → skill: `ict-market-structure-shift`

## Skills Relacionadas
- ict-fair-value-gap (CE del FVG = mitad del gap)
- ict-order-block (CE del OB = mitad del cuerpo)
- ict-implied-fvg (CE se usa para calcular el IFVG)
- ict-07am-model (usa CE del IFVG para entrada)
