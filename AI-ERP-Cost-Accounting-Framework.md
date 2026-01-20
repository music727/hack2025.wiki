# AI ERP Cost Accounting Framework

**Document Version:** 1.0  
**Date:** January 20, 2026  
**Purpose:** Define the foundational cost accounting framework for AI ERP Unified Costing

---

## Executive Summary

This document answers the seven fundamental questions of cost accounting and defines how AI ERP Unified Costing will support each—in MVP and future phases. The goal is to provide conceptual clarity before diving into technical implementation.

---

# The Seven Questions of Cost Accounting

---

## 1. What Are We Costing?

### The Fundamental Question

> "What objects/entities do we attach costs to, and at what level of granularity?"

### Cost Objects Defined

| Cost Object | Definition | Examples |
|-------------|------------|----------|
| **Product** | A physical item we buy, make, or sell | SKU, Item, Finished Good |
| **Product + Dimension** | A product at a specific location/variant | Item + Site + Warehouse + Batch |
| **Service** | An intangible deliverable | Consulting hour, Maintenance contract |
| **Project** | A discrete work effort | Customer project, Internal initiative |
| **Customer** | The entity we sell to | Customer account, Customer group |
| **Channel** | The route to market | Retail, Wholesale, E-commerce |
| **Cost Center** | An organizational unit that incurs costs | Department, Location, Function |

### Cost Object Levels in Inventory Costing

```
GRANULARITY SPECTRUM:

Coarse ◄─────────────────────────────────────────────────► Fine

┌──────────┐  ┌──────────────┐  ┌────────────────────────┐  ┌────────────────────────────┐
│ Product  │  │ Product +    │  │ Product + Site +       │  │ Product + Site + Warehouse │
│ Only     │  │ Site         │  │ Warehouse              │  │ + Batch/Serial             │
└──────────┘  └──────────────┘  └────────────────────────┘  └────────────────────────────┘
     │              │                     │                            │
     │              │                     │                            │
   Simplest     Most common          GIA default                   Most granular
   (rarely      for distribution                                   (pharma, food,
   sufficient)                                                     serial-tracked)
```

### Current State vs. AI ERP

| Capability | Cost Object Level | Configurable? |
|------------|-------------------|---------------|
| **Classic Inventory Costing** | Product + Inventory Dimensions | Yes (per item model group) |
| **GIA** | Product + Site + Warehouse (default) | Yes (Cost Object Policy) |
| **Cost Accounting** | Cost Center, Product (via dimension hierarchy) | Yes (complex) |
| **AI ERP Unified Costing** | Product + Configurable Dimensions | Yes (per Cost Book) |

### AI ERP Approach

