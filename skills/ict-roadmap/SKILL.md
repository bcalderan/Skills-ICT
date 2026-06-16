---
name: ict-roadmap
description: >
  Meta-skill del sistema ICT completo. Usar cuando se necesite orientación
  sobre qué concepto ICT aplicar, en qué orden aprender los conceptos,
  o cómo conectar todos los skills ICT entre sí.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Páginas 14-19)
version: 1.0
dependencies: [all ict skills]
---

# ICT Learning Roadmap — Sistema Completo

## Phase 1 (Weeks 1-4): Core ICT Concepts
### PD-Arrays
- ict-pd-array → ict-order-block → ict-breaker-block
- ict-fair-value-gap → ict-inverse-fvg → ict-implied-fvg
- ict-balanced-price-range → ict-rejection-block
- ict-vacuum-block → ict-mitigation-block

### Liquidity Zones
- ict-buy-sell-liquidity → ict-liquidity-pool → ict-liquidity-void
- ict-liquidity-sweep → ict-hrlr-lrlr
- ict-internal-external-range-liquidity

## Phase 2 (Weeks 5-8): Market Profiles & Structure
- ict-market-structure-shift (base de todo)
- ict-advance-market-structure → ict-weekly-profiles
- ict-daily-bias → ict-intraday-profiles
- ict-market-maker-model → ict-judas-swing
- ict-erl-to-irl-move → ict-hrlr-to-lrlr-move

## Phase 3 (Weeks 9-12): Timing & Execution
- ict-kill-zones → ict-asian-range
- ict-macros → ict-silver-bullet
- ict-amd-pattern → ict-cisd → ict-turtle-soup
- ict-sibi-bisi → ict-consequent-encroachment
- ict-relative-equal-highs-lows → ict-displacement → ict-fractal → ict-ote
- ict-dealing-range

## Phase 4 (Weeks 13-16): Advanced Models & Risk
- ict-08am-model → ict-07am-model
- ict-risk-management

## Mapa de Dependencias (Simplificado)

```
ict-buy-sell-liquidity
         ↓
ict-liquidity-sweep
         ↓
ict-order-block → ict-breaker-block
         ↓
ict-market-structure-shift
         ↓
ict-daily-bias
         ↓
ict-intraday-profiles (+ ict-judas-swing + CBDR)
         ↓
ict-silver-bullet / ict-08am-model / ict-07am-model
```

## Flujo de Análisis ICT (Top-Down)
1. **HTF:** Weekly Chart → identificar Weekly Profile → skill: `ict-weekly-profiles`
2. **Daily:** Daily Bias (MSS en 1D) → skill: `ict-daily-bias`
3. **Sesión:** Kill Zone + Intraday Profile → skills: `ict-kill-zones`, `ict-intraday-profiles`
4. **Setup:** Identificar PD Array (OB/FVG/Breaker) → skills: PD-Array skills
5. **Entrada:** Confirmar MSS en LTF → skill: `ict-market-structure-shift`
6. **Ejecución:** Model (07am/08am/Silver Bullet) → strategy skills
7. **Riesgo:** Aplicar framework → skill: `ict-risk-management`
