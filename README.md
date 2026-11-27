# SponsorOS — RISA Labs Growth APM assignment
**Kanchan Godara | Challenge B: Sponsorship Growth | Bengaluru**

SponsorOS is a local-first growth command center for a fictional CampusFest. Its north-star metric is cash actually received before the festival. It deliberately separates historical confirmed sponsorship value, simulated payment records and forecast cash. The deck contains exactly three slides, as requested.

### Working Link of Web Application
https://marvelous-tiramisu-632328.netlify.app
## 1. Quick start and deployment

**No API key / fastest demo:** extract this ZIP and open `index.html` in Chrome, Edge or Firefox. The file contains the original source records and all application code; no framework, package manager or internet connection is required. If local file access/storage is restricted, run the server below. The default Offline data analyst is a deterministic natural-language query engine, not a generative model. It computes answers from the current app state rather than returning fixed numerical responses.

**Recommended local run:** install Python 3.9+ if needed, open a terminal in the extracted `sponsoros` folder, then run:

```bash
python server.py
```

Open http://127.0.0.1:8000/ and choose **AI Copilot**. No Python packages are required. On Windows use `py server.py` if `python` is unavailable. Browser localStorage preserves changes within the same origin/browser profile; use **Data → Export saved state** to retain a copy. Clear/reset only when you want a fresh demo.

**Enable the embedded Gemini chatbot:** obtain your own Gemini API key from https://aistudio.google.com/ and set it in the server environment (never add the key to HTML or commit it). Start the same server and select Gemini in AI Copilot.

macOS/Linux:
```bash
export GEMINI_API_KEY='YOUR_KEY'
python server.py
```
Windows PowerShell:
```powershell
$env:GEMINI_API_KEY='YOUR_KEY'
py server.py
```
The optional `GEMINI_MODEL` environment variable overrides the default `gemini-2.5-flash`. Availability/quota may vary; select a model supported by your account. The server passes current source records, calculated metrics, editable plans, tasks and recent chat turns to Gemini at question time. It never exposes the API key in the browser. API failure falls back to local analysis with a visible warning. Task creation is deliberately a separate, confirmed action. No fine-tuning is necessary: retrieval/context grounding updates immediately when data changes. Generative model access was not verified because no key or external network was available in the build environment.

**Submission access:** this is a runnable demo, not a hosted URL. To publish the offline version, upload `index.html` to any static host (e.g., Netlify or GitHub Pages); share the resulting URL after testing it. To publish the Gemini version, adapt the local proxy to a server-side deployment with environment secrets, authentication, HTTPS, rate limits and restricted origins; the included server is intentionally bound to localhost. The source is synthetic, but do not publish private datasets or keys. The static deployment stores data separately in each browser, not in a shared backend.

## 2. Source, research and data quality

- Primary sources: RISA Labs Growth APM Assignment (1).pdf, pp. 1–4; original supplied `data/Sponsor Dataset.xlsx` (all 12 sheets, unchanged). The JSON version preserves every source row, including repeated IDs, and is embedded in the demo. See `data/source.json`.
- CampusFest 2025 is fictional, held 12–13 April 2025. History runs 15 Jan–20 Apr 2025. All source dates are interpreted as India local dates, selected date = end-of-day. City selection is a planning assumption, not a sourced fact about the historical event.
- Bengaluru is chosen because a mix of startup, technology, consumer, education and mobility companies can plausibly benefit from student recruitment, trial and opt-in engagement packages. This rationale is qualitative; external market-size and pricing benchmarks were not verified. Validate it with a prospect census, sponsor budget interviews and venue inventory before committing spend.
- Raw row counts: 180 brands, 270 contacts, 6 campaigns, 953 interaction rows (950 unique interaction IDs), 434 qualification versions (433 unique history IDs), 58 opportunities, 230 opportunity versions (228 unique history IDs), 3 activation links. Deduplication uses stable source IDs. Histories are full-state records: latest eligible version per entity as of selected date; never sum historical versions. Current qualification is not the same as opportunity stage. Distinct brands, contacts, attempts and opportunities are different denominators. Associations do not establish causal impact. Source timestamps are typed spreadsheet dates; exported ISO strings are treated as local wall-clock times, not converted to UTC.
- Original workbook reports no payment receipts, due dates, actual campaign budgets or cash collection rate. Confirmed value is not cash. In-kind commitments are excluded from the north-star metric. User-entered ledger entries are labeled simulated and never alter the workbook. The source also has limited rejection context and no causal experiments.

