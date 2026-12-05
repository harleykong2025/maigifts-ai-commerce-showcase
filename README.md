# Maigifts AI Commerce Showcase

Public overview of how Maigifts builds and operates AI-assisted commerce software for corporate gifting and customized merchandise.

Built on ShopXO with extensive custom development for Maigifts' corporate-gifting storefront, internal ERP, and operations workflows. ShopXO provides the commerce foundation; the ERP, custom-order, payment-flow, product-data, and automation layers described here are our secondary development.

Live site: https://www.maigifts.cn

## What we build

Maigifts runs a small, production commerce stack that combines a public storefront, customer-specific storefronts, and an internal ERP. The system supports the full path from product discovery and quotation to purchasing, payment tracking, fulfillment, and after-sales operations.

Selected capabilities include:

- **Corporate gifting storefront** — product catalog, customer ordering, online payment flow, and customized-logo order intake.
- **Customer-specific storefronts** — separate buying experiences for enterprise customers while reusing the same core commerce and operations foundation.
- **Internal ERP** — sales orders, purchase orders, quotations and proposals, payment due-date tracking, reimbursement and advance-fund workflows.
- **Product data pipeline** — structured collection and review of product information before publication, with price and specification checks.
- **Operations automation** — internal notifications and triage for customer-service and logistics workflows, with human approval before external messages are sent.
- **Custom-order proofing** — logo/file upload, missing-file detection, proof confirmation, and production hold until the customer confirms.

## How we use AI

We use AI agents as part of everyday product development and operations, not as a demo layer. Grok is one of the coding and research agents in our workflow, alongside other model-based tools.

Our current workflow emphasizes:

- Small, reviewable task cards with explicit acceptance criteria.
- Clean branches/worktrees for each change.
- Static tests and regression checks before merge.
- A staging mirror for end-to-end verification before production release.
- Human approval for merges, production releases, payments, and external communications.
- Clear separation between public showcase material, private production code, customer data, and credentials.

We are interested in Grok for Builders because we want to evaluate Grok Build, Grok API, and Grok Bot in real commerce-development workflows: code generation, code review, product-data processing, internal operations automation, and faster iteration for a two-person company.

## Technology

- PHP
- MySQL
- JavaScript
- ShopXO-based commerce foundation with custom ERP extensions
- Docker-based staging mirror
- GitHub-based development workflow

## Repository note

This repository is a public showcase only. Production source code, customer data, credentials, server configuration, and internal operations documents remain private.

## Links

- Website: https://www.maigifts.cn
- GitHub: https://github.com/harleykong2025
