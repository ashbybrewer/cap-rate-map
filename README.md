# CAP//RATE — the insurance-adjusted cap rate map

**[Launch the live instrument →](https://ashbybrewer.github.io/cap-rate-map/)**

Investors still underwrite single-family deals with 2021-era insurance assumptions. This
instrument re-prices every county in the FIO dataset: the same house, the same rent, the
same expense stack — first with its 2021 homeowners premium, then with its current one.
The difference is the **insurance drag**, in basis points of cap rate. In most of the
Midwest it is noise. On the Gulf, it is the deal.

Companion to [The Premium Map](https://ashbybrewer.github.io/premium-map/), which supplies
the county premium series.

Everything is a single `index.html` + vendored D3 — double-click it from `file://` and it
works. Deep links encode full state, e.g.
[`#l=dr&s=FL`](https://ashbybrewer.github.io/cap-rate-map/#l=dr&s=FL) (insurance-drag lens,
Florida) or
[`#l=cn&c=12086&p=450000&r=2600`](https://ashbybrewer.github.io/cap-rate-map/#l=cn&c=12086&p=450000&r=2600)
(Miami-Dade with a $450k / $2,600-mo deal loaded in the calculator).

## Every figure is SOURCED or MODELED

| Figure | Tag | Source |
|---|---|---|
| Home value (per county) | **SOURCED** | Zillow ZHVI, all-homes mid-tier, smoothed & seasonally adjusted, latest month (May 2026) |
| Market rent (1,345 counties) | **SOURCED** | Zillow ZORI, all-homes asking rent, latest month (May 2026) |
| Market rent (1,650 fallback counties) | **SOURCED** | HUD FY2026 Fair Market Rent, 3-bedroom (a 40th-percentile rent — understates market; basis flagged per county) |
| Effective property-tax rate | **SOURCED** | ACS 2019–23 5-yr: median real-estate taxes paid (B25103) ÷ median home value (B25077); national-median 1.1% fallback where ACS is suppressed (**MODELED**, flagged) |
| Homeowners premium 2018–2022 | **SOURCED** | Treasury FIO PCMI public subset, decile-weighted ZIP→county means (built by [premium-map](https://github.com/ashbybrewer/premium-map)) |
| Homeowners premium 2023–2025 | **MODELED** | 2022 base escalated on S&P Global Market Intelligence approved-rate anchors: +12.7% (2023), +10.4% (2024), +6.0% (2025) |
| Non-renewal rate 2023 | **SOURCED** | Senate Budget Committee county file (via premium-map) |
| Operating-expense stack | **MODELED** | 5% vacancy + 8% management + 10% maintenance & capex = 23% of gross rent |
| Cap rates & drag | **MODELED** | arithmetic on the above |

## Method

For each county:

```
gross            = 12 × rent
EGI              = gross × (1 − 0.23)                  # vacancy, mgmt, maint/capex
property tax     = ACS effective rate × ZHVI value
NOI @ 2021 ins.  = EGI − tax − premium_2021            # what a 2021 pro-forma assumes
NOI @ current    = EGI − tax − premium_2025
cap rate         = NOI ÷ ZHVI value
insurance drag   = (premium_2025 − premium_2021) ÷ value × 10,000   # bps
```

The **deal calculator** replaces value and rent with your list price and rent. The premium
scales proportionally with price (premium ≈ replacement cost ≈ value — **MODELED**); the
county's tax *rate* is applied to your price. The breakeven line converts the premium
increase into the extra monthly rent needed to restore the 2021 cap rate, net of the 23%
stack.

### Lenses

- `cn` — **Effective cap rate** after current insurance (the headline)
- `c21` — Cap at the 2021 premium (the number stale pro-formas still print)
- `dr` — **Insurance drag**, bps of cap rate lost to premium escalation since 2021
- `is` — Insurance as % of gross rent (Miami-Dade: ~43%; Cuyahoga OH: ~10%)
- `gy` — Gross yield, the only fully SOURCED ratio (12 × rent ÷ value)

## Caveats that matter

- **Levels vs differences.** ZHVI is a mid-tier owner-occupied index, not investor purchase
  prices; investor stock is usually cheaper, so absolute cap-rate levels here run low. The
  instrument's point is the *cross-county comparison* and the *insurance drag*, which are
  robust to a level shift.
- **FMR fallback.** In 1,650 mostly-rural counties the rent basis is HUD's 40th-percentile
  3-BR FMR, which understates market rent and therefore understates cap rates there. Basis
  is flagged per county and in the tooltip.
- **FIO composition smoothing.** County premiums are decile-weighted ZIP means from the FIO
  public subset and are composition-smoothed (~+7.5 pp national growth vs FIO's
  policy-weighted headline). Florida's *negative* 2018–22 escalation in the raw panel is a
  carrier-exit composition artifact — documented in the premium-map methodology, not
  "fixed."
- **Bps drag denominators.** Drag is expressed per dollar of ZHVI value, so cheap-house
  counties (Delta MS, southwest OK, west TX) top the drag table with modest dollar
  increases. That is the correct underwriting arithmetic — a $600 premium hike on an $80k
  house really is ~75 bps — but read the dollar figures alongside.
- **2025 premium is MODELED.** FIO's public subset ends in 2022; escalation to 2025 uses
  statewide-average approved-rate anchors applied uniformly, which understates within-state
  coastal/wildland dispersion. True current premiums in the worst ZIPs are higher than
  shown.

## Reproduce

```bash
bash pipeline/fetch.sh     # pulls Zillow, HUD, ACS; copies premium-map county metrics
python3 pipeline/build.py  # writes data/counties.js, data/national.js, processed CSV
open index.html            # no server needed
```

Requires Python 3 + `openpyxl`. `raw/` inputs are committed so the build is reproducible
even if an upstream URL rots. The county topology is
[us-atlas counties-10m](https://github.com/topojson/us-atlas) (arrives unprojected;
rendered with `d3.geoAlbersUsa`).

## License

MIT. Data remain subject to their original terms (Zillow Research data are free to use
with attribution; HUD, Census, and Treasury data are public domain).
