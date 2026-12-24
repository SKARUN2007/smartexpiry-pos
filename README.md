# SmartExpiry POS — Intelligent Supermarket POS & Food-Waste Reduction System

A Java-based retail Point-of-Sale and expiry-aware inventory management system built to reduce supermarket food waste and enforce safe, efficient stock rotation.

## FEFO & Expiry Control Workflow

```mermaid
flowchart TD
    A["Batch Stock Intake (Batch ID + Expiry Date)"] --> B["Relational Inventory DB (JDBC)"]
    B --> C["Automated Expiry Scanner"]
    C --> D{"Batch Expiry Status"}
    D -- "Fresh" --> E["FEFO Priority Dispatch at POS"]
    D -- "Near Expiry" --> F["Dynamic Discount & Staff Alert"]
    F --> G["Clearance Sale or Charity Donation Queue"]
    D -- "Expired" --> H["Automatic POS Billing Block"]
    H --> I["Waste Tracking & Analytics Dashboard"]
```

## Key Features

- **Batch-Level Expiry Tracking:** Tracks inventory per batch rather than only aggregate SKU quantity.
- **FEFO Stock Handling:** Enforces First-Expired, First-Out stock rotation to minimize spoilage.
- **Automated Near-Expiry Alerts & Dynamic Discounts:** Surfaces items approaching expiry for timely markdowns or charity donation.
- **Expired-Item Billing Block:** Prevents expired items from being scanned and billed at checkout.
- **Store Operations Suite:** Low-stock reorder monitoring, sales reporting, waste analytics, and staff account administration.

## Tech Stack

- **Language & Core:** Java, Object-Oriented Programming (OOP)
- **Data & UI:** JDBC, Relational Database Management, Desktop GUI

## Author

**SK Arun Amuthan** — [GitHub](https://github.com/SKARUN2007) · [LinkedIn](https://www.linkedin.com/in/arun-amuthan/)
