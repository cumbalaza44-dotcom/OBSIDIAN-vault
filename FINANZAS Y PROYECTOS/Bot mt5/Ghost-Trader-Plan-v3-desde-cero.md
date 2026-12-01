# 👻 Ghost Trader v3 — Plan de Construcción desde Cero

> Fecha: 28/11/2026 · Estado: arquitectura · Base: Deriv API v1 + MCP

## 🎯 Objetivo

Sistema funcional de trading algorítmico: Python 24/7 → Deriv API directa → control Telegram. Demo primero, real después.

## 📐 Principios

1. **API = manos, MCP = ojos.** El bot corre solo con API. El MCP solo se usa al programar y mantener.
2. **Demo hasta probar.** Nada real sin Sharpe >1 + 200 trades demo.
3. **Risk primero.** Ninguna orden sin pasar por Risk Engine. Sin bypass.
4. **Campo nuevo.** Símbolo = `underlying_symbol` (API v1). Código viejo con `symbol` se actualiza.

## 🏗️ Arquitectura

```
Deriv WS público (ticks/velas, sin auth)
   → Deriv Connector (OTP + Bearer, auto-reconnect, ping 30s, req_id)
   → Data Engine (Polars: ticks → velas → RSI/EMA/ATR)
   → Strategy Engine (EMA Cross, RSI Reversal → OrderSignal)
   → Risk Engine (pérdida diaria -2%, máx 3 posiciones, horario 08-20 UTC)
   → Deriv Connector (proposal → buy)
   → Log + Telegram (vía OpenClaw)
```

### Capas

| Capa | Archivo | Responsabilidad |
|------|---------|-----------------|
| Conector | `deriv_connector.py` | WS público/demo/real, OTP, reconnect, ping, forget |
| Datos | `data_engine.py` | Buffer ticks → velas OHLC, indicadores Polars |
| Estrategia | `strategy_engine.py` | Clases Strategy → OrderSignal, min_bars propio |
| Riesgo | `risk_engine.py` | Único aprobador, sin bypass |
| Backtest | `backtester.py` | Sharpe, Sortino, Profit Factor, Max DD |
| Modelos | `models.py` | Dataclasses config |
| API local | puerto 9001 | price, indicators, candles, order, positions, account |
| MCP dev | Deriv AI Hub | Schemas vivos al programar, no en runtime |

## 🔑 Auth flow (API v1)

1. OAuth2 + PKCE → access token
2. `GET /trading/v1/options/accounts` → IDs
3. `POST .../accounts/{id}/otp` → URL WS demo/real
4. Conectar y mandar `proposal` (subscribe) → `buy` con ID

## 📅 Fases

### FASE 1 — Conector + Data (semana 1) — 🟡 en curso
> Resuelve: interpretación — ver el mercado sin estar pegado.
- [x] `deriv_connector.py`: WS público v1 (velas + ticks push), ping 30s, reconnect, req_id, resubscribe
- [x] Test: 500 velas R_100 + EMA/RSI/ATR validados (`scripts/phase1_smoke.py`)
- [ ] OTP demo/real (requiere PAT + account_id) + `balance` / `portfolio`
- [ ] `data_engine.py`: buffer de ticks → velas en vivo + indicadores (pandas)
- [ ] Validar schemas contra MCP Deriv (schemas oficiales ya consultados)
- [ ] Pipeline base con pasos obligatorios (ningún dato salta de capa)

### FASE 2 — Estrategia + Risk (semana 2)
> Resuelve: lenguaje → reglas + gestión con criterio. Núcleo iterativo.
- [ ] `strategy_engine.py`: EMACross + RSIReversal, timestamp de vela
- [ ] Lenguaje natural → regla: parser de instrucciones habladas a parámetros de estrategia
- [ ] `risk_engine.py`: -2% diario, máx 3, horario, margen — único aprobador, sin bypass
- [ ] Pipeline de ejecución con pasos verificados (propuesta → validación risk → buy)
- [ ] `backtester.py`: sizing consistente, comisión sin doble cobro
- [ ] Test: backtest 1 año R_75, métricas completas

### FASE 3 — Ejecución demo (semana 3)
> Resuelve: ejecución autónoma + criterio de cierre. Taller iterativo vivo.
- [ ] `proposal` → `buy` en demo, `sell`/`portfolio`/`statement`
- [ ] Regla de cierre: cuándo cerrar (TP/SL/tiempo/indicador) como parte de la estrategia
- [ ] Ciclo iterativo: hablar → regla → backtest → ajuste → demo, todo por Telegram
- [ ] API local :9001 + Telegram vía OpenClaw
- [ ] 200 trades demo, Sharpe >1 para pasar a real
- [ ] Bitácora de conocimiento: cada iteración guarda qué se aprendió
- [ ] Tests 80%+, CI básico

