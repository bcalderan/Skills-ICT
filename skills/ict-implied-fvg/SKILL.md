---
name: ict-implied-fvg
description: >
  Usar cuando se necesite identificar un Implied Fair Value Gap — un FVG
  oculto que el algoritmo usa para re-pricear. Se forma con velas grandes
  donde las mechas se solapan sin dejar gap visual.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 39-42)
version: 1.0
dependencies: [ict-fair-value-gap]
---

# ICT Implied Fair Value Gap

## Definición
El ICT Implied Fair Value Gap NO es un FVG típico. Es un FVG OCULTO
que el algoritmo usa para re-pricear y balancear la entrega de precio.
Se forma cuando precio cae/sube con velas grandes cuyas MECHAS se
solapan entre sí sin dejar gap visual.

## Diferencia con FVG Normal
- FVG normal: gap VISIBLE entre high de vela 1 y low de vela 3
- Implied FVG: NO hay gap visual — las mechas de las velas se SOLAPAN
  pero existe un FVG "implícito" que el algoritmo reconoce

## VARIANTE I: Bullish Implied FVG
Buscar una vela bullish de body grande cuyo body está solapado
por las mechas de las velas anterior y posterior.

**Cómo identificar:**
1. Buscar vela bullish grande (body grande)
2. Verificar que el body está solapado por mechas de velas 1 y 3
3. Usar Fibonacci → medir el CE (50%) de la mecha SUPERIOR de vela 1
4. Usar Fibonacci → medir el CE (50%) de la mecha INFERIOR de vela 3
5. La zona entre esos dos CEs = Bullish Implied FVG

## VARIANTE II: Bearish Implied FVG
Buscar una vela bearish grande cuyo body está solapado por las mechas.

**Cómo identificar:**
1. Buscar vela bearish grande (body grande)
2. Verificar que el body está solapado por mechas de velas 1 y 3
3. Usar Fibonacci → medir CE (50%) de la mecha INFERIOR de vela 1
4. Usar Fibonacci → medir CE (50%) de la mecha SUPERIOR de vela 3
5. La zona entre esos dos CEs = Bearish Implied FVG

## Checklist de Setup
- [ ] Identificar movimiento de displacement con velas grandes
- [ ] Buscar vela central con body solapado por mechas de velas adyacentes
- [ ] Aplicar Fibonacci a mechas de velas 1 y 3 (CE al 50%)
- [ ] Marcar zona del Implied FVG
- [ ] Verificar contexto con skill: `ict-pd-array`

## Skills Relacionadas
- ict-fair-value-gap (concepto base)
- ict-consequent-encroachment (CE = 50% usado para identificarlo)
- ict-pd-array (zona de Premium/Discount)

## Notas
- El Implied FVG es un concepto avanzado del algoritmo IPDA
- Menos visible que el FVG estándar pero igual de válido para el algoritmo