### Historical calibration: 11 April 2025 EOD (pre-event)

| Metric | Value |
|---|---:|
| Brands created | 180 |
| Deduplicated interactions | 948 |
| Distinct responding brands | 109 |
| Distinct meeting-held brands | 60 |
| Currently qualified brands | 60 (target 55) |
| Brands ever at proposal stage or later | 45 |
| Confirmed partnerships | 24 (target 28) |
| Confirmed cash opportunities | 20 |
| Confirmed cash face value | ₹20,00,000 |
| Confirmed in-kind | 4 opportunities, ₹2,40,000 |
| Actual cash collected | Unknown / not supplied |

These indicators are not a strictly nested funnel, so do not divide adjacent historical populations as causal stage conversion rates. The forward scenario uses explicitly nested prospect cohorts and assumed stage conversion rates.

| Historical channel | Reached brands* | Meeting brands | Confirmed cash deals | Confirmed cash value |
|---|---:|---:|---:|---:|
| Creator Network Referrals | 19 | 15 | 8 | ₹7,25,000 |
| Partner Interest Form | 17 | 13 | 6 | ₹6,35,000 |
| Warm Partner Introductions | 8 | 8 | 6 | ₹6,40,000 |
| Brand Discovery Email | 91 | 7 | 0 | ₹0 |
| Brand Leader LinkedIn | 37 | 10 | 0 | ₹0 |
| Past Conversation Revival | 20 | 7 | 0 | ₹0 |

*Distinct brands with any recorded interaction in the channel; overlap across channels is possible. Confirmed cash outcomes are credited to opportunity originating campaign, not to a causal attribution model. Source targets are the latest version effective 15 March 2025.

## 3. Growth target and model

North star: verified cash collected before festival opening, excluding in-kind and unpaid agreements. Use a six-week sprint, 12 student team members, campaign operating cap ₹1,50,000 and an assumed maximum of 42 sponsor packages (confirm venue inventory and exclusivity). Sponsorship delivery/venue costs are not included in the operating budget; this is gross cash, not profit. Base capacity is 300 / 12 / 6 = 4.17 unique prospects per person per week; stretch 360 / 12 / 6 = 5.0. Allow W1–2 acquisition/qualification, W2–4 proposal and negotiation, W4–6 signing, payment and reconciliation. Require a documented payment deadline and payment reference for every confirmed deal. Where possible request an advance upon signature and balance by event minus three days; no assumption that all signed deals pay in full.

Prospect criteria: student audience fit, cash budget, accessible decision maker, clear measurable activation, short approval cycle, payment readiness and category exclusivity. Illustrative segment pool of 300 (planning assumption, not city population): consumer/food/personal care 110; mobility 45; education 55; media/entertainment 40; technology/other 50. Count each brand once using a stable CRM identifier, primary cohort precedence: inbound, warm intro, creator referral, revival, outbound. Segments are planning categories, not a claim that source has a technology industry field. Cross-check exposure against existing sponsors and opt-outs.

| Rank / campaign | Prospects | Conv. | Proposals | Deals | Avg deal | Collect rate | Signed | Projected cash | Cost |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| P1 Intent-led partner form | 60 | 30 | 18 | 10 | ₹90k | 90% | ₹9.00L | ₹8.10L | ₹25k |
| P2 Alumni / partner intro | 70 | 25 | 15 | 9 | ₹1.20L | 90% | ₹10.80L | ₹9.72L | ₹35k |
| P3 Creator referrals | 70 | 28 | 16 | 9 | ₹1.00L | 85% | ₹9.00L | ₹7.65L | ₹40k |
| P4 Revival | 20 | 8 | 5 | 2 | ₹90k | 85% | ₹1.80L | ₹1.53L | ₹15k |
| P5 Targeted outreach | 80 | 16 | 8 | 3 | ₹1.20L | 80% | ₹3.60L | ₹2.88L | ₹35k |
| **Total** | **300** | **107** | **62** | **33** | | **87.37% weighted** | **₹34.20L** | **₹29.88L** | **₹1.50L** |

