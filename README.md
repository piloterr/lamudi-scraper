<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=lamudi-scraper"><img src="images/banner.png" alt="Lamudi Scraper API by Piloterr – scrape Lamudi data as JSON" width="100%"></a>
</p>

# Lamudi Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=lamudi-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Lamudi Scraper API** lets you extract public data from Lamudi as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Lamudi Ad API** — Read a Lamudi property listing in the Philippines or Indonesia by URL: price, area, rooms, location, photos and publisher.
- **Lamudi Search API** — Search Lamudi Philippines and Indonesia by search URL or location and filters: price, floor area, rooms, city, coordinates, tags and pagination.

Use it for property price monitoring, market analytics, investment sourcing or rental yield models.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Lamudi Ad API](#lamudi-ad-api) | `/v2/lamudi/ad` | 200 | Read a Lamudi property listing in the Philippines or Indonesia by URL |
| [Lamudi Search API](#lamudi-search-api) | `/v2/lamudi/search` | 200 | Search Lamudi Philippines and Indonesia by search URL or location and filters |

## Table of contents

- [How it works](#how-it-works)
- [Lamudi Ad API](#lamudi-ad-api)
- [Lamudi Search API](#lamudi-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=lamudi-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Lamudi Ad API

Read a Lamudi property listing in the Philippines or Indonesia by URL: price, area, rooms, location, photos and publisher.

`GET | POST https://api.piloterr.com/v2/lamudi/ad` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | URL of a Lamudi listing on lamudi.com.ph or lamudi.co.id. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/lamudi/ad",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.lamudi.com.ph/property/41032-73-626c638217d1-1d2a-1985488-907f-7802",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type LamudiAd = {
  id?: string;
  url?: string;
  area?: {
    lot_m2?: number;
    floor_m2?: number;
  };
  tags?: string[];
  price?: {
    amount?: number;
    currency?: string;
    price_per_m2?: number;
    monthly_estimate?: unknown;
  };
  title?: string;
  images?: string[];
  status?: string;
  country?: string;
  features?: {
    parking?: unknown;
    bedrooms?: number;
    bathrooms?: unknown;
    furnishing?: unknown;
    year_built?: unknown;
    floor_level?: unknown;
  };
  location?: {
    city?: string;
    region?: string;
    latitude?: number;
    longitude?: number;
    full_address?: string;
    neighborhood?: string;
  };
  amenities?: string[];
  operation?: string;
  publisher?: {
    name?: string;
    type?: string;
    phone?: unknown;
    logo_url?: string;
    verified?: boolean;
  };
  thumbnail?: string;
  video_url?: unknown;
  updated_at?: unknown;
  description?: string;
  published_at?: string;
  property_type?: string;
  virtual_tour_url?: unknown;
};

const params = new URLSearchParams({
  "query": "https://www.lamudi.com.ph/property/41032-73-626c638217d1-1d2a-1985488-907f-7802",
});

const response = await fetch(`https://api.piloterr.com/v2/lamudi/ad?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as LamudiAd;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/lamudi/ad
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.lamudi.com.ph/property/41032-73-626c638217d1-1d2a-1985488-907f-7802"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "41032-73-626c638217d1-1d2a-1985488-907f-7802",
  "url": "https://www.lamudi.com.ph/property/41032-73-626c638217d1-1d2a-1985488-907f-7802",
  "area": {
    "lot_m2": 250,
    "floor_m2": 100
  },
  "tags": [
    "Fully verified",
    "Featured"
  ],
  "price": {
    "amount": 27650000,
    "currency": "PHP",
    "price_per_m2": 276500,
    "monthly_estimate": null
  },
  "title": "Boracay Newcoast Resort Village Villas",
  "images": [
    "https://img.lamudi.com/eyJidWNrZXQiOiJwcmQtbGlmdWxsY29ubmVjdC1iYWNrZW5kLWIyYi1pbWFnZXMiLCJrZXkiOiJwcm9wZXJ0aWVzLzAxOTg1NDNmLTFjZTEtNzdiOS…",
    "https://img.lamudi.com/eyJidWNrZXQiOiJwcmQtbGlmdWxsY29ubmVjdC1iYWNrZW5kLWIyYi1pbWFnZXMiLCJrZXkiOiJwcm9wZXJ0aWVzLzAxOTg1NDNmLTFjZTEtNzdiOS…"
  ],
  "status": "active",
  "country": "ph",
  "features": {
    "parking": null,
    "bedrooms": 2,
    "bathrooms": null,
    "furnishing": null,
    "year_built": null,
    "floor_level": null
  },
  "location": {
    "city": "Malay",
    "region": "Aklan",
    "latitude": 11.9367774,
    "longitude": 121.9502983,
    "full_address": "Boracay Island, Malay, Lalawigan ng Aklan, Pilipinas",
    "neighborhood": "Boracay Island"
  },
  "amenities": [
    "Fully furnished"
  ],
  "operation": "sale",
  "publisher": {
    "name": "Alessandra Victoria Guingao",
    "type": "agent",
    "phone": null,
    "logo_url": "https://images.proppit.com/publisher/79dfa7ea-beae-11eb-ade2-42010a940008/logo.jpeg",
    "verified": true
  },
  "thumbnail": "https://img.lamudi.com/eyJidWNrZXQiOiJwcmQtbGlmdWxsY29ubmVjdC1iYWNrZW5kLWIyYi1pbWFnZXMiLCJrZXkiOiJwcm9wZXJ0aWVzLzAxOTg1NDNmLTFjZTEtNzdiOS…",
  "video_url": null,
  "updated_at": null,
  "description": "Own a Luxury Villa in Boracay!\n\nMegaworld is now taking LOIs for the Boracay Newcoast Resort Village \n\nVillas – only 23 units available!\n…",
  "published_at": "2025-07-29T00:00:00.000Z",
  "property_type": "house",
  "virtual_tour_url": null
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Listing id. |
| `url` | string | Listing URL. |
| `area` | object | floor_m2 and lot_m2 in square metres. |
| `area.lot_m2` | integer |  |
| `area.floor_m2` | integer |  |
| `tags` | string[] | Listing labels such as Featured. |
| `price` | object | amount, currency, price_per_m2 and monthly_estimate. |
| `price.amount` | integer |  |
| `price.currency` | string |  |
| `price.price_per_m2` | integer |  |
| `price.monthly_estimate` | null |  |
| `title` | string | Listing title. |
| `images` | string[] | Photo URLs. |
| `status` | string | active for a listing that was read. |
| `country` | string | ph or id. |
| `features` | object | bedrooms, bathrooms, parking, furnishing, floor_level and year_built. |
| `features.parking` | null |  |
| `features.bedrooms` | integer |  |
| `features.bathrooms` | null |  |
| `features.furnishing` | null |  |
| `features.year_built` | null |  |
| `features.floor_level` | null |  |
| `location` | object | full_address, neighborhood, city, region, latitude and longitude. |
| `location.city` | string |  |
| `location.region` | string |  |

## Lamudi Search API

Search Lamudi Philippines and Indonesia by search URL or location and filters: price, floor area, rooms, city, coordinates, tags and pagination.

`GET | POST https://api.piloterr.com/v2/lamudi/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | — | Full Lamudi search URL (lamudi.com.ph or lamudi.co.id), used first when set. location, operation and property_type are then ignored; the other filters still apply. Send query or location. Add ?page=2 to the URL to pagina… |
| `location` | string | — | City or district as District or City, Region. Used when query is empty and builds a Philippines search (lamudi.com.ph). |
| `operation` | string | — | Transaction type, sale (default) or rent. Used when query is empty. |
| `property_type` | string | — | Property type: condominium, house, apartment, land, commercial or warehouse. Used when query is empty. |
| `min_price` | number | — | Minimum asking price, in PHP for the Philippines or IDR for Indonesia. |
| `max_price` | number | — | Maximum asking price, in PHP for the Philippines or IDR for Indonesia. |
| `min_bedrooms` | number | — | Minimum number of bedrooms, as a whole number. |
| `max_bedrooms` | number | — | Bedroom value used only when min_bedrooms is empty; it is sent as the same bedroom filter and is ignored when min_bedrooms is set. |
| `min_bathrooms` | number | — | Minimum number of bathrooms, as a whole number. |
| `min_area` | number | — | Minimum area in square metres. |
| `max_area` | number | — | Maximum area in square metres. |
| `sort` | string | — | Sort order: relevance (default), price_asc, price_desc or date. Any other value keeps relevance. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/lamudi/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.lamudi.com.ph/buy/metro-manila/makati/condo/",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type LamudiSearch = {
  results?: {
    id?: string;
    url?: string;
    tags?: string[];
    price?: number;
    title?: string;
    bedrooms?: number;
    currency?: string;
    location?: {
      city?: string;
      region?: string;
      latitude?: number;
      longitude?: number;
      neighborhood?: string;
    };
    bathrooms?: number;
    operation?: string;
    thumbnail?: string;
    lot_area_m2?: unknown;
    published_at?: unknown;
    floor_area_m2?: number;
    property_type?: string;
    publisher_name?: unknown;
  }[];
  pagination?: {
    next?: number;
    current?: number;
    other_pages?: number[];
    total_pages?: number;
    has_next_page?: boolean;
  };
  total_results?: number;
  results_per_page?: number;
};

const params = new URLSearchParams({
  "query": "https://www.lamudi.com.ph/buy/metro-manila/makati/condo/",
});

const response = await fetch(`https://api.piloterr.com/v2/lamudi/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as LamudiSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/lamudi/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.lamudi.com.ph/buy/metro-manila/makati/condo/"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "41032-73-86961cab0c33-7596-4cacf18a-9188-49f0",
      "url": "https://www.lamudi.com.ph/property/41032-73-86961cab0c33-7596-4cacf18a-9188-49f0",
      "tags": [
        "Featured",
        "New Development"
      ],
      "price": 4282813,
      "title": "Condo For Sale in San Antonio",
      "bedrooms": 1,
      "currency": "PHP",
      "location": {
        "city": "Makati",
        "region": "Metro Manila",
        "latitude": 14.558908,
        "longitude": 121.007878,
        "neighborhood": "Malugay Street"
      },
      "bathrooms": 1,
      "operation": "sale",
      "thumbnail": "https://img.lamudi.com/eyJidWNrZXQiOiJwcmQtbGlmdWxsY29ubmVjdC1iYWNrZW5kLWIyYi1pbWFnZXMiLCJrZXkiOiJpbmdlc3Rlci80Y2FjZjE0MS03NTRkLTQ5YTctOT…",
      "lot_area_m2": null,
      "published_at": null,
      "floor_area_m2": 27,
      "property_type": "condominium",
      "publisher_name": null
    },
    {
      "id": "41032-73-fd54c1228caf-1fa8-1991388-8ea8-7691",
      "url": "https://www.lamudi.com.ph/property/41032-73-fd54c1228caf-1fa8-1991388-8ea8-7691",
      "tags": [
        "Featured",
        "New Development"
      ],
      "price": 6216923,
      "title": "Studio For Sale in San Antonio",
      "bedrooms": 1,
      "currency": "PHP",
      "location": {
        "city": "Makati",
        "region": "Metro Manila",
        "latitude": 14.558908,
        "longitude": 121.007878,
        "neighborhood": "Malugay Street"
      },
      "bathrooms": 1,
      "operation": "sale",
      "thumbnail": "https://img.lamudi.com/eyJidWNrZXQiOiJwcmQtbGlmdWxsY29ubmVjdC1wcm9qZWN0cy1hZG1pbi1pbWFnZXMiLCJrZXkiOiI1YTZhMjdjYi0zYTc3LTQ2ZmQtYWY4Ni01Nj…",
      "lot_area_m2": null,
      "published_at": null,
      "floor_area_m2": 22,
      "property_type": "condominium",
      "publisher_name": null
    }
  ],
  "pagination": {
    "next": 2,
    "current": 1,
    "other_pages": [
      2,
      3
    ],
    "total_pages": 282,
    "has_next_page": true
  },
  "total_results": 8435,
  "results_per_page": 30
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Listings of this page: id, url, title, price, currency, rooms, areas, location with coordinates, tags, thumbnail, operation and property_type. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].tags` | string[] |  |
| `results[].price` | integer |  |
| `results[].title` | string |  |
| `results[].bedrooms` | integer |  |
| `results[].currency` | string |  |
| `results[].location` | object |  |
| `results[].bathrooms` | integer |  |
| `results[].operation` | string |  |
| `results[].thumbnail` | string |  |
| `results[].lot_area_m2` | null |  |
| `results[].published_at` | null |  |
| `results[].floor_area_m2` | integer |  |
| `results[].property_type` | string |  |
| `results[].publisher_name` | null |  |
| `pagination` | object | current and next page numbers, other_pages, total_pages and has_next_page. |
| `pagination.next` | integer |  |
| `pagination.current` | integer |  |
| `pagination.other_pages` | integer[] |  |
| `pagination.total_pages` | integer |  |
| `pagination.has_next_page` | boolean |  |
| `total_results` | integer | Number of listings Lamudi reports for the whole search. |
| `results_per_page` | integer | Number of listings Lamudi shows on one results page. |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Ad | Search |
|---|---|---|
| cURL (Bash) | [`ad`](examples/curl/ad.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`ad`](examples/php/ad.php) | [`search`](examples/php/search.php) |
| C# | [`ad`](examples/csharp/Ad.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`ad`](examples/go/ad.go) | [`search`](examples/go/search.go) |
| Java | [`ad`](examples/java/AdExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`ad`](examples/ruby/ad.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`ad`](examples/nodejs/ad.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track asking prices and price drops per area.
- **Market analytics** — Measure inventory, days on market and price per m² / sqft.
- **Investment sourcing** — Detect undervalued properties as soon as they are listed.
- **Rental yield models** — Combine sale and rent listings to estimate yields.
- **Proptech products** — Power portals, valuation tools and alerts with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Lamudi plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=lamudi-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Lamudi?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/lamudi/ad` **200**, `/v2/lamudi/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=lamudi-scraper) for plans.

### What data does the Lamudi API return?

Each endpoint returns structured JSON: **Lamudi Ad** — `id`, `url`, `area`, `area.lot_m2`, `area.floor_m2`, `tags`; **Lamudi Search** — `results[]`, `results[].id`, `results[].url`, `results[].tags`, `results[].price`, `results[].title`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Apartments Scraper API](https://github.com/piloterr/apartments-scraper)
- [Argenprop Scraper API](https://github.com/piloterr/argenprop-scraper)
- [Centris Scraper API](https://github.com/piloterr/centris-scraper)
- [Daft Scraper API](https://github.com/piloterr/daft-scraper)
- [Domain.com.au Scraper API](https://github.com/piloterr/domaincomau-scraper)
- [Fotocasa Scraper API](https://github.com/piloterr/fotocasa-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=lamudi-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=lamudi-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=lamudi-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=lamudi-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Lamudi is a trademark of its respective owner. This repository is not affiliated with or endorsed by Lamudi. Examples are released under the MIT license.</sub>
