# 🎯 ICT Skills Pack

43 skills de Claude Code que codifican el sistema completo de **Inner Circle Trader (ICT)**, basadas en *Practical ICT Strategies, 5th Edition* — Ayub Rana.

> ⚠️ **Disclaimer**: contenido **educativo / de referencia** sobre una metodología de análisis técnico. No es asesoría financiera ni recomendación de inversión. El trading conlleva riesgo de pérdida.

## Qué es esto

Cada skill es un `SKILL.md` con frontmatter (`name`, `description`, `source`, `version`, `dependencies`) que Claude Code activa automáticamente cuando una tarea menciona el concepto ICT correspondiente. Las skills se referencian entre sí formando un grafo de dependencias coherente.

## Instalación

Copia los directorios de skills al directorio de skills de Claude Code:

```bash
# macOS / Linux
cp -r skills/ict-* ~/.claude/skills/

# Windows (Git Bash)
cp -r skills/ict-* "$HOME/.claude/skills/"
```

(El plan original apuntaba a `/mnt/skills/user/`; en una instalación estándar el path real es `~/.claude/skills/`.)

## Las 43 skills por fase

| Fase | Tema | Skills |
|---|---|---|
| **1** | PD-Arrays | `ict-pd-array` · `ict-order-block` · `ict-breaker-block` · `ict-fair-value-gap` · `ict-inverse-fvg` · `ict-implied-fvg` · `ict-balanced-price-range` · `ict-rejection-block` · `ict-vacuum-block` · `ict-mitigation-block` |
| **2** | Liquidity Zones | `ict-buy-sell-liquidity` · `ict-hrlr-lrlr` · `ict-internal-external-range-liquidity` · `ict-liquidity-pool` · `ict-liquidity-void` · `ict-liquidity-sweep` |
| **3** | Market Structure & Essentials | `ict-market-structure-shift` · `ict-cisd` · `ict-advance-market-structure` · `ict-amd-pattern` · `ict-turtle-soup` |
| **4** | Market Profiles | `ict-weekly-profiles` · `ict-daily-bias` · `ict-intraday-profiles` · `ict-market-maker-model` · `ict-judas-swing` · `ict-erl-to-irl-move` · `ict-hrlr-to-lrlr-move` |
| **5** | Time & Price | `ict-asian-range` · `ict-macros` · `ict-silver-bullet` · `ict-kill-zones` |
| **6** | Advanced Concepts | `ict-sibi-bisi` · `ict-consequent-encroachment` · `ict-relative-equal-highs-lows` · `ict-displacement` · `ict-fractal` · `ict-ote` |
| **7** | Trading Models | `ict-08am-model` · `ict-07am-model` |
| **8** | Risk Management | `ict-risk-management` |
| **Bonus** | Soporte + Meta | `ict-dealing-range` · `ict-roadmap` |

Empieza por **`ict-roadmap`** — es el mapa del sistema y el orden de aprendizaje.

## Validación

- 43/43 `SKILL.md` con frontmatter completo
- 0 referencias colgantes — todos los cross-refs `ict-*` resuelven
- Arrays de `dependencies` válidos

## Fuente

*Practical ICT Strategies, 5th Edition* — Ayub Rana. Skills generadas como material de estudio estructurado del libro.
