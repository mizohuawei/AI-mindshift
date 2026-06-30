# EGX30 — Constituents & Data Sources

> The EGX30 (formerly CASE 30) is the benchmark index of the Egyptian Exchange (EGX),
> tracking the 30 most active and highly capitalized companies. Membership is reviewed
> semi-annually (Feb / Aug), so **always confirm the current constituents via a live
> source before building a watchlist** — the list below is a reference snapshot, not
> a guaranteed live roster.

## Reference constituent snapshot (verify before use)

| Reuters / Code | Company (EN) | Sector |
|---|---|---|
| COMI | Commercial International Bank (CIB) | Banks |
| FWRY | Fawry for Banking Technology | Tech / Payments |
| TMGH | Talaat Moustafa Group | Real Estate |
| SWDY | Elsewedy Electric | Industrials |
| EKHO | Egyptian Kuwaiti Holding (USD) | Holding / Energy |
| EKHOA | Egyptian Kuwaiti Holding (EGP) | Holding / Energy |
| ABUK | Abu Qir Fertilizers | Chemicals / Fertilizers |
| MFPC | Misr Fertilizers Production (MOPCO) | Chemicals / Fertilizers |
| ESRS | Ezz Steel | Steel |
| EFIH | e-finance for Digital & Financial Inv. | Tech / Payments |
| HRHO | EFG Hermes Holding | Financial Services |
| ETEL | Telecom Egypt | Telecom |
| SKPC | Sidi Kerir Petrochemicals (Sidpec) | Petrochemicals |
| ORWE | Oriental Weavers | Textiles |
| JUFO | Juhayna Food Industries | Food & Beverage |
| EAST | Eastern Company | Tobacco |
| MASR | Madinet Masr for Housing & Dev. | Real Estate |
| PHDC | Palm Hills Developments | Real Estate |
| HELI | Heliopolis Housing & Development | Real Estate |
| AMOC | Alexandria Mineral Oils (AMOC) | Energy / Refining |
| CIEB | Crédit Agricole Egypt | Banks |
| SUGR | Delta Sugar | Food / Agriculture |
| CCAP | Citadel Capital (Qalaa Holdings) | Holding / Investment |
| ORAS | Orascom Construction | Construction |
| EFIC | Egyptian Financial & Industrial | Chemicals |
| GBCO | GB Corp (GB Auto) | Auto / Consumer Finance |
| ISPH | Ibnsina Pharma | Healthcare / Distribution |
| CLHO | Cleopatra Hospitals Group | Healthcare |
| BTFH | Beltone Financial Holding | Financial Services |
| ADIB | Abu Dhabi Islamic Bank - Egypt | Banks |

*Tickers/weights change at each review — treat as a starting watchlist universe only.*

## Trusted live-data sources (query these in order of preference)

1. **EGX official** — https://www.egx.com.eg (index level, indices page, disclosure news).
2. **Mubasher (Arabic)** — https://www.mubasher.info/markets/EGX — quotes, movers, news.
3. **Investing.com (Arabic)** — https://sa.investing.com/indices/egx-30 and per-stock pages.
4. **Reuters / LSEG** — index level & macro headlines (EGYPT, .EGX30 if available).
5. **Hapi Trade / Thndr / brokerage research notes** — sentiment & local commentary.
6. **CBE (Central Bank of Egypt)** — https://www.cbe.org.eg — rates, EGP/USD, macro drivers.

### Macro drivers to always check (they move EGX30 hard)
- EGP/USD exchange rate and any new devaluation/flotation news.
- CBE interest-rate decisions (MPC meetings).
- Inflation prints (CAPMAS), IMF program milestones, foreign inflows/outflows.
- Global oil & commodity prices (affect ABUK, MFPC, SKPC, AMOC, ESRS).

### Search query templates
- `EGX30 index today level change` / `مؤشر EGX30 اليوم اغلاق`
- `البورصة المصرية اليوم الاسهم الاكثر ارتفاعا وانخفاضا`
- `<ticker/company> stock price EGX today`
- `أخبار البورصة المصرية اليوم`
- `سعر الدولار مقابل الجنيه اليوم` (EGP/USD)
