---
name: ict-intraday-profiles
description: >
  Usar cuando se necesite identificar los 4 perfiles intradía ICT basados
  en la protracción de la sesión London (Normal o Delayed, Sell o Buy
  profile) para anticipar el high/low del día y cómo operarlo.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 94-100)
version: 1.0
dependencies: [ict-daily-bias, ict-judas-swing, ict-market-structure-shift, ict-pd-array]
---

# ICT Intraday Profiles

## Definición
ICT Intraday Profiles son frameworks conceptuales que describen patrones
típicos de precio durante un día de trading. Describen el daily high (en
sell day) y daily low (en buy day).

## Concepto Clave: CBDR (Central Bank Dealers Range)
- Rango desde 02:00 PM hasta 08:00 PM (New York local time)
- Medir height del CBDR con High y Low del rango
- ICT prefiere BODIES de velas (no mechas) para medir
- CBDR ideal: MENOS de 40 pips (preferiblemente 20-30 pips)
- CBDR mayor a 40 pips: no operar los perfiles (dejar que el precio actúe)

---

## PERFIL SELL (Bearish Day)

### (I) London Normal Protraction — Sell Profile
**Condiciones:**
1. Bearish directional bias para el día → skill: `ict-daily-bias`
2. CBDR < 40 pips
3. Asian range < 20-30 pips (07:00 PM - 04:00 AM NY time)
4. Precio SUBE después de 12:00 AM y antes de 02:00 AM (NY time)
5. Protracción (Judas Swing) ≤ 2-3 Standard Deviations del CBDR

**Cómo Operar:**
- Ver rally de precio justo después de 12:00 AM
- Entry puede formarse tan temprano como 01:00 AM o después de 02:00 AM
- Después de la protracción de London SOBRE el CBDR
- Esperar ICT MSS en TF menor (5-min o menor) → skill: `ict-market-structure-shift`
- SELL trade en Premium con stop loss SOBRE el London session high
- Take Profit: HTF draw on liquidity o Discount PD Array → skill: `ict-pd-array`

### (II) London Delayed Protraction — Sell Profile
- Esperar hasta que el rally de 02:00 AM ocurra
- Marcar el ICT Dealing Range reciente
- Encontrar Premium PD-arrays del dealing range → skill: `ict-pd-array`
- Cuando precio alcanza el Premium PD-Array: ir short
  (o esperar ICT MSS en TF menor para confirmación)
- Stop loss: SOBRE el high del ICT Dealing Range
- Take Profit: Discount PD-Arrays o Sell Side Liquidity

---

## PERFIL BUY (Bullish Day)

### (III) London Normal Protraction — Buy Profile
**Condiciones:**
1. Bullish directional bias → skill: `ict-daily-bias`
2. CBDR < 40 pips
3. Asian range: 20-30 pips
4. Precio DIP entre 12:00 AM y 02:00 AM (NY time)
5. Judas Swing Protraction ≤ 2-3 Standard Deviations del CBDR

**Cómo Operar:**
- Después de 12:00 AM precio debe caer (una pequeña subida previa es aceptable)
- Entry: tan temprano como 01:00 AM o después de 02:00 AM
- Después de que London session precio cae BAJO el CBDR
- Esperar MSS en TF menor (5-min) → skill: `ict-market-structure-shift`
- BUY trade en Discount con stop loss BAJO el London session low
- Take Profit: HTF liquidity pools o Premium PD-arrays → skill: `ict-pd-array`

### (IV) London Delayed Protraction — Buy Profile
- Precio no cae como se espera después de 12:00 AM
- IPDA entra en protracción en o después de 02:00 AM
- Enfocarse en Intraday Discount PD-Arrays para entrada
- Marcar el ICT Dealing Range reciente
- Cuando precio alcanza Discount PD-Array: comprar
  (o esperar ICT MSS en TF menor)
- Stop loss: BAJO el low del ICT Dealing Range
- Take Profit: Premium PD-arrays o Buy Side Liquidity

---

## Checklist Completo
- [ ] Determinar Daily Bias → skill: `ict-daily-bias`
- [ ] Medir el CBDR (02:00 PM - 08:00 PM NY) — ¿menos de 40 pips?
- [ ] Medir Asian Range (07:00 PM - 04:00 AM NY) — ¿menos de 20-30 pips?
- [ ] Para Sell: ¿rallió precio después de 12:00 AM? → Normal / Antes de 02:00 AM → Delayed
- [ ] Para Buy: ¿cayó precio después de 12:00 AM? → Normal / Antes de 02:00 AM → Delayed
- [ ] Verificar Judas Swing protraction ≤ 2-3 SDs del CBDR → skill: `ict-judas-swing`
- [ ] Post-protracción: esperar MSS en TF menor → skill: `ict-market-structure-shift`
- [ ] Ejecutar trade en Premium (sell) o Discount (buy) con SL/TP definidos

## Skills Relacionadas
- ict-daily-bias (condición previa necesaria)
- ict-judas-swing (la protracción = Judas Swing)
- ict-market-structure-shift (confirmación post-Judas)
- ict-pd-array (para encontrar Premium/Discount PD-Arrays)
- ict-kill-zones (sesiones dentro de los perfiles)
- ict-asian-range (Asian range como condición del perfil)
