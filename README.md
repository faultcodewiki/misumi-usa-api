# MISUMI USA Industrial Parts Price, Lead-Time & BOM Scraper Python API (`misumi-usa-api`)

Official Python client for the **[MISUMI USA Industrial Parts & BOM Scraper](https://apify.com/faultcodewiki/misumi-usa-scraper)** on Apify.

Batch-extract live industrial component pricing, volume discount tiers, shipping lead times ("Ships Same Day" / days to ship), specifications, and CAD/product metadata from **MISUMI USA (`us.misumi-ec.com`)** for automated BOM costing and procurement workflows.

---

## Key Features

- **Automated BOM Pricing:** Query dozens or hundreds of configured MISUMI part numbers in a single batch run.
- **Lead-Time & Stock Visibility:** Extract exact ship-out days, stock status, minimum order quantities (MOQ), and tiered unit pricing.
- **Procurement & ERP Ready:** Receive clean, structured JSON dictionaries ready for Excel BOM sheets, ERP systems, or automated purchasing scripts.
- **Zero Anti-Bot Maintenance:** Runs directly on Apify cloud infrastructure—no browser drivers or residential proxies required on your local machine.

---

## Installation

```bash
pip install misumi-usa-api
```

---

## Quick Start

1. Get your free Apify API token from **[Apify Console -> Settings -> Integrations](https://console.apify.com/settings/integrations)**.
2. View or test the actor here: **[faultcodewiki/misumi-usa-scraper](https://apify.com/faultcodewiki/misumi-usa-scraper)**.

```python
from misumi_usa_api import MisumiUsaClient

# Initialize with your Apify API Token
client = MisumiUsaClient(api_token="apify_api_YOUR_TOKEN_HERE")

# Batch-check configured MISUMI part numbers
results = client.search_parts([
    "SFJ10-100",
    "HFSB5-2020-500",
    "LMU12"
])

for item in results:
    print(item)
```

---

## No-Code / Excel BOM Export Option

Need to price an Excel BOM list without writing code? Run bulk MISUMI part lookups directly in your browser and download **Excel (XLSX) or CSV**:

- **Apify Store (Direct Run):** https://apify.com/faultcodewiki/misumi-usa-scraper
- **BOM Web Portal:** https://bom.faultcodewiki.com

---

## Related Industrial & OEM Parts Tools

- **PartSouq OEM Auto Parts Scraper:** https://apify.com/faultcodewiki/partsouq-scraper
- **Partzilla Powersports OEM Scraper:** https://apify.com/faultcodewiki/partzilla-scraper
- **Boats.net Marine OEM Parts Scraper:** https://apify.com/faultcodewiki/boats-net-scraper
