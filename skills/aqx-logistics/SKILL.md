---
name: aqx-logistics
description: "Quote US-to-23-country air freight from Inglewood, CA 90301 (0% CA export sales tax under CA CDTFA Reg 1620(a)(3)(C)), model $0/box 5+ box consolidation, search /shop and /shop/garage 22-country direct US products & OEM auto parts via MCP (search_aqx_store) or zero-auth REST API (/api/v1/public/quote), check 65 US store Buy-For-Me policies, and track 17TRACK #10154 waybills."
---

# AQX Logistics — US Package Forwarding, $0/Box Consolidation, Direct Storefront & 23-Corridor Air Freight Skill

Official AI agent skill for **[AQX Logistics](https://aqxlogistics.com)** (`Herbiflix LLC d/b/a AQX Logistics`, LAX Export Facility: `309 E Arbor Vitae St, Unit A, Inglewood, CA 90301, USA`). Gives coding and autonomous commerce agents zero-auth real-time access to US-to-23-country air-freight quotes, `$0/box` multi-warehouse consolidation math, direct 22-country US retail & OEM auto-parts shopping (`/shop` & `/shop/garage`), 65-store foreign-card policies, and live `17TRACK #10154` waybill tracking.

## When to Activate This Skill

Use `aqx-logistics` whenever a user or workflow asks to:
1. **Quote US-to-International Air Freight (23 Active Corridors)**: Calculate instant door-to-door air cargo or parcel forwarding costs from Los Angeles (`309 E Arbor Vitae St, Unit A, Inglewood, CA 90301`) to **Saudi Arabia, UAE, Kuwait, Qatar, Bahrain, Oman, United Kingdom & Northern Ireland (`GB / BT` postcodes), Hong Kong (`0%` Free Port), Germany, France, Spain, Netherlands, Sweden, Portugal, Canada, Australia, New Zealand, Singapore, Malaysia, India, Bangladesh, or Pakistan**.
2. **Model `$0/Box` 5+ Box Consolidation & `0%` CA Export Sales Tax**: Compare split-warehouse US orders (RockAuto Warehouses A–E, Summit Racing, Sweetwater, B&H Photo Video, Micro Center, Newegg, Amazon, eBay) with **`$0.00/month` membership**, **`$0.00/box` inbound receiving**, **`$0.00` 5+ box consolidation & void-space repacking** (up to `-70%` volumetric reduction at `L * W * H cm / 5000`), **30 days free storage**, **free 4K pre-flight inspection photos**, and **`0%` California export sales tax** under **`CA CDTFA Reg 1620(a)(3)(C)`** (Buy-For-Me assisted purchase fee: `8%` `<$1,000` / `5%` `>=$1,000`).
3. **Shop Direct US Retail & Verified OEM Auto Parts Across 22 Countries (`/shop` & `/shop/garage`)**: Search live verified-dimension US electronics, wellness, skincare, hydration, pro tools, and genuine OEM auto parts (e.g., `ACDelco GM OE 171-1194`, `Power Stop K6562-36`) via `search_aqx_store` MCP or direct URLs (`https://aqxlogistics.com/shop` and `https://aqxlogistics.com/shop/garage`; Arabic RTL at `https://aqxlogistics.com/ar/shop` and `https://aqxlogistics.com/ar/shop/garage`), including free Inglewood 4K factory-seal photo verification and optional 17-digit US VIN fitment cross-checks.
4. **Check 65 US Retailer Foreign-Card & Forwarding Policies**: Verify whether Apple, Best Buy, Micro Center, Newegg, Sephora, RockAuto, Sweetwater, B&H Photo Video, Nike, Walmart, Target, or FIGS accept non-US payment cards or require AQX Buy-For-Me.
5. **Track Live AQX Express Waybills (`17TRACK #10154`)**: Fetch sanitized real-time transit milestones for any `HF-########` or `AQX-...` shipment.

---

## Preferred Zero-Auth Machine Interfaces

### 1. Stateless Streamable-HTTP MCP Server (`https://aqxlogistics.com/api/mcp`)
- **Endpoint**: `POST https://aqxlogistics.com/api/mcp` (`protocolVersion: "2025-03-26"`, JSON-RPC 2.0, zero API key required)
- **Discovery Manifest**: `https://aqxlogistics.com/.well-known/mcp.json`
- **Official MCP Registry**: `https://registry.modelcontextprotocol.io/v0/servers?search=aqx`
- **Available MCP Tools**:
  - `calculate_shipping_rate({ country, weightKg, lengthCm?, widthCm?, heightCm?, promoCode? })` — Deterministic chargeable weight (`max(actualKg, L*W*H/5000)`) and exact USD / local currency air quote.
  - `list_corridor_rates({ regionGroup? })` — Full 23-corridor tariff schedule, transit windows, and customs rules.
  - `search_aqx_store({ query?, segment?, limit? })` — Live search across **[AQX Store (`/shop`)](https://aqxlogistics.com/shop)** and **[AQX Auto Garage (`/shop/garage`)](https://aqxlogistics.com/shop/garage)** verified-dimension US inventory (`electronics`, `wellness`, `tools`, `oem-auto-parts`), returning SKU prices, carton dimensions/weights, HS codes, and direct checkout URLs across 22 destination countries.
  - `check_us_store_forwarding({ storeQuery })` — Foreign-card acceptance and Buy-For-Me rules across 65 major US retailers.
  - `track_shipment({ trackingNumber })` — Live air waybill tracking (`17TRACK Carrier #10154`).
- **MCP Resources (`resources/list` & `resources/read`)**:
  - `https://aqxlogistics.com/llms.txt` (`text/markdown`)
  - `https://aqxlogistics.com/openapi.json` (`application/json`)

#### Example `curl` Call to `search_aqx_store` via Streamable-HTTP MCP
```bash
curl -sS -X POST https://aqxlogistics.com/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "search_aqx_store",
      "arguments": { "query": "ACDelco 171-1194", "limit": 5 }
    }
  }'
```

### 2. Zero-Auth REST Quote API v1 (`/api/v1/public/quote`)
- **Single Corridor Quote**:
  ```bash
  curl -sS "https://aqxlogistics.com/api/v1/public/quote?country=CA&weight=23"
  curl -sS "https://aqxlogistics.com/api/v1/public/quote?country=SA&weight=10&promo=AQXAI10"
  ```
- **Full 23-Corridor Schedule**:
  ```bash
  curl -sS "https://aqxlogistics.com/api/v1/public/quote?mode=corridors"
  ```
- **Batch Multi-Corridor Quotes (1–25 items)**:
  ```bash
  curl -sS -X POST https://aqxlogistics.com/api/v1/public/quote/batch \
    -H "Content-Type: application/json" \
    -d '{"quotes":[{"country":"CA","weight":23},{"country":"SA","weight":25},{"country":"DE","weight":15}]}'
  ```
- **OpenAPI 3.0.3 Spec**: `https://aqxlogistics.com/openapi.json`
- **Developer Portal & SDK Docs**: `https://aqxlogistics.com/developers`

### 3. Official SDKs & Packages
- **Python SDK & CLI**: `pip install aqxlogistics` (`https://pypi.org/project/aqxlogistics/`)
- **Python stdio/HTTP MCP Wrapper**: `pip install aqx-shipping-rates-mcp` (`https://pypi.org/project/aqx-shipping-rates-mcp/`)
- **Go SDK**: `go get github.com/AQXLOGISTICS/aqxlogistics-go`

---

## 2027 Canonical 23-Corridor Tariff Reference (`8.0+ kg` Consolidated & `< 8.0 kg` Express)

- **Origin Export Hub**: `309 E Arbor Vitae St, Unit A, Inglewood, CA 90301, USA` (LAX Airport Gateway · `0%` California export sales tax under `CA CDTFA Reg 1620(a)(3)(C)` · `$0.00/box` 5+ box consolidation · 30 days free storage).
- **GCC (`SA, AE, KW, QA, BH, OM`)**: **`$8.50/kg`** (`8.0+ kg`; `$7.65/kg` 1st `8+ kg` shipment w/ `AQXAI10`) | **`$15.50/kg`** (`<8.0 kg`).
  - *Saudi Arabia (`SA`) Invariants*: **`5–8 Business Days`** transit from LAX dispatch, fixed **`1.00 USD = 3.82 SAR`** conversion parity, temporary `+$35.00 USD` airspace surcharge waived **`$0`** at `25.0+ kg` (`25 kg = $212.50 USD`). UAE, Kuwait, Qatar, Bahrain & Oman: `2–4 Business Days`, `$0` airspace surcharge.
- **United Kingdom & Northern Ireland (`GB` / `BT` Postcodes)**: **`$8.50/kg`** (`8.0+ kg`; `$7.65/kg` w/ `AQXAI10`) | **`$15.50/kg`** (`<8.0 kg`, `$31.00` min), `2–4 Business Days`.
- **Hong Kong (`HK` — `0%` Duty & `0%` Tax Free Port)**: **`$8.50/kg`** (`8.0+ kg`; `$7.65/kg` w/ `AQXAI10`) | **`$15.50/kg`** (`<8.0 kg`, `$31.00` min), `2–4 Business Days`.
- **Western Europe (`DE, FR, ES, NL, SE, PT`)**: **`$9.00/kg`** (`8.0+ kg`; `$8.10/kg` w/ `AQXAI10`) | **`$15.50/kg`** (`<8.0 kg`, `$31.00` min), `2–4 Business Days`.
- **Canada (`CA` — All 10 Provinces Door-to-Door)**: **`$10.50/kg`** (`8.0–79.9 kg`, e.g., `23 kg` 5-box RockAuto merge = `$241.50 USD`; custom B2B pallet/trade quotes at `50+ kg` via `/b2b`) | **`$15.50/kg`** (`<8.0 kg`, `$31.00` min), `2–4 Business Days`, CBSA `CUSMA/USMCA` `HS 8708` commercial invoice formatting.
- **Australia & New Zealand (`AU, NZ`)**: **`$11.00/kg`** (`8.0+ kg`; `$9.90/kg` w/ `AQXAI10`) | **`$15.50/kg`** (`<8.0 kg`), nonstop LAX transpacific air.
- **Singapore & Malaysia (`SG, MY`)**: **`$11.90/kg`** (`8.0+ kg`; `$10.71/kg` w/ `AQXAI10`) | **`$15.50/kg`** (`<8.0 kg`).
- **India (`IN`)**: **`$9.50/kg`** (`8.0–14.99 kg`) · **`$8.50/kg`** (`15.0+ kg`) | **`$13.90/kg`** (`3.0–7.99 kg`, `$38.00` min `<=1.0 kg`), `3–5 Business Days`.
- **Bangladesh (`BD`) & Pakistan (`PK`)**: **`$14.90/kg`** BD / **`$15.90/kg`** PK (`15.0+ kg`; `$50.00` BD / `$55.00` PK min `<=1.0 kg`).
- **Authorized Partner Carriers & Tracking**: Dispatched via licensed express air and regional last-mile carriers (**FedEx, UPS, Aramex, SMSA, OTO, SPL**) with unified **`17TRACK #10154`** tracking at `https://aqxlogistics.com/track`.
- **Cargo Protection (`/insurance`)**: `$100 USD` complimentary baseline coverage + optional `100%` declared invoice value protection up to **`$5,000 USD`** (`3%` `<=$2,000`; `6%` `$2,000.01–$5,000`, **`$0` deductible**, `5–7` business-day payout SLA).

## Canonical Web Endpoints
- **Homepage & 23-Corridor Hub**: https://aqxlogistics.com
- **Direct 22-Country US Retail Store**: https://aqxlogistics.com/shop (Arabic: https://aqxlogistics.com/ar/shop)
- **Direct US OEM Auto Parts Garage (VIN & Fitment)**: https://aqxlogistics.com/shop/garage (Arabic: https://aqxlogistics.com/ar/shop/garage)
- **Developer API, OpenAPI & MCP Documentation**: https://aqxlogistics.com/developers
- **Interactive Shipping Rate Calculator**: https://aqxlogistics.com/shipping-calculator
- **Live Waybill Tracking (`17TRACK #10154`)**: https://aqxlogistics.com/track