Formula per campaign: projected cash = deals × average deal value × collection rate (fraction of signed value received by cutoff). Total projected cash is the sum across exclusive cohorts. Rates are unverified assumptions, not historical payment rates. Base: 107/300 = 35.7%, 62/107 = 57.9%, 33/62 = 53.2%. Operational target rounded to ₹30L. Stretch: 360 prospects → 144 conversations → 84 proposals → 42 deals × ₹115,000 × 88% = ₹42,50,400. Stretch requires full inventory utilization, stronger sourcing and pricing, and faster collections without a larger campaign budget; treat as conditional, not promised. Downside: base signed value at uniform 70% collection = ₹23.94L; 20% fewer deals at same weighted value/rate ≈ ₹23.90L. To hit ₹30L with the base signed value, collection must reach 30/34.2 ≈ 87.72%.

Campaign spend allocations are estimates: P1 landing page/promotion and qualification tools ₹25k; P2 targeted alumni meetups and proposal materials ₹35k; P3 capped creator referral rewards and collateral ₹40k; P4 CRM cleanup and follow-up ₹15k; P5 research, personalization and tests ₹35k. Staff allocation is 2+3+3+1+3 = 12. Gross projected cash per ₹1 campaign spend = 19.92× overall; this is not net ROI because fulfillment and event costs are excluded. Incremental contributions are forecast cohort contributions (not measured causal lift); the primary cohort rule prevents double counting.

## 4. Prioritization and experimentation

Rank by forecast cash / campaign spend, then historical evidence, risk and execution capacity. P1 32.4×, P2 27.8×, P3 19.1×, P4 10.2×, P5 8.2×. P1–P3 merit most resources because they correspond to all historical confirmed cash commitments and plausible intent advantages. P4 and P5 remain deliberately small experiments; historical data show no confirmed cash for their channels. Do not fund mass email, expensive celebrity promotions or unqualified vanity leads.

| Experiment | Minimum test | Scale | Change | Stop | Key additional KPI |
|---|---|---|---|---|---|
| P1 form | 15 eligible submissions | ≥50% meaningful conversations | 30% to <50% | <30% | response SLA <24h, qualified share |
| P2 warm | 15 unique introductions | ≥35% | 20% to <35% | <20% | intro-to-meeting time |
| P3 creators | 20 referred brands | ≥40% | 20% to <40% | <20% | cost/qualified lead, deduplication |
| P4 revival | 10 dormant prospects | ≥40% | 20% to <40% | <20% | opt-outs, revived proposals |
| P5 outbound | 25 unique brands | ≥20% | 10% to <20% | <10% | delivery/opt-out, meeting quality |

Meaningful conversation = an eligible decision maker expresses substantive interest or holds a meeting; not just delivery/open. Compare distinct cohorts over the same time window; do not claim significance with these small sample sizes. Hold cost and offer fixed where feasible. Scale only after checking proposal quality, actual spend, package availability, and payment commitments. Test variants one at a time. Track week-end cash milestones ₹0, ₹2L, ₹6L, ₹12L, ₹20L, ₹29.88L. If collection lags: reconcile receipt ledger, contact finance and sponsors, prioritize deals with documented pre-event deadlines. If no due dates, ask for them rather than declare a payment overdue. Reallocate only unspent budget; update campaign owner/status and create a task. Consent: opt-in participation and no transfer of personal data without permission; respect opt-outs and category exclusivity.

## 5. Application architecture and functionality

