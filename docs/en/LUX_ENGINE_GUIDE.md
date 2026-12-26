# Lux Engine (F-Lux 1.0) — Technical Specification & Setup Guide

Official setup and state-transition reference for **Lux Engine** and the **F-Lux 1.0** state core on [TickerLux](https://tickerlux.com).

> Looking to consume real-time JSON events from your Lux Engine session? See [**TickerLux/signal-api**](https://github.com/TickerLux/signal-api).

---

## 1. F-Lux 1.0 Design Philosophy

Rather than relying on lagging indicators (RSI, MACD) or raw volume bars, **F-Lux 1.0** verifies market participation through **two direct price-displacement layers**:

1. **Layer 1 — Volatility Screen (`Coin Filter` / `Neo Coin` via 24h `%` change):** Rapidly narrows 200–300 Perpetual Futures contracts down to actively moving symbols.
2. **Layer 2 — Multi-Stage Price Action (`Anchor 1`, `Anchor 2` & `Wait Zone C1–C3`):** Participation must prove itself by shifting and holding price across **Anchor 2** and sequential **Wait Zone** checkpoints while staying inside **Upper / Lower Drop** bounds before triggering **Action (`H1` / `H2`)**.

**Core Architectural Boundaries:**
- **Zero Exchange Credentials:** Lux Engine reads public market price ticks (~1s cadence), never asks for exchange API keys, and never executes trades.
- **1 Slot = At Most 1 Action:** Each slot evaluates one complete lifecycle for a qualifying symbol, triggering at most one Action (`LONG` or `SHORT`) and monitoring simulated `TP` / `SL` until exit before freeing the slot.

---

## 2. Six Deterministic State Rules

1. **Feed & Cadence:** Processes public **Binance Futures USDT-M** last-traded price ticks and rolling 24h `%` change at ~1-second resolution.
2. **Slot Persistence After `Coin Filter`:** `Coin Filter` acts strictly as the slot-entry gate (up to your plan's concurrent symbol cap). Once opened, the slot is governed exclusively by Anchor, Wait Zone, Drop, and TP/SL rules.
3. **Single-Lock `Anchor 2` (`A1` / `A2`) & Single-Sided `Anchor 2 Wait Limit`:**
   - When `A1` (`> Anchor 1`) or `A2` (`< Anchor 1`) crosses its threshold for the first time, **Anchor 2** locks once and becomes the active reference price for all downstream stages.
   - When strictly **one** branch (`A1` XOR `A2`) is enabled, you may enable **Anchor 2 wait limit** (`1 minute – 720 hours`, counted from `Anchor 1` lock). Slots failing to reach Anchor 2 within that limit are evicted as **`Time Drop`**; the timer stops immediately once Anchor 2 locks.
4. **Sequential Latched Confirmations (`C1 → C2 → C3`):** Enabled Wait Zone checkpoints latch in order with at most **1 stage advance per tick**.
5. **Drop Precedence (`Upper Drop` / `Lower Drop`):** Pre-action Drop bounds are evaluated **before** Action triggers on every tick. Simultaneous gap crossovers drop the slot safely rather than entering.
6. **Action Trigger (`H1` / `H2`) & `TP / SL` Exit:** Once all enabled confirmations are latched and `H1` or `H2` matches, Lux Engine opens the simulated position, emits **Set 1 (`action.triggered`)** over Signal API v1 (if active), and monitors `TP %` / `SL %` until exit (emitting **Set 2 (`tpsl.hit`)**).

---

## 3. Complete `Setup` Chip Map

Click **Setup** (`Thiết lập`) on the **Lux Engine** card to configure the 6 chip groups. All `%` thresholds feature smooth sliders with **fixed clickable numeric ends** for typing exact values directly (including beyond `±10%`):

### 3.1. Technology & Data Source
- **Technology:** `F-Lux 1.0`.
- **Data Source:** `Binance Futures USDT-M` (24/7 public market price feed).

### 3.2. Symbols & Limit
- **Exclude (`Loại mã`):** Search and check symbols to exclude from scanning.
- **Watched Symbol Limit (`Số lượng mã`):** Slider from `1` up to your plan cap (`200` Alpha/Standard, `250` Pro, `300` Whale) plus direct numeric input.

### 3.3. Volatility Entry Filter (`Coin Filter` / `Neo Coin`)
- Condition (`> pct`, `< pct`, `≥ pct`, `≤ pct`) + fixed-ends bipolar **24h Change (%)** slider (`-10% .. +10%`).

### 3.4. Anchor 1 & Anchor 2 (including `Anchor 2 wait limit`)
- **Anchor 1:** `Immediate (once)` upon slot entry, or `By 24h % (pct)`.
- **Anchor 2** *(optional)*: `Branch A1` (`> Anchor 1`) and/or `Branch A2` (`< Anchor 1`). When strictly one branch is enabled, **Anchor 2 wait limit** (`1m – 720h`, presets `1h · 4h · 12h · 24h`) appears inside the popup and displays live elapsed wait time (`Waiting for Anchor 2 · 1h 30m / 4h`) in the Live table's *Progress* column.

### 3.5. Process & Drop Bounds
- **Upper Drop:** `> Anchor` (`+0.1% .. +10%+`).
- **Lower Drop:** `< Anchor` (`-0.1% .. -10%-`).
- **Wait Zone (`C1`, `C2`, `C3`):** Up to 3 sequential confirmation switches relative to the active Anchor.

### 3.6. Action (`H1`, `H2`) & TP / SL
- Enable `H1`, `H2`, or both in a clean left-to-right flow: `Condition → Threshold % → Side (LONG | SHORT)`, paired with **Take Profit (`TP %`)** and **Stop Loss (`SL %`)** sliders.

### 3.7. Interactive Processing Flow Diagram & History Setup Reuse
- **Flow Diagram (`Sơ đồ xử lý`):** Renders a live 2D price trajectory normalized to `Anchor 1 = 100.00` (with `[A1]/[A2]` and `[H1]/[H2]` toggles), alerting strictly on mathematical threshold conflicts.
- **Apply Setup (`Áp dụng thiết lập`):** Every archived session in `/history` renders its setup chips alongside a 1-click **Apply Setup** button that loads those parameters into Setup as an unsaved draft for inspection before saving.

---

## 4. Worked State-Transition Example

Setup: `Coin Filter ≥ 5%` · `Anchor 1: once` · `Anchor 2: A1 > 2% (Wait limit 4h)` · `Wait Zone C1 < -0.5%` · `Upper Drop 4% / Lower Drop -2.5%` · `Action H1: > 1% LONG (TP 2% / SL 1%)`.

On hypothetical `ABCUSDT` (price `100.00`, 24h move `+6.2%`):
1. **Tick 1 (`100.00`):** `+6.2% ≥ 5%` → Opens slot, locks **Anchor 1 = 100.00**, starts Anchor 2 wait clock (`0m / 4h`).
2. **Tick 2 (`102.00` at 35m):** `+2%` above Anchor 1 → Locks **Anchor 2 = 102.00**, stops Anchor 2 wait clock, materializes downstream levels from `102.00` (`C1 = 101.49`, `Upper Drop = 106.08`, `Lower Drop = 99.45`, `H1 = 103.02`).
3. **Tick 3 (`101.40`):** Pulls back below `101.49` while staying above `99.45` → Latches **Wait Zone C1**.
4. **Tick 4 (`103.05`):** Rises above `103.02` with `C1` latched → Triggers **H1 LONG @ 103.05** (`TP = 105.11`, `SL = 102.02`) and immediately emits `action.triggered` JSON over **Signal API v1**.

---

## 5. Two Starter Learning Presets (Paper Mode Only)

*(For observing state transitions in free Paper mode — not financial advice)*

- **Preset A — Single-Anchor Continuation:** `Symbol Limit: 100` · `Coin Filter: ≥ 5%` · `Anchor 1: once` · `Anchor 2: Off` · `Upper Drop: 3%` · `Lower Drop: -2%` · `Wait Zone: Off` · `H1: > 1% LONG (TP 2% / SL 1%)`.
- **Preset B — Pullback Confirmation (`C1`):** `Symbol Limit: 100` · `Coin Filter: ≥ 6%` · `Anchor 1: once` · `Anchor 2: A1 > 1.5% (Wait limit 4h)` · `Wait Zone C1: ≤ -0.8%` · `Upper Drop: 3.5%` · `Lower Drop: -2.5%` · `H1: ≥ 0.6% LONG (TP 2.2% / SL 1.1%)`.
