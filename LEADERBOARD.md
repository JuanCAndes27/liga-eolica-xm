# 🌬️ Liga de Pronóstico Eólico Colombia — Leaderboard

_Actualizado: 2026-12-30 18:43 (hora Colombia) · Parque: **Guajira I** (20 MW) · Gana quien **pierde menos dinero por desviaciones**: faltar cuesta 50% del precio de bolsa, sobrar cuesta 20% · TRM 3,800 · Cuantil óptimo teórico ≈ 0.29_

## 🏆 Liga oficial (compromisos hechos ANTES de conocer el dato real)

| # | Modelo | Autor | Días | 💵 Costo de desvío (USD/día) | % del valor de la energía | Skill $ vs persistencia | MAE (MWh) | Sesgo (MWh) |
|---|---|---|---|---|---|---|---|---|
| 🥇 | GBM cuantil óptimo | profe | 56 | 4,620 | 6.9% | +28.1% | 3.07 | -0.13 |
| 🥈 | GBM viento | profe | 56 | 4,891 | 7.3% | +23.9% | 2.96 | +0.69 |
| 🥉 | Curva de potencia empírica | profe | 56 | 5,417 | 8.1% | +15.7% | 3.14 | +1.16 |
| 4 | Perfil horario 14 días | profe | 56 | 6,106 | 9.2% | +5.0% | 3.93 | -0.06 |
| 5 | Persistencia | profe | 56 | 6,428 | 9.6% | — | 4.46 | -0.70 |

![último día](resultados/ultimo_dia.png)

## 🧪 Backtest (días pasados, para arrancar en frío)

_Ojo: en el backtest el 'pronóstico' de viento es casi el viento observado → resultados optimistas._

| # | Modelo | Autor | Días | 💵 Costo de desvío (USD/día) | % del valor de la energía | Skill $ vs persistencia | MAE (MWh) | Sesgo (MWh) |
|---|---|---|---|---|---|---|---|---|
| 🥇 | GBM cuantil óptimo | profe | 14 | 3,377 | 5.8% | +46.4% | 2.85 | -0.80 |
| 🥈 | GBM viento | profe | 14 | 3,816 | 6.5% | +39.4% | 2.72 | +0.29 |
| 🥉 | Curva de potencia empírica | profe | 14 | 4,016 | 6.9% | +36.2% | 3.11 | -0.26 |
| 4 | Perfil horario 14 días | profe | 14 | 5,536 | 9.5% | +12.1% | 3.52 | +1.73 |
| 5 | Persistencia | profe | 14 | 6,295 | 10.8% | — | 4.55 | +0.66 |

![backtest](resultados/backtest.png)

**Cómo leer la tabla:** el *sesgo* negativo significa que el modelo compromete menos de lo que genera. Con estas reglas eso **conviene** un poco: faltar castiga más que sobrar.
