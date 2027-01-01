# StockItUp

**Track stocks like a pro.** StockItUp is a lightweight stock-tracking web app with live quotes, a personal watchlist, interactive charts and market news, built with plain HTML, CSS and JavaScript.

## Features

- **Real-time data** — live quotes and market indices from the [Finnhub](https://finnhub.io/) API
- **Personal watchlist** — add and track the stocks you care about
- **Interactive charts** — price charts for each stock
- **Market analysis & news** — latest headlines with relative timestamps
- **Stock search** — look up companies by name or ticker
- **Light / dark theme** and **auto-refresh**
- **Mock data mode** — works offline without an API key
- **Mobile optimized** responsive layout

## Pages

| File | Description |
|------|-------------|
| `index.html` | Landing page with live market preview and feature overview |
| `dashboard.html` | Main dashboard: watchlist, charts, indices and news |
| `script.js` | Data fetching, watchlist, charts, theme and refresh logic |
| `styles.css` | Styles and themes |
| `WebsiteDemoVideo.mp4` | Demo video of the website |

## Getting Started

No build step is needed.

1. Clone the repository:
   ```bash
   git clone https://github.com/Shambhavi500/StockItUp.git
   cd StockItUp
   ```
2. Open `index.html` in a browser, or serve the folder locally:
   ```bash
   npx serve .
   ```

### API configuration

Data settings are at the top of `script.js`:

```js
const API_CONFIG = {
    FINNHUB_API_KEY: 'your-finnhub-key',
    FINNHUB_BASE_URL: 'https://finnhub.io/api/v1',
    PROVIDER: 'mock' // 'finnhub' or 'mock'
};
```

The app starts with sample data, so it runs without a key. For live prices, get a free key from [finnhub.io](https://finnhub.io/register), add it above and set `PROVIDER` to `'finnhub'`.

## Tech Stack

HTML5 · CSS3 · JavaScript (ES6) · Finnhub API · Lucide Icons

## Author

Shambhavi Patil
