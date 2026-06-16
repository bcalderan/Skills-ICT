---
name: ict-weekly-profiles
description: >
  Usar cuando se necesite anticipar el movimiento semanal usando los
  12 ICT Weekly Profiles. Define cuándo se forma el high/low de la semana
  y el comportamiento esperado por día (Monday-Friday).
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 76-89)
version: 1.0
dependencies: [ict-buy-sell-liquidity, ict-pd-array, ict-daily-bias]
---

# ICT Weekly Profiles (12 Perfiles)

## Definición
ICT Weekly Profiles son frameworks conceptuales que describen patrones
típicos de comportamiento de precio durante una semana de trading.
No son predicciones fijas sino tendencias del mercado.

---

## PERFILES BULLISH (Semana alcista)

**(I) Classic Tuesday Low of the Week (Bullish)**
- Monday: precio manipula y FLOTA sobre HTF Discount Array
- Tuesday: precio CAE al HTF Discount Array → forma el LOW de la semana
  (en sesión London o NY)
- Anticipa si: mercado falla en caer al discount array el lunes

**(II) Wednesday Low of the Week (Bullish)**
- Monday + Tuesday: precio manipula y flota sobre HTF Discount Array
- Wednesday: precio CAE al HTF Discount Array → forma el LOW
- Anticipa si: fallo de caída en lunes Y martes

**(III) Consolidation Thursday Bullish Reversal**
- Monday-Wednesday: precio consolida
- Thursday: corre el intra-week LOW y lo rechaza → reversal alcista
- En: market driver news o Interest Rate Release ~02:00 PM NY time

**(IV) Consolidation Midweek Rally (Bullish)**
- Monday-Wednesday: precio bullish consolida
- Corre hacia intra-week HIGH y EXPANDE hacia el viernes
- Anticipa si: precio bullish no ha llegado al HTF Premium Array
  y pausa sin acción bearish

**(V) Seek and Destroy Bullish Friday (Neutral/Low Probability)**
- Monday-Thursday: consolidación con shallow stops arriba y abajo
- Thursday/Friday: corre intra-week HIGH y expande al alza el viernes
- Cuidado: frecuente en meses de verano (Julio/Agosto)
- Evitar en condiciones previas a NFP o Interest Rate announcements

**(VI) Wednesday Weekly Bullish Reversal**
- Monday-Tuesday: consolidación en bullish market
- Wednesday: CAE al HTF Discount Array en sesión tarde/NY para
  inducir sell stops → luego REVIERTE fuerte al alza
- Contexto: mercado en low de largo/mediano plazo

---

## PERFILES BEARISH (Semana bajista)

**(VII) Classic Tuesday High of the Week (Bearish)**
- Monday: precio manipula y flota bajo HTF Premium Array
- Tuesday: precio SUBE al HTF Premium Array → forma el HIGH de la semana
  (en sesión London o NY)

**(VIII) Wednesday High of the Week (Bearish)**
- Monday + Tuesday: precio manipula y flota bajo HTF Premium Array
- Wednesday: precio SUBE al HTF Premium Array → forma el HIGH

**(IX) Consolidation Thursday Bearish Reversal**
- Monday-Wednesday: precio consolida
- Thursday: corre intra-week HIGH y lo rechaza → reversal bearish
- Timing: market driver news / Interest Rate Release ~02:00 PM NY

**(X) Consolidation Midweek Decline (Bearish)**
- Monday-Wednesday: precio bearish consolida
- Corre hacia intra-week LOW y expande abajo hasta el viernes

**(XI) Seek and Destroy Bearish Friday (Neutral/Low Probability)**
- Monday-Thursday: consolidación
- Corre intra-week LOW y expande abajo el viernes
- Evitar en condiciones NFP/tasas en verano

**(XII) Wednesday Weekly Bearish Reversal**
- Monday-Tuesday: consolidación en bearish market
- Wednesday: SUBE al HTF Premium Array para inducir buy stops → REVIERTE fuerte

---

## Checklist de Identificación
- [ ] Determinar sesgo semanal: bullish o bearish
- [ ] Conocer el HTF PD Array relevante (Premium/Discount) → skill: `ict-pd-array`
- [ ] Monitorear Monday: ¿llegó precio al HTF array?
- [ ] Si no llegó Monday → el Tuesday puede marcar el high/low
- [ ] Si no llegó Tuesday → el Wednesday puede marcar el high/low
- [ ] Verificar dia del perfil que corresponde (Tuesday, Wednesday, Thursday, Friday)
- [ ] Confirmar con Daily Bias del día → skill: `ict-daily-bias`
- [ ] Verificar Buy/Sell Side Liquidity targets → skill: `ict-buy-sell-liquidity`

## Skills Relacionadas
- ict-pd-array (HTF arrays que determinan el perfil)
- ict-daily-bias (bias de cada día dentro del perfil semanal)
- ict-buy-sell-liquidity (targets de liquidity del perfil)
- ict-judas-swing (ocurre dentro de los weekly profiles)
- ict-kill-zones (sessions dentro de cada perfil)