### FASE 4 — Real micro (semana 4+) — 🔴 bloqueada hasta edge + capital
> Resuelve: consistencia con poco. Sistema maduro y estable.
- [ ] **Fase 4a - Test técnico ($20):** 1-2 trades reales solo para validar ejecución (`--allow-real --confirm`). Stake $0.40 (2%). Objetivo: que el broker compre y liquide, NO rentabilidad.
- [ ] **Fase 4b - Micro consistente ($70-100):** único capital válido para operar preset `demo_200` (0.5%/trade, -2% diario, ~4 pérdidas/día). Stake $0.35-0.50. Ahí sí 200 trades.
- [ ] Monitoreo Telegram + log completo
- [ ] Revisión semanal de bitácora: conocimiento acumulado → reglas más maduras
- [ ] Modelo JEV (Buy/Sell/Hold 70-300ms) como señal extra — solo si FASE 3 verde

## 🗂️ Mapa de archivos

```
ghost-trader/
├── core/main.py
├── deriv_connector.py
├── data_engine.py
├── strategy_engine.py
├── risk_engine.py
├── backtester.py
├── models.py
├── settings.toml
├── requirements.txt (polars pineado)
├── pyproject.toml
├── tests/ + conftest.py
└── openclaw/skills/
```

## ⚠️ Decisiones tomadas (28/11)

- API v1 + `underlying_symbol` (no `symbol` viejo)
- MCP solo en dev/mantenimiento, nunca en runtime
- Sintéticos primero (R_75, R_100, Boom/Crash), Forex/Multipliers después
- Demo → real solo con métricas verdes

## 🎤 Entrevista 28/11 — visión del sistema

**1. Problema que resuelve — TIEMPO en 3 frentes:**
- Interpretación: detectar patrones con indicadores sin estar pegado a pantalla
- Ejecución: lenguaje natural → reglas claras de operación
- Gestión: criterio de dirección de apertura y momento de cierre, sin emoción

**2. Usuario — solo personal.** Herramienta propia, no producto. Sin UI pública ni multiusuario.

**3. Diferencia — versátil e iterativo.** No estrategia fija: taller para probar ideas hablándolas, convertir en regla, backtestear, ajustar, repetir.

**4. Visión 1 año — maduro, estable, consistente aunque sea con poco.** Sistema con conocimiento acumulado, no pelotazo.

**5. Innegociable — nunca saltarse normas de seguridad ni pasos de ejecución.** Pipeline obligatorio, sin bypass. Risk Engine como único aprobador.

## ✅ Estado real del repositorio (28/11, verificado)

### Lo que ya existe y funciona (prototipo v2)
- `src/data/deriv_client.py`: cliente WS legacy con failover y sondeo.
- `src/data/indicators.py`: EMA, RSI, MACD, ATR, ADX, Bollinger, estocástico (pandas).
- `src/ai/`: 29 features, `HistGradientBoostingClassifier`, agente, estrategia de reglas.
- `src/trading/`: `PaperBroker` + `RiskManager` + persistencia (`state.json`, `trades.jsonl`).
- `src/backtest/backtester.py`, `train.py`, `backtest.py`, `main.py`, dashboard Streamlit.
- Modelo entrenado: `data/models/model_R_75_60.joblib`.

### Nuevo (v3) construido hoy
- `src/data/deriv_connector.py`: conector **Options API v1** (REST + WS público/cuenta, OTP, `req_id`, ping 30 s, backoff, resubscribe automático).
- `src/data/data_engine.py`: ticks → velas OHLC cerradas + indicadores; `CandleBuffer` thread-safe.
- `src/trading/risk_engine.py`: `BinaryRiskEngine` + `RiskApproval`; stake = equity × riesgo, topes, límite diario, horario, cooldown, persistencia.
- `src/trading/binary_broker.py`: broker paper con liquidación por expiry (stake al abrir, payout al ganar, empate pierde).
- `src/trading/deriv_broker.py`: broker **demo/real** sobre API v1 (`proposal` → `buy` → `proposal_open_contract`); exige `RiskApproval`.
- `src/backtest/binary_backtester.py`: backtest binario con payout/expiry, Sharpe/Sortino diario, PF, DD, expectancy.
- `src/live/demo_loop.py`: bucle vela cerrada → señal → riesgo → compra → expiry; **dry-run por defecto**.
- `scripts/phase1_smoke.py`: **FASE 1 verde** → 500 velas R_100 en 0.29 s, 5 ticks por push, EMA/RSI/ATR válidos.
- `scripts/check_account.py`: PAT → cuentas → OTP → WS autenticado → saldo (+ `--probe` de payout).
- `scripts/live_demo.py`: ejecución demo con salvaguardas (real exige `--allow-real` + `--confirm`).
- `src/env_loader.py`: lectura de `.env` sin dependencias; `.env.example` con todas las variables v3.
- `train.py`: usa el conector v1 y soporta `--horizon` alineado al contrato.
- `backtest_binary.py`: CLI v3 con `--risk demo|plan`, `--oos N` (train/test separados) y `--no-model`.
- `tests/`: **60 unittests OK** (conector, data engine, riesgo, broker paper, broker live, bucle demo, backtester, features).

