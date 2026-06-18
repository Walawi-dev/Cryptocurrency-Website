# Cryptocurrency Website

A modern, static cryptocurrency landing page built with HTML, CSS, and JavaScript. This project showcases a responsive hero section, navigation, and live cryptocurrency pricing pulled from the CoinGecko API.

## Features

- Clean, responsive landing page design
- Live price fetch for Bitcoin, Ethereum, and Dogecoin
- Mobile-friendly layout with scalable hero section
- Static site structure using plain HTML, CSS, and JavaScript
- Designed for easy customization and extension

## Project Structure

- `index.html` - Main landing page markup
- `style.css` - Styling for the page layout, typography, buttons, and coin cards
- `script.js` - Fetches live cryptocurrency prices from CoinGecko and updates the UI
- `images/` - Asset folder containing logo, coin icons, and background visuals

## How to Use

1. Clone or download the repository.
2. Open `index.html` in your browser.

> For the best local development experience, use a local server or VS Code Live Server to avoid any browser restrictions on local file requests.

## Live Crypto Data

The page uses the CoinGecko API endpoint:

`https://api.coingecko.com/api/v3/simple/price?ids=bitcoin%2Cethereum%2Cdogecoin&vs_currencies=usd`

This populates the Bitcoin, Ethereum, and Dogecoin price cards in USD.

## Customization Ideas

- Add more coins by extending the API request and page cards
- Add sections for features, market trends, or user testimonials
- Replace static navigation links with smooth scrolling anchors
- Add a dark/light theme toggle
- Add mobile menu support

## Notes

- No build tools or dependencies required
- Works as a static website
- Ensure internet connectivity for real-time price data

## License

This project is free to use and customize.