**MVP (Phase 1):**
- Cost object level: **Product + Site + Warehouse** (GIA parity)
- Configurable per Cost Book (match GIA's Cost Object Policy)
- Reference existing Released Products, Sites, Warehouses—no duplicate master data

**Future (Phase 2+):**
- Extend to Batch/Serial for industries requiring lot costing
- Extend to Customer/Channel for profitability analysis
- Extend to Project for project-based costing

```yaml
# Cost Object Configuration (per Cost Book)
CostBook:
  bookId: "GAAP_PRIMARY"
  costObjectLevel: "ProductSiteWarehouse"  # Options: Product | ProductSite | ProductSiteWarehouse | ProductSiteWarehouseBatch
  
  # Which inventory dimensions are tracked
  trackingDimensions:
    - Site: required
    - Warehouse: required
    - Batch: optional
    - Serial: none
```

---

## 2. What Costs Are We Tracking?

### The Fundamental Question

> "What types of costs do we capture, categorize, and attach to cost objects?"

### Cost Category Taxonomy

```
COST CATEGORIES:

┌─────────────────────────────────────────────────────────────────────────────┐
│                           DIRECT COSTS                                       │
│  (Directly traceable to a cost object; no allocation needed)                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │ Direct Material │  │ Direct Freight  │  │ Direct Duty/Tax │              │
│  │                 │  │                 │  │                 │              │
│  │ • PO line cost  │  │ • Per-shipment  │  │ • Customs duty  │              │
│  │ • Item cost     │  │ • Per-container │  │ • Import tax    │              │
│  │ • Unit price    │  │ • Per-PO line   │  │ • Excise        │              │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                          INDIRECT COSTS                                      │
│  (Cannot be directly traced; must be allocated to cost objects)             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │ Overhead        │  │ Handling        │  │ Storage         │              │
│  │                 │  │                 │  │                 │              │
│  │ • Warehouse rent│  │ • Receiving     │  │ • Pre-sale      │              │
│  │ • Utilities     │  │ • Put-away      │  │ • Post-sale     │              │
│  │ • Depreciation  │  │ • Picking       │  │ • Cold storage  │              │
│  │ • Insurance     │  │ • Packing       │  │ • Obsolescence  │              │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘              │
│                                                                              │
│  ┌─────────────────┐  ┌─────────────────┐                                   │
│  │ Administrative  │  │ Selling         │                                   │
│  │                 │  │                 │                                   │
│  │ • Management    │  │ • Sales salary  │   ◄── Usually NOT capitalized    │
│  │ • HR/Finance    │  │ • Commissions   │       to inventory (expensed)    │
│  │ • IT support    │  │ • Marketing     │                                   │
│  └─────────────────┘  └─────────────────┘                                   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Cost Category Behaviors

| Cost Category | Typical Treatment | GAAP | IFRS | Management |
|---------------|-------------------|------|------|------------|
| **Direct Material** | Capitalize | ✓ | ✓ | ✓ |
| **Direct Freight (Inbound)** | Capitalize | ✓ | ✓ | ✓ |
| **Customs Duty** | Capitalize | ✓ | ✓ | ✓ |
| **Warehouse Overhead** | Capitalize | ✓ | ✓ | ✓ |
| **Handling/Receiving** | Capitalize | ✓ | ✓ | ✓ |
| **Storage (Pre-Sale)** | Policy choice | ✓ | ✗ Expense | ✓ |
| **Storage (Post-Sale)** | Expense | ✗ | ✗ | ✗ |
| **Administrative Overhead** | Expense | ✗ | ✗ | ✓ (optional) |
| **Selling Overhead** | Expense | ✗ | ✗ | ✓ (optional) |

### Current State vs. AI ERP

| Capability | Cost Categories | Treatment Rules |
|------------|-----------------|-----------------|
| **Classic Inventory Costing** | Material only (others via misc. charges) | Fixed per company |
| **GIA** | Material, Freight, Duty (via Cost Elements) | Per Convention |
| **Cost Accounting** | Flexible (Cost Element Dimensions) | Complex hierarchies |
| **AI ERP Unified Costing** | Standard categories + extensible | Per Policy Template |

### AI ERP Approach

**MVP (Phase 1):**
- Standard cost categories matching GIA:
  - DirectMaterial
  - FreightInbound
  - CustomsDuty
  - Surcharge (miscellaneous)
- Treatment rules defined in Policy Templates
- No manual cost element maintenance (derive from transaction type)

**Future (Phase 2+):**
- Extended categories for allocation:
  - WarehouseOverhead
  - HandlingCost
  - StorageCost
  - AdminOverhead (management books only)
- Custom categories via extension

```yaml
# Standard Cost Categories (system-defined)
CostCategories:
  - id: "DIRECT_MATERIAL"
    name: "Direct Material"
    type: "Direct"
    defaultTreatment: "Capitalize"
    source: "PurchaseLine"
    
  - id: "FREIGHT_INBOUND"
    name: "Inbound Freight"
    type: "Direct"
    defaultTreatment: "Capitalize"
    source: "LandedCost | MiscCharge | Manual"
    
  - id: "CUSTOMS_DUTY"
    name: "Customs Duty"
    type: "Direct"
    defaultTreatment: "Capitalize"
    source: "LandedCost | MiscCharge"
    
  - id: "WAREHOUSE_OVERHEAD"  # Phase 3
    name: "Warehouse Overhead"
    type: "Indirect"
    defaultTreatment: "PolicyChoice"
    source: "Allocation"
    allocationBasis: ["CubicMeterDays", "PalletDays", "Value", "Quantity"]
```

---

## 3. How Do We Measure Activity?

### The Fundamental Question

> "What statistical measures do we use to drive cost allocation and track activity?"

### Activity Measures (Cost Drivers)

Activity measures are the **bases** for allocating indirect costs to cost objects. The right measure ensures costs are allocated in proportion to actual resource consumption.

```
ACTIVITY MEASURES:

┌─────────────────────────────────────────────────────────────────────────────┐
│                        VOLUME-BASED MEASURES                                 │
│  (Simple; widely used; may not reflect true cost causation)                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │ Quantity        │  │ Value           │  │ Weight          │              │
│  │                 │  │                 │  │                 │              │
│  │ • Units on hand │  │ • Inventory $   │  │ • Kilograms     │              │
│  │ • Units received│  │ • Receipt $     │  │ • Pounds        │              │
│  │ • Units shipped │  │ • Sales $       │  │ • Metric tons   │              │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘              │
│                                                                              │
│  ┌─────────────────┐  ┌─────────────────┐                                   │
│  │ Volume          │  │ Pallet Count    │                                   │
│  │                 │  │                 │                                   │
│  │ • Cubic meters  │  │ • Pallets stored│                                   │
│  │ • Cubic feet    │  │ • Pallets moved │                                   │
│  │ • Liters        │  │                 │                                   │
│  └─────────────────┘  └─────────────────┘                                   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                        TIME-BASED MEASURES                                   │
│  (Better for storage; reflects holding period)                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │ Quantity-Days   │  │ Volume-Days     │  │ Pallet-Days     │              │
│  │                 │  │                 │  │                 │              │
│  │ Units × Days    │  │ Cubic m × Days  │  │ Pallets × Days  │              │
│  │ stored          │  │ stored          │  │ stored          │              │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                     TRANSACTION-BASED MEASURES                               │
│  (Activity-based costing; more accurate but complex)                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │ Receipts        │  │ Picks           │  │ Shipments       │              │
│  │                 │  │                 │  │                 │              │
│  │ • PO lines      │  │ • Pick lines    │  │ • Orders        │              │
│  │ • Containers    │  │ • Pick units    │  │ • Shipment lines│              │
│  │ • ASNs          │  │ • Waves         │  │ • Cartons       │              │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Measure Sources in D365

| Measure | D365 Source | Availability |
|---------|-------------|--------------|
| Quantity | InventSum, InventTrans | Real-time |
| Value | InventSum (financial) | Real-time |
| Weight | InventTable.NetWeight × Qty | Calculated |
| Volume | InventTable.Volume × Qty | Calculated |
| Pallet Count | WHSInventReserve, InventLocation | WHS required |
| Days Stored | InventTrans.DatePhysical → Now | Calculated |
| Cubic Meter-Days | Volume × Days | Calculated |
| PO Lines | PurchLine count | Real-time |
| Pick Lines | WHSWorkLine count | WHS required |

### Current State vs. AI ERP

| Capability | Activity Measures | Automatic Calculation |
|------------|-------------------|----------------------|
| **Classic Inventory Costing** | None (no allocation) | N/A |
| **GIA** | Statistical dimensions (manual entry) | No |
| **Cost Accounting** | Statistical measures via providers | Yes (complex setup) |
| **AI ERP Unified Costing** | Built-in measures + extensible | Yes (auto-calculated) |

### AI ERP Approach

**MVP (Phase 1):**
- Not applicable (no allocation in MVP)
- Foundation: Track quantity, value per cost object in subledger

**Future (Phase 3 - Allocation):**
- Standard measures auto-calculated:
  - Quantity, Value, Weight, Volume
  - Quantity-Days, Volume-Days, Pallet-Days
- Integration with Warehouse Management for transaction-based measures
- Measure snapshot at period-end for allocation

```yaml
# Activity Measure Configuration (Phase 3)
ActivityMeasures:
  - measureId: "CUBIC_METER_DAYS"
    name: "Cubic Meter-Days"
    formula: "Product.Volume × DaysInWarehouse"
    sources:
      volume: "InventTable.NetVolume"
      daysInWarehouse: "DATEDIFF(InventTrans.DatePhysical, AllocationDate)"
    aggregation: "Sum by CostObject"
    timing: "PeriodEnd"
    
  - measureId: "PALLET_DAYS"
    name: "Pallet-Days"
    formula: "PalletCount × DaysStored"
    sources:
      palletCount: "WHSInventReserve.PalletId COUNT"
      daysStored: "DATEDIFF(WHSInventReserve.CreatedDateTime, AllocationDate)"
    requires: "WarehouseManagement"
```

---

## 4. How Do We Value Inventory?

### The Fundamental Question

> "What method do we use to determine the cost of inventory on hand and cost of goods sold?"

### Valuation Methods Explained

```
VALUATION METHODS:

┌─────────────────────────────────────────────────────────────────────────────┐
│                        WEIGHTED AVERAGE                                      │
│  (Most common for distribution; smooths cost fluctuations)                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Formula: New Avg Cost = (On-hand Value + Receipt Value) ÷ Total Qty       │
│                                                                              │
│  Example:                                                                    │
│    On-hand: 100 units @ $10 = $1,000                                        │
│    Receipt: 50 units @ $13 = $650                                           │
│    New Avg: $1,650 ÷ 150 = $11.00 per unit                                  │
│                                                                              │
│  ✓ Allowed: GAAP, IFRS                                                      │
│  ✓ Best for: High-volume, commodity-like products                          │
│  ✗ Not for: Unique items, volatile cost environments (masks true cost)     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                        FIFO (First-In, First-Out)                           │
│  (Oldest costs flow to COGS first; ending inventory at newest costs)       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Concept: When you sell, assume you're selling the oldest stock first      │
│                                                                              │
│  Example:                                                                    │
│    Layer 1: 100 units @ $10 (oldest)                                        │
│    Layer 2: 50 units @ $13 (newest)                                         │
│    Sell 120 units → COGS = (100 × $10) + (20 × $13) = $1,260                │
│    Remaining inventory: 30 units @ $13 = $390                               │
│                                                                              │
│  ✓ Allowed: GAAP, IFRS                                                      │
│  ✓ Best for: Perishables, rising cost environments                         │
│  ✗ Not for: US companies wanting tax deferral (use LIFO)                   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                        LIFO (Last-In, First-Out)                            │
│  (Newest costs flow to COGS first; ending inventory at oldest costs)       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Concept: When you sell, assume you're selling the newest stock first      │
│                                                                              │
│  Example:                                                                    │
│    Layer 1: 100 units @ $10 (oldest)                                        │
│    Layer 2: 50 units @ $13 (newest)                                         │
│    Sell 40 units → COGS = 40 × $13 = $520                                   │
│    Remaining inventory: 100 @ $10 + 10 @ $13 = $1,130                       │
│                                                                              │
│  ✓ Allowed: US GAAP only (prohibited under IFRS)                           │
│  ✓ Best for: US companies in inflationary environments (tax benefit)       │
│  ✗ Not for: IFRS reporters; creates "LIFO reserve" complexity              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                        STANDARD COST                                         │
│  (Pre-determined cost; variances tracked separately)                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Concept: Value inventory at a fixed "standard" cost; capture differences  │
│           as purchase price variance (PPV) or production variance          │
│                                                                              │
│  Example:                                                                    │
│    Standard cost: $12.00 per unit                                           │
│    Receipt: 50 units @ $13 (actual)                                         │
│    Inventory: 50 × $12 = $600                                               │
│    PPV (expense): 50 × ($13 - $12) = $50                                    │
│                                                                              │
│  ✓ Allowed: GAAP, IFRS (if updated regularly to approximate actual)        │
│  ✓ Best for: Manufacturing, stable cost environments, budgeting            │
│  ✗ Not for: Volatile pricing; requires periodic standard updates           │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Valuation Method Selection by Standard

| Valuation Method | US GAAP | IFRS | Tax (US) | Management |
|------------------|---------|------|----------|------------|
| **Weighted Average** | ✓ | ✓ | ✓ | ✓ |
| **FIFO** | ✓ | ✓ | ✓ | ✓ |
| **LIFO** | ✓ | ✗ Prohibited | ✓ (preferred for tax) | ✓ |
| **Standard Cost** | ✓ (if ~actual) | ✓ (if ~actual) | ✓ | ✓ |

### Current State vs. AI ERP

| Capability | Valuation Methods | Per-Book Selection |
|------------|-------------------|-------------------|
| **Classic Inventory Costing** | Avg, FIFO, Std (no LIFO in cloud) | Per Item Model Group |
| **GIA** | Weighted Average only | Per GIA Ledger |
| **Cost Accounting** | N/A (uses source valuation) | N/A |
| **AI ERP Unified Costing** | Avg, FIFO, LIFO, Standard | Per Cost Book |

### AI ERP Approach

**MVP (Phase 1):**
- **Weighted Average only** (GIA parity)
- Same valuation calculation as GIA
- Each Cost Book can have different currency (multi-currency valuation)

**Future (Phase 2):**
- Add FIFO, LIFO, Standard Cost
- LIFO implementation for US GAAP/Tax books
- Layer-based tracking for FIFO/LIFO
- Standard cost with variance capture

---

### Multi-Currency Support Per Book

**The Business Need:**

Global companies need to value inventory in multiple currencies:
- **Functional currency:** Day-to-day operations (e.g., USD for US subsidiary)
- **Reporting currency:** Group consolidation (e.g., EUR for European parent)
- **Local statutory:** Country requirements (e.g., BRL for Brazil operations)
- **Management:** Global analysis in a common currency

**How Multi-Currency Per Book Works:**

```
MULTI-CURRENCY EXAMPLE:

PO Receipt: 100 units @ €100 = €10,000 (transaction currency)

┌─────────────────────────────────────────────────────────────────────────────┐
│  COST BOOK: US GAAP (Functional = USD)                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Currency: USD (linked to US ledger)                                        │
│  Exchange Rate: 1 EUR = 1.10 USD (at receipt date)                          │
│  Inventory Value: €10,000 × 1.10 = $11,000 USD                              │
│                                                                              │
│  ✓ Posts to GL in USD                                                       │
│  ✓ Cost per unit: $110 USD                                                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│  COST BOOK: IFRS Reporting (Reporting = EUR)                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Currency: EUR (linked to EUR reporting ledger)                             │
│  No conversion needed (transaction already in EUR)                          │
│  Inventory Value: €10,000 EUR                                               │
│                                                                              │
│  ✓ Subledger entries in EUR                                                 │
│  ✓ Cost per unit: €100 EUR                                                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│  COST BOOK: Group Consolidation (Group = GBP)                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Currency: GBP (for UK parent consolidation)                                │
│  Exchange Rate: 1 EUR = 0.85 GBP                                            │
│  Inventory Value: €10,000 × 0.85 = £8,500 GBP                               │
│                                                                              │
│  ✓ Subledger entries in GBP                                                 │
│  ✓ Cost per unit: £85 GBP                                                   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Multi-Currency Configuration:**

| Book | Linked Ledger | Currency | Rate Type | Use Case |
|------|---------------|----------|-----------|----------|
| GAAP Primary | USMF | USD | Spot at receipt | US statutory |
| IFRS Reporting | EURF | EUR | Spot at receipt | EU consolidation |
| Group Consol | GBPF | GBP | Spot at receipt | UK parent reporting |
| Management | (any) | USD | Budget rate | Global analysis |

**Key Multi-Currency Behaviors:**

| Behavior | Description |
|----------|-------------|
| **Currency per book** | Each book has one currency (from linked ledger) |
| **Rate at transaction** | FX rate captured when inventory transaction occurs |
| **Rate type configurable** | Spot, average, budget, or custom rate type |
| **Revaluation support** | Period-end FX revaluation per book (Phase 2) |
| **No currency mixing** | Each book's values are purely in its currency |

**Why This Matters for Reporting:**

```
INVENTORY VALUATION COMPARISON (Same 100 units):

┌────────────────────────────────────────────────────────────┐
│ Book              │ Currency │ Value      │ Unit Cost     │
├───────────────────┼──────────┼────────────┼───────────────┤
│ GAAP Primary      │ USD      │ $11,000    │ $110.00       │
│ IFRS Reporting    │ EUR      │ €10,000    │ €100.00       │
│ Group Consol      │ GBP      │ £8,500     │ £85.00        │
│ Management        │ USD      │ $11,000    │ $110.00       │
└────────────────────────────────────────────────────────────┘

✓ Each book reports in its own currency
✓ No runtime currency conversion needed
✓ Consistent with D365 ledger currency model
```

```yaml
# Valuation Method Configuration (per Cost Book)
CostBook:
  bookId: "GAAP_PRIMARY"
  valuationMethod: "WeightedAverage"  # MVP: WeightedAverage only
                                       # Phase 2: FIFO | LIFO | Standard
  
  # For Standard Cost (Phase 2)
  standardCostConfig:
    standardCostSource: "InventItemPrice"  # Use D365 standard cost tables
    varianceAccounts:
      purchasePriceVariance: "520100"
      productionVariance: "520200"
    updateFrequency: "Monthly"

  # For LIFO (Phase 2)
  lifoConfig:
    lifoLayerRetention: "36 months"  # How long to keep old layers
    lifoReserveAccount: "140500"     # LIFO reserve for GAAP reconciliation
```

---

## 5. How Do We Allocate/Distribute Indirect Costs?

### The Fundamental Question

> "How do we assign indirect (overhead) costs to cost objects in a fair and meaningful way?"

### Allocation Concepts

```
ALLOCATION PROCESS:

┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 1: IDENTIFY COST POOL                                                 │
│  (What costs are we allocating?)                                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────┐                                                        │
│  │   COST POOL     │                                                        │
│  │                 │                                                        │
│  │ Warehouse Costs │  ← $50,000/month                                       │
│  │ • Rent: $20,000 │                                                        │
│  │ • Labor: $25,000│                                                        │
│  │ • Utilities: $5k│                                                        │
│  └─────────────────┘                                                        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 2: SELECT ALLOCATION BASIS                                            │
│  (What activity measure drives cost consumption?)                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Total Cubic Meter-Days for all products: 10,000                            │
│  Allocation Rate = $50,000 ÷ 10,000 = $5.00 per cubic meter-day            │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 3: ALLOCATE TO COST OBJECTS                                           │
│  (Distribute costs based on each object's share of the basis)              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Product A: 500 cubic meter-days × $5.00 = $2,500 allocated                │
│  Product B: 300 cubic meter-days × $5.00 = $1,500 allocated                │
│  Product C: 200 cubic meter-days × $5.00 = $1,000 allocated                │
│  ...                                                                        │
│  All Products: 10,000 cubic meter-days × $5.00 = $50,000 total             │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 4: UPDATE INVENTORY COST                                              │
│  (Add allocated cost to product's inventory value)                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Product A (100 units on hand):                                             │
│    Before allocation: $10.00/unit                                           │
│    Allocation: $2,500 ÷ 100 = $25.00/unit                                   │
│    After allocation: $35.00/unit                                            │
│                                                                              │
│  Accounting Entry:                                                          │
│    Dr. Inventory (Product A)  $2,500                                        │
│    Cr. Overhead Applied       $2,500                                        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Allocation Patterns

| Pattern | Description | Use Case |
|---------|-------------|----------|
| **Cost Center → Products** | Allocate department costs to products stored/handled there | Warehouse overhead to inventory |
| **Shipment → PO Lines** | Allocate container/freight costs to individual receipts | Landed cost allocation |
| **Step-Down** | Allocate service departments to production, then to products | Full absorption costing |
| **Reciprocal** | Handle mutual service between departments | Complex manufacturing |

### Allocation Timing

| Timing | Description | Pros | Cons |
|--------|-------------|------|------|
| **At Receipt** | Allocate when goods are received | Real-time cost visibility | Requires estimate (actual not known) |
| **At Invoice** | Allocate when vendor invoice arrives | Actual cost known | Delay; may be different period |
| **Period-End** | Allocate accumulated costs monthly | Most accurate for overhead | No intra-period visibility |
| **On-Demand** | User-triggered allocation | Flexibility | Requires manual action |

### Current State vs. AI ERP

| Capability | Allocation Support | Patterns |
|------------|-------------------|----------|
| **Classic Inventory Costing** | Misc. charges only (no true allocation) | Per-line only |
| **GIA** | None | N/A |
| **Cost Accounting** | Full allocation engine | All patterns |
| **Landed Cost Module** | Freight/duty to PO lines | Shipment → PO Lines |
| **AI ERP Unified Costing** | Pattern-based (simplified) | Standard patterns |

### AI ERP Approach

**MVP (Phase 1):**
- No allocation (GIA parity)
- Pass-through of Landed Cost allocations (if customer uses Landed Cost module)

**Future (Phase 3 - Allocation):**
- Standard allocation patterns:
  - Cost Center → Products (overhead)
  - Shipment → PO Lines (landed cost integration)
- Period-end allocation jobs
- Allocation results visible per Cost Book
- What-if allocation scenarios

```yaml
# Allocation Rule Configuration (Phase 3)
AllocationRule:
  ruleId: "WH_OVERHEAD_TO_PRODUCTS"
  name: "Warehouse Overhead to Products"
  
  # What are we allocating?
  source:
    costPool: "CostCenter"
    costCenters: ["WH-CENTRAL", "WH-EAST"]
    costCategories: ["WarehouseRent", "WarehouseLabor", "WarehouseUtilities"]
    periodAmount: "FromGeneralLedger"  # Read from GL balance
    
  # How do we allocate?
  basis: "CubicMeterDays"
  
  # Where do we allocate?
  target:
    type: "ProductsInCostCenters"
    filter: "InventoryOnHand > 0"
    
  # When do we allocate?
  timing: "PeriodEnd"
  schedule: "Monthly"
  
  # Which books receive this allocation?
  applicableBooks: 
    - "GAAP_PRIMARY"     # Capitalize per GAAP
    - "MGMT_FULL"        # Full absorption
  excludeBooks:
    - "IFRS_PRIMARY"     # IFRS may expense some overhead
    
  # Accounting
  accounts:
    sourceRelief: "540200"      # Overhead Applied
    targetCapitalize: "INHERIT" # Inventory account from posting profile
```

---

## 6. How Do We Post to the Ledger?

### The Fundamental Question

> "How do cost book entries become accounting entries, and where do they post?"

### Posting Architecture

```
POSTING FLOW:

┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 1: COST EVENT                                                          │
│  (Inventory transaction triggers cost event)                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  PO Receipt: 100 units @ $10.00 = $1,000 + $50 freight                      │
│                                                                              │
│  Cost Event:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ EventId: CE-001                                                      │   │
│  │ SourceTransaction: PO-12345, Line 1                                  │   │
│  │ CostComponents:                                                      │   │
│  │   - DirectMaterial: $1,000                                           │   │
│  │   - FreightInbound: $50                                              │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 2: VALUATION (Per Book)                                               │
│  (Apply valuation method and policy treatments)                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  GAAP Book (Weighted Average):                                              │
│    DirectMaterial: Capitalize $1,000                                        │
│    FreightInbound: Capitalize $50                                           │
│    Inventory Value: $1,050                                                  │
│                                                                              │
│  IFRS Book (Weighted Average):                                              │
│    DirectMaterial: Capitalize $1,000                                        │
│    FreightInbound: Capitalize $50                                           │
│    Inventory Value: $1,050                                                  │
│                                                                              │
│  Management Book (Full Absorption):                                         │
│    DirectMaterial: Capitalize $1,000                                        │
│    FreightInbound: Capitalize $50                                           │
│    Overhead Estimate: Capitalize $100 (pending allocation)                  │
│    Inventory Value: $1,150                                                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 3: SUBLEDGER POSTING (All Books)                                      │
│  (Create subledger journal entries for every book)                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Subledger Journal Entry (GAAP Book):                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ BookId: GAAP_PRIMARY                                                 │   │
│  │ Dr. Inventory (140100)           $1,050                              │   │
│  │ Cr. Accounts Payable (210100)    $1,000                              │   │
│  │ Cr. Accrued Freight (211100)       $50                               │   │
│  │                                                                       │   │
│  │ PostingType: SubledgerOnly (MVP) / GL (Phase 2)                      │   │
│  │ PostingLayer: Current (if GL)                                        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  Subledger Journal Entry (Management Book):                                 │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ BookId: MGMT_FULL                                                    │   │
│  │ Dr. Inventory (140100)           $1,150                              │   │
│  │ Cr. Accounts Payable (210100)    $1,000                              │   │
│  │ Cr. Accrued Freight (211100)       $50                               │   │
│  │ Cr. Overhead Applied (540200)     $100                               │   │
│  │                                                                       │   │
│  │ PostingType: SubledgerOnly (always for management)                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 4: GL POSTING (Books with PostingType = GL only)                      │
│  (Transfer from subledger to general ledger via posting layer)             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ General Ledger Entry (GAAP Book → Current Layer):                   │   │
│  │                                                                       │   │
│  │ Dr. 140100 Inventory              $1,050    [Current Layer]          │   │
│  │ Cr. 210100 Accounts Payable       $1,000    [Current Layer]          │   │
│  │ Cr. 211100 Accrued Freight          $50    [Current Layer]          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ General Ledger Entry (IFRS Book → Operations Layer):                │   │
│  │                                                                       │   │
│  │ Dr. 140100 Inventory              $1,050    [Operations Layer]       │   │
│  │ Cr. 210100 Accounts Payable       $1,000    [Operations Layer]       │   │
│  │ Cr. 211100 Accrued Freight          $50    [Operations Layer]       │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  Management Book: NO GL posting (stays in subledger)                        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### The Hybrid Posting Model

**Key Insight:** Most customers need ONE book that posts to the General Ledger (their primary statutory book), while other books remain in the subledger for reporting and analysis. This is exactly how the system should work.

```
HYBRID POSTING SCENARIO:

┌─────────────────────────────────────────────────────────────────────────────┐
│  INVENTORY TRANSACTION: PO Receipt 100 units @ $10 + $50 freight           │
└─────────────────────────────────────────────────────────────────────────────┘
                                     │
                    ┌────────────────┼────────────────┐
                    │                │                │
                    ▼                ▼                ▼
            ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
            │  GAAP Book   │ │  IFRS Book   │ │  Mgmt Book   │
            │  (Primary)   │ │  (Reporting) │ │  (Analysis)  │
            │              │ │              │ │              │
            │ Wtd Avg: $1050│ │ FIFO: $1,040 │ │ Avg+OH: $1,150│
            │              │ │              │ │              │
            │ PostingType: │ │ PostingType: │ │ PostingType: │
            │ ═══ GL ═══   │ │ SubledgerOnly│ │ SubledgerOnly│
            └──────┬───────┘ └──────┬───────┘ └──────┬───────┘
                   │                │                │
                   ▼                ▼                ▼
            ┌─────────────────────────────────────────────────┐
            │           D365 FINANCE SUBLEDGER                │
            │                                                  │
            │  ALL THREE BOOKS POST TO SUBLEDGER              │
            │  • Full audit trail for every book              │
            │  • Queryable via standard inquiries             │
            │  • Reportable via Power BI / Entity Store       │
            └─────────────────────────────────────────────────┘
                   │                │                │
                   │                │                │
                   ▼                ×                ×
            ┌──────────────┐
            │ GENERAL      │   IFRS Book:       Mgmt Book:
            │ LEDGER       │   Stays in         Stays in
            │              │   subledger        subledger
            │ Current Layer│   (no GL impact)   (no GL impact)
            │              │
            │ Inv: $1,050  │   Available for:   Available for:
            │ A/P: $1,000  │   • IFRS reporting • Cost analysis
            │ Accr: $50    │   • Consolidation  • Margin reports
            └──────────────┘   • Comparison      • What-if
```

**Why This Model Works:**

| Benefit | Description |
|---------|-------------|
| **Primary book controls GL** | Only one book (typically GAAP) affects financial statements |
| **No GL pollution** | Management and analysis books don't clutter the GL |
| **Full audit trail** | All books have subledger entries for inquiry and audit |
| **Reporting flexibility** | Report from any book via subledger or Entity Store |
| **Matches current behavior** | Primary book posts to GL like classic inventory costing today |
| **Adds multi-method** | Additional books provide FIFO/LIFO/Management views without GL impact |

### Posting Layers in D365

D365 Finance has built-in **Posting Layers** that allow multiple sets of GL balances:

| Layer | Purpose | Typical Use |
|-------|---------|-------------|
| **Current** | Primary statutory books | GAAP, local statutory |
| **Operations** | Secondary statutory | IFRS, consolidation adjustments |
| **Tax** | Tax basis adjustments | Tax depreciation, LIFO reserve |
| (Custom layers) | Extensible | Country-specific needs |

### Current State vs. AI ERP

| Capability | Subledger | GL Posting | Posting Layers |
|------------|-----------|------------|----------------|
| **Classic Inventory Costing** | Yes (InventTrans) | Yes (single) | Current only |
| **GIA** | No (shadow tables) | No | N/A |
| **Cost Accounting** | Partial | No | N/A |
| **AI ERP Unified Costing** | Yes (all books) | Yes (designated books) | Current, Operations, Tax |

### AI ERP Approach

**MVP (Phase 1):**
- **All books post to subledger** (like GIA today)
- **One book CAN post to GL** (like classic inventory costing today)
- This hybrid approach means:
  - Primary book: Subledger + GL (financial statements)
  - Other books: Subledger only (reporting and analysis)
- Subledger entries queryable, reportable for ALL books

**Typical Customer Setup (MVP):**

| Book | Valuation | Posting | Purpose |
|------|-----------|---------|----------|
| **GAAP Primary** | Weighted Avg | **GL (Current)** | Financial statements |
| IFRS Reporting | Weighted Avg | Subledger | IFRS analysis/consolidation |
| Management | Weighted Avg | Subledger | Cost analysis |

**Future (Phase 2):**
- Multiple books can post to GL (via different posting layers)
- FIFO/LIFO/Standard Cost valuation methods
- Subledger ↔ GL reconciliation
- Period close integration

**Phase 2 Customer Setup (Multi-GL):**

| Book | Valuation | Posting | Purpose |
|------|-----------|---------|----------|
| **GAAP Primary** | Weighted Avg | **GL (Current)** | US GAAP statements |
| **IFRS Secondary** | FIFO | **GL (Operations)** | IFRS statements |
| **Tax Book** | LIFO | **GL (Tax)** | Tax returns |
| Management | Avg + Overhead | Subledger | Cost analysis |

```yaml
# MVP Configuration: One Book to GL, Others to Subledger

# Primary Book - Posts to GL (like classic inventory costing)
CostBook:
  bookId: "GAAP_PRIMARY"
  postingType: "GL"             # ← This book posts to General Ledger
  postingLayer: "Current"
  postingProfile: "INV_STD"     # Uses existing Inventory Posting Profile
  valuationMethod: "WeightedAverage"
  
# Secondary Book - Subledger Only (like GIA)
CostBook:
  bookId: "IFRS_REPORTING"
  postingType: "SubledgerOnly"  # ← Subledger for reporting only
  valuationMethod: "WeightedAverage"  # MVP: same method, different treatments
  # Available for: IFRS reports, consolidation, comparison
  
# Management Book - Subledger Only (like GIA)
CostBook:
  bookId: "MGMT_ANALYSIS"
  postingType: "SubledgerOnly"  # ← Subledger for analysis only
  valuationMethod: "WeightedAverage"
  # Available for: Cost breakdown, margin analysis, what-if

# Phase 2: Multiple GL-Posting Books
CostBook:
  bookId: "IFRS_SECONDARY"
  postingType: "GL"             # Phase 2: Can also post to GL
  postingLayer: "Operations"    # Different layer, no conflict
  valuationMethod: "FIFO"       # Phase 2: Different valuation method
  
CostBook:
  bookId: "TAX_LIFO"
  postingType: "GL"
  postingLayer: "Tax"
  valuationMethod: "LIFO"       # Phase 2: LIFO for US tax
```

### Comparison: Current State vs. AI ERP Hybrid Model

| Aspect | Classic Inventory Costing | GIA | AI ERP Unified |
|--------|--------------------------|-----|----------------|
| **GL Posting** | ✅ Yes (one method) | ❌ No | ✅ Yes (primary book) |
| **Multi-Method Views** | ❌ No | ✅ Yes (subledger) | ✅ Yes (subledger) |
| **Audit Trail** | ✅ GL only | ⚠️ Shadow tables | ✅ Subledger (all books) |
| **Standard Inquiries** | ✅ Yes | ❌ Custom only | ✅ Yes (all books) |
| **Reconciliation** | ✅ Inventory to GL | ❌ Cannot | ✅ Subledger to GL |

**Key Point:** AI ERP Unified Costing combines the best of both:
- **From Classic Costing:** GL posting for financial statements
- **From GIA:** Multi-method subledger views for reporting

---

## 7. How Do We Report Under Different Conventions?

### The Fundamental Question

> "How do we produce financial reports, cost analyses, and management views for each convention/purpose?"

### Reporting Requirements by Stakeholder

```
REPORTING NEEDS:

┌─────────────────────────────────────────────────────────────────────────────┐
│  EXTERNAL REPORTING (Statutory)                                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ FINANCIAL STATEMENTS                                                 │   │
│  │                                                                       │   │
│  │ Balance Sheet:                                                        │   │
│  │   Inventory (per GAAP): $12,450,000                                  │   │
│  │   Inventory (per IFRS): $12,380,000                                  │   │
│  │                                                                       │   │
│  │ Income Statement:                                                     │   │
│  │   COGS (per GAAP): $45,230,000                                       │   │
│  │   COGS (per IFRS): $45,300,000                                       │   │
│  │                                                                       │   │
│  │ Source: General Ledger (via posting layers)                          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ TAX RETURNS                                                          │   │
│  │                                                                       │   │
│  │ Inventory (Tax/LIFO): $11,950,000                                    │   │
│  │ LIFO Reserve: $500,000                                               │   │
│  │                                                                       │   │
│  │ Source: Tax Layer in GL or dedicated Tax Book                        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│  INTERNAL REPORTING (Management)                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ COST ANALYSIS                                                        │   │
│  │                                                                       │   │
│  │ Product Cost Breakdown:                                               │   │
│  │   Direct Material: $850.00                                           │   │
│  │   Freight: $45.00                                                    │   │
│  │   Duty: $22.00                                                       │   │
│  │   Overhead (allocated): $75.00                                       │   │
│  │   Total: $992.00                                                     │   │
│  │                                                                       │   │
│  │ Source: Management Book (subledger)                                  │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ MARGIN ANALYSIS                                                      │   │
│  │                                                                       │   │
│  │ Product X:                                                           │   │
│  │   Revenue: $1,200                                                    │   │
│  │   True Cost (incl. overhead): $992                                   │   │
│  │   Gross Margin: $208 (17.3%)                                         │   │
│  │                                                                       │   │
│  │ Source: Management Book + Sales data                                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ BOOK COMPARISON                                                      │   │
│  │                                                                       │   │
│  │ Same Product, Different Views:                                       │   │
│  │                                                                       │   │
│  │           GAAP      IFRS      Tax       Management                   │   │
│  │ Cost:     $947      $935      $962      $992                         │   │
│  │ Method:   Avg       FIFO      LIFO      Avg+OH                       │   │
│  │                                                                       │   │
│  │ Source: All Cost Books (subledger)                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Report Types and Sources

| Report Type | Source | MVP | Phase 2+ |
|-------------|--------|-----|----------|
| **Balance Sheet** | GL (posting layers) | N/A | ✓ |
| **Income Statement** | GL (posting layers) | N/A | ✓ |
| **Inventory Valuation** | Subledger (CostBookBalance) | ✓ | ✓ |
| **Cost Breakdown** | Subledger (CostBookEntry by category) | ✓ | ✓ |
| **Book Comparison** | Subledger (multiple books) | ✓ | ✓ |
| **Variance Analysis** | Subledger + GL | Partial | ✓ |
| **Margin Analysis** | Subledger + Sales | ✓ | ✓ |
| **Allocation Detail** | Subledger (allocation entries) | N/A | ✓ |

### Reporting by Convention

| Convention | Primary Reports | Data Source |
|------------|-----------------|-------------|
| **US GAAP** | Balance Sheet, Income Statement, 10-K | GL Current Layer |
| **IFRS** | Balance Sheet, Income Statement, Annual Report | GL Operations Layer |
| **Tax** | Tax Returns, LIFO Reserve Schedule | GL Tax Layer |
| **Management** | Cost Analysis, Margin Reports, What-If | Subledger (Management Book) |

### AI ERP Approach

**MVP (Phase 1):**
- **Subledger-based reporting only**
- Inventory valuation by book (Power BI, Entity Store)
- Cost breakdown by category
- Book comparison views
- No GL impact = no statutory financial statement changes

**Future (Phase 2+):**
- GL-based statutory reporting (after GL posting enabled)
- Subledger ↔ GL reconciliation reports
- Variance reports (PPV, inventory adjustments)
- Allocation trace reports

```yaml
# Report Configuration

# MVP Reports (Subledger-Based)
Reports:
  - reportId: "INVENTORY_VALUATION"
    name: "Inventory Valuation by Book"
    source: "CostBookBalance"
    dimensions: ["BookId", "ProductId", "Site", "Warehouse"]
    measures: ["Quantity", "Amount", "UnitCost"]
    filters: ["LegalEntity", "AsOfDate"]
    output: ["PowerBI", "Excel", "EntityStore"]
    
  - reportId: "COST_BREAKDOWN"
    name: "Product Cost Breakdown"
    source: "CostBookEntry"
    dimensions: ["BookId", "ProductId", "CostCategory"]
    measures: ["Amount"]
    filters: ["LegalEntity", "DateRange"]
    
  - reportId: "BOOK_COMPARISON"
    name: "Multi-Book Cost Comparison"
    source: "CostBookBalance"
    dimensions: ["ProductId", "Site"]
    pivotBy: "BookId"
    measures: ["UnitCost", "TotalAmount"]

# Phase 2+ Reports (GL-Integrated)
Reports:
  - reportId: "SL_GL_RECONCILIATION"
    name: "Subledger to GL Reconciliation"
    source: ["SubledgerBalance", "GLBalance"]
    groupBy: ["BookId", "PostingLayer", "MainAccount"]
    measures: ["SubledgerAmount", "GLAmount", "Difference"]
    
  - reportId: "VARIANCE_ANALYSIS"
    name: "Cost Variance Analysis"
    source: "CostBookEntry"
    filters: ["VarianceType"]
    varianceTypes: ["PPV", "InventoryAdjustment", "Revaluation"]
```

---

# Summary: What Changes in AI ERP

---

## MVP (Phase 1) Changes

| Question | Current State (GIA) | Current State (Classic) | AI ERP MVP |
|----------|---------------------|------------------------|------------|
| **What are we costing?** | Product + Site + Warehouse | Product + Dimensions | Same (native) |
| **What costs?** | Material, Freight, Duty | Material only | Material, Freight, Duty |
| **Activity measures?** | Statistical (manual) | N/A | N/A (no allocation) |
| **Valuation method?** | Weighted Average | Avg/FIFO/Std | Weighted Average |
| **Allocation?** | None | None | None |
| **GL Posting?** | ❌ No (shadow) | ✅ Yes (one method) | ✅ **One book to GL** |
| **Multi-Method?** | ✅ Yes (subledger) | ❌ No | ✅ **Other books to subledger** |
| **Reporting?** | GIA-specific | Standard D365 | **Standard D365 (all books)** |
| **Multi-Currency?** | ✅ Yes | ⚠️ Limited | ✅ **Per book** |

### The Hybrid Model: Best of Both Worlds

```
AI ERP MVP = Classic Inventory Costing (GL) + GIA (Multi-Method Subledger)

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│   GAAP Primary Book ──────────► Subledger ──────────► General Ledger        │
│   (like Classic Costing)                               (Current Layer)      │
│                                                                              │
│   IFRS Reporting Book ────────► Subledger ──────────► (stays here)          │
│   (like GIA)                                           for reporting        │
│                                                                              │
│   Management Book ────────────► Subledger ──────────► (stays here)          │
│   (like GIA)                                           for analysis         │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Key MVP Deliverables

1. **Native CostBook entity** — replaces GIA Ledger; no add-on
2. **Hybrid posting model** — one book to GL (like classic), others to subledger (like GIA)
3. **Subledger integration** — all books post to D365 Finance subledger
4. **Multi-currency per book** — each book in its own currency
5. **Policy templates** — replaces GIA Conventions
6. **Weighted Average valuation** — GIA parity
7. **GIA migration tools** — enable customers to move

---

## Phase 2 Changes (GL Posting & Valuation)

| Question | MVP | Phase 2 |
|----------|-----|---------|
| **Valuation method?** | Weighted Average only | **+FIFO, LIFO, Standard** |
| **Posting?** | Subledger only | **+GL via posting layers** |
| **Period close?** | None | **Inventory close integration** |
| **Reconciliation?** | N/A | **Subledger ↔ GL reconciliation** |

### Key Phase 2 Deliverables

1. **GL posting via posting layers** — statutory books flow to GL
2. **FIFO/LIFO/Standard valuation** — full method support
3. **Inventory close integration** — period-end adjustments
4. **Reconciliation reports** — subledger to GL tie-out

---

## Phase 3 Changes (Allocation)

| Question | Phase 2 | Phase 3 |
|----------|---------|---------|
| **Activity measures?** | N/A | **Auto-calculated measures** |
| **Allocation?** | None | **Period-end overhead allocation** |
| **What costs?** | Direct only | **+Indirect (overhead)** |

### Key Phase 3 Deliverables

1. **Allocation engine** — pattern-based overhead allocation
2. **Activity measures** — auto-calculated from D365 data
3. **Landed Cost integration** — freight/duty allocation
4. **What-if allocation** — scenario analysis

---

## Phase 4 Changes (AI & Profitability)

| Question | Phase 3 | Phase 4 |
|----------|---------|---------|
| **What are we costing?** | Products | **+Customers, Channels** |
| **Reporting?** | Cost-focused | **+Profitability analysis** |
| **Allocation?** | Rule-based | **+AI-recommended** |

### Key Phase 4 Deliverables

1. **Customer/channel costing** — extend cost objects
2. **Profitability analysis** — margin by customer/channel
3. **AI allocation recommendations** — optimize allocation bases
4. **Anomaly detection** — flag unusual cost patterns

---

## Architecture Summary

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        AI ERP UNIFIED COSTING                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                   ┌─────────────────────────────────┐                       │
│                   │         COST BOOKS              │                       │
│                   │  GAAP | IFRS | Tax | Management │                       │
│                   └───────────────┬─────────────────┘                       │
│                                   │                                          │
│  ┌────────────────┬───────────────┼───────────────┬────────────────┐        │
│  │                │               │               │                │        │
│  ▼                ▼               ▼               ▼                ▼        │
│ WHAT          WHAT COSTS      VALUATION      ALLOCATION       POSTING      │
│ (Cost Object) (Categories)    (Method)       (Overhead)       (Layer)      │
│                                                                              │
│ ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│ │Product+  │  │Material  │  │Weighted  │  │Cost Ctr→ │  │Subledger │       │
│ │Site+     │  │Freight   │  │Average   │  │Products  │  │ + GL     │       │
│ │Warehouse │  │Duty      │  │FIFO/LIFO │  │Shipment→ │  │ (layers) │       │
│ │(+Batch)  │  │Overhead  │  │Standard  │  │PO Lines  │  │          │       │
│ └──────────┘  └──────────┘  └──────────┘  └──────────┘  └──────────┘       │
│                                                                              │
│     MVP            MVP         MVP:Avg       Phase 3      MVP:SL only      │
│                                Phase 2:All                Phase 2:+GL       │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              REPORTING                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │ STATUTORY       │  │ MANAGEMENT      │  │ TAX             │              │
│  │                 │  │                 │  │                 │              │
│  │ GL → Financial  │  │ Subledger →     │  │ GL Tax Layer → │              │
│  │ Statements      │  │ Cost Analysis   │  │ Tax Returns     │              │
│  │                 │  │ Margin Reports  │  │                 │              │
│  │ Phase 2+        │  │ MVP             │  │ Phase 2+        │              │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

*Document Version: 1.0*  
*Date: January 20, 2026*  
*Status: Cost Accounting Framework for AI ERP Unified Costing*  
*Scope: Answers to 7 fundamental questions; MVP vs. Future phasing*
