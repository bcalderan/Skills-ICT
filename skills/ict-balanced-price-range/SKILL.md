---
name: ict-balanced-price-range
description: >
  Usar cuando dos Fair Value Gaps opuestos (bullish y bearish) se solapan
  horizontalmente, creando un Balanced Price Range (BPR) — zona de
  alta confluencia como soporte/resistencia.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 43-44)
version: 1.0
dependencies: [ict-fair-value-gap]
---

# ICT Balanced Price Range (BPR)

## Definición
El Balanced Price Range (BPR) es el área en el gráfico donde DOS
FAIR VALUE GAPS OPUESTOS se SOLAPAN.

## Cómo Identificar el BPR
1. Marcar un FVG en el sell-side del precio (bearish FVG)
   → usar skill: `ict-fair-value-gap`
2. Marcar otro FVG en el buy-side del precio (bullish FVG)
   → usar skill: `ict-fair-value-gap`
3. Ambos FVGs deben ser horizontalmente OPUESTOS entre sí
4. La zona donde AMBOS FVGs se SOLAPAN = ICT Balanced Price Range

## Importancia
- El BPR es una zona de alta confluencia
- Representa equilibrio entre buyers y sellers
- Precio tiende a reaccionar fuertemente en esta zona
- Es más poderoso que un FVG individual

## Checklist de Setup
- [ ] Identificar FVG bullish → skill: `ict-fair-value-gap`
- [ ] Identificar FVG bearish → skill: `ict-fair-value-gap`
- [ ] Verificar que ambos FVGs son horizontalmente opuestos
- [ ] Marcar la zona de solapamiento como BPR
- [ ] Verificar contexto del BPR con → skill: `ict-pd-array`

## Skills Relacionadas
- ict-fair-value-gap (dos FVGs que forman el BPR)
- ict-pd-array (zona de Premium/Discount del BPR)

## Notas
- El BPR requiere DOS FVGs opuestos — no uno solo
- La zona exacta del BPR es el OVERLAP entre los dos FVGs
- Mayor la zona de solapamiento = mayor confluencia