### API v1 verificada (no asumida)

| Pieza | Valor real |
|---|---|
| REST base | `https://api.derivws.com` |
| Cuentas | `GET /trading/v1/options/accounts` |
| OTP | `POST /trading/v1/options/accounts/{id}/otp` → `data.url` (120 s, un solo uso) |
| WS público | `wss://api.derivws.com/trading/v1/options/ws/public` |
| WS demo/real | la URL que devuelve el OTP |
| Auth | `Authorization: Bearer`; PAT exige header `Deriv-App-ID` |
| Campo símbolo | `underlying_symbol` (nunca `symbol`) |
| Cuenta (schema) | `account_id`, `balance`, `currency`, `group`, `status`, `account_type` |
| Símbolos activos | 95; sintéticos R_10/25/50/75/100 + 1HZ* disponibles |

### Mecánica real de R_100 (medida hoy)
- CALL/PUT (RISE/FALL) 5 ticks, stake 10 USD → **payout 19.54**.
- Ganar: **+9.54**; perder: **−10.00**. **Break-even ≈ 51.2%** de aciertos.
- Stake mínimo 0.35 USD; payout máximo 1000 USD.
- Duraciones: tick (1–10 t), intradía (15 s–1 d), diario (1–365 d).
- MULTUP/MULTDOWN existen, pero no devolvieron propuesta con los parámetros probados.

### ⚠️ Hallazgos que cambian el diseño
1. **Riesgo binario mal modelado en v2.** `RiskManager.stake_size()` dimensiona por distancia entry→SL (lógica CFD). En binarios se pierde **todo el stake**. Con balance 1000 y tope 5%, un stop de 1 ATR produjo stake 50 → primera pérdida = −5% = límite diario. El `state.json` actual está detenido exactamente por eso (modo offline). En v3: `stake = balance × risk_per_trade` (2%), con tope absoluto, sin distancia.
2. **TP/SL de precio no existen en CALL/PUT binario.** El contrato liquida en expiry (o se vende antes al bid). El `PaperBroker` actual cierra por precio y marca PnL no realizado, lo que no representa a Deriv. v3 debe simular **liquidación por expiry**: `win = close_expiry > entry` (CALL); PnL = `payout − stake` o `−stake`.
3. **El label del ML no coincide con el horizonte del contrato.** `make_labels(horizon=1)` predice la siguiente vela; un contrato de 5 ticks o 1 minuto necesita `horizon` = duración. Alinear label ↔ expiry antes de backtestear.
4. **Backtest no representativo.** Usa TP/SL y no payout/expiry reales. Debe reescribirse sobre la mecánica binaria y usar el payout real de `proposal`.
5. **Polars vs pandas.** El plan pide Polars; el código funciona con pandas. Para 500–5000 velas no hay ganancia medible. Recomendación: mantener pandas en v3 y migrar solo si el volumen lo exige.

## 🧭 Decisiones cerradas (28/11)

- [x] **Estructura:** evolucionar `src/` reutilizando datos/ML/backtest (no reescribir plano).
- [x] **Contrato v3:** CALL/PUT binario (RISE/FALL). MULTUP/MULTDOWN se evalúa en Fase 4.
- [x] **Auth inicial:** PAT con header `Deriv-App-ID`; OAuth2 PKCE después.
- [x] **Duración base:** 1 minuto (alinea vela de 1m, label ML y expiry).
- [x] **Datos:** mantener pandas (500–10 000 velas; Polars no aporta aún).
- [x] **Riesgo binario:** stake = equity × riesgo; sin TP/SL de precio; liquidación por expiry.

## 📊 Resultados de backtest (28/11, datos reales R_100 1m)

