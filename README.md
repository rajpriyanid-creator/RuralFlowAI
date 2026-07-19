# RuralFlow AI

**AI-Powered Cash Flow Prediction, Risk Intelligence & Decision Support
Platform for Rural Micro Enterprises**
Built for the NABARD Hackathon, Global Fintech Fest 2026.
*Predict Early. Explain Clearly. Act Smart. Grow Sustainably.*

RuralFlow AI predicts the cash flow of rural micro enterprises — SHGs,
FPOs, dairy farmers, poultry farms, food processors, handicraft businesses
and rural retailers — 3 to 6 months ahead, explains *why* in plain
language, rates overall financial health with a simple traffic-light
score, and recommends the next concrete action for the owner or their
supporting field officer.

## Why

Millions of rural micro enterprises lack formal credit histories and
proactive financial guidance. Monitoring today is manual, so early
warning signs of stress are often missed — leading to delayed
interventions, liquidity issues and avoidable credit risk. Meanwhile,
UPI transactions, market prices and climate data already carry a
real-time signal of enterprise health that goes almost entirely unused.
RuralFlow AI closes that gap — and instead of stopping at a warning, it
answers: *what will happen, why, how serious is it, what should I do now,
and which enterprise should be visited first.*

## What's in this repo

- **`ruralflow-ai-prototype.html`** — the working prototype. A single,
  dependency-free HTML/CSS/JS file: open it directly in any browser, no
  build step and no backend required. Simulates 8 enterprises across 5
  sectors and implements:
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
- **`ruralflow-ai-idea-deck.pptx`** — the 9-slide hackathon idea deck, with clickable in-deck navigation from the title slide.
- **`ruralflow-ai-submission-content.md`** — copy-paste text for the
  hackathon submission form.
- **`ruralflow-ai-demo-video-script.md`** — a shot-by-shot script for the
  3-minute demo video.

## Running the prototype

No installation needed:

```bash
open ruralflow-ai-prototype.html      # macOS
xdg-open ruralflow-ai-prototype.html  # Linux
```

Or just double-click the file. Everything — mock data generation,
forecasting, health scoring, the timeline, next-best-action engine, voice
assistant and heatmap — runs client-side in the browser.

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

## Team

Rajpriyan S - Anna Uni

## License

[Add a license before publishing, e.g. MIT.]
