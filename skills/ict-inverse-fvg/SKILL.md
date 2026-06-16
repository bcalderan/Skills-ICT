---
name: ict-inverse-fvg
description: >
  Usar cuando un Fair Value Gap ha sido violado por el precio, 
  convirtiéndose en Inverse FVG — la primera señal de cambio de
  momentum o dirección.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 37-38)
version: 1.0
dependencies: [ict-fair-value-gap]
---

# ICT Inverse Fair Value Gap (IFVG)

## Definición
Un Inverse Fair Value Gap se forma cuando un FVG FALLA en sostener
el precio y el precio lo traspasa (rompe el FVG). El IFVG señala el
PRIMER SHIFT en momentum del precio.

## Lógica
- Mientras precio se mueve en una dirección, RESPETA los FVGs
- Si un FVG es VIOLADO → actúa como IFVG
- El IFVG señala el primer cambio de momentum que puede resultar en:
  - Un retroceso corto, O
  - Un cambio de dirección mayor

## Identificación
1. Identificar un FVG válido → usar skill: `ict-fair-value-gap`
2. Verificar que precio atravesó el FVG completamente
3. El FVG violado se convierte en IFVG
4. El IFVG actúa como zona de resistencia (si era bullish FVG) 
   o soporte (si era bearish FVG) en dirección OPUESTA

## Uso en Estrategias
En el 07:00 AM Model: el IFVG MÁS CERCANO al stop-hunt es el
más sensible → ver skill: `ict-07am-model`
Entrada: al Consequent Encroachment (50%) del IFVG → skill: `ict-consequent-encroachment`

## Checklist de Setup
- [ ] Identificar FVG original → skill: `ict-fair-value-gap`
- [ ] Confirmar que precio violó completamente el FVG
- [ ] Marcar la zona del FVG como IFVG
- [ ] Identificar el IFVG más cercano al stop-hunt (el más sensible)
- [ ] Esperar precio retrace al CE del IFVG para entrada

## Skills Relacionadas
- ict-fair-value-gap (FVG original que falló)
- ict-consequent-encroachment (nivel 50% para entrada)
- ict-market-structure-shift (confirmar cambio previo)
- ict-07am-model (estrategia que usa IFVG como entrada)

## Notas
- El IFVG previo al stop-hunt es el que ICT usa en el modelo 2024
- Señala el PRIMER cambio de momentum — no necesariamente reversal completo
