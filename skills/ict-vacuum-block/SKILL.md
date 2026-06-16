---
name: ict-vacuum-block
description: >
  Usar cuando se necesite identificar Vacuum Blocks — gaps de liquidez
  creados por eventos de alta volatilidad (FOMC, NFP, guerra, apertura
  de sesión). Precio tiende a regresar para "rellenar" estos gaps.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 48-51)
version: 1.0
dependencies: []
---

# ICT Vacuum Block

## Definición
ICT Vacuum Block es un gap creado en el precio por un evento de ALTA
VOLATILIDAD: FOMC, NFP, evento geopolítico (guerra), o por apertura de
sesión semanal/diaria. Se llama "vacuum" por el vacío de liquidez —
ningún trader pudo ejecutar en ese gap durante el evento.

## Causa
- Precio ABRE arriba o abajo del precio de mercado dejando un gap
- No hay actividad de trading en ese gap (vacío de liquidez)
- El gap representa un desequilibrio que el mercado debe balancear

## VARIANTE I: Bullish Vacuum Block
- Precio abre SOBRE el precio de mercado actual dejando gap hacia arriba
- Causado por evento bullish de alta volatilidad
- Indica strong uptrend
- Precio tiende a REGRESAR a rellenar el vacuum antes de continuar

## VARIANTE II: Bearish Vacuum Block
- Precio abre BAJO el precio de mercado actual dejando gap hacia abajo
- Causado por evento bearish de alta volatilidad
- Precio tiende a regresar a rellenar el vacuum

## Comportamiento típico
El precio mayormente RELLENA estos gaps y luego continúa en la
dirección del gap original.

## Checklist de Setup
- [ ] Identificar evento de alta volatilidad (FOMC, NFP, apertura, evento geo)
- [ ] Confirmar gap visible entre precio de cierre y precio de apertura
- [ ] Marcar el rango del gap (vacío sin trading)
- [ ] Esperar que precio regrese al gap (vacuum) para entrada
- [ ] Verificar dirección con → skill: `ict-daily-bias`

## Skills Relacionadas
- ict-daily-bias (dirección del día para confirmar el trade)
- ict-pd-array (zona de Premium/Discount donde está el vacuum)
- ict-liquidity-void (concepto similar pero diferente causa)

## Notas
- Diferencia con Liquidity Void: el Vacuum Block es causado por EVENTO
  específico de volatilidad; el Liquidity Void es por ausencia de buyers/sellers
- Ocurre frecuentemente en el gap del Sunday Open (apertura de semana)
