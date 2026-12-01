# Shopee Brazil Scraper - Flash Sales, Shops, Reviews (No Login)

Shopee Brazil without login: today's and tomorrow's flash sales with units sold and stock, shop reputation with the featured product's sales, shop reviews by stars, product details with stock per variation, keyword suggestions and official shops. From $0.30 per 1,000.

**[Run it on Apify](https://apify.com/pomlabs/shopee-brazil-scraper?utm_source=github&utm_medium=readme&utm_campaign=shopee-brazil-scraper)**: no install, free credit on a new Apify account.

Data from **Shopee Brazil (shopee.com.br) without login, cookies or an account**: the **flash sales** of today and tomorrow **with units sold and stock left**, the **reputation of any shop** (good, neutral and bad ratings, response rate, cancellation rate, followers) **with the sales of its featured product**, **shop reviews filtered by stars**, **product details with stock per variation**, **search suggestions** and the **directory of 2,000 official shops**.

## Why this one

- **Units sold and stock without login:** every flash sale item comes with `sold` (all-time units sold), `stock` and the flash sale stock, plus price, list price, discount and rating. Most Shopee scrapers say sold counts and stock need a login.
- **Full shop reputation:** good / neutral / bad ratings, star rating, followers, response rate and time, cancellation rate, official and preferred badges, item count, when it opened and when it was last active.
- **The featured product of a shop with its sales:** units sold in the last 30 days and in total, likes, reviews, price range.
- **Shop coupons and categories:** the active coupon codes of a shop (minimum spend, discount, valid until, how much was claimed) and its categories with item counts.
- **Bad reviews in one call:** `reviewStars: 1` returns only the 1-star reviews of a shop, with product, variation, text, photos and the seller's reply.
- **Product details:** title, description, images, brand, categories, attributes, every variation with its stock, shop city and condition.
- **Keyword suggestions:** what Shopee suggests for a keyword, in order: the search terms buyers use.
- **No login, no cookies:** nothing to set up and no account at risk.

## Input

| Field | What it does |
|---|---|
| `mode` | `auto` (default: a product link gets the product, a shop link or id the shop, a word or nothing today's flash sales filtered by it), `flash_sales`, `discover`, `shop`, `shop_reviews`, `product`, `keywords` or `official_shops` |
| `queries` | Shop links, usernames or ids (`shop`, `shop_reviews`); product links (`product`); keywords (`keywords`); for `flash_sales` and `official_shops`, optional words to filter by name. Up to 50 |
| `maxResults` | Rows per query (default 50; reviews up to 2,000 per shop) |
| `session` | `flash_sales`: `all` (now and next, default), `current` or `next` |
| `reviewStars` | `shop_reviews`: 1 to 5 for only those stars; 0 for all |
| `includeCouponsAndCategories` | `shop`: also the coupons and categories (default on) |

Links accepted: `https://shopee.com.br/<shop>`, `https://shopee.com.br/shop/<id>`, `https://shopee.com.br/product/<shop>/<item>` and `https://shopee.com.br/<name>-i.<shop>.<item>`.

## Output

A flash sale item:

```json
{
  "type": "product",
  "source": "flash_sale",
  "itemId": "23698734800",
  "shopId": "1397076460",
  "name": "Creatina Suplemento Monohidratada em Pó 100% Pura Importada - Soldiers Nutrition",
  "url": "https://shopee.com.br/product/1397076460/23698734800",
  "price": 68.9,
  "sold": 278232,
  "stock": 34,
  "rating": 4.95,
  "ratingCount": 152033,
  "saleEnd": "2026-11-26T03:00:00Z",
  "currency": "BRL",
  "status": "ok"
}
```

A shop:

```json
{
  "type": "shop",
  "shopId": "396321395",
  "name": "Foot One Sports",
  "username": "footonesport",
  "followers": 3010,
  "rating": 4.89,
  "ratingsGood": 4872,
  "ratingsNormal": 98,
  "ratingsBad": 42,
  "responseRate": 70,
  "cancellationRate": 0,
  "officialShop": true,
  "itemCount": 2609,
  "featuredProduct": { "name": "Chinelo Melissa Free Platform Slide Feminino", "price": 220.49, "soldLast30Days": 242, "soldTotal": 370, "reviews": 166 },
  "coupons": [ { "code": "FOOT5", "minSpend": 99.99, "validUntil": "2027-01-06T..." } ],
  "status": "ok"
}
```

Other rows: `review` (stars, text, product, variation, photos, seller reply, date), `product` from a product page, `keyword` and `official_shop`. Queries that fail (shop not found, bad link) come as a row with `type: "error"` and the reason, and are not charged.

## Use cases

- **Affiliates and deal pages:** the flash sales of the day with real discount, units sold and stock left, to post the best deals first.
- **Seller research:** compare the reputation of competing shops, their coupons and their best seller.
- **Product research:** which products sell, how many variations are in stock, which words buyers search for.
- **Customer feedback:** read the 1-star reviews of a shop or brand in one call.

## Pricing

- **$0.30 per 1,000** products (flash sales, daily discover, product details).
- **$3.00 per 1,000** shops (with featured product, coupons and categories).
- **$1.50 per 1,000** reviews.
- **$0.30 per 1,000** keyword suggestions and official shops.

Less on higher Apify plans.

## Notes

- Shopee shows the **price of a product page only to logged-in visitors**: `product` rows bring everything else and say so in `priceNote`. Prices come with flash sales, the daily discover shelf and the featured product of each shop.
- Flash sales: Shopee shows about 40 items per session, and two sessions are open (today and tomorrow).
- Keyword search of products is not offered: Shopee only returns it to logged-in visitors.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~shopee-brazil-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "auto", "queries": [], "maxResults": 20}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/shopee-brazil-scraper").call(run_input={"mode": "auto", "queries": [], "maxResults": 20})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add shopee-brazil-scraper "https://mcp.apify.com?tools=pomlabs/shopee-brazil-scraper" -t http
```

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## More Actors by Pom Labs

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=shopee-brazil-scraper)
