---
name: ict-liquidity-void
description: >
  Usar cuando se necesite identificar Liquidity Voids — zonas de ausencia
  de liquidez creadas cuando precio rompe una consolidación y se mueve
  unidireccionalmente sin retroceso ni solapamiento de mechas.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 69)
version: 1.0
dependencies: []
---

# ICT Liquidity Void

## Definición
"Void" = ausencia. ICT Liquidity Void = ausencia de compradores
o vendedores en el mercado.

## Cómo se Forma
Cuando precio rompe una fase de consolidación y se mueve FUERTEMENTE
en una dirección SIN:
- Retroceso
- Mechas dentro del rango de velas anteriores (sin solapamiento)

El desequilibrio creado por las velas = ICT Liquidity Void

## Diferencia con FVG
- FVG: gap entre high de vela 1 y low de vela 3 (3 velas específicas)
- Liquidity Void: ausencia de solapamiento en un movimiento más amplio
  (puede ser múltiples velas)
- Ambos representan desequilibrio que el mercado tiende a rellenar

## Comportamiento
El precio tiende a REGRESAR a rellenar la Liquidity Void.
Es similar al concepto de Vacuum Block pero sin un evento específico como causa.

## Identificación
1. Buscar breakout de consolidación con velas fuertes
2. Verificar que NO hay solapamiento entre velas (sin mechas en range anterior)
3. La zona sin solapamiento = Liquidity Void
4. Esperar que precio regrese a esa zona

## Skills Relacionadas
- ict-fair-value-gap (concepto similar, más específico)
- ict-vacuum-block (ausencia de liquidez por evento específico)
- ict-hrlr-lrlr (LRLR moves crean Liquidity Voids)
- ict-displacement (movimiento que crea el void)
