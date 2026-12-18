# 🌬️ Liga de Pronóstico Eólico Colombia — Leaderboard

_Actualizado: 2026-12-18 12:15 (hora Colombia) · Parque: **Guajira I** (20 MW) · Gana quien **pierde menos dinero por desviaciones**: faltar cuesta 50% del precio de bolsa, sobrar cuesta 20% · TRM 3,800 · Cuantil óptimo teórico ≈ 0.29_

## 🏆 Liga oficial (compromisos hechos ANTES de conocer el dato real)

| # | Modelo | Autor | Días | 💵 Costo de desvío (USD/día) | % del valor de la energía | Skill $ vs persistencia | MAE (MWh) | Sesgo (MWh) |
|---|---|---|---|---|---|---|---|---|
| 🥇 | GBM cuantil óptimo | profe | 44 | 3,587 | 5.2% | +37.7% | 2.99 | -0.94 |
| 🥈 | GBM viento | profe | 44 | 3,698 | 5.3% | +35.8% | 2.78 | -0.03 |
| 🥉 | Curva de potencia empírica | profe | 44 | 3,877 | 5.6% | +32.7% | 2.85 | +0.34 |
| 4 | Perfil horario 14 días | profe | 44 | 4,598 | 6.6% | +20.2% | 3.76 | -1.30 |
| 5 | Persistencia | profe | 44 | 5,760 | 8.3% | — | 4.54 | -1.43 |

![último día](resultados/ultimo_dia.png)

## 🧪 Backtest (días pasados, para arrancar en frío)

_Ojo: en el backtest el 'pronóstico' de viento es casi el viento observado → resultados optimistas._

| # | Modelo | Autor | Días | 💵 Costo de desvío (USD/día) | % del valor de la energía | Skill $ vs persistencia | MAE (MWh) | Sesgo (MWh) |
|---|---|---|---|---|---|---|---|---|
| 🥇 | GBM cuantil óptimo | profe | 14 | 3,377 | 5.8% | +46.3% | 2.85 | -0.80 |
| 🥈 | GBM viento | profe | 14 | 3,818 | 6.6% | +39.3% | 2.72 | +0.29 |
| 🥉 | Curva de potencia empírica | profe | 14 | 4,013 | 6.9% | +36.2% | 3.11 | -0.26 |
| 4 | Perfil horario 14 días | profe | 14 | 5,531 | 9.5% | +12.1% | 3.52 | +1.73 |
| 5 | Persistencia | profe | 14 | 6,292 | 10.8% | — | 4.55 | +0.66 |

![backtest](resultados/backtest.png)

**Cómo leer la tabla:** el *sesgo* negativo significa que el modelo compromete menos de lo que genera. Con estas reglas eso **conviene** un poco: faltar castiga más que sobrar.
