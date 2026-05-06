# 📊 Research Desk v2 — Live NSE/BSE Equity Research Generator

Institutional equity research reports powered by **real live NSE/BSE data** + Google Gemini AI.
100% free. No credit card. 1500 reports/day.

---

## What's New in v2
- ✅ **REAL live data** from NSE/BSE via Yahoo Finance
- ✅ 4 years of actual financial statements (P&L, Balance Sheet, Cash Flow)
- ✅ Live P/E, EV/EBITDA, P/B, ROE, margins
- ✅ Analyst consensus & price targets
- ✅ 5-year price performance
- ✅ AI analysis built on real numbers, not guesses

---

## Deploy to Netlify (5 minutes)

### Step 1 — Free Gemini API Key
1. Go to https://aistudio.google.com/app/apikey
2. Sign in with Gmail → Create API Key → Copy (starts with AIza...)

### Step 2 — Upload to GitHub
1. Go to github.com → New repository → name: `research-desk`
2. Upload ALL files from this folder (keep folder structure intact)
3. Commit changes

### Step 3 — Deploy on Netlify
1. Go to netlify.com → Sign up with GitHub
2. Add new site → Import from GitHub → pick `research-desk`
3. Build settings are auto-detected from netlify.toml
4. Click Deploy

### Step 4 — Add Environment Variable
1. Netlify dashboard → Site configuration → Environment variables
2. Add variable:
   - Key:   GEMINI_API_KEY
   - Value: AIza... (your key)
3. Save → Deploys → Trigger deploy

### Done ✅
Your live URL: https://your-site.netlify.app

---

## File Structure
```
research-desk/
├── public/
│   └── index.html                    ← Frontend
├── netlify/
│   └── functions/
│       └── generate.js               ← Backend (real data + Gemini)
├── netlify.toml                      ← Config
├── package.json                      ← Dependencies (yahoo-finance2)
└── README.md
```

---

## Supported Tickers
Any NSE/BSE listed company. Examples:
RELIANCE, TCS, HDFCBANK, INFY, ICICIBANK, ZOMATO, WIPRO,
TATAMOTORS, SUNPHARMA, ADANIENT, BAJFINANCE, ITC, HINDUNILVR,
MARUTI, NESTLEIND, KOTAKBANK, AXISBANK, SBIN, ONGC, NTPC

---

*For informational purposes only. Not financial advice.*
