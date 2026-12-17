# Amazon Price Tracker

A Python script that checks the price of an Amazon product and sends an email alert when it drops below a target price.

## How it works

1. **Request:** fetches the product page with `requests`, using browser-like headers so Amazon serves the normal page.
2. **Parse:** uses `BeautifulSoup` to extract the product title and current price from the HTML.
3. **Clean:** strips the currency symbol and converts the price to a `float`.
4. **Compare:** checks the price against a target (`BUY_PRICE`).
5. **Alert:** if the price is below the target, sends an email with the product name, price and link via `smtplib` (SMTP over TLS).

```
Amazon product page -> requests -> BeautifulSoup -> price (float) -> below target? -> email alert
```

## Tech stack

- Python 3
- `requests`: HTTP requests
- `beautifulsoup4`: HTML parsing
- `smtplib`: sending email
- `python-dotenv`: loading credentials from a `.env` file

## Setup

**1. Clone the repo and install dependencies**

```bash
git clone https://github.com/ChinmayiCM/AmazonLiveWebScrape.git
cd AmazonLiveWebScrape
pip install requests beautifulsoup4 python-dotenv
```

**2. Create a `.env` file** in the project folder:

```
SMTP_ADDRESS=smtp.gmail.com
EMAIL_ADDRESS=your_email@gmail.com
EMAIL_PASSWORD=your_app_password
```

- For Gmail, use an **App Password** (Google Account -> Security -> 2-Step Verification -> App passwords), not your normal password.
- Never commit `.env`. Add it to `.gitignore`.

**3. Set the product and target price** in the script:

```python
url = "https://www.amazon.com/dp/<PRODUCT_ID>"
BUY_PRICE = 70
```

**4. Run it**

```bash
python main.py
```

(Replace `main.py` with your script's file name.)

## Example output

```
69.99
<product title>
```

If the price is below `BUY_PRICE`, you receive an email with the subject **"Amazon Price Alert!"**.

## Limitations

- Tracks a single hardcoded product.
- Runs once per execution; it has to be re-run (or scheduled) to check again.
- Amazon changes its page layout and may block automated requests (CAPTCHA), which can break the selectors for the price and title.
- Prices are parsed assuming a `$` format.

## Future improvements

- Schedule runs automatically (cron, Windows Task Scheduler or GitHub Actions).
- Track multiple products from a list or CSV.
- Store price history (CSV or database) and chart price changes over time.
- Add error handling for blocked requests and missing elements.
- Remove the debug `print(soup.prettify())` or put it behind a flag.

## Disclaimer

Built for learning purposes. Automated scraping may violate a website's terms of service; use responsibly and at a low request rate.
