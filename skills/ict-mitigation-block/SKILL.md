---
name: ict-mitigation-block
description: >
  Usar cuando precio fallé en continuar la tendencia (falla en HH o LL),
  señalando un Mitigation Block — zona de reversal donde precio regresa
  para "mitigar" órdenes no ejecutadas.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 52-56)
version: 1.0
dependencies: [ict-market-structure-shift, ict-order-block, ict-breaker-block, ict-buy-sell-liquidity]
---

# ICT Mitigation Block

## Definición
Mitigation Block en ICT es un patrón de REVERSAL indicado por la FALLA
del precio en marcar un nuevo Higher High (HH) o Lower Low (LL).
Es un movimiento de precio que FALLÓ en continuar la tendencia actual
y falló en romper la estructura de mercado previa.

## Concepto Core
"Mitigación" = precio retrocede para vender los rallies de corto plazo
en tendencia bearish (o comprar los dips en tendencia bullish).
→ Vender retracements (short-term rallies en bearish trend)

## VARIANTE I: Bearish Mitigation Block
Se forma al FINAL de una tendencia BULLISH cuando precio alcanza
una referencia institucional bearish fuerte:
- Bearish Order Block → skill: `ict-order-block`
- Breaker Block → skill: `ict-breaker-block`
- Buy Side Liquidity de TF mayor tomada → skill: `ict-buy-sell-liquidity`

### Secuencia de eventos — Bearish Mitigation Block:
1. Precio hace un Higher High (HH)
2. Retrocede formando un Higher Low (HL)
3. El Higher Low FALLA en producir un nuevo HH → hace un LOWER HIGH
4. Precio cae y ROMPE el Higher Low anterior (BOS — Break of Structure)
5. La zona desde el swing low roto (punto A) hasta el lower swing high (punto B) = BEARISH MITIGATION BLOCK
6. La ÚLTIMA vela DOWN-CLOSE antes del rally = el MB más reactivo

**Confirmación:** MSS al downside → skill: `ict-market-structure-shift`

## VARIANTE II: Bullish Mitigation Block
Se forma al FINAL de una tendencia BEARISH cuando precio alcanza
referencia institucional bullish fuerte.

### Secuencia de eventos — Bullish Mitigation Block:
1. Precio hace un Lower Low (LL)
2. Retrocede formando un Lower High (LH)
3. El Lower High FALLA en producir un nuevo LL → hace un HIGHER LOW
4. Precio sube y ROMPE el Lower High anterior (BOS)
5. La zona desde el swing high roto (punto A) hasta el higher swing low (punto B) = BULLISH MITIGATION BLOCK
6. La ÚLTIMA vela UP-CLOSE en el Lower High = el MB más reactivo

## Checklist de Setup
- [ ] Identificar tendencia actual (bullish o bearish)
- [ ] Confirmar que precio alcanzó referencia institucional (OB/BB/Liquidity)
- [ ] Verificar falla en nuevo HH (bearish MB) o nuevo LL (bullish MB)
- [ ] Confirmar Break of Structure (BOS) → skill: `ict-market-structure-shift`
- [ ] Marcar zona del Mitigation Block (desde punto A hasta punto B)
- [ ] Identificar la última vela reactiva (más sensible) dentro del MB
- [ ] Esperar retrace al MB para entrada

## Skills Relacionadas
- ict-market-structure-shift (BOS que confirma el MB)
- ict-order-block (referencia institucional donde inicia la reversión)
- ict-breaker-block (otra referencia institucional posible)
- ict-buy-sell-liquidity (liquidity tomada que inicia el proceso)
- ict-pd-array (zona Premium/Discount del MB)

## Notas
- La ÚLTIMA vela en la dirección del movimiento fallido es el MB más sensible
- Punto A = swing low/high que fue roto
- Punto B = lower high / higher low formado después del BOS
