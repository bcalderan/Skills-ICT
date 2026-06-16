---
name: ict-internal-external-range-liquidity
description: >
  Usar cuando se necesite identificar IRL (Internal Range Liquidity = FVG
  dentro del dealing range) y ERL (External Range Liquidity = swing highs/lows
  fuera del dealing range). El precio cicla entre IRL y ERL.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 64-67)
version: 1.0
dependencies: [ict-buy-sell-liquidity, ict-fair-value-gap]
---

# ICT Internal & External Range Liquidity (IRL / ERL)

## Concepto: ICT Dealing Range
El Dealing Range es el área entre:
- Un Swing High ESTABLECIDO (que tomó liquidez de un old high)
- Un Swing Low ESTABLECIDO (que tomó liquidez de un old low)

## Internal Range Liquidity (IRL)
Lo que está DENTRO del ICT Dealing Range.
**Solo el Fair Value Gap es IRL** → skill: `ict-fair-value-gap`

**¿Por qué SOLO el FVG?**
El FVG es una formación de 3 velas que deja un área donde precio
NO se solapó. El high y low de las velas que forman el FVG son
un swing low establecido → nivel de liquidez en TF menor.
Cuando precio regresa a balancear el FVG, barre la liquidez de TF menor.
Por eso el FVG = ICT Internal Range Liquidity.

## External Range Liquidity (ERL)
Los Swing Highs y Swing Lows del ICT Dealing Range:
- HIGH del Dealing Range = Buy Side Liquidity (buy stops sobre el high)
  → skill: `ict-buy-sell-liquidity`
- LOW del Dealing Range = Sell Side Liquidity (sell stops bajo el low)
  → skill: `ict-buy-sell-liquidity`

## Ciclo del Precio: ERL → IRL → ERL
Precio CICLA constantemente entre external e internal liquidity:
1. Precio toma ERL (barre el swing high/low del dealing range)
2. Precio se mueve hacia IRL (balancea el FVG dentro del range)
3. Precio toma el otro ERL (nuevo swing high o low)
4. El ciclo se repite

→ ver skill: `ict-erl-to-irl-move` para la mecánica completa

## Checklist
- [ ] Identificar el ICT Dealing Range (swing high y swing low establecidos)
- [ ] Marcar ERL: swing high del dealing range → BSL
- [ ] Marcar ERL: swing low del dealing range → SSL
- [ ] Identificar IRL: FVGs dentro del dealing range → skill: `ict-fair-value-gap`
- [ ] Determinar si precio viene de tomar ERL → anticipa movimiento hacia IRL
- [ ] Determinar si precio viene de tomar IRL → anticipa movimiento hacia ERL

## Skills Relacionadas
- ict-fair-value-gap (único IRL válido)
- ict-buy-sell-liquidity (ERL = BSL/SSL)
- ict-erl-to-irl-move (dinámica del ciclo)
- ict-daily-bias (dirección del ciclo ERL/IRL)

## Notas
- Solo el FVG cuenta como IRL — no las Order Blocks ni Highs/Lows menores
- El Dealing Range se define por el swing más reciente que tomó liquidez
