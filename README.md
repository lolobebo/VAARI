# VAARI — Portfolio Tracker

VAARI is a simple investment portfolio calculator & tracker. This lightweight web app runs entirely in the browser (no server required). It stores data in localStorage, supports CSV import/export, and can optionally fetch current prices using Alpha Vantage.

Features
- Add / edit / remove holdings (symbol, quantity, buy price)
- Calculates current value, cost basis, unrealized profit/loss, and percent allocation
- CSV import & export
- Optional price fetch from Alpha Vantage (requires API key)
- Persistent data in browser via localStorage
- Ready to host on GitHub Pages

Quick start (no build)
1. Clone this repo:
   git clone https://github.com/lolobebo/VAARI.git
2. Open `index.html` in your browser, or enable GitHub Pages via repository Settings -> Pages -> Branch: main -> / (root)

Using Alpha Vantage (optional)
1. Get a free API key from https://www.alphavantage.co/
2. Open the app, click "Settings", paste your API key into the field and save.
3. Use "Fetch Prices (API)" to try updating current prices automatically (rate limits apply).

CSV format (supported for import)
- Header row: symbol,quantity,buy_price[,current_price]
- Example:
  AAPL,10,120.50,160.00

How to publish to GitHub Pages
1. Commit all files and push to your repo:
   git add .
   git commit -m "Initial VAARI portfolio tracker"
   git push origin main
2. In GitHub, open Settings > Pages, and set source to branch `main` and folder `/ (root)`.
3. Your site will be available at `https://<your-username>.github.io/VAARI/` after a few minutes.

License
- MIT
