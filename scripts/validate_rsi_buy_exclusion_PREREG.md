# Hipótesis 9 — Exclusión de BUYs respaldados por rsi_reversion

**Pre-registro escrito y commiteado ANTES de correr la validación.**
Fecha: 2026-12-31. Regla inmutable: nada de lo que sigue se ajusta después
de ver los números.

## Motivación (dos fuentes independientes que coinciden)

1. **Forward log** (`signals_log.jsonl`, corte 2026-12-28, n=587 calificadas,
   horizonte 10 días):

   | Rebanada | Aciertos | Retorno fwd medio |
   |---|---|---|
   | rsi_reversion **BUY** | **5/37 (13.5%)** | **−5.82%** |
   | trend_confirmation BUY | 11/12 (91.7%) | +1.58% |
   | sma_crossover SELL | 113/152 (74.3%) | −3.42% (acierta) |

   La rebanada rsi_reversion BUY es hoy la peor de todo el log — comprar
   "reversiones" en activos que siguen cayendo. El patrón es estable en los
   cortes semanales de diciembre y lo ilustran los seis bandazos de XRP
   (SELL 96.9% → BUY 97.7% → fuera → BUY 99.1% en diez días).

2. **Backtest standalone** (compare5, misma añada congelada, 3 años):
   rsi_reversion es la peor estrategia por operación (g/op −0.94%, total
   −8.71%), la única cuyo diagnóstico forward y backtest coinciden en
   negativo.

**Lección incorporada de la hipótesis 7 (rechazada):** excluir BUYs de
sma_crossover dolió (−3.78 pp de media, −25 pp en crisis) porque sma es
históricamente la estrategia *fuerte* del backtest (+5.5% en compare5): el
filtro quitaba candidatos buenos. rsi_reversion es el caso opuesto — débil
en ambas fuentes — por lo que el mismo mecanismo apunta ahora a una rebanada
coherentemente mala, no a una divergencia de régimen.

## Mecanismo exacto (brazo B)

Toggle `rsi_buy_exclusion` (default False) en `_select_portfolio` /
`_run_simulation`, espejo exacto del de la hipótesis 7. Solo en la selección
de cartera (frontera inicial y cada rebalanceo); el walk-forward diario,
stops, sizing y todo lo demás quedan intactos:

- Un candidato con `overall_action == "BUY"` cuyo
  `best_historical_strategy.strategy` empieza con `"rsi_reversion"` se
  **excluye** de la selección SALVO que la estrategia `trend_confirmation`
  esté alcista para ese símbolo en esa misma frontera
  (`per_strategy` → señal en `{"BUY", "HOLD_LONG"}`).
- Todo lo demás (otros BUYs, todos los SELLs, HOLDs) no cambia.
- Sin lookahead: usa la misma ventana estrictamente anterior al primer día
  simulado que ya usa `_select_portfolio`.

## Brazos y datos

- **A (default actual, sin re-correr):** long-only, selección ajustada por
  riesgo, tope 2 por clase, risk parity, stop 15%, confianza mínima 55,
  `risk_regime_sizing`, rebalanceo 3m, `equity_regime_tilt`,
  `fundamental_pe_tilt`. Números por ventana leídos del comiteado
  `scripts/validate_pe_tilt_result.json` (brazo `pe_tilt_return_pct`).
- **B:** A + `rsi_buy_exclusion=True`.
- Ventanas: las mismas 9 (2004-07-30 … 2023-07-30, warmup 2a, sim 3a),
  mismo universo (`EXAMPLE_SYMBOLS`), mismo `get_ohlcv` (añada congelada).

## Regla de decisión (fijada ahora, idéntica a la de la hipótesis 7)

**ADOPTAR** `rsi_buy_exclusion` como default solo si se cumplen LAS CUATRO:

1. **Actúa de verdad:** al menos 2 de las 9 ventanas cambian de retorno
   (|delta| > 0.01 pp). Si cambia menos, RECHAZAR por falta de evidencia en
   backtest (el forward log sigue acumulando evidencia real).
2. **Gana donde actúa:** entre las ventanas que cambian, las que mejoran son
   estrictamente más que las que empeoran.
3. **Media positiva:** el delta medio de retorno sobre las 9 ventanas es > 0.
4. **Guardia de crisis:** ninguna de las dos ventanas de crisis (2007-2010,
   2017-2020) empeora más de 10 pp.

Si falla cualquiera: **RECHAZAR** y mantener el default (marcador pasa a
6 adoptadas / 8 rechazadas). Drawdown y vs-S&P se reportan por honestidad
pero no son parte del listón.
