# Macys Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=macys-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=macys-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=macys-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=macys-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Oxylabs’ [Macy's Scraper](https://oxylabs.io/products/web-api/scrape/ecommerce/macys?utm_source=github&utm_medium=referral&utm_content=macys-scraper&groupid=877) is a dedicated endpoint for collecting public Macy's data, so you do not have to build and maintain the fetching layer yourself. New projects reach it through [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=macys-scraper&groupid=877); this guide explains how the Macy's Scraper works and provides code examples you can run.

- [What is the Macy's Scraper?](#what-is-the-macys-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the Macy's Scraper?

Macy's is a department store, so one listing usually covers a family of variants — size, colour,
width, length — each with its own availability and sometimes its own price. Collecting the parent
listing alone will tell you a garment exists but not which sizes you can actually buy.

Promotions are the other defining feature. Macy's runs frequent, overlapping sales with coupon
codes and category exclusions, so a displayed price is a point-in-time figure that may sit beside
a struck-through original and a "with offer" price. Record which of those you captured, or a price
series will quietly mix three different things.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=macys-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=macys-scraper&groupid=877) instead.

## How it works

You can get Macys results by providing your own URLs to our service. We can return the HTML for any Macys page you like.

### Python code example

The example below illustrates how you can get HTML of Macys page.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://www.macys.com/shop/sale?id=3536&trackingid=407x733169&m_sc=sem&m_sb=google&m_tp=trademark&m_ac=google_trademark_international&m_ag=macy%27score_exact&m_cn=ggl_trademark_intl_lithuania_exact&m_pi=go_cmp-94807774_adg-154238318312_ad-674544461209_kwd-252677959_dev-c_ext-102882313401_prd-&gad_source=1&gclid=cj0kcqiayewrbhddarisagp1mwsg3z6ogoqrztdycjyqio5togc316ldkwuqkkbhrmiv4i_ho0gcjlkaagl6ealw_wcb'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```
Find code examples for other programming languages [**here**](https://github.com/oxylabs/macys-scraper/tree/main/code%20examples)

### Output Example
```json
{
  "results": [
    {
      "content": "<!DOCTYPE html>\n<html lang=\"en\">\n<head>\n  <meta http-equiv=\"X-UA-Compatible\" content=\"IE=edge\">\n  <m ... </html>",
      "created_at": "2023-12-18 10:35:28",
      "updated_at": "2023-12-18 10:35:31",
      "page": 1,
      "url": "https://www.macys.com/shop/sale?id=3536&trackingid=407x733169&m_sc=sem&m_sb=google&m_tp=trademark&m_ac=google_trademark_international&m_ag=macy%27score_exact&m_cn=ggl_trademark_intl_lithuania_exact&m_pi=go_cmp-94807774_adg-154238318312_ad-674544461209_kwd-252677959_dev-c_ext-102882313401_prd-&gad_source=1&gclid=cj0kcqiayewrbhddarisagp1mwsg3z6ogoqrztdycjyqio5togc316ldkwuqkkbhrmiv4i_ho0gcjlkaagl6ealw_wcb",
      "job_id": "7142462363617271809",
      "status_code": 200
    }
  ]
}
```
With our Macys Scraper, you can easily pull public data from any Macys web page. Gather specific product details like the sizes available, color options, shipping details or material specifications to better understand the market and outshine your competitors. If you need assistance, feel free to reach out to our responsive support team through live chat or shoot us an email at support@oxylabs.io.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Price and markdown tracking | Regular, sale and promotional prices kept apart across a season |
| Variant availability | Which sizes and colours are in stock for a style, not just whether the style exists |
| Assortment research | Which brands and products appear in a category over time |
| Competitive benchmarking | The same brands and styles as they are priced at other department stores |
| Promotion calendar | When coupon and event pricing starts and ends, and how deep it goes |
| Brand coverage | Which labels Macy's carries in a category, and which are dropped between seasons |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=macys-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### How do I handle sizes and colours?

Treat them as variants of the listing, each with its own availability and sometimes its own price. A parent-only record will overstate what is actually buyable.

### Which price should I store?

Store them separately: the regular price, the sale price and any offer-conditional price. Macy's shows several at once, and mixing them produces a price history that is not comparable to itself.

### Does it render JavaScript?

Yes. Product variants and pricing load client-side, so request a rendered page. The example below handles that through the Universal source.

### Can I collect reviews?

Review text and ratings are on the public product page. Keep in mind that reviews are user-generated content and may carry personal data, so handle them accordingly.

### Is scraping Macy's legal?

Collecting publicly available information is generally permitted, but it depends on your jurisdiction, the data and your use of it. Check the site's terms and take your own legal advice.

## Learn more

- [Macy's Scraper API](https://oxylabs.io/products/web-api/scrape/ecommerce/macys?utm_source=github&utm_medium=referral&utm_content=macys-scraper&groupid=877) — the product page for this target
- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=macys-scraper&groupid=877) — parameters, sources and response formats
- [E-commerce scraping targets](https://oxylabs.io/products/web-api/scrape/ecommerce?utm_source=github&utm_medium=referral&utm_content=macys-scraper&groupid=877) — other marketplaces and retailers
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=macys-scraper&groupid=877) — usage, credentials and live chat

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=macys-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
