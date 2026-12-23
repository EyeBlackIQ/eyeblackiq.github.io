# EyeBlackIQ

**Winter baseball model projections: win probability, projected runs, and probability scores.**

Public site: [eyeblackiq.com](https://eyeblackiq.com/)  
Also reachable at [eyeblackiq.github.io](https://eyeblackiq.github.io/), which redirects to the canonical host.

This repository publishes one public product: EyeBlackIQ.  
POD is omitted from the public product.

Separate products, not published here:
- 2027 Valuation Engine — offline roster desk
- Sports Market Ops Desk — private settlement board
- Baseball IQ — coaching decision lab

---

## What the public site shows

- Daily matchup projections for winter baseball leagues
- MLB futures as simulated title probability and projected season wins
- Results as outcomes, accuracy, Brier, and log-loss

Public pages show projections and probability scores. Projections, Futures, and Results are views of this one product.

---

## Repository layout

```
docs/                    ← GitHub Pages site
├── index.html           ← Projections, futures, results
├── methodology.html     ← How the model works
├── style.css
└── data/
    ├── today_slip.json
    ├── futures_board.json
    ├── day1_results_latest.json
    └── record.json
```

GitHub Pages publishes the `docs/` folder. The canonical host in the HTML is `https://eyeblackiq.com/`.

Daily publish writes the public slate, commits the public data files, and pushes `origin/main`:

```
powershell -File C:\EyeBlackIQ\kalshi-live-engine-protected\deploy\run_intl_daily.ps1
```

Pass `-NoPush` only when the run should stay local.

---

## Disclaimer

EyeBlackIQ is informational only, for research and entertainment.  
Not gambling advice. 18+ where required.

---

*© 2026 EyeBlackIQ*
