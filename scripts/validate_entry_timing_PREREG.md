# Hipótesis 8 — Momento de ejecución del rebalanceo del libro vivo

**Pre-registro escrito y commiteado ANTES de medir.** Fecha: 2026-12-02.
Regla inmutable: nada se ajusta después de ver los números.

## Motivación

El rebalanceo vivo del 2026-11-17 registró entradas con la última cotización
disponible antes de la apertura (≈ cierre de T−1) y el mercado cayó el resto
de la sesión: ~1.1pp que la simulación nunca paga. Al revisar el código quedó
claro un desajuste de convenciones:

- **Simulación** (`_walk_forward_result`): `position_shifted` hace que el día
  de señal T no devengue retorno — equivale a **entrar al cierre de T**.
- **Libro vivo** (`build_dashboard._select...`): `entry_price = Close.iloc[-1]`
  al momento del escaneo pre-apertura — equivale a **entrar al cierre de T−1**.

El libro vivo captura el movimiento del día T completo; el modelo validado no
lo asume. ¿Esa exposición extra de un día por trimestre ayuda o estorba?

## Medición (sin cambiar código del modelo)

Para cada una de las ~108 fronteras trimestrales del informe de operaciones
(`scripts/ops_report_result.json`, 9 ventanas 2004-2026):

- T = primer día hábil ≥ la fecha de frontera del segmento.
- r_T = retorno del día T de la cartera recién seleccionada, con **pesos
  iguales** entre sus picks (los pesos risk-parity no están guardados en el
  JSON; la aproximación se declara aquí, antes de medir).
- Trimestres en efectivo: r_T = 0, excluidos del conteo de afectados.
- Datos: mismos `get_ohlcv(start, end)` de los validadores.

Entrar en T−1 (práctica actual del libro) **gana** r_T; entrar al cierre de T
(convención de la simulación) lo deja pasar. La pregunta es el signo
sistemático de r_T.

## Regla de decisión (fijada ahora)

**ADOPTAR la ejecución al cierre del día de señal** (cambiar la práctica del
libro y el registro de `entry_price` en el dashboard para que marque el
cierre de T) solo si se cumplen AMBAS:

1. La media de r_T sobre todas las fronteras con cartera es **negativa**
   (la exposición extra del día T cuesta en promedio), y
2. La suma de r_T por ventana es negativa en una **mayoría de las 9
   ventanas** (no es el artefacto de un periodo).

Si falla cualquiera: **RECHAZAR** — se mantiene la entrada temprana actual y
se documenta que captura deriva positiva (el 17-nov habría sido ruido, no un
defecto). El marcador de hipótesis pasa a 5 adoptadas / 8 rechazadas o
6 adoptadas / 7 rechazadas según el resultado. Mediana y distribución se
reportan por honestidad; no son parte del listón.
