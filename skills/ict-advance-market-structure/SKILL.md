---
name: ict-advance-market-structure
description: >
  Usar cuando se necesite clasificar swings de mercado como Short Term
  High/Low (STH/STL), Intermediate Term High/Low (ITH/ITL) y Long Term
  High/Low (LTH/LTL) para el análisis de estructura avanzado ICT.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 101-108)
version: 1.0
dependencies: [ict-market-structure-shift]
---

# ICT Advanced Market Structure — STH/ITH/LTH & STL/ITL/LTL

## Concepto Base — Market Structure
Market Structure = framework del mercado en cualquier momento dado.
Proporciona insight sobre comportamiento, condición y flujo actual.

## Tipos de Market Structure
- Bullish: precios subiendo → Higher Long-Term Highs + Higher Long-Term Lows
- Bearish: precios bajando → Lower Long-Term Lows + Lower Long-Term Highs
- Sideways: precio en rango → Equal Highs + Equal Lows

---

## SHORT TERM HIGH (STH)
Un Swing High de 3 velas donde:
- El HIGH de la vela CENTRAL (2da) es MAYOR que el high de vela 1 (izquierda)
  Y mayor que el high de vela 3 (derecha)

## INTERMEDIATE TERM HIGH (ITH)
Un Short Term High con:
- Un STH menor en su LADO IZQUIERDO
- Un STH menor en su LADO DERECHO
→ El ITH está "en el medio" como el más alto de los tres STHs

## LONG TERM HIGH (LTH)
Un Intermediate Term High con:
- Un ITH menor en su lado IZQUIERDO
- Un ITH menor en su lado DERECHO
→ Es el ITH más alto con ITHs menores a ambos lados
→ Típicamente forma en HTF PD Array tras reacción de precio

**En Bullish Structure:** precio hace LTHs más altos y LTLs más altos.
Si precio viola el LTL reciente → estructura DEJA de ser bullish.

---

## SHORT TERM LOW (STL)
Un Swing Low de 3 velas donde:
- El LOW de la vela CENTRAL (2da) es MENOR que el low de vela 1 (izquierda)
  Y menor que el low de vela 3 (derecha)

## INTERMEDIATE TERM LOW (ITL)
Un Short Term Low con:
- Un STL mayor en su lado IZQUIERDO
- Un STL mayor en su lado DERECHO
→ El ITL está en el medio como el más bajo de los tres STLs

## LONG TERM LOW (LTL)
Un Intermediate Term Low con:
- Un ITL mayor en su lado IZQUIERDO
- Un ITL mayor en su lado DERECHO
→ El ITL más bajo con ITLs mayores a ambos lados
→ Forma en HTF PD Array

**En Bearish Structure:** precio hace LTLs más bajos y LTHs más bajos.
Si precio viola el LTH reciente → estructura DEJA de ser bearish.

---

## Checklist de Identificación
- [ ] Identificar Swing Highs/Lows de 3 velas → STH/STL
- [ ] Para ITH: verificar STH con STHs menores a ambos lados
- [ ] Para LTH: verificar ITH con ITHs menores a ambos lados
- [ ] Mismo proceso para STL/ITL/LTL
- [ ] Clasificar la estructura actual: Bullish/Bearish/Sideways
- [ ] Verificar si LTH/LTL reciente fue violado → cambio de estructura

## Skills Relacionadas
- ict-market-structure-shift (ruptura de STH/STL señala MSS)
- ict-weekly-profiles (usa LTH/LTL para contexto semanal)
- ict-daily-bias (usa ITH/ITL para bias diario)
- ict-market-maker-model (usa LTH/LTL como targets)
