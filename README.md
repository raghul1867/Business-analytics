# Marketplace Performance Analytics

An end-to-end business analytics project focused on marketplace performance across multiple e-commerce channels.

## Project Objective

Build a repeatable analytics workflow that turns marketplace exports and advertising data into decision-ready business metrics.

The project covers:

- Data cleaning and standardization
- Cross-channel SKU mapping
- GST-aware sales normalization
- Marketplace funnel analysis
- Advertising performance and ROAS
- Daily sales trends
- SKU-level CTR and CVR analysis
- Inventory / out-of-stock diagnostics
- Business recommendations

## Analytics Workflow

```text
Raw Marketplace Exports
        ↓
Data Cleaning & Validation
        ↓
SKU ID Standardization
        ↓
Sales / GST Normalization
        ↓
Channel-Level Metrics
        ↓
SKU-Level Analysis
        ↓
Business Insights
```

## Core Metrics

| Metric | Definition |
|---|---|
| CTR | Clicks / Impressions |
| CVR | Units / Clicks |
| Add-to-Cart Rate | Add to Cart / Clicks |
| ROAS | Ad Sales / Ad Spend |
| Sales ex-GST | Comparable sales after applying the required GST treatment |

## Planned Analysis

### Channel performance
Compare traffic, engagement, conversion, units and sales across marketplace channels.

### Funnel performance
Identify where customers are being lost between impressions, visits/clicks, cart/bag actions and purchases.

### SKU performance
Standardize channel-specific product identifiers into a common SKU ID and compare product-level CTR, CVR, units and sales.

### Advertising efficiency
Measure spend, attributed sales and blended ROAS.

### Inventory diagnostics
Detect products showing customer interest but no resulting sales, which can indicate availability or conversion issues.

## Project Structure

```text
.
├── analysis/
│   ├── README.md
│   └── metrics.md
├── data/
│   └── README.md
├── docs/
│   └── project-plan.md
└── README.md
```

## Tools

- Excel
- SQL
- Python
- Power BI
- Git / GitHub

## Data Handling

Source exports are intentionally kept outside this public repository. Do not commit employer-provided, confidential, personally identifiable, or otherwise restricted datasets.

For portfolio development, use synthetic or independently sourced data with the same analytical structure.

## Status

Project scaffold created. The next stage is to implement the cleaning, SKU mapping, metric calculations and visualization workflow using a permitted dataset.
