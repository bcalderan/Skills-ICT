---
name: ict-dealing-range
description: >
  Usar cuando se necesite definir un ICT Dealing Range y aplicar los
  inputs correctos del Fibonacci ICT para identificar zonas Premium,
  Discount y OTE dentro del rango.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Páginas 21-23, 64-66)
version: 1.0
dependencies: [ict-pd-array, ict-buy-sell-liquidity]
---

# ICT Dealing Range & Fibonacci

## Definición del Dealing Range
El ICT Dealing Range es el área ENTRE:
- Un Swing High ESTABLECIDO que tomó la liquidez de un old high
- Un Swing Low ESTABLECIDO que tomó la liquidez de un old low

Es el "range of interest" para análisis y trading ICT.

## Fibonacci ICT — Inputs Correctos
Para el PD-Array analysis:
- (I) 1 = Start (High del dealing range)
- (II) 0.5 = Equilibrium (50% del range)
- (III) 0 = End (Low del dealing range)

Para OTE entry:
- 0 = inicio
- 0.5 = equilibrium
- 1 = fin
- -2 y -2.5 = extensiones (usado en 07:00 AM Model)

## Zonas Dentro del Dealing Range
**Premium Zone** (sobre el 0.5): zona para VENDER
**Discount Zone** (bajo el 0.5): zona para COMPRAR
**Equilibrium (0.5)**: zona neutral — 50% del range

## Cómo Plotear
1. Identificar el Swing High más reciente que tomó liquidez (old high)
2. Identificar el Swing Low más reciente que tomó liquidez (old low)
3. Plotear Fibonacci desde el High (1) al Low (0)
4. 0.5 = equilibrium
5. Sobre 0.5 = Premium | Bajo 0.5 = Discount

## Skills Relacionadas
- ict-pd-array (usa el Dealing Range para las zonas)
- ict-buy-sell-liquidity (el High/Low del DR son ERL)
- ict-internal-external-range-liquidity (IRL/ERL dentro del DR)
- ict-ote (OTE usa el Fibonacci del Dealing Range)
