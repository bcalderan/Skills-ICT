---
name: ict-daily-bias
description: >
  Usar cuando se necesite determinar el sesgo direccional del día
  (bullish o bearish). Se basa en el Market Structure Shift más reciente
  en el gráfico diario y define las condiciones exactas para ejecutar
  trades alineados con ese bias.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 90-93)
version: 1.0
dependencies: [ict-market-structure-shift, ict-pd-array]
---

# ICT Daily Bias

## Definición
ICT Daily Bias es la dirección ANTICIPADA del precio para el día, que
ayuda a identificar y ejecutar oportunidades de trading.

## Cómo Encontrar el Daily Bias
1. Examinar el GRÁFICO DIARIO del activo
2. Buscar el MSS más reciente en cualquier dirección
   → skill: `ict-market-structure-shift`
3. Usar SOLO el timeframe de 1 día para esta determinación

---

## Bullish Daily Bias
Si precio ha shifteado estructura al BUY-SIDE recientemente → BULLISH BIAS

### Pasos para Operar el Bullish Bias:
1. Encontrar la Discount Zone o usar el ICT OTE Pattern sweet-spot
   → skill: `ict-pd-array` y `ict-ote`
2. ESPERAR que precio retroceda al ICT PD Array en zona Discount
   o al OTE sweet spot
3. IMPORTANTE: mientras retrocede, precio NO debe shiftear estructura
   al sell-side
4. Cuando precio alcanza el ICT Discount Area o área OTE:
   - Buscar confirmación de MSS al upside en TF menor
   - No usar TF menor a 15 minutos para confirmación
5. Mayor el TF de confirmación → más válida la confirmación

---

## Bearish Daily Bias
Si precio ha shifteado estructura al SELL-SIDE recientemente → BEARISH BIAS

### Pasos para Operar el Bearish Bias:
1. Identificar la Premium Zone o usar ICT OTE Pattern sweet-spot
2. ESPERAR que precio retroceda al ICT PD Array en zona Premium
3. IMPORTANTE: mientras retrocede, precio NO debe shiftear al buy-side
4. Cuando precio alcanza el ICT Premium Area o OTE:
   - Buscar confirmación de MSS al downside en TF menor
   - No usar TF menor a 15 minutos
5. Mayor TF de confirmación → más válida la confirmación

---

## Checklist Completo de Daily Bias
- [ ] Abrir el Daily Chart (1D timeframe)
- [ ] Identificar el MSS más reciente → skill: `ict-market-structure-shift`
- [ ] Determinar: MSS al upside → Bullish Bias / MSS al downside → Bearish Bias
- [ ] Para Bullish: identificar zona Discount → skill: `ict-pd-array`
- [ ] Para Bearish: identificar zona Premium → skill: `ict-pd-array`
- [ ] Esperar retroceso al PD Array SIN que estructura cambie en contra
- [ ] Buscar confirmación MSS en TF menor (mínimo 15min) → skill: `ict-market-structure-shift`
- [ ] Entrar con bias confirmado

## Skills Relacionadas
- ict-market-structure-shift (base del daily bias)
- ict-pd-array (zonas Premium/Discount para entrada)
- ict-ote (OTE sweet-spot alternativo)
- ict-weekly-profiles (contexto semanal del daily bias)
- ict-intraday-profiles (profiles dependen del daily bias)
- ict-kill-zones (sesiones donde operar el daily bias)
