# Lux Engine & F-Lux 1.0 — Official Documentation

Official public technical specification and parameter setup guide for **Lux Engine** and the **F-Lux 1.0** real-time volatility & price-action state engine on [TickerLux](https://tickerlux.com).

- **Vietnamese Guide (Hướng dẫn Tiếng Việt):** [`docs/vi/LUX_ENGINE_GUIDE.md`](docs/vi/LUX_ENGINE_GUIDE.md)
- **English Guide:** [`docs/en/LUX_ENGINE_GUIDE.md`](docs/en/LUX_ENGINE_GUIDE.md)
- **Signal API v1 Specification & Client Examples:** [`TickerLux/signal-api`](https://github.com/TickerLux/signal-api)
- **Live Platform:** [https://tickerlux.com](https://tickerlux.com) · [Web Docs](https://tickerlux.com/docs)

---

## Overview (Tổng quan)

**TickerLux** (`https://tickerlux.com`) is a non-custodial 24/7 Crypto Futures market-state scanner and JSON Signal API platform:
1. **F-Lux 1.0 Core:** A deterministic 4-stage price-action & volatility state machine (`Coin Filter` -> `Anchor 1 & Anchor 2` -> `Wait Zone C1–C3 & Upper/Lower Drop` -> `Action H1/H2 & TP/SL`).
2. **Lux Engine:** A 24/7 cloud forward-testing command center tracking up to `200–300` concurrent USDT-M Futures symbols on public market ticks, complete with interactive 2D **Processing Flow Diagrams**, live **Results & Performance** analytics, **Session Setup Reuse**, and **Shareable Performance Cards**.
3. **Zero Exchange Account Coupling:** TickerLux never requests or stores exchange API keys, never holds funds, and never executes trades on behalf of users. External integrations consume standardized JSON events via [**Signal API v1**](https://github.com/TickerLux/signal-api).

---

## Quick Navigation / Mục lục nhanh

| Topic / Chủ đề | Tiếng Việt | English |
| :--- | :--- | :--- |
| F-Lux 1.0 Philosophy & 6 State Rules | [Xem mục 1–2](docs/vi/LUX_ENGINE_GUIDE.md#1-triết-lý-thiết-kế-f-lux-10) | [Sections 1–2](docs/en/LUX_ENGINE_GUIDE.md#1-f-lux-10-design-philosophy) |
| Complete Setup Chip Map & Sliders | [Xem mục 3](docs/vi/LUX_ENGINE_GUIDE.md#3-bản-đồ-chi-tiết-các-nhóm-chip-thiết-lập) | [Section 3](docs/en/LUX_ENGINE_GUIDE.md#3-complete-setup-chip-map) |
| Single-Sided Anchor 2 Wait TTL (`Time Drop`) | [Xem mục 3.4](docs/vi/LUX_ENGINE_GUIDE.md#34-neo-giá-1--neo-giá-2-kèm-hạn-chờ-chạm-neo-giá-2) | [Section 3.4](docs/en/LUX_ENGINE_GUIDE.md#34-anchor-1--anchor-2-including-anchor-2-wait-limit) |
| Worked Numeric Example & Starter Presets | [Xem mục 4–5](docs/vi/LUX_ENGINE_GUIDE.md#4-ví-dụ-minh-họa-luồng-chuyển-trạng-thái) | [Sections 4–5](docs/en/LUX_ENGINE_GUIDE.md#4-worked-state-transition-example) |

---

*Disclaimer: TickerLux is an independent software project built by an individual developer (currently in Public Beta). Not an exchange, non-custodial, and not financial or investment advice.*
