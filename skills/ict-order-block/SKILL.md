---
name: ict-order-block
description: >
  Usar cuando se necesite identificar Order Blocks bullish o bearish en el
  gráfico. Son áreas de órdenes institucionales que señalan reversal o
  continuación fuerte de precio.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 24-28)
version: 1.0
dependencies: [ict-market-structure-shift]
---

# ICT Order Block

## Definición
ICT Order Block es un área en el gráfico de precios que indica órdenes
institucionales masivas y señala un reversal fuerte o continuación del precio.

## VARIANTE I: Bullish Order Block
La ÚLTIMA vela bearish ANTES del movimiento impulso bullish.
Estructura típica: 2 velas (primera bearish, segunda bullish).

### Reglas de Identificación — Bullish OB:
1. Segunda vela (bullish) debe tomar el LOW de la vela bearish anterior
   → Precio debe ir BAJO el mínimo de la vela bearish previa
2. Segunda vela (bullish) debe CERRAR SOBRE el HIGH de la vela bearish
3. Debe haber IMBALANCE (FVG) en timeframe menor dentro de la zona OB
4. Debe haber Market Structure Shift en timeframe menor
5. La segunda vela debe ENGULFAR completamente la primera (body-to-body y wick-to-wick)

**Nota 2024:** ICT menciona que todas las velas bearish consecutivas antes
del movimiento bullish son el OB, pero la ÚLTIMA bearish es la más sensible
y es el OB preferido.

## VARIANTE II: Bearish Order Block
La ÚLTIMA vela bullish ANTES del movimiento impulso bearish.

### Reglas de Identificación — Bearish OB:
1. Segunda vela (bearish) debe tomar el HIGH de la vela bullish anterior
   → Precio debe ir SOBRE el máximo de la vela bullish previa
2. Segunda vela (bearish) debe CERRAR BAJO el LOW de la vela bullish
3. Debe haber IMBALANCE en timeframe menor dentro de la zona OB
4. Debe haber ICT Market Structure Shift en timeframe menor
5. La segunda vela debe ENGULFAR completamente la primera

## Checklist de Setup Completo
- [ ] Identificar el movimiento impulso (bullish o bearish)
- [ ] Marcar la última vela opuesta al impulso como OB
- [ ] Verificar que segunda vela tomó el high/low de la primera
- [ ] Verificar que segunda vela cerró más allá del high/low de la primera
- [ ] Confirmar imbalance en TF menor → usar skill: `ict-fair-value-gap`
- [ ] Confirmar Market Structure Shift en TF menor → usar skill: `ict-market-structure-shift`
- [ ] Verificar que el OB está en zona Premium (bearish OB) o Discount (bullish OB) → usar skill: `ict-pd-array`

## Skills Relacionadas
- ict-pd-array (para zona Premium/Discount)
- ict-market-structure-shift (confirmación TF menor)
- ict-fair-value-gap (imbalance dentro del OB)
- ict-breaker-block (cuando el OB falla)
- ict-daily-bias (para dirección del día)

## Notas
- La zona válida del Order Block es entre el open y close de la vela
- Si el OB falla (precio lo rompe), se convierte en Breaker Block
- Timeframe mínimo para confirmación MSS: no menor a 15 minutos
