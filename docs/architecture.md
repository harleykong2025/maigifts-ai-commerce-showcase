# Architecture Overview

This document describes the public, high-level architecture of the Maigifts commerce stack. It intentionally omits production configuration, credentials, customer data, and internal endpoints.

```mermaid
flowchart LR
    Customer[Customer] --> Storefront[Public storefront]
    Enterprise[Enterprise buyer] --> CustomerMall[Customer-specific storefront]
    Storefront --> Commerce[Commerce core]
    CustomerMall --> Commerce
    Commerce --> ERP[Internal ERP]
    ERP --> Purchasing[Purchasing and payment tracking]
    ERP --> Fulfillment[Fulfillment and after-sales]
    ProductData[Product data collection and review] --> Commerce
    Ops[Operations automation] --> Team[Internal team review]
    Team --> ERP
```

## Components

### Commerce core

The commerce core manages products, specifications, pricing, inventory display, carts, orders, and payment state. Product publication is gated by human review so incomplete prices, specifications, or images do not go live automatically.

### Customer-specific storefronts

Enterprise customers can have dedicated storefront experiences while sharing the same operational foundation. This keeps customer-facing presentation flexible without duplicating the ERP.

### Internal ERP

The ERP supports sales, purchasing, quotations, proposals, payment schedules, reimbursement, and advance-fund tracking. It references commerce products directly so sales and purchasing teams work from the same product master data.

### Product data pipeline

Product information is collected, normalized, and reviewed before import. The pipeline checks key fields such as title, images, specifications, and price basis. Supplier cost data and mall selling prices are kept conceptually separate.

### Operations automation

Automation helps triage customer and logistics updates for internal review. External replies and sensitive business actions remain human-approved.

## Safeguards

- Production code and data stay in private repositories and private infrastructure.
- Public material is sanitized before publication.
- Merges and production releases require human approval.
- Staging verification happens before production changes.
- Credentials and customer information are never included in showcase material.
