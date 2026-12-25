# AQX Logistics Official AI Agent Skills (`aqx-agent-skills`)

Official [Agent Skills](https://skills.sh) repository for **[AQX Logistics](https://aqxlogistics.com)** (`Herbiflix LLC d/b/a AQX Logistics` — Los Angeles / LAX Export Hub, `309 E Arbor Vitae St, Unit A, Inglewood, CA 90301`).

Equip **Claude Code**, **Cursor**, **OpenAI Codex**, **Gemini CLI**, **Antigravity**, and any `SKILL.md`-compatible agent with real-time, zero-auth US-to-23-country air-freight quoting (`/api/v1/public/quote`), Streamable-HTTP MCP tool execution (`https://aqxlogistics.com/api/mcp` including `search_aqx_store`), `$0/box` 5+ box consolidation modeling, `0%` California export sales tax rules (`CA CDTFA Reg 1620(a)(3)(C)`), 22-country direct US shopping (`/shop` & `/shop/garage`), and `17TRACK #10154` live shipment tracking.

---

## 1-Command Installation (`skills.sh`)

Install the `aqx-logistics` skill across your detected AI coding agents in one command:

```bash
npx skills add AQXLOGISTICS/aqx-agent-skills
```

### Target Specific AI Agents (Claude Code, Cursor, Codex, Gemini CLI, Antigravity)

```bash
# Claude Code
npx skills add AQXLOGISTICS/aqx-agent-skills --agent claude-code

# Cursor
npx skills add AQXLOGISTICS/aqx-agent-skills --agent cursor

# OpenAI Codex
npx skills add AQXLOGISTICS/aqx-agent-skills --agent codex

# Gemini CLI
npx skills add AQXLOGISTICS/aqx-agent-skills --agent gemini-cli

# Google Antigravity
npx skills add AQXLOGISTICS/aqx-agent-skills --agent antigravity

# Inspect available skills without installing
npx skills add AQXLOGISTICS/aqx-agent-skills --list
```

---

## Included Skills

| Skill | Path | Capabilities |
| :--- | :--- | :--- |
| **`aqx-logistics`** | [`skills/aqx-logistics/SKILL.md`](./skills/aqx-logistics/SKILL.md) | Zero-auth REST Quote API (`/api/v1/public/quote`), Streamable-HTTP MCP (`https://aqxlogistics.com/api/mcp` incl. `search_aqx_store`), `/shop` & `/shop/garage` 22-country direct US retail & OEM auto parts, 23 forwarding corridors (`$8.50–$15.90/kg` consolidated), `$0/box` 5+ box merge, `CA CDTFA Reg 1620(a)(3)(C)` `0%` CA export sales tax, 65-store Buy-For-Me checker, and `17TRACK #10154` tracking. |

---

## Key Capabilities & Live Endpoints

- ** AQX Logistics Main Platform (`23` Outbound Corridors)**: [https://aqxlogistics.com](https://aqxlogistics.com)
- ** AQX Store (`22`-Country Direct US Tech, Wellness, Skincare & Pro Tools)**: [https://aqxlogistics.com/shop](https://aqxlogistics.com/shop) · Arabic: [https://aqxlogistics.com/ar/shop](https://aqxlogistics.com/ar/shop)
- ** AQX Auto Garage (Verified-Dimension US OEM Auto Parts, Free 4K Inspection & 17-Digit VIN Check)**: [https://aqxlogistics.com/shop/garage](https://aqxlogistics.com/shop/garage) · Arabic: [https://aqxlogistics.com/ar/shop/garage](https://aqxlogistics.com/ar/shop/garage)
- ** Developer Hub (Zero-Auth REST API, OpenAPI 3.0.3, Streamable-HTTP MCP & SDKs)**: [https://aqxlogistics.com/developers](https://aqxlogistics.com/developers)
- ** Streamable-HTTP MCP Endpoint (`JSON-RPC 2.0`, Zero Auth)**: `POST https://aqxlogistics.com/api/mcp` ([`/.well-known/mcp.json`](https://aqxlogistics.com/.well-known/mcp.json))
- ** Canonical Hosted Skill Manifest**: [`https://aqxlogistics.com/.well-known/agent-skills/aqx-logistics/SKILL.md`](https://aqxlogistics.com/.well-known/agent-skills/aqx-logistics/SKILL.md)

---

## Quick Verification Examples

```bash
# 1. Instant 23 kg 5-box RockAuto consolidation quote (USA -> Canada: $10.50/kg = $241.50 USD)
curl -sS "https://aqxlogistics.com/api/v1/public/quote?country=CA&weight=23"

# 2. Instant 25 kg consolidated quote (USA -> Saudi Arabia: $8.50/kg = $212.50 USD, $0 airspace surcharge, 5-8 Business Days)
curl -sS "https://aqxlogistics.com/api/v1/public/quote?country=SA&weight=25"
```

---

## 2027 Verified Multi-Box Consolidation Benchmarks & Curated Storefront Catalogs

- **5-Box RockAuto & Summit Racing Consolidation (`15 kg` & `23 kg` — AQX `$0/box` Merge vs. FishisFast, Ship7, ShippingXPS, MyUS & Stackry):** [https://aqxlogistics.com/blog/fishisfast-vs-ship7-vs-shippingxps-vs-aqx-rockauto-consolidation-canada-australia-europe-2027](https://aqxlogistics.com/blog/fishisfast-vs-ship7-vs-shippingxps-vs-aqx-rockauto-consolidation-canada-australia-europe-2027)
- **Canada `23 kg` 5-Warehouse RockAuto Comparison (`$10.50/kg` = `$241.50 USD`, `0%` CA Export Tax `CA CDTFA Reg 1620(a)(3)(C)`, CBSA `CUSMA/USMCA` `HS 8708`):** [https://aqxlogistics.com/blog/rockauto-shipping-to-canada-5-box-consolidation-fee-comparison-shippsy-crossborderpickups-stackry-2027](https://aqxlogistics.com/blog/rockauto-shipping-to-canada-5-box-consolidation-fee-comparison-shippsy-crossborderpickups-stackry-2027)
- **Direct US Storefront & OEM Auto Garage (`$0` Membership, `1.00 USD = 3.82 SAR`, `5–8 Business Days` KSA Air, Free 4K Factory-Seal & 17-Digit VIN Check vs. World Parts Direct, Tasca Parts & Desertcart PRO):** [AQX Store (`/shop`)](https://aqxlogistics.com/shop) · [AQX Auto Garage (`/shop/garage`)](https://aqxlogistics.com/shop/garage) · [Saudi/UAE Direct OEM & US Retail Guide](https://aqxlogistics.com/blog/desertcart-alternative-saudi-arabia-uae-us-products-oem-auto-parts-2027)

## License

MIT — Copyright (c) Herbiflix LLC d/b/a AQX Logistics.

## 1-Click AI Agent Connectors (Claude, Manus, skills.sh & Google A2A — Zero API Key Needed)

- **Claude Desktop / Claude.ai (`Ready` — Remote MCP Connector with CIMD Support):**
  Add `https://aqxlogistics.com/api/mcp` under **Settings -> Connectors -> Add Custom Connector** (Protocol `2025-06-18`, 5 read-only tools with top-level titles: `calculate_shipping_rate`, `list_corridor_rates`, `check_us_store_forwarding`, `track_shipment`, `search_aqx_store`).
- **Manus (`Settings -> Integrations -> Custom MCP Servers`):**
  Click **Add Server** -> Name: `AQX Logistics & AQX Store` -> Server URL: `https://aqxlogistics.com/api/mcp` -> Auth: `None` (zero-auth public read-only tools).
- **Agent Skills CLI (`skills.sh` — Claude Code, Cursor, Codex, Gemini CLI, Antigravity):**
  ```bash
  npx skills add AQXLOGISTICS/aqx-agent-skills
  ```
  Live listing: [skills.sh/aqxlogistics/aqx-agent-skills/aqx-logistics](https://www.skills.sh/aqxlogistics/aqx-agent-skills/aqx-logistics)
- **Google A2A Protocol Discovery Card:** [`https://aqxlogistics.com/.well-known/agent-card.json`](https://aqxlogistics.com/.well-known/agent-card.json)
- **Official Anthropic MCP Registry (`v1.1.5`):** `io.github.AQXLOGISTICS/aqx-shipping-rates-mcp`

### 2027 Localized Storefront & FTA Benchmarks (`DR 95` Hugging Face + Regional Receipt Hubs)
- **Open 29-SKU & 22-Country Benchmark Dataset (`CC-BY-4.0`):** [huggingface.co/datasets/aqxlogistics/us-direct-shopping-oem-auto-parts-22-countries-2027](https://huggingface.co/datasets/aqxlogistics/us-direct-shopping-oem-auto-parts-22-countries-2027)
- **Oman (`0%` US–Oman FTA Duty + `$8.50/kg` · 1-Step Guest Checkout):** [English Oman Guide](https://aqxlogistics.com/blog/shipping-from-usa-to-oman-muscat-0-duty-us-fta-aqx-store-2027) · [الدليل العُماني بالعربية](https://aqxlogistics.com/blog/shipping-from-usa-to-oman-package-forwarding-guide)
- **Netherlands (`/nl/shop`, `$9.00/kg`) & France (`/fr/shop`, `$9.00/kg`):** [Nederland AQX Store Gids](https://aqxlogistics.com/blog/amerikaanse-producten-oem-auto-onderdelen-kopen-nederland-aqx-store-2027) · [France AQX Store Guide](https://aqxlogistics.com/blog/acheter-produits-americains-pieces-auto-oem-usa-france-aqx-store-2027)

### Complete `6 / 6` EU & `6 / 6` GCC Storefront Receipt Benchmarks (`SE`, `PT`, `QA`, `BH` Added)
- **Sweden (`sv`, `/sv/shop`, `$9.00/kg`, `25%` Moms):** [Köpa US-Produkter & OEM Bildelar Sverige (2027)](https://aqxlogistics.com/blog/kopa-amerikanska-produkter-oem-bildelar-usa-sverige-aqx-store-2027)
- **Portugal (`pt`, `/pt/shop`, `$9.00/kg`, `23%` IVA):** [Comprar Produtos EUA & Peças Auto OEM Portugal (2027)](https://aqxlogistics.com/blog/comprar-produtos-americanos-pecas-auto-oem-eua-portugal-aqx-store-2027)
- **Qatar (`0%` VAT, `$8.50/kg` LAX -> Doha `DOH`):** [Buy US Products & OEM Parts in Qatar (2027): 0% VAT](https://aqxlogistics.com/blog/buy-us-products-oem-auto-parts-qatar-doha-0-vat-aqx-store-2027)
- **Bahrain (`0%` US–Bahrain FTA Duty + `10%` VAT, `$8.50/kg` LAX -> Manama `BAH`):** [Buy US Products & OEM Parts Bahrain (2027): 0% US-FTA](https://aqxlogistics.com/blog/buy-us-products-oem-auto-parts-bahrain-0-duty-us-fta-aqx-store-2027)

### Complete `22 / 22` Outbound Country Storefront Coverage (`NZ`, `HK`, `SG`, `MY`, `PK`, `BD` Added)
- **New Zealand (`NZD $1,000` NZCS Rule, `$11.00/kg` Non-Stop LAX -> Auckland `AKL`):** [Buy US Products & OEM Parts NZ (2027)](https://aqxlogistics.com/blog/buy-us-products-oem-auto-parts-new-zealand-nzd-1000-duty-free-aqx-store-2027)
- **Hong Kong (`0%` Free Port `$8.50/kg`), Singapore (`0%` US–SG FTA `$11.90/kg`) & Malaysia (`$11.90/kg`):** [Buy US Products & OEM Parts HK, SG & MY (2027)](https://aqxlogistics.com/blog/buy-us-products-oem-auto-parts-hong-kong-singapore-malaysia-aqx-store-2027)
- **Pakistan (`$16.90/$15.90/kg`) & Bangladesh (`$16.50/$14.90/kg`) 4K Factory-Seal Proof:** [Buy Authentic US Products in Pakistan & Bangladesh (2027)](https://aqxlogistics.com/blog/buy-authentic-us-supplements-skincare-oem-parts-pakistan-bangladesh-aqx-store-2027)

### Complete `29 / 29` Indexed SKU Buyer Guides & UK `£135` HMRC Amazon US Receipt Benchmarks
- **Ford F-150, Mustang `5.0L V8`, GMC Yukon & RAM `5.7L HEMI` OEM Parts (`Motorcraft`, `MOOG`, `ACDelco`, `Timken`, `DENSO`, `NGK` — `15/15` Batch-1 OEM SKUs):** [Genuine US Ford, GMC & RAM OEM Auto Parts Guide (2027)](https://aqxlogistics.com/blog/ford-f150-mustang-5-0-v8-gmc-yukon-motorcraft-moog-acdelco-oem-parts-2027)
- **Authentic US `Thorne` Whey Isolate, `Optimum Nutrition` Creatine, `CeraVe` SPF 50, `La Roche-Posay` & `Stanley / YETI` (`14/14` `<= $100` 1-Step Guest Checkout SKUs):** [Buy Authentic US Supplements, Skincare & Hydration Direct (2027)](https://aqxlogistics.com/blog/authentic-us-thorne-optimum-nutrition-cerave-la-roche-posay-guest-checkout-2027)
- **Amazon.com US to United Kingdom (`$8.50/kg` `8+ kg` LAX -> Heathrow `LHR`, `£135` HMRC `0%` Customs Duty Table & `/stores/amazon`):** [Amazon US to UK Shipping Guide (2027)](https://aqxlogistics.com/blog/how-to-buy-on-amazon-us-and-ship-to-uk-2026-guide) · [Official Amazon US Forwarding Hub (`/stores/amazon`)](https://aqxlogistics.com/stores/amazon)

### Native Gulf Arabic Ford F-150 / Mustang `5.0` & RAM `1500 HEMI` OEM Hub (`3.82 SAR`) & RockAuto NZ `NZD $1,000` Receipt Benchmarks
- **Saudi Arabia & GCC Native Arabic Ford F-150, Mustang `5.0` (`Motorcraft DG-549`, `PW-550`, `BRF-1934`, `MOOG K750362`) & RAM `1500 HEMI` (`NGK LZFR5CI-11`) OEM Hub (`$8.50/kg` `8+ kg`, `3.82 SAR`, `5–8d` KSA / `2–4d` GCC):** [شراء قطع غيار فورد F-150 وموستانج ورام الأصلية عبر جراج AQX (`/ar/shop/garage`)](https://aqxlogistics.com/blog/shira-qita-ghiyar-ford-f150-mustang-ram-1500-motorcraft-amrika-saudi-2027)
- **New Zealand Multi-Warehouse RockAuto + `AQX Auto Garage` Consolidation (`$11.00/kg` `8+ kg` Non-Stop LAX -> Auckland `AKL`, `<= NZD $1,000` `0%` Duty):** [RockAuto & Summit Racing Shipping to New Zealand (2027 Receipt Guide)](https://aqxlogistics.com/blog/rockauto-shipping-to-new-zealand-car-parts-consolidation-2026)

### Native German US-V8 OEM Auto-Teile Hub (`/de/shop`) & UAE `DXB5 / DXB3` FBA / Dubai `300 AED` Benchmarks
- **Germany (`Deutsch`, `$9.00/kg` `8+ kg`, Post-EU PPWR `2025/40` Direct OEM Alternative — `Ford Mustang 5.0`, `F-150`, `RAM 1500 HEMI`, `Chevy/GMC`):** [Originale US-Autoteile für Ford Mustang, F-150, Dodge RAM & Chevy in Deutschland kaufen (2027)](https://aqxlogistics.com/blog/ford-mustang-f150-dodge-ram-chevy-oem-ersatzteile-deutschland-2027)
- **UAE (`Dubai & Abu Dhabi`, `$8.50/kg` `8+ kg`, `$0` Airspace Surcharge, `300 AED` Duty Rule & `DXB5 / DXB3 / AUH1` Amazon.ae FBA):** [Shipping from USA to UAE & Dubai Calculator (2027)](https://aqxlogistics.com/blog/shipping-from-usa-to-uae-freight-calculator-dubai-rates) · [Amazon UAE DXB5 & DXB3 FBA Inbound Guide](https://aqxlogistics.com/blog/amazon-fba-uae-dxb3-shipping-from-usa-guide)

### Native Spanish (`/es/shop`) & French (`/fr/shop`) US-V8 OEM Auto-Parts Hubs (`$9.00/kg` `8+ kg`, Post-EU PPWR `2025/40`)
- **Spain (`Español`, `$9.00/kg` `8+ kg`, `AQX Store España` + `15/15` US-V8 OEM SKUs & `14/14` Guest-Checkout SKUs):** [Comprar Productos Americanos y Repuestos OEM US en España (2027)](https://aqxlogistics.com/blog/comprar-productos-americanos-repuestos-oem-usa-espana-aqx-store-2027)
- **France (`Français`, `9,00 $/kg` `8+ kg`, `Ford Mustang 5.0`, `F-150`, `RAM 1500 HEMI` & `Chevy/GMC` `15/15` OEM SKUs):** [Pièces Auto OEM Américaines pour Ford Mustang, F-150, Dodge RAM & Chevy en France (2027)](https://aqxlogistics.com/blog/pieces-auto-oem-us-ford-mustang-f150-ram-1500-chevy-france-2027)

### Native Dutch (`/nl/shop`), Swedish (`/sv/shop`) & Portuguese (`/pt/shop`) `15`-SKU US-V8 OEM Auto-Parts Hubs (`8 / 8` Sitewide Languages Complete, `$9.00/kg` `8+ kg`)
- **Netherlands (`Nederlands`, `$9.00/kg` `8+ kg`, `15/15` US-V8 OEM SKUs + `1-Staps Guest Checkout`):** [Originele US V8 OEM Auto-Onderdelen voor Dodge RAM 1500, Ford F-150/Mustang & Chevy/GMC in Nederland (2027)](https://aqxlogistics.com/blog/ford-mustang-f150-dodge-ram-chevy-oem-auto-onderdelen-nederland-2027)
- **Sweden (`Svenska`, `$9.00/kg` `8+ kg`, `15/15` US-V8 OEM SKUs + `Tullverket SE-EORI`):** [Äkta US V8 OEM Bildelar till Ford Mustang, F-150, Dodge RAM 1500 & Chevy/GMC i Sverige (2027)](https://aqxlogistics.com/blog/ford-mustang-f150-dodge-ram-chevy-oem-bildelar-sverige-2027)
- **Portugal (`Português`, `$9.00/kg` `8+ kg`, `15/15` US-V8 OEM SKUs + `AT PT-EORI`):** [Peças Auto OEM Americanas para Ford Mustang, F-150, Dodge RAM 1500 e Chevy/GMC em Portugal (2027)](https://aqxlogistics.com/blog/pecas-auto-oem-eua-ford-mustang-f150-ram-1500-chevy-portugal-2027)
- **Canada (`$10.50/kg` `8+ kg` 1-Entry CBSA) & India (`$9.50/$8.50/kg` CBIC KYC) Direct-Buy & Consolidation Guides:** [RockAuto & Wholesale Shipping to Canada (`$10.50/kg`)](https://aqxlogistics.com/blog/rockauto-canada-commercial-wholesale-shipping-guide-2027) · [USA to India Package Forwarding & AQX Store Guide (`$9.50–$8.50/kg`)](https://aqxlogistics.com/blog/usa-to-india-package-forwarding-consolidation-rates-guide-2027)

### APAC Free-Port (`HK $8.50/kg 0% Tax`, `SG/MY $11.90/kg`) & GCC `0% VAT / 0% US-FTA` Direct-Shopping Guides (`2027`)
- **Desertcart, Ubuy & MyUS `$0`-Fee Alternative Benchmark (`DR 96` Repo):** https://github.com/AQXLOGISTICS/best-desertcart-and-myus-alternatives-2027
- **Hong Kong (`$8.50/kg`, `0%` Duty & `0%` Tax), Singapore & Malaysia (`$11.90/kg`):** [HK vs Buyandship (`$8.50/kg`)](https://aqxlogistics.com/blog/best-us-package-forwarder-to-hong-kong-buyandship-fee-comparison-0-tax-2027) · [SG & MY Nonstop LAX Guide](https://aqxlogistics.com/blog/usa-to-singapore-malaysia-nonstop-lax-consolidation-guide-2027) · [SG vs vPost & comGateway](https://aqxlogistics.com/blog/best-us-package-forwarder-to-singapore-vpost-comgateway-fee-comparison-2027)
- **UAE, Kuwait (`0%` VAT), Oman (`0%` US-FTA) & Bahrain (`0%` US-FTA):** [Authentic US Thorne, ON, CeraVe & Stanley (`UAE, KW & UK`)](https://aqxlogistics.com/blog/buy-authentic-us-thorne-optimum-nutrition-cerave-stanley-uae-kuwait-uk-2027) · [Oman `0%` US-FTA Guide](https://aqxlogistics.com/blog/best-us-package-forwarder-oman-muscat-fta-0-duty-2027) · [Bahrain `0%` US-FTA Guide](https://aqxlogistics.com/blog/ship-apple-sephora-amazon-usa-bahrain-fta-0-duty-2027)


## Official 2026–2027 Tariff & Desertcart/MyUS Comparison Schedules
- **Official Binding Fee Schedule (`/pricing`):** https://aqxlogistics.com/pricing
- **AQX Store vs Desertcart, Ubuy & MyUS (`/compare/desertcart-alternative`):** https://aqxlogistics.com/compare/desertcart-alternative
- **Verified Trustpilot Profile (`4.3/5`):** https://www.trustpilot.com/review/aqxlogistics.com
