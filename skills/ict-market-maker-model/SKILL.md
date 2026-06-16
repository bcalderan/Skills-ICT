---
name: ict-market-maker-model
description: >
  Usar cuando se necesite identificar el Market Maker Buy Model (blueprint
  alcista de entrega) o Market Maker Sell Model (blueprint bajista) para
  entender la mecánica completa de cómo el smart money mueve el precio.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 110-113)
version: 1.0
dependencies: [ict-pd-array, ict-liquidity-sweep, ict-market-structure-shift, ict-advance-market-structure, ict-daily-bias]
---

# ICT Market Maker Buy & Sell Model

## MARKET MAKER BUY MODEL (MMBM)

### Definición
Blueprint de la entrega de precio desde un PD Array BULLISH hasta
un PD Array BEARISH en estructura alcista.

### Condiciones Previas (Verificar antes):
1. Market structure del HTF debe ser BULLISH → skill: `ict-advance-market-structure`
2. Next draw on liquidity o Daily Bias apuntando HACIA ARRIBA → skill: `ict-daily-bias`
3. Debe haber un SELL PROGRAM en el TF menor PREVIO al HTF PD Array

### 4 Componentes del MMBM:
**(I) Original Consolidation**
- Rango consolidado entre dos límites de precio

**(II) Engineering Liquidity**
- Movimiento al SELL-SIDE haciendo Lower Highs
- Estos lower highs actúan como liquidez cuando precio va al buy-side

**(III) Smart Money Reversal**
- Reversión del sell-side al buy-side cuando precio alcanza el HTF PD Array bullish

**(IV) Liquidity Hunt**
- Barrida de old highs formados durante Engineering Liquidity
- Y finalmente barrida del área de Original Consolidation

### Cómo Operar el MMBM:
1. Confirmar bullish order flow y next draw on liquidity upside en HTF
2. Esperar sell program en TF menor para que precio llegue al bullish PD Array
3. Cuando precio llega al bullish PD Array del HTF: esperar confirmaciones bullish
   - MSS → skill: `ict-market-structure-shift`
4. Ejecutar BUY trade en cualquier FVG cuando precio retrace bajo el MSS level
   → skill: `ict-fair-value-gap`

---

## MARKET MAKER SELL MODEL (MMSM)

### Definición
Blueprint de la entrega de precio desde un PD Array BEARISH hasta
un PD Array BULLISH en estructura bajista.

### Condiciones Previas:
1. Market structure del HTF debe ser BEARISH → skill: `ict-advance-market-structure`
2. Next draw on liquidity o Daily Bias apuntando HACIA ABAJO → skill: `ict-daily-bias`
3. Debe haber un BUY PROGRAM en el TF menor previo al HTF PD Array

### 4 Componentes del MMSM:
**(I) Original Consolidation:** rango consolidado

**(II) Engineering Liquidity:** movimiento al BUY-SIDE haciendo Higher Lows
(actúan como liquidez cuando precio va al sell-side)

**(III) Smart Money Reversal:** reversión del buy-side al sell-side cuando
precio alcanza el HTF Bearish PD Array

**(IV) Liquidity Hunt:** barrida de old lows formados durante Engineering
Liquidity y del área de Original Consolidation

### Cómo Operar el MMSM:
1. Confirmar bearish market structure y draw on liquidity downside en HTF
2. Esperar buy program en TF menor para que precio llegue al bearish PD Array
3. Cuando precio llega: esperar MSS bearish → skill: `ict-market-structure-shift`
4. Ejecutar SELL trade en cualquier FVG cuando precio retrace SOBRE el MSS level
   → skill: `ict-fair-value-gap`

---

## Checklist MMBM
- [ ] Confirmar HTF bullish structure → skill: `ict-advance-market-structure`
- [ ] Confirmar Daily Bias bullish o draw on liquidity upside → skill: `ict-daily-bias`
- [ ] Identificar sell program en TF menor previo al bullish PD Array
- [ ] Esperar que precio llegue al HTF Bullish PD Array → skill: `ict-pd-array`
- [ ] Buscar MSS bullish en TF menor → skill: `ict-market-structure-shift`
- [ ] Ejecutar BUY en FVG del rally inicial → skill: `ict-fair-value-gap`

## Checklist MMSM
- [ ] Confirmar HTF bearish structure → skill: `ict-advance-market-structure`
- [ ] Confirmar Daily Bias bearish o draw on liquidity downside → skill: `ict-daily-bias`
- [ ] Identificar buy program en TF menor previo al bearish PD Array
- [ ] Esperar que precio llegue al HTF Bearish PD Array → skill: `ict-pd-array`
- [ ] Buscar MSS bearish en TF menor → skill: `ict-market-structure-shift`
- [ ] Ejecutar SELL en FVG del movimiento bajista inicial → skill: `ict-fair-value-gap`

## Skills Relacionadas
- ict-advance-market-structure (estructura del HTF)
- ict-daily-bias (dirección del modelo)
- ict-pd-array (PD Arrays del modelo)
- ict-liquidity-sweep (Liquidity Hunt component)
- ict-market-structure-shift (confirmación de entrada)
- ict-fair-value-gap (zona de entrada en el modelo)