- `index.html`: self-contained HTML, CSS and JavaScript, with all source records embedded. Overview, Campaigns, Sponsor pipeline, Cash ledger, Tasks, AI Copilot, Data tabs. All tables and calculations generated from live state. Date filters, campaign-level diagnostics and scenario edits update relevant analytics. Editable plan fields validate nested stages, numeric ranges, budget and inventory warnings. The pipeline is a read-only historical snapshot to preserve source integrity.
- Cash ledger: validated simulated receipts with unique reference, confirmed cash opportunity, positive amount and date after confirmation, cumulative cap at confirmed value; only pre-event dates count toward the metric. The unrecorded balance is not verified receivables. The default empty ledger is not an assertion that zero cash was historically received.
- Execution: owner, deadline, campaign status and tasks; task status updates, delete, confirm-before-create from Copilot. Persistence in browser localStorage, not multi-user database. State export is available. No automatic messages or external payments.
- Local analyst: deterministic query routing over real current state, with arithmetic for channel ranking, funnel, dates, individual brands, cash commitments vs receipts, forecast, uniform collection scenario, budget-cut heuristic and task proposals. It supports limited follow-ups and admits unsupported questions. No hardcoded numerical answers. The language interpretation is limited; the optional Gemini mode provides broader conversational analysis using the same data.
- `server.py`: Python standard-library HTTP server; optional API proxy. `data/Sponsor Dataset.xlsx`: original unchanged workbook. `data/source.json`: raw source records for inspection. `index.template.html`: editable source template; replace `__SOURCE__` with JSON (escape `</` as `<\/`) to regenerate standalone HTML.
- Tools used: ChatGPT for coding, design and reasoning; pandas/openpyxl for source conversion; JavaScript/HTML/CSS; Python standard library; PptxGenJS and LibreOffice for the slide deck and PDF. No paid API subscription was used in this build. Source facts checked programmatically; no current external research was available.

## 6. Evaluator demo script (2–3 minutes)

1. Open Overview; select 11 Apr 2025. Confirm 180 brands, 60 qualified, 24 confirmed, ₹20L cash commitments. Change the date to 15 March and see earlier counts/values. Return to 11 April.
2. Open AI Copilot and ask “Which campaign is best?” then “Why?”; the local analyst ranks current confirmed cash by campaign and warns it is not ROI. Ask “How much cash was actually collected?” → original data cannot answer; simulated ledger is separate.
3. Open Campaigns. Reduce P1 collection from 90% to 80%. Forecast becomes ₹28.98L, target gap ₹1.02L. Ask “What is our forecast and target gap?” and check updated result. Ask “What if collection rate is 70%?” or “Reduce budget by 30%”. Restore base plan if desired.
4. Open Cash ledger; choose a confirmed cash sponsor, enter ₹1,000 dated 11 Apr 2025, reference SIM-001. Overview and AI answer should now show ₹1,000 recorded simulated receipts; source confirmed cash remains ₹20L and original actual receipts unknown. Remove the test entry later if needed.
5. Ask “Create a task to follow up payments”. Review owner and due date, confirm. Tasks lists the new task; change its status and reload the page to verify persistence. The chatbot cannot write a task without confirmation.
6. Ask “Why did Beardo reject us?” The analyst should not invent a reason; inspect Beardo's actual history. Ask for an unknown field, e.g. sponsor's internal marketing budget, and expect an insufficiency response. In Gemini mode ask follow-ups over unfamiliar source fields; inspect cited IDs and verify computations against source.

## 7. Verification and limitations

Verified: source workbook counts and pre-event totals independently calculated in Python; JavaScript syntax check; Node VM tests for historical metrics, as-of filtering, changing plan calculations, persisted state, simulated ledger entry, cash uncertainty response, confirm-to-create task, and rendering markup for all seven tabs. Local Python server served the exact HTML; no-key API response handled. Slides exported to exactly 3 PDF pages and visually inspected. The environment blocked Chromium navigation (including local file and test URL), so a full real-browser end-to-end visual interaction test was not completed. Test the local app in your own browser before final submission. Gemini endpoint could not be exercised without external access and credentials; optional integration is implemented but not live-verified. The local fallback is not a fully general LLM chatbot and may decline unfamiliar queries, so enable and test Gemini for the strongest submission. Historical source data is synthetic; forecasts are estimates, not measured results. No shared database, authentication, production hosting, payment integrations, verified receipt evidence, or causal experiment results are included. Verify the candidate name on slide 1 before submission.
