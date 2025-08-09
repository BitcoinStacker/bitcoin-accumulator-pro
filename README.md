# Bitcoin Accumulator Pro 🚀💰

*Visualize your path to Bitcoin accumulation*

A sophisticated tool that calculates when your daily Bitcoin investments will reach your target amount, based on projected growth rates.

## Features ✨

- **Real-time Price Data**: Fetches current BTC price from CoinGecko API
- **Customizable Targets**: Set any BTC accumulation goal (default: 1 BTC)
- **Growth Projections**: Adjustable annual growth rate (default: 50%)
- **Detailed Analytics**:
  - Days required to reach target
  - Projected completion date
  - Total investment amount
  - Portfolio value projection
- **Interactive Chart**: Visualize accumulation progress over time
- **Responsive Design**: Works on desktop and mobile devices

## How to Use 🛠️

1. **Set Your Parameters**:
   - Enter daily investment amount (USD)
   - Adjust expected annual growth rate
   - (Optional) Click "Advanced Settings" to change target BTC amount

2. **Calculate**:
   - Click "Calculate Accumulation"
   - View detailed results and interactive chart

3. **Interpret Results**:
   - See exact days needed to reach your target
   - View projected completion date
   - Analyze investment vs. portfolio value

## Technical Details ⚙️

- **Frontend**: Pure HTML/CSS/JavaScript
- **Charting**: Chart.js for visualizations
- **API**: CoinGecko for real-time price data
- **Design**: Modern dark theme with Bitcoin orange accents
- **Dependencies**: 
  - Chart.js (via CDN)
  - Font Awesome icons
  - Google Fonts (Orbitron + Roboto)

## Installation 💻

No installation required! Simply:
1. Download the `index.html` file
2. Open in any modern browser
3. Or deploy to GitHub Pages for web hosting

## Customization 🎨

Adjust these variables in the code:
```javascript
// In calculateAccumulation() function:
const dailyInvestment = parseFloat(dailyInvestmentInput.value);
const growthRate = parseFloat(growthRateInput.value) / 100;
const targetBtc = parseFloat(targetBtcInput.value); // Change default in HTML
