---
name: ict-kill-zones
description: >
  Usar cuando se necesite identificar los 4 ICT Kill Zones — franjas
  horarias de alta actividad institucional y volatilidad donde se presentan
  las mejores oportunidades de trading: Asian, London, New York y London Close.
source: Practical ICT Strategies 5th Edition - Ayub Rana (Página 138-142)
version: 1.0
dependencies: []
---

# ICT Kill Zones (Session Times)

## Definición
ICT Kill Zones son franjas de tiempo con ALTO VOLUMEN Y VOLATILIDAD
resultando en buenas oportunidades de trading. Basados en las 4 sesiones
principales del forex: Sydney, Tokyo, London, New York.
Factor clave: alta actividad de INSTITUTIONAL TRADERS = Kill Zones.

---

## KILL ZONE 1: Asian Kill Zone
**Horario:** 07:00 PM – 10:00 PM (New York Local Time)
| | EST | GMT |
|-|-----|-----|
| Asian KZ | 7:00 PM - 10:00 PM | 00:00 AM - 03:00 AM |

**Pares Ideales:** AUD, NZD, JPY (USD consolida mayormente en Asian session)

**Características:**
- Menor volatilidad — rango estrecho (tight ranges)
- HTF bias útil pero short-term retracements también válidos para OTE
- Mayormente setups en CROSS PAIRS (por consolidación del USD)
- Asian open puede generar setup OTE de 15-20 pips de scalp
- Establece el Asian Range para el día → skill: `ict-asian-range`

---

## KILL ZONE 2: London Kill Zone
**Horario:** 02:00 AM – 05:00 AM (New York Local Time)
| | EST | GMT |
|-|-----|-----|
| London KZ | 02:00 AM - 05:00 AM | 07:00 AM - 10:00 AM |

**Pares Ideales:** EUR, GBP

**Características:**
- Sesión con el MAYOR VOLUMEN DE TRADING (comparado con Asian)
- MAYOR probabilidad de movimiento direccional grande (>30 pips)
- En día alcista: London suele establecer el LOW del día
- En día bajista: London suele establecer el HIGH del día
- HTF bias muy útil en esta sesión
- Judas Swing ocurre aquí → skill: `ict-judas-swing`
- Intraday Profiles se basan en London → skill: `ict-intraday-profiles`

---

## KILL ZONE 3: New York Kill Zone
**Horario:** 07:00 AM – 10:00 AM (New York Local Time)
| | EST | GMT |
|-|-----|-----|
| New York KZ | 07:00 AM - 10:00 AM | 12:00 PM - 15:00 PM |

**Pares Ideales:** Todos los pares con USD

**Características:**
- Alta volatilidad por OVERLAP entre London y New York
- Retrocede frecuentemente al rango de trading London
- Setup OTE de 30-40 pips
- HTF bias útil pero short-term retracements también funcionan
- El 07:00 AM Model ICT opera aquí → skill: `ict-07am-model`
- El 08:00 AM Model ICT opera aquí → skill: `ict-08am-model`

---

## KILL ZONE 4: London Close Kill Zone
**Horario:** 10:00 AM – 12:00 PM (New York Local Time)
| | EST | GMT |
|-|-----|-----|
| London Close KZ | 10:00 AM - 12:00 PM | 15:00 PM - 17:00 PM |

**Características:**
- Importante por su timing: traders aseguran posiciones antes del cierre
- Precio retrocede frecuentemente al daily range
- Setup OTE de 5-min con 15-20 pips de scalp
- En día alcista: tras el high del día, precio retrocede al daily range
- En día bajista: tras el low del día, precio retrocede al daily range
- Pares con USD funcionan bien

---

## Resumen Visual de Kill Zones
```
NYC midnight  Asian KZ        London KZ      NY KZ          London Close
|------------|----------------|--------------|--------------|------------|
12 AM        7 PM - 10 PM    2 AM - 5 AM   7 AM - 10 AM  10 AM - 12 PM
             (prev day)       
```

## Checklist de Uso
- [ ] Identificar en qué Kill Zone se está operando
- [ ] Ajustar pares según la sesión (AUD/NZD/JPY en Asian; EUR/GBP en London; USD en NY)
- [ ] Verificar Daily Bias para la sesión → skill: `ict-daily-bias`
- [ ] Para London: anticipar posible Judas Swing → skill: `ict-judas-swing`
- [ ] Para NY: verificar si precio retrocede a rango London para OTE

## Skills Relacionadas
- ict-asian-range (Asian KZ define el Asian Range)
- ict-judas-swing (ocurre en London Kill Zone)
- ict-intraday-profiles (dependen de Kill Zones)
- ict-silver-bullet (ventanas del Silver Bullet dentro de Kill Zones)
- ict-daily-bias (contexto del Kill Zone)
- ict-07am-model y ict-08am-model (modelos dentro de NY Kill Zone)
