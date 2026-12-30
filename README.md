# Stock Search

A web app for looking up stocks, following their prices and practising trades with a virtual wallet. Built with Angular, with a responsive layout for desktop and mobile.

![Stock Search on a laptop and a phone](docs/images/overview.png)

There is also an iOS version: [stockSearchApp](https://github.com/dreddyyerram/stockSearchApp).

## Features

- **Search** by ticker symbol, with suggestions as you type
- **Summary** with the latest price, daily high and low, company details, peers and an hourly price chart
- **Top news** for the company
- **Historical charts** with candlesticks, volume, moving average and volume by price
- **Insights** on insider sentiment, analyst recommendations and earnings surprises
- **Watchlist** for the stocks you want to follow
- **Portfolio** that starts with $25,000 of virtual money for buying and selling shares

## Screenshots

### Historical charts
![Candlestick chart with moving average, volume and volume by price](docs/images/charts.png)

### Insights
![Insider sentiment, recommendation trends and earnings surprises](docs/images/insights.png)

### Buying shares
<img src="docs/images/trade.png" alt="Buy window showing price, wallet balance, quantity and total" width="400">

### Portfolio
![Portfolio page with wallet balance and one holding](docs/images/portfolio.png)

*The four screenshots above use the sample data included in the app.*

## Built with

Angular 16, TypeScript, Angular Material, Bootstrap, Highcharts and RxJS. Market data comes from [Finnhub](https://finnhub.io), and the watchlist and portfolio are stored in MongoDB, both through a Node.js API.

## Running it locally

```bash
npm install
npm start
```

Then open `http://localhost:4200`.

This repository holds the front end, which expects the Node.js API at `/api`. To try the app without it, set `test` and `mongoTest` to `true` in `src/app/node-api.service.ts`. The app then shows built-in sample data for Apple and keeps your portfolio in the browser.

| Command | What it does |
|---|---|
| `npm start` | Development server |
| `npm run build` | Production build in `dist/` |
| `npm test` | Unit tests with Karma |
