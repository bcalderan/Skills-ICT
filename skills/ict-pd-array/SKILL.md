---
name: ict-pd-array
description: >
  Usar cuando se necesite identificar zonas Premium y Discount del mercado
  usando Fibonacci ICT, o como base para cualquier análisis de PD-Arrays
  (Order Block, FVG, Breaker Block, Balanced Price Range, etc.)
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 21-23)
version: 1.0
dependencies: []
---

# ICT PD-Array (Premium and Discount Arrangement)

## Definición
ICT PD-Array (Premium and Discount Arrangement) es un checklist para
determinar los puntos de entrada óptimos en el mercado. Los traders usan
los PD-Arrays para encontrar el precio óptimo para comprar (en descuento)
y vender (en premium).

## Fibonacci ICT para PD-Array
Usar la herramienta Fibonacci con los siguientes inputs:
- (I) 1 → Start (Punto de inicio)
- (II) 0.5 → Equilibrium (Nivel 50%)
- (III) 0 → End (Punto final)

Plotear el Fibonacci desde un High establecido hacia un Low establecido.

### Zona Premium
Área SOBRE el nivel 0.5 del Fibonacci (por encima del equilibrio).
→ Zona óptima para VENDER.

### Zona Discount
Área BAJO el nivel 0.5 del Fibonacci (por debajo del equilibrio).
→ Zona óptima para COMPRAR.

## Lista de los 9 PD-Arrays del Sistema ICT
1. ICT Order Block → ver skill: `ict-order-block`
2. ICT Breaker Block → ver skill: `ict-breaker-block`
3. ICT Fair Value Gap → ver skill: `ict-fair-value-gap`
4. ICT Inverse Fair Value Gap → ver skill: `ict-inverse-fvg`
5. ICT Implied Fair Value Gap → ver skill: `ict-implied-fvg`
6. ICT Balanced Price Range (BPR) → ver skill: `ict-balanced-price-range`
7. ICT Rejection Block → ver skill: `ict-rejection-block`
8. ICT Vacuum Block → ver skill: `ict-vacuum-block`
9. ICT Mitigation Block → ver skill: `ict-mitigation-block`

## Regla de Uso
- Comprador: siempre busca entrar en zona DISCOUNT (bajo el 0.5 Fib)
- Vendedor: siempre busca entrar en zona PREMIUM (sobre el 0.5 Fib)

## Skills Relacionadas
- ict-order-block, ict-fair-value-gap, ict-breaker-block
- ict-daily-bias (para dirección del día)
- ict-market-structure-shift (para confirmar estructura)
