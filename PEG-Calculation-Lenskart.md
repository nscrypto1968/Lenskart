# How to Calculate Lenskart's PEG (FY24 → FY26)

**PEG = P/E Ratio ÷ Earnings Growth Rate (%)**

PEG normalises the P/E for how fast earnings are growing. Rule of thumb: PEG < 1 = cheap, PEG ≈ 1 = fairly valued, PEG > 2 = expensive.

---

## Step 1 — Get the audited earnings (consolidated)

| Metric (₹ crore) | FY23 | FY24 | FY25 | FY26 |
|---|---|---|---|---|
| Revenue from operations | 3,788.0 | 5,427.7 | 6,652.5 | 8,814.0 |
| Profit/(loss) for the year (reported) | **(637.6)** | **(10.2)** | **297.3** | **500.9** |
| Basic EPS (₹, bonus-adjusted) | (0.43) | **(0.11)** | **1.77** | **2.91** |

*Sources: RHP "Summary of Restated Consolidated Financial Information" (FY23–FY25); Annual Report 2025-26, Consolidated Statement of P&L p.239 (FY26). ₹ in million in the reports ÷ 10 = ₹ crore.*

**Earnings-quality adjustments you must know:**
- **FY25 PAT is flattered by ~₹178 cr of one-offs** in "other income": ₹167.2 cr FVTPL gain on deferred consideration (Owndays acquisition) + ₹10.7 cr gain on fair value of call option (RHP note, "Other income" break-up). Core FY25 PAT ≈ ₹120–130 cr.
- **FY26 PAT includes a ₹15.7 cr exceptional loss** (Note 52). Ex-exceptionals FY26 PAT ≈ ₹516.7 cr.

---

## Step 2 — Get the market value

| Item | Value | Source |
|---|---|---|
| Share price (NSE, 28 Aug 2026) | **₹636** | Kotak Neo / Bajaj Finserv / Screener |
| Shares outstanding (post-IPO) | ~1,740 cr (1,685.6 cr pre-issue + fresh issue) | IPO Note 2 / RHP |
| Market cap | **~₹1,10,646 cr** | Kotak Neo / Bajaj Finserv |

---

## Step 3 — Compute the P/E

| Basis | PAT (₹ cr) | P/E = Mkt Cap ÷ PAT | or P/E = Price ÷ EPS |
|---|---|---|---|
| FY26 reported PAT | 500.9 | **220.9x** | 636 ÷ 2.91 = **218.6x** |
| FY26 ex-exceptionals | 516.7 | 214.2x | — |
| FY25 reported PAT | 297.3 | 372.1x | 636 ÷ 1.77 = 359.3x |

---

## Step 4 — Compute earnings growth (the tricky part)

**FY24 → FY26 CAGR is NOT calculable** because FY24 was a loss (₹-10.2 cr). You cannot compound a growth rate from a negative base — the formula (FY26/FY24)^(1/2) − 1 is meaningless. Same for FY23 → FY26 (FY23 was also a loss).

So the cleanest trailing growth measures are **FY25 → FY26**:

| Growth measure | Formula | Result |
|---|---|---|
| EPS growth FY25→FY26 | (2.91 − 1.77) ÷ 1.77 | **+64.4%** |
| PAT growth FY25→FY26 (reported) | (500.9 − 297.3) ÷ 297.3 | +68.5% |
| Revenue growth FY25→FY26 | (8,814.0 − 6,652.5) ÷ 6,652.5 | +32.5% |
| Revenue 2-yr CAGR FY24→FY26 | (8,814.0 ÷ 5,427.7)^0.5 − 1 | +27.4% |

---

## Step 5 — Compute the PEG

**PEG = P/E ÷ growth (use the growth % as a whole number)**

| Scenario | P/E | Growth used | PEG |
|---|---|---|---|
| **Base case (recommended)** — FY26 EPS × EPS growth FY25→FY26 | 218.6x | 64.4% | **3.4** |
| FY26 PAT × reported PAT growth | 220.9x | 68.5% | **3.2** |
| FY26 PAT × revenue growth (rough proxy) | 220.9x | 32.5% | **6.8** |
| Normalised (FY26 ex-except. ÷ FY25 core ~₹130 cr) | 214.2x | ~300% | **~0.7 — distorted, don't use** |
| Forward (FY26 EPS × FY27E PAT growth 15–20% per one analyst note) | 218.6x | ~17.5% | **~12.5** |

---

## Bottom line

1. **You can't compute a meaningful PEG from FY24→FY26** — FY24 was a loss, so there's no valid 2-year EPS CAGR. Any PEG you see for Lenskart must be built on FY25→FY26 (or forward FY27) growth, and should be labelled as such.
2. On the cleanest trailing basis — **PEG ≈ 3.2–3.4** — comfortably in "expensive" territory vs. the <1.0–2.0 rule of thumb. Even the FY26 P/E of ~220x alone is extreme for a company whose FY25 profit was inflated by one-off gains.
3. Watch out for **base distortion**: because FY25 PAT included ~₹178 cr of one-offs, reported FY25→FY26 growth (68%) *understates* real momentum; using core FY25 (~₹130 cr) makes growth look ~3x and PEG ≈ 0.7 — both extremes show how fragile the number is. State which earnings base you used.

**Quick formula to reuse:** `PEG = Market Cap ÷ PAT ÷ (EPS growth in %)` — e.g., 1,10,646 ÷ 500.9 = 220.9 → 220.9 ÷ 64.4 = **3.4**.
