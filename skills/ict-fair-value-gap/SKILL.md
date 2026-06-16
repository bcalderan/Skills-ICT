---
name: ict-fair-value-gap
description: >
  Usar cuando se necesite identificar Fair Value Gaps (FVGs), estructuras
  de tres velas que muestran desequilibrio de precio donde el mercado
  tiende a regresar para "rellenar" el gap.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 33-36)
version: 1.0
dependencies: []
---

# ICT Fair Value Gap (FVG)

## Definición
ICT Fair Value Gap es una estructura de 3 velas que indica un gap
entre el HIGH de la 1ra vela y el LOW de la 3ra vela. El gap existe porque
el precio no retrocedió en esa área, dejándola "abierta".

## Cómo Identificar un FVG
1. Buscar una VELA GRANDE con el mayor body range (vela del medio)
2. Marcar el HIGH de la vela PREVIA a la vela grande
3. Marcar el LOW de la vela SIGUIENTE a la vela grande
4. El gap visible entre esos dos niveles = ICT Fair Value Gap

## VARIANTE I: Bullish Fair Value Gap
Aparece durante una tendencia ALCISTA en un patrón de 3 velas.
- La vela del medio tiene un body grande
- Gap entre el HIGH de la 1ra vela y el LOW de la 3ra vela
- En uptrend: actúa como SOPORTE fuerte
- El precio tiende a REGRESAR a rellenar el gap antes de continuar subiendo

## VARIANTE II: Bearish Fair Value Gap
Aparece durante una tendencia BAJISTA en un patrón de 3 velas.
- La vela del medio tiene un body grande
- Gap entre el LOW de la 1ra vela y el HIGH de la 3ra vela
- En downtrend: actúa como RESISTENCIA fuerte
- El precio tiende a regresar a rellenar el gap antes de continuar bajando

## Términos Asociados
- BISI (Buy-side Imbalance, Sell-side Inefficiency): FVG UP-CLOSED → ver skill: `ict-sibi-bisi`
- SIBI (Sell-side Imbalance, Buy-side Inefficiency): FVG DOWN-CLOSED → ver skill: `ict-sibi-bisi`
- Consequent Encroachment (CE): nivel del 50% del FVG → ver skill: `ict-consequent-encroachment`

## Checklist de Setup
- [ ] Identificar vela grande con mayor body range (vela del medio)
- [ ] Marcar HIGH de vela 1 (previa)
- [ ] Marcar LOW de vela 3 (posterior)
- [ ] Verificar gap visible entre ambos niveles
- [ ] Identificar si es bullish (gap hacia arriba) o bearish (gap hacia abajo)
- [ ] Verificar que el FVG está en zona Premium/Discount → skill: `ict-pd-array`
- [ ] Esperar que precio regrese al FVG para entrada

## Skills Relacionadas
- ict-pd-array (zona donde está el FVG)
- ict-inverse-fvg (cuando el FVG falla)
- ict-implied-fvg (FVG oculto)
- ict-balanced-price-range (dos FVGs que se solapan)
- ict-sibi-bisi (clasificación del FVG según dirección)
- ict-consequent-encroachment (nivel 50% del FVG)
- ict-silver-bullet (estrategia basada en FVG)

## Notas
- Interna Range Liquidity = Fair Value Gap → ver skill: `ict-internal-external-range-liquidity`
- Los FVGs más importantes están cerca de Order Blocks
- Si precio viola un FVG → se convierte en Inverse FVG