| Prueba | Config | Trades | Aciertos | Retorno | PF | Max DD | Sharpe diario |
|---|---|---|---|---|---|---|---|
| Reglas, 10 000 velas | demo 0.5% | 669 | 52.17% | +5.82% | 1.035 | 12.23% | 5.205 |
| Reglas, 10 000 velas | plan 2% | 135 | 47.41% | −20.13% | — | — | halt |
| Reglas, últimas 5 000 | demo 0.5% | 216 | 51.85% | +1.16% | 1.022 | 11.72% | 4.296 |
| ML in-sample, 10 000 | demo 0.5% | 17 | 94.12% | +7.37% | 15.07 | 0.50% | 14.6 |
| **ML OOS (15k train / 5k test)** | demo 0.5% | 5 | 20.00% | −1.52% | 0.238 | 1.52% | −9.55 |

**Lectura honesta:**
- El resultado ML in-sample (94% aciertos) es **sobreajuste**, no edge. El OOS con
  ROC AUC holdout **0.510** no supera el break-even (51.18%) y casi no dispara señales.
- La estrategia de reglas sí tiene un edge pequeño pero real: **+0.67%** sobre
  break-even en 5 000 velas, con PF 1.02 y DD 11.7%. Es frágil: no alcanza para
  considerar el sistema listo.
- **Conclusión:** antes de demo real hay que encontrar/validar una señal con edge
  estable (walk-forward, otros símbolos/velas, filtros de régimen). El pipeline ya
  está; falta la ventaja estadística.

## ⚠️ Riesgo: incoherencia del plan y decisión

El plan pide **2% por trade** y **−2% diario**. En binarios el stake ES la pérdida,
así que **una sola pérdida detiene el día** (y el backtest con ese preset terminó
en −20.13% y halt). Decisión:

- **Preset operativo demo/evaluación:** `BinaryRiskConfig.preset_demo_200()` →
  **0.5%/trade**, mismo −2% diario ⇒ ~4 pérdidas/día, viable para 200 trades.
- **Preset `plan` (2%/−2%)** queda como referencia literal, no para operar.
- Para real micro, el límite real no es el % sino el **stake mínimo 0.35 USD**.

## 🚧 Bloqueo Fase 4: capital vs stake mínimo (replanteado 01/12)

- Stake mínimo Deriv: **0.35 USD**. Fórmula: `Capital_mínimo = 0.35 / riesgo`.
- $2 USD es **imposible**: 17.5% por trade, sin gestión posible. Se descarta.
- Decisión 01/12 (corregida con backtest balance 70 vs 100):
  - **$20 → solo test técnico 4a** (valida compra/liquidación, 1-2 trades).
  - **$70 → MUERTE confirmada:** con 0.5% el primer stake es 0.35 exacto, pero tras
    UNA pérdida (equity 69.65) el siguiente stake es 0.348 < 0.35 → bloqueo
    permanente. Backtest 5k velas: 1 operación y 3220 bloqueadas. $70 NO opera.
  - **$80 = mínimo matemático con buffer DD 12%** (0.35/(0.005×0.88)). **$100 ideal**
    (stake 0.50, sobrevive al DD 11% medido; 343 trades vs 1 con $70).
  - Backtests desde ahora con `--balance 100`, no 70 ni 1000.
- Opciones: (a) subir capital real a 70-100 USD; (b) quedarse en demo hasta
  validar edge; (c) evaluar MULTUP/MULTDOWN con stake mínimo distinto. **No se
  pasa a real consistente con menos de $70.**

## ⏭️ Siguiente acción

1. [x] FASE 1: conector público + 500 velas R_100
2. [x] Cerrar decisiones (estructura, contrato, auth, duración, datos, riesgo)
3. [x] `data_engine.py` + tests
4. [x] Risk Engine binario + broker paper + backtester por expiry + tests
5. [x] `check_account.py` + `.env.example` (listo para PAT real)
6. [x] Broker live (`proposal`/`buy`/`proposal_open_contract`) + bucle demo dry-run
7. [ ] **Usuario:** crear PAT, poner `DERIV_TOKEN`/`DERIV_APP_ID` y correr
   `python scripts/check_account.py --probe`
8. [ ] Correr `scripts/live_demo.py` (dry-run) y luego `--confirm` en demo
9. [ ] Encontrar señal con edge estable: walk-forward, barrido de umbral,
   otros símbolos (R_25/R_50/R_75) y velas; documentar cada prueba
10. [ ] Telegram vía OpenClaw (señal, apertura, resultado, halt)
11. [ ] Decidir capital Fase 4: **4a $20 test técnico / 4b $70-100 micro real** (ver § Bloqueo replanteado 01/12). Backtests con `--balance 70`.
