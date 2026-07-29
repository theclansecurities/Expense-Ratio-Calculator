# 📊 Expense Ratio Calculator — MF & ETF

A fully client-side, interactive calculator that shows how mutual fund and ETF expense ratios silently erode your wealth over time. Built with plain HTML, CSS, and JavaScript — no frameworks, no dependencies except Chart.js.

---

## 🚀 Live Demo

> Upload `expense_ratio_calculator.html` to any static host (GitHub Pages, Netlify, Vercel) and share the link. No server needed.

---

## 💡 What It Does

Most investors focus only on returns. This calculator forces you to see the other side — **how much of your potential corpus goes to fund expenses** — and compares two funds side by side so the cost difference is impossible to ignore.

### Key Features

- **SIP & Lump Sum modes** — switch between monthly SIP and one-time lump sum investment
- **MF vs ETF toggle** — pre-fills typical expense ratios for each type when you switch
- **Two-fund comparison** — enter any two funds with custom names and expense ratios
- **Auto net return** — net return = gross return − expense ratio, recalculated live
- **Three result tabs:**
  - 📈 Year-wise Projection — corpus growth per year for both funds
  - 💸 Expense Paid — year-by-year fee amount paid to each fund, with cumulative totals
  - 📊 Expense Chart — visual line chart of fees paid over time with hover tooltips
- **Wealth erosion bars** — visual breakdown of how much of your gross corpus each fund takes as fees
- **Insight sentence** — plain-language summary of exactly what choosing the costlier fund costs you
- **Light / Dark mode** toggle
- **All values in ₹**, formatted in Lakh / Crore shorthand

---

## 🧮 How the Math Works

| Formula | Description |
|---|---|
| `Net Return = Gross Return − Expense Ratio` | Expense ratio is deducted from your return annually |
| `SIP FV = PMT × [(1+r)^n − 1] / r × (1+r)` | Standard SIP future value, compounded monthly |
| `Lump Sum FV = P × (1+r)^n` | Standard compound interest |
| `Fee Cost = Gross Corpus − Net Corpus` | Opportunity cost of the expense ratio |
| `Implied Yield Decay` | Shown in the Rent & Invest tab of the paired calculator |

> **Note:** This is an opportunity-cost model. The expense ratio doesn't come out of your pocket directly — it reduces the return the fund generates for you. The "fee paid" shown is what your corpus *would have been* without that drag.

---

## 🏦 Index Return Reference (10-yr CAGR, built into quick-pick)

| Index | 10-yr CAGR |
|---|---|
| FD | 6.95% |
| Conservative estimate | 10.82% |
| Nifty 50 | 14.69% |
| Nifty 100 | 14.80% |
| Nifty 500 | 15.58% |
| Nifty Midcap 100 | 18.32% |
| Nifty Midcap 50 | 20.37% |

*Source: niftyindices.com historical data. Past returns ≠ future guarantees.*

---

## 📁 File Structure

```
expense_ratio_calculator.html   ← Single self-contained file, open in any browser
```

No build step. No npm install. No config. Just open the file.

---

## 🛠 How to Use

1. Choose **SIP** or **Lump Sum**
2. Choose **Mutual Fund** or **ETF** (pre-fills typical expense ratios)
3. Enter your **investment amount**, **period**, and **expected gross return**
4. Name your two funds and enter their **expense ratios**
5. Results update live — switch tabs to explore projections, expense breakdown, and chart

---

## 📌 Assumptions & Limitations

- Expense ratio is modelled as a reduction in annual return, not a direct monthly deduction
- SIP is compounded monthly
- Does not account for exit loads, STT, or capital gains tax
- Past index returns are used for reference only — actual future returns will differ
- All currency is Indian Rupee (₹)

---

## 🧑‍💻 Tech Stack

| Layer | Technology |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 with CSS custom properties (light/dark theming) |
| Logic | Vanilla JavaScript (ES6+) |
| Charts | [Chart.js 4.4.1](https://www.chartjs.org/) via CDN |
| Fonts | Google Fonts (Fraunces + DM Mono) |

---

## 🤝 Contributing

Pull requests are welcome. If you find a calculation error, please open an issue with the input values and expected output so it can be reproduced.

---

## 📄 License

MIT License — free to use, modify, and distribute.
