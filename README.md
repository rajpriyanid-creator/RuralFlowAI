# RuralFlow AI

**AI-Powered Cash Flow Prediction, Risk Intelligence & Decision Support Platform for Rural Micro Enterprises**

*Predict Early. Explain Clearly. Act Smart. Grow Sustainably.*

Built for the **NABARD Hackathon — Global Fintech Fest 2026**
Theme: *AI for Rural Finance* · Problem Statement: *AI-Driven Cash Flow Prediction & Risk Flagging System for Rural Micro Enterprises*

Status: prototype · Offline-first · No backend required · License: TBD

**[▶ Watch the demo video](https://youtu.be/zXaLSLdJfZs)** · **[📊 View the slide deck](https://docs.google.com/presentation/d/1021Ixc5D5BjvOjBfBsr4nW-dMrgElAxV/edit?usp=drive_link&ouid=115713157852702237388&rtpof=true&sd=true)** · **[💻 View the prototype source on GitHub](https://github.com/rajpriyanid-creator/RuralFlowAI/blob/main/index%20(1).html)** · **[🖥 Run it yourself](#running-the-prototype)**

---

## Table of contents

- [Why](#why)
- [What's in this repo](#whats-in-this-repo)
- [Running the prototype](#running-the-prototype)
- [How it works](#how-it-works)
- [Proposed production architecture](#proposed-production-architecture)
- [Assumptions & constraints](#assumptions--constraints)
- [Roadmap](#roadmap)
- [Team](#team)
- [License](#license)

---

## Why

Millions of rural micro enterprises lack formal credit histories and
proactive financial guidance. Monitoring today is manual, so early
warning signs of stress are often missed — leading to delayed
interventions, liquidity issues and avoidable credit risk. Meanwhile,
UPI transactions, market prices and climate data already carry a
real-time signal of enterprise health that goes almost entirely unused.

RuralFlow AI closes that gap. Instead of stopping at a warning, it
answers five questions:

1. **What** will happen? — a 3–6 month cash flow forecast
2. **Why** will it happen? — explainable AI, in plain language
3. **How serious** is it? — a 0–100 health score, traffic-light rated
4. **What should I do now?** — a Next Best Action recommendation
5. **Who should be visited first?** — officer risk ranking & a district heatmap

## What's in this repo

- **`ruralflow-ai-prototype.html`** — the working prototype (also pushed to
  GitHub: [index (1).html](https://github.com/rajpriyanid-creator/RuralFlowAI/blob/main/index%20(1).html)).
  A single, dependency-free HTML/CSS/JS file: open it directly in any
  browser, no build step and no backend required. Simulates 8 enterprises
  across 5 sectors and implements:
  - 3–6 month cash flow forecasting against actual history
  - An explainable Enterprise Health Score (0–100, 🟢/🟡/🔴 traffic light)
    with the specific reasons behind every rating
  - A Smart Timeline projecting status at Today / 30 / 60 / 90 days
  - A Next Best Action engine (reduce inventory, increase collections,
    apply for working capital, buy raw material early, diversify buyers…)
  - A voice assistant (type or speak) for logging entries and asking
    questions in plain language
  - A field-officer portfolio dashboard with sector/region filters
  - A District Risk Heatmap for prioritising visits geographically
- **`ruralflow-ai-idea-deck.pptx`** — the 9-slide hackathon idea deck, with
  clickable in-deck navigation from the title slide ([view on Google Slides](https://docs.google.com/presentation/d/1021Ixc5D5BjvOjBfBsr4nW-dMrgElAxV/edit?usp=drive_link&ouid=115713157852702237388&rtpof=true&sd=true)).
- **`ruralflow-ai-submission-content.md`** — copy-paste text for the
  hackathon submission form.
- **`ruralflow-ai-demo-video-script.md`** — the shot-by-shot script behind
  the [demo video](https://youtu.be/zXaLSLdJfZs).

## Running the prototype

No installation needed:

```bash
open ruralflow-ai-prototype.html      # macOS
xdg-open ruralflow-ai-prototype.html  # Linux
# or just double-click the file
```

Everything — mock data generation, forecasting, health scoring, the
timeline, next-best-action engine, voice assistant and heatmap — runs
client-side in the browser. No server, no API keys, no build step.

## How it works

1. **Data in.** Financial records, UPI transaction trends, loan/repayment
   history, savings, commodity prices and climate/seasonal data are
   captured per enterprise, per month. (The prototype simulates this;
   production would ingest real proxy sources.)
2. **Forecast.** A trend + seasonality model projects net cash flow
   forward 3–6 months, adjusted for market and climate signals.
3. **Score & explain.** A weighted, four-factor composite (financial trend
   35%, digital/UPI signal 25%, market intelligence 20%, climate risk 20%)
   produces a 0–100 health score with a 🟢 Healthy / 🟡 Watch / 🔴 High Risk
   rating, and the specific reasons behind it.
4. **Project forward.** A Smart Timeline turns the forecast into a
   Today → 30 → 60 → 90-day narrative (e.g. "Cash shortage likely by day
   60").
5. **Act.** A Next Best Action engine and voice assistant turn the score
   into a concrete, sector-aware next step — phrased simply for the
   enterprise owner, and as evidence + recommended action for the field
   officer, who also sees a district-level risk heatmap for prioritising
   visits.

## Proposed production architecture

| Layer | Technology |
|---|---|
| Frontend | React + Next.js (web); React Native, offline-first (field officer mobile) |
| Backend | FastAPI / Node.js REST API, JWT auth, role-based access |
| AI / ML | XGBoost, LightGBM & Prophet (forecasting); LSTM (sequence patterns); SHAP (explainability) |
| Data | PostgreSQL + Redis (platform); SQLite (on-device offline storage) |
| Maps & charts | Leaflet (district heatmap); ECharts (forecasts, KPIs) |
| Infrastructure | Docker, deployable on AWS / Azure / GCP |
| External signals | UPI aggregate trends, market/commodity price feeds, climate advisories |

```
DATA SOURCES              AI PIPELINE                     SURFACES
─────────────             ───────────                     ────────
Financial records   │
UPI transaction      │──▶ Feature engineering
trends                │        │
Loans, repayments,    │        ▼
savings               │  Forecast model                ──▶ Entrepreneur app
Commodity prices      │  (XGBoost / LightGBM /              · forecast + health score
Climate & weather     │   Prophet / LSTM)                   · explainable AI reasons
data                  │        │                            · Smart Timeline
Seasonal patterns     │        ▼                            · Next Best Actions
                       │  Risk classification                · voice assistant
                       │  (4-factor weighted score)
                       │        │
                       │        ▼
                       │  Explainable AI (SHAP)          ──▶ Field officer dashboard
                       │        │                            · portfolio + risk ranking
                       │        ▼                            · district risk heatmap
                       │  Next Best Action engine             · sector & region filters
                       │        │                            · enterprise deep-dive
                       │        ▼
                       │  Dashboards & alerts
```

The prototype's forecasting, scoring and recommendation logic is written
to mirror this interface directly, so the rule-based JS version can be
swapped for the production ML services without changing what the UI
consumes.

## Assumptions & constraints

- All financial, UPI, market and climate data in the prototype is
  **simulated** for demonstration purposes.
- Designed to work offline / in low-network conditions — the prototype
  itself has zero runtime network dependencies (the voice assistant's mic
  input is the one optional exception, and falls back to typing).
- No sensitive personal information is used or required by the
  transaction proxy model.
- Voice assistant currently understands English commands; regional-language
  support is a planned extension, not yet implemented in the prototype.

## Roadmap

- [ ] Swap the rule-based forecasting/risk engine for the production
      XGBoost/LightGBM/Prophet + SHAP stack
- [ ] Real UPI, market and climate data integrations
- [ ] Regional-language voice assistant support
- [ ] React Native offline-first mobile app for field officers
- [ ] Bank/NBFC-facing API for the credit-appraisal use case

## Team

**Rajpriyan S** — Anna University

## License

[Add a license before publishing, e.g. MIT.]
