# AI ERP Unified Costing: Expert Blueprint

**Document Version:** 1.1  
**Date:** January 20, 2026  
**Author Perspective:** Costing Expert | Finance Lead | Product Manager | Program Manager | Tech Architect | Engineering Lead | Business Consultant

---

## The Real Challenge We're Solving

Let me be direct: Microsoft has three costing-related capabilities that confuse customers, compete internally, and none of which fully solves the core problem.

| Current Capability | What It Does Well | What It Fails At |
|--------------------|-------------------|------------------|
| **Classic Inventory Costing** | Simple, understood, posts to GL | Single valuation only; no multi-ledger |
| **GIA** | Multi-ledger architecture; good conceptual model | Add-on friction; shadow-only; no FIFO/LIFO; no overhead |
| **Cost Accounting** | Powerful allocation; managerial analysis | Overly complex; low adoption; doesn't value inventory |

**The customer's actual need:** "I want to value my inventory multiple ways (GAAP, IFRS, Tax, Management), have all views post to my ledger(s) where appropriate, allocate overhead to get true product cost, and configure it in days, not months."

None of the three current options deliver this. The draft Costing Engine spec recognizes the need but proposes an overly complex solution that would take months to configure and years to stabilize.

**Our approach:** Deliver incrementally. MVP matches GIA business scenarios with native integration and subledger-only posting. GL posting, additional valuation methods, and allocations follow in subsequent phases.

---

# PART I: EXPERT PERSPECTIVES

---

## 1. The Costing Expert's View

### What Matters to Cost Accountants

Having worked with cost accountants across industries, here's what they actually care about:

| Priority | What They Need | What They Don't Need |
|----------|----------------|---------------------|
| **#1** | **See true product cost** (material + freight + overhead) | Abstract "cost element hierarchies" |
| **#2** | **Reconcile to GL** (prove costing matches financial statements) | Shadow subledgers that don't tie out |
| **#3** | **Explain variances** (why did cost change?) | Complex allocation formulas they can't audit |
| **#4** | **Support close process** (period-end adjustments, accruals) | Manual data entry into parallel systems |
| **#5** | **Answer business questions** (margin by product/customer) | Theoretical purity over practical answers |

### Critical Costing Scenarios the System Must Handle

**Scenario 1: Multi-Standard Inventory Valuation**
```
Same PO Receipt of $100,000 + $5,000 freight + $2,000 duties

GAAP Book (posts to GL Current layer):
  Inventory: $107,000 (capitalize all)
  
IFRS Book (posts to GL Operations layer):  
  Inventory: $105,000 (expense $2,000 admin handling)
  P&L Expense: $2,000
  
Tax Book (posts to GL Tax layer):
  Inventory: $107,000 (LIFO basis instead of Avg)
  
Management Book (shadow):
  Inventory: $112,000 (add allocated warehouse overhead)
```

**Scenario 2: Overhead Allocation**
```
Warehouse costs: $50,000/month (rent, labor, utilities)
Products stored: 10,000 SKUs, varying cubic meters

Allocation need:
  - Allocate $50,000 to 10,000 SKUs
  - Basis: Cubic meter-days (volume × days stored)
  - Result: Each SKU's inventory value increases
  - Timing: Period-end (monthly)
```

**Scenario 3: Landed Cost Integration**
```
Ocean shipment: 3 containers, 50 PO lines, total freight $15,000

Allocation need:
  - Allocate $15,000 to 50 PO lines
  - Basis: Weight or value (user choice)
  - Result: Each line's unit cost increases
  - Timing: At receipt or when freight invoice arrives
```

### What the Draft Gets Wrong (Costing Perspective)

| Draft Proposal | Problem | What Should Happen |
|----------------|---------|-------------------|
| Three cost element types (Primary/Secondary/Statistical) | Unnecessary complexity; cost accountants think in categories, not types | Single concept: Cost Categories (Material, Freight, Overhead, etc.) |
| 1000+ cost object records | Duplicates master data; maintenance nightmare | Reference existing entities (Products, Sites, Cost Centers) |
| 200+ posting rules | Explosion of combinations; error-prone | Template + exceptions (5-10 overrides max) |
| 15-field distribution rules | Too granular; obscures business intent | Pattern-based wizard (3-5 fields per pattern) |

---

## 2. The Finance Leader's View

### What CFOs and Controllers Actually Need

| Business Requirement | Technical Implication | Priority |
|---------------------|----------------------|----------|
| **Multi-GAAP compliance** | Multiple valuations for same inventory | Critical |
| **Audit readiness** | Clear trace from transaction to valuation to GL | Critical |
| **Fast close** | Automated period-end processing | High |
| **Accurate margins** | True product cost including overhead | High |
| **Low TCO** | Minimal configuration, minimal specialists | Medium |
| **Future-proof** | Handle new standards, new business models | Medium |

### The Subledger & GL Posting Architecture

This is the most important architectural decision. Current state:

```
D365 Today:
  Inventory Transaction → Inventory Subledger → GL (one valuation only)
  
With GIA:
  Inventory Transaction → GIA Ledgers (shadow, no subledger or GL)
  
Draft Costing Engine:
  Inventory Transaction → Cost Books (one posts to GL, others shadow)
```

**What Finance Actually Needs:**

```
AI ERP Unified Costing (Subledger-First Architecture):

  Inventory Transaction → Cost Event → Multiple Cost Books
                                        │
                          ┌─────────────┼─────────────┬─────────────┐
                          ▼             ▼             ▼             ▼
                    ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
                    │ GAAP Book│  │ IFRS Book│  │ Tax Book │  │ Mgmt Book│
                    │          │  │          │  │          │  │          │
                    │ PostType:│  │ PostType:│  │ PostType:│  │ PostType:│
                    │ GL       │  │ GL       │  │ GL       │  │ Subledger│
                    │ Layer:   │  │ Layer:   │  │ Layer:   │  │ Only     │
                    │ Current  │  │ Operations│ │ Tax      │  │          │
                    └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘
                         │             │             │             │
                         ▼             ▼             ▼             ▼
                    ┌─────────────────────────────────────────────────┐
                    │           D365 FINANCE SUBLEDGER                │
                    │     (All books create subledger entries)        │
                    └────────────────────┬────────────────────────────┘
                                         │
                         ┌───────────────┼───────────────┐
                         ▼               ▼               ▼
                    ┌─────────┐    ┌─────────┐    ┌─────────┐
                    │GL       │    │GL       │    │GL       │    (Mgmt Book
                    │Current  │    │Operations│   │Tax      │     stays in
                    │Layer    │    │Layer    │    │Layer    │     subledger)
                    └─────────┘    └─────────┘    └─────────┘
```

**Key architectural principle:** 
- **ALL cost books post to the D365 Finance Subledger** (this is the costing subledger)
- **Only designated books flow from Subledger → GL** (via posting layers)
- **Managerial/reporting books remain in Subledger only** (queryable, reportable, but not in GL)

**This is the Hybrid Model:**
- **Like Classic Inventory Costing:** Primary book posts to GL for financial statements
- **Like GIA:** Other books provide multi-method views in subledger for reporting
- **Best of both:** Single architecture supports both patterns

**Why Subledger-First Matters:**

| Benefit | Description |
|---------|-------------|
| **Unified audit trail** | All books have subledger entries; consistent inquiry |
| **Reconciliation** | GL-posting books reconcile subledger ↔ GL; managerial books reconcile to subledger |
| **Flexibility** | Change a book from "Subledger-only" to "GL-posting" without data migration |
| **Performance** | Subledger handles volume; GL gets summarized postings |

### Critical Scenario: Standard Cost (GL) + Weighted Average (Subledger)

**The Business Need:**

Many global companies require:
- **GAAP Book**: Standard Cost valuation → Posts to GL (statutory)
- **IFRS Book**: Weighted Average valuation → Subledger only (reporting)

**Today's Workaround (Classic F&O + GIA):**
- Classic Inventory Costing: Standard Cost → GL
- GIA Add-on: Weighted Average → Shadow tables (no subledger)
- **Problem:** Two separate systems; GIA has no audit trail; different UIs

**AI ERP Unified Costing Solution:**

```
SAME TRANSACTION → DIFFERENT VALUATIONS → DIFFERENT DESTINATIONS

PO Receipt: 100 units @ $10.00 (actual cost)
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
┌───────────────────┐   ┌───────────────────┐
│ GAAP BOOK         │   │ IFRS BOOK         │
│                   │   │                   │
│ Method: Std Cost  │   │ Method: Wtd Avg   │
│ Standard: $9.50   │   │ Actual: $10.00    │
│                   │   │                   │
│ Inventory: $950   │   │ Inventory: $1,000 │
│ PPV: $50 (expense)│   │ (no variance)     │
│                   │   │                   │
│ → Subledger       │   │ → Subledger       │
│ → GL (Current)    │   │ → (stops here)    │
└───────────────────┘   └───────────────────┘
```

**Configuration:**

```yaml
# GAAP: Standard Cost → GL
CostBook:
  bookId: "GAAP_PRIMARY"
  valuationMethod: "Standard"
  postingType: "GL"
  postingLayer: "Current"
  standardCostConfig:
    varianceAccounts:
      purchasePriceVariance: "520100"

# IFRS: Weighted Average → Subledger Only  
CostBook:
  bookId: "IFRS_REPORTING"
  valuationMethod: "WeightedAverage"
  postingType: "SubledgerOnly"
```

**Why This Works:**

| Aspect | Classic + GIA | AI ERP Unified |
|--------|---------------|----------------|
| Std Cost to GL | ✅ Classic F&O | ✅ GAAP Book |
| Wtd Avg for IFRS | ✅ GIA (add-on) | ✅ IFRS Book (native) |
| Same system | ❌ Two systems | ✅ One system |
| Subledger audit | ❌ GIA: none | ✅ All books |
| Standard inquiries | ❌ Different UIs | ✅ Same UI |

### Period-End Process Requirements

| Close Activity | What's Needed | Current Gap |
|----------------|---------------|-------------|
| **Run allocations** | Execute overhead allocation jobs | GIA: none; Cost Accounting: manual |
| **Capture variances** | Purchase price, cost revaluation | Classic: exists; GIA: partial |
| **Revalue inventory** | Standard cost updates, FX revaluation | Classic: exists; GIA: none |
| **Close periods** | Prevent backdating, lock values | Classic: exists; GIA: none |
| **Reconcile** | Subledger to GL tie-out | GIA: problematic (shadow) |

---

## 3. The Program Manager's View

### Why Previous Costing Initiatives Struggled

| Initiative | What Went Wrong | Lesson |
|------------|-----------------|--------|
| **GIA Launch** | Add-on friction (LCS, Power Platform), shadow-only limitation | Native integration is essential |
| **Cost Accounting Adoption** | Too complex for the value delivered; 15+ entities to configure | Simplicity drives adoption |
| **Costing Sheet (F&O)** | Manufacturing-focused; confusing for distribution | Segment the scenarios |

### Success Criteria for AI ERP Costing

| Criterion | Measure | Target |
|-----------|---------|--------|
| **Time to value** | Days from project start to first multi-book valuation | ≤ 5 days |
| **Configuration complexity** | Number of master data records to create | ≤ 50 records |
| **Specialist dependency** | Can a finance consultant (not costing specialist) configure it? | Yes |
| **Customer satisfaction** | Would they recommend to peers? | NPS > 50 |
| **Support burden** | Tickets per 1000 customers | < 10/month |

### Phased Delivery Roadmap

```
PHASE 1: MVP - GIA PARITY + NATIVE INTEGRATION (4-5 months)
┌─────────────────────────────────────────────────────────────────┐
│ Goal: Replace GIA with native capability; subledger-only        │
├─────────────────────────────────────────────────────────────────┤
│ ✓ Native multi-book architecture in D365 F&O                   │
│ ✓ Weighted Average valuation (GIA's current method)            │
│ ✓ Multi-currency support per book                              │
│ ✓ ALL books post to D365 Finance Subledger                     │
│ ✓ Subledger inquiries & reporting (no GL posting yet)          │
│ ✓ Pre-built policy templates (GAAP, IFRS, Management)          │
│ ✓ Cost categories: Material, Freight, Duty (GIA scope)         │
│ ✓ GIA migration tools                                          │
│                                                                  │
│ NOT in Phase 1: GL posting, FIFO/LIFO, allocations, close      │
└─────────────────────────────────────────────────────────────────┘

PHASE 2: GL POSTING & VALUATION METHODS (3-4 months)
├── GL posting via posting layers (Current, Operations, Tax)
├── FIFO, LIFO, Standard Cost valuation methods
├── Inventory close integration
├── Subledger ↔ GL reconciliation
└── Period close workflow

PHASE 3: ALLOCATION & LANDED COST (3 months)
├── Basic overhead allocation (period-end, by quantity/value)
├── Advanced allocation patterns (volume, weight, custom)
├── Landed Cost module integration
├── Freight/duty allocation to PO lines
└── Allocation versioning and what-if

PHASE 4: PROFITABILITY & AI (6 months)
├── Customer costing
├── Channel costing  
├── Project costing integration
├── AI-driven allocation recommendations
├── Anomaly detection for cost variances
└── Natural language cost inquiry
```

**Why MVP = GIA Parity + Subledger-Only:**

| Rationale | Benefit |
|-----------|--------|
| **De-risk delivery** | Smaller scope; faster to market |
| **Prove architecture** | Validate subledger-first before adding GL complexity |
| **GIA migration path** | Customers can move to native without feature loss |
| **Incremental value** | Each phase adds clear value; no "big bang" |
| **Learn from usage** | Real customer feedback before Phase 2 |

### Risk Register

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Engineering underestimates complexity | High | High | Prototype early; spike on GL posting integration |
| Customers demand GIA feature parity | Medium | Medium | Clear communication; migration tools |
| Cost Accounting customers feel abandoned | Medium | Low | Maintain Cost Accounting for legacy; clear roadmap |
| Performance at scale | Medium | High | Design for 10M+ transactions; benchmark early |
| Localization requirements | Medium | Medium | Build with country extensions in mind |

---

## 4. The Product Manager's View

### Product Vision

> **"One costing capability that replaces three, configured in days, adopted by thousands."**

As a Product Manager, my job is to ensure we build the **right thing** (not just build it right). Here's how I'd frame this product:

### The Product Strategy Canvas

| Dimension | Current State (Problem) | Future State (Solution) |
|-----------|------------------------|------------------------|
| **Customer Job** | "I need multi-GAAP inventory valuation" | "I have it natively in D365" |
| **Pain Points** | Three options, none complete; specialist expertise required | One option, complete; finance consultant can configure |
| **Gain Creators** | N/A | Days to value; audit-ready; true product cost |
| **Value Proposition** | Fragmented: GIA (multi-ledger) + Cost Accounting (allocation) + Classic (GL posting) | Unified: Multi-book valuation with allocation, subledger integration, optional GL posting |

### Jobs To Be Done (JTBD) Framework

| Job | Importance | Current Satisfaction | Opportunity Score |
|-----|------------|---------------------|-------------------|
| **Value inventory under multiple standards** | 9/10 | 4/10 (GIA is incomplete) | **HIGH** |
| **Post inventory to GL correctly** | 10/10 | 7/10 (Classic works but single-view) | MEDIUM |
| **Allocate overhead to products** | 7/10 | 3/10 (Cost Accounting too complex) | **HIGH** |
| **Reconcile costing to financials** | 9/10 | 5/10 (Shadow subledgers don't tie) | **HIGH** |
| **Close books quickly** | 8/10 | 6/10 (Manual reconciliation) | MEDIUM |
| **Analyze profitability** | 6/10 | 4/10 (Requires separate tools) | MEDIUM |

### Product Positioning

**For** global distribution and manufacturing companies  
**Who** need multi-standard inventory valuation  
**Our** Unified Costing capability  
**Is a** native D365 Finance & SCM feature  
**That** provides multi-book inventory valuation with subledger integration and optional GL posting  
**Unlike** GIA (add-on, shadow-only) or Cost Accounting (complex, no valuation)  
**Our product** is simple to configure, posts to subledger, and works with existing D365 infrastructure.

### Feature Prioritization (MoSCoW for MVP)

| Feature | Priority | Phase | Rationale |
|---------|----------|-------|----------|
| **Multi-book architecture (native)** | **Must Have** | 1 | Core value proposition; replaces GIA add-on |
| **Weighted Average valuation** | **Must Have** | 1 | GIA's current method; sufficient for MVP |
| **Subledger integration for all books** | **Must Have** | 1 | Audit trail; reporting; GIA parity |
| **Pre-built policy templates** | **Must Have** | 1 | Simplicity; GIA convention replacement |
| **Multi-currency per book** | **Must Have** | 1 | GIA feature; global customers need this |
| **GIA migration tools** | **Must Have** | 1 | Enable existing GIA customers to move |
| **GL posting via posting layers** | **Should Have** | 2 | Key capability but adds complexity |
| **FIFO/LIFO/Standard Cost** | **Should Have** | 2 | Extends beyond GIA; Phase 2 enhancement |
| **Inventory close integration** | **Should Have** | 2 | Required for GL posting books |
| **Basic overhead allocation** | **Could Have** | 3 | Key differentiator from GIA; Phase 3 |
| **Landed Cost integration** | **Could Have** | 3 | Important but can wait |
| **Customer/channel profitability** | **Could Have** | 4 | Extends value but not core |
| **AI-driven recommendations** | **Won't Have (MVP)** | 4 | Future differentiator |

### Key Product Decisions

| Decision | Options Considered | Decision Made | Rationale |
|----------|-------------------|---------------|----------|
| **MVP scope** | Full feature set / GIA parity first | **GIA parity first** | De-risk; faster to market; prove architecture |
| **MVP GL posting** | Include GL posting / Subledger-only | **Subledger-only** | Reduces complexity; GIA customers don't have GL today |
| **MVP valuation** | All methods / Weighted Avg only | **Weighted Avg only** | GIA's current method; sufficient for MVP |
| **Replace or extend GIA?** | Extend GIA / Replace GIA / Coexist | **Replace** | GIA's add-on architecture is the root problem; clean break needed |
| **Replace or freeze Cost Accounting?** | Replace / Freeze / Enhance | **Freeze** | Existing customers need stability; new customers get Unified Costing |
| **All books to subledger?** | All to subledger / GL-posting books only | **All to subledger** | Consistent audit trail; flexibility to promote books later |
| **Template-based or fully configurable?** | Full config / Templates + overrides | **Templates + overrides** | 80% use templates; 20% need overrides; balance simplicity & power |
| **Native or add-on?** | Native in D365 / LCS add-on / Power Platform | **Native** | Deployment friction killed GIA adoption; must be standard feature |

### Competitive Positioning

| Competitor | Their Approach | Our Differentiation |
|------------|---------------|--------------------|
| **SAP S/4HANA** | Multi-ledger via parallel ledgers; complex | Simpler configuration; faster time-to-value |
| **Oracle Fusion** | Subledger accounting with multiple books | Native D365 integration; lower TCO for D365 customers |
| **Standalone costing tools** | Bolt-on solutions | Native; no integration overhead; single source of truth |
| **Excel-based costing** | Manual, error-prone | Automated; auditable; real-time |

### Success Metrics (Product KPIs)

| Metric | Definition | MVP Target | Phase 2+ Target | Measurement |
|--------|------------|------------|-----------------|-------------|
| **Adoption rate** | % of new D365 AI ERP customers using Unified Costing | 30% by Year 1 | 60% by Year 2 | Telemetry |
| **Time to first book** | Days from project start to first cost book live | ≤ 3 days | ≤ 5 days | Customer surveys |
| **Configuration complexity** | # of master data records created | ≤ 30 | ≤ 50 | Telemetry |
| **GIA migration rate** | % of GIA customers migrated | 50% within 6 months | 80% within 2 years | CRM tracking |
| **NPS** | Net Promoter Score from costing users | > 40 | > 50 | Quarterly surveys |
| **Support tickets** | Tickets per 1000 active customers | < 15/month | < 10/month | Support data |

**MVP-Specific Success Criteria:**

| Criterion | Measure | Target |
|-----------|---------|--------|
| **GIA feature parity** | All GIA scenarios supported | 100% |
| **No GL impact** | MVP books stay in subledger | Zero GL postings |
| **Migration success** | GIA customers can cut over | < 1 day cutover |
| **Reporting available** | Power BI / Entity Store works | Day 1 |

### User Personas

| Persona | Role | Goals | Pain Points | What They Need |
|---------|------|-------|-------------|----------------|
| **Controller Carl** | Corporate Controller | Multi-GAAP compliance; fast close | Reconciliation burden; specialist dependency | Books that reconcile automatically; subledger → GL tie-out |
| **Cost Accountant Carla** | Cost Accountant | True product cost; variance analysis | No overhead in cost; manual allocation | Allocation rules; variance reports |
| **CFO Fiona** | CFO | Audit-ready financials; low TCO | Too many tools; high consulting costs | One solution; simple to adopt |
| **IT Manager Ian** | IT Manager | Stable, supported software | Add-on maintenance; version conflicts | Native D365; standard upgrade path |
| **Consultant Chris** | Implementation Partner | Quick implementations; happy customers | Complex configuration; expertise gaps | Templates; wizards; clear documentation |

### Product Roadmap Communication

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       UNIFIED COSTING ROADMAP                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  PHASE 1: MVP            PHASE 2              PHASE 3          PHASE 4     │
│  (GIA Parity)            (GL Posting)         (Allocation)     (AI)        │
│  ───────────────         ───────────          ───────────      ─────       │
│                                                                              │
│  ✓ Native multi-book     • GL posting         • Overhead       • AI-driven │
│  ✓ Weighted Average        via layers           allocation       recommend │
│  ✓ Subledger posting     • FIFO/LIFO/Std      • Landed Cost    • Anomaly   │
│  ✓ Policy templates      • Inventory close      integration      detection │
│  ✓ Multi-currency        • SL↔GL reconcile    • What-if        • Profitab- │
│  ✓ GIA migration         • Period close       • Customer         ility     │
│                            workflow             costing                     │
│                                                                              │
│  📊 Subledger Only       📊 + General Ledger  📊 + Allocation  📊 + AI     │
│                                                                              │
│  4-5 months              3-4 months           3 months         6 months    │
│                                                                              │
│  ─────────────────────────────────────────────────────────────────────────  │
│  WHY THIS ORDER:                                                             │
│  1. MVP proves architecture & enables GIA migration                         │
│  2. GL posting adds statutory compliance (most customers need this)        │
│  3. Allocation differentiates from GIA (for customers who need it)         │
│  4. AI adds future value once foundation is stable                         │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Go-to-Market Considerations

| GTM Element | Approach |
|-------------|----------|
| **Positioning** | "Multi-GAAP inventory valuation, simplified" |
| **Target segment** | Global distributors first; manufacturers second |
| **Channel enablement** | Partner certification program; 2-day training |
| **Pricing** | Included in D365 Finance & SCM license (no add-on fee) |
| **Migration incentive** | Free migration tools; parallel run support |
| **Launch strategy** | Private preview → Public preview → GA |

---

## 5. The Technical Architect's View

### Architecture Principles

| Principle | Implication | Why It Matters |
|-----------|-------------|----------------|
| **Native D365 integration** | No external services, no Dataverse dependency | Deployment simplicity; performance; reliability |
| **Extend, don't replace** | Build on inventory subledger, posting profiles, dimensions | Leverage existing investments; reduce risk |
| **Event-sourced valuation** | Store cost events, derive valuations | Auditability; recalculation capability |
| **Template + override** | Defaults handle 90%; exceptions are sparse | Configuration simplicity; maintainability |
| **Posting layer utilization** | Multiple books → multiple layers | True multi-GAAP without architectural hacks |

### Data Model Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     D365 F&O FOUNDATION                          │
├─────────────────────────────────────────────────────────────────┤
│  EXISTING (unchanged):                                           │
│  • Ledger (currency, calendar, posting layers)                   │
│  • Financial Dimensions (CostCenter, Department, etc.)           │
│  • Inventory Dimensions (Site, Warehouse, Batch)                 │
│  • Inventory Posting Profiles                                    │
│  • Released Products                                             │
│  • Inventory Transactions                                        │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                     NEW: COSTING LAYER                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  CORE ENTITIES:                                                  │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │   CostBook      │  │ CostingPolicy   │  │  CostEvent      │  │
│  │                 │  │  Template       │  │                 │  │
│  │ - BookId        │  │                 │  │ - EventId       │  │
│  │ - LegalEntity   │  │ - TemplateId    │  │ - SourceTxnId   │  │
│  │ - LedgerId (FK) │  │ - Name          │  │ - EventType     │  │
│  │ - ValuationMethod│ │ - Standard      │  │ - CostComponents│  │
│  │ - PolicyTemplate│  │ - Treatments[]  │  │ - Timestamp     │  │
│  │ - PostsToGL     │  │ - Accounts[]    │  │                 │  │
│  │ - PostingLayer  │  └─────────────────┘  └─────────────────┘  │
│  └─────────────────┘                                             │
│                                                                  │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │ CostBookEntry   │  │ AllocationRule  │  │ CostBookBalance │  │
│  │                 │  │                 │  │                 │  │
│  │ - EntryId       │  │ - RuleId        │  │ - BookId        │  │
│  │ - BookId        │  │ - Pattern       │  │ - ProductId     │  │
│  │ - EventId       │  │ - Source        │  │ - DimensionSet  │  │
│  │ - CostCategory  │  │ - Basis         │  │ - Quantity      │  │
│  │ - Amount        │  │ - Target        │  │ - Amount        │  │
│  │ - PostingLayer  │  │ - Timing        │  │ - CostPerUnit   │  │
│  │ - GLPosted      │  │ - AppliesTo[]   │  │ - AsOfDate      │  │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Integration Points

| Integration | How It Works | Technical Approach |
|-------------|--------------|-------------------|
| **Inventory Transactions** | Subscribe to transaction events | Event handler on InventTrans insert/update |
| **Subledger Journal** | Generate journal entries per book | Extend SubledgerJournalEntry with BookId |
| **GL Posting** | Post to appropriate layer | Use existing posting layer infrastructure |
| **Inventory Posting Profiles** | Inherit account defaults | Read existing profiles; apply book overrides |
| **Inventory Close** | Participate in close process | Register in close workflow; process adjustments |
| **Landed Cost** | Consume allocated amounts | Subscribe to LandedCostAllocation events |
| **Warehouse Management** | Pull statistical measures | Read InventLocation, InventDim values |

### Processing Architecture (Subledger-First)

```
TRANSACTION FLOW:

1. CAPTURE
   InventTrans Created → CostEventGenerator → CostEvent Record
   
2. VALUATION (per book)
   CostEvent → For Each Active CostBook:
              ├── Apply Valuation Method (FIFO/LIFO/Avg/Std)
              ├── Apply Cost Category Treatments (Capitalize/Expense)
              ├── Generate CostBookEntry
              └── Update CostBookBalance

3. SUBLEDGER POSTING (ALL books)
   CostBookEntry → SubledgerJournalEntry (with BookId)
                 → Costing Subledger
                 
   ┌────────────────────────────────────────────────────────┐
   │ ALL cost book entries live in D365 Finance Subledger  │
   │ This provides: Audit trail, Inquiry, Reconciliation   │
   └────────────────────────────────────────────────────────┘

4. GL POSTING (only books with postingType = "GL")
   SubledgerJournalEntry (postingType=GL) → GeneralJournalEntry
                                          → Posting Layer
                                          
   SubledgerJournalEntry (postingType=SubledgerOnly) → Stays in Subledger
                                                     → Available for reporting
                                                     → No GL impact

5. ALLOCATION (period-end)
   AllocationRule → Read Source Costs (from Subledger)
                 → Apply Allocation Basis
                 → Generate CostBookEntry (allocated)
                 → Post to Subledger (all books)
                 → Post to GL (if postingType = GL)

6. CLOSE
   InventoryClose → For Each CostBook:
                   ├── Calculate Adjustments
                   ├── Post Adjustments to Subledger
                   ├── Post to GL (if applicable)
                   └── Lock Period

7. RECONCILIATION
   ┌─────────────────────────────────────────────────────────────┐
   │ GL-Posting Books:                                           │
   │   Subledger Balance ↔ GL Balance (must match per layer)    │
   │                                                              │
   │ Subledger-Only Books:                                        │
   │   Subledger Balance = Source of truth (no GL to reconcile) │
   └─────────────────────────────────────────────────────────────┘
```

### Performance Considerations

| Concern | Design Decision | Target |
|---------|-----------------|--------|
| **Transaction volume** | Async batch processing option | 100K+ transactions/day |
| **Valuation calculation** | Incremental updates, not full recalc | < 1 sec per transaction |
| **Balance inquiry** | Pre-aggregated CostBookBalance table | < 100ms response |
| **Allocation processing** | Batch job with parallelization | 1M allocations in < 10 min |
| **GL posting volume** | Summarization options | Configurable: detail or summary |

---

## 6. The Engineering Lead's View

### What Makes This Achievable

| Factor | Assessment | Why |
|--------|------------|-----|
| **GIA code exists** | ✅ Can learn from | Event model, multi-ledger patterns |
| **Subledger framework exists** | ✅ Can extend | Core posting infrastructure |
| **Posting layers exist** | ✅ Can use | Multi-book GL posting solved |
| **Inventory costing exists** | ✅ Can extend | Valuation engines (FIFO, etc.) already work |
| **Cost Accounting exists** | ✅ Can learn from | Allocation patterns, dimension hierarchies |

### What Makes This Hard

| Challenge | Difficulty | Mitigation |
|-----------|------------|------------|
| **Integrating with inventory close** | High | Early prototyping; work with inventory team |
| **LIFO implementation** | Medium | Port existing LIFO logic; not new algorithm |
| **Multi-book performance** | Medium | Async processing; smart indexing |
| **Migration from GIA** | Medium | Data migration tools; parallel run support |
| **Localization variations** | Medium | Extension points; country-specific templates |

### Technical Spikes Needed

Before full development, these technical questions must be answered:

| Spike | Question to Answer | Duration |
|-------|-------------------|----------|
| **Posting layer integration** | Can we post same transaction to multiple layers cleanly? | 2 weeks |
| **Inventory close extension** | Can we hook into close process without breaking it? | 2 weeks |
| **LIFO in D365 cloud** | Performance characteristics of LIFO at scale | 1 week |
| **Subledger extension** | Can we add BookId without breaking existing subledger? | 1 week |
| **GIA migration** | What data needs to move? What's the cutover process? | 2 weeks |

### Engineering Estimates (Order of Magnitude)

**PHASE 1: MVP (GIA Parity + Subledger-Only)**

| Component | Effort | Dependencies |
|-----------|--------|--------------|
| **CostBook entity and management** | 4 weeks | None |
| **CostingPolicy templates** | 3 weeks | CostBook |
| **CostEvent capture** | 3 weeks | CostBook |
| **Weighted Average valuation** | 3 weeks | CostEvent |
| **CostBookEntry generation** | 3 weeks | Valuation engine |
| **Subledger posting (all books)** | 4 weeks | CostBookEntry |
| **Multi-currency support** | 2 weeks | CostBook |
| **Workspaces and inquiries** | 3 weeks | All above |
| **GIA migration tools** | 3 weeks | All above |
| **Testing and stabilization** | 6 weeks | All above |

**Phase 1 Total: ~34 weeks of engineering effort**

With a team of 5-6 engineers, **MVP could be delivered in 4-5 months**.

**PHASE 2: GL Posting & Valuation Methods**

| Component | Effort | Dependencies |
|-----------|--------|--------------|
| **GL posting integration** | 6 weeks | Phase 1 complete |
| **FIFO/LIFO/Standard Cost engines** | 6 weeks | Phase 1 complete |
| **Inventory close integration** | 6 weeks | GL posting |
| **SL ↔ GL reconciliation** | 3 weeks | GL posting |
| **Testing and stabilization** | 4 weeks | All above |

**Phase 2 Total: ~25 weeks** (3-4 months with 4-5 engineers)

**PHASE 3: Allocation & Landed Cost**

| Component | Effort | Dependencies |
|-----------|--------|--------------|
| **Allocation engine** | 6 weeks | Phase 2 complete |
| **Landed Cost integration** | 4 weeks | Allocation engine |
| **What-if scenarios** | 3 weeks | Allocation engine |
| **Testing** | 3 weeks | All above |

**Phase 3 Total: ~16 weeks** (3 months with 3-4 engineers)

---

## 7. The Business Consultant's View

### Customer Segmentation

| Segment | Size | Current Pain | What They'll Buy |
|---------|------|--------------|------------------|
| **Global distributors** | Large | Multi-GAAP compliance; manual reconciliation | Full multi-book with GL posting |
| **Regional distributors** | Medium | No true product cost; overhead not allocated | Single book + allocation |
| **Manufacturers** | Large | Complex cost rollup; variance analysis | Phase 2+ features |
| **Retailers** | Medium | Margin visibility; landed cost | Landed cost integration |
| **New D365 customers** | All sizes | Don't want to choose between 3 costing options | Unified solution |

### Implementation Pattern

Based on typical customer implementations:

**MVP IMPLEMENTATION (GIA Migration / New Customer):**

```
WEEK 1: SETUP & MIGRATION
├── Day 1: Business requirements workshop
│   └── Identify: Books needed, currencies, key cost categories
├── Day 2-3: System configuration  
│   └── Create: Cost Books, assign policy templates
├── Day 4: GIA Migration (if applicable)
│   └── Run: GIA data migration tool
└── Day 5: Validation
    └── Test: Sample transactions through each book
    └── Verify: Subledger entries, inquiry reports

WEEK 2: REPORTING & GO-LIVE
├── Day 1-2: Reporting setup
│   └── Configure: Power BI reports, Entity Store refresh
├── Day 3-4: Parallel run (optional)
│   └── Compare: New costing vs. GIA/existing
└── Day 5: Go-live
    └── Enable: Production processing
    └── Disable: GIA (if migrating)
```

**Total MVP implementation: 10 working days** (vs. 60+ days for Cost Accounting)

**PHASE 2+ IMPLEMENTATION (Adding GL Posting):**

```
WEEK 1: GL CONFIGURATION
├── Day 1-2: Identify which books need GL posting
│   └── Configure: PostingType = GL, assign posting layers
├── Day 3-4: Account mapping
│   └── Validate: Inventory posting profiles, overrides
└── Day 5: Testing
    └── Verify: Subledger ↔ GL reconciliation

WEEK 2: INVENTORY CLOSE & GO-LIVE
├── Day 1-2: Inventory close integration
│   └── Configure: Close workflow for GL-posting books
├── Day 3-4: Period close testing
│   └── Run: Full period close cycle
└── Day 5: Go-live
    └── Enable: GL posting for designated books
```

### Common Configuration Patterns

| Customer Type | Books | Valuation | Allocations | Posting Type & Layer |
|---------------|-------|-----------|-------------|---------------------|
| **US Multinational** | GAAP (Weighted Avg), IFRS (FIFO), Tax (LIFO), Mgmt | Mixed | Warehouse OH | GAAP→GL:Current, IFRS→GL:Operations, Tax→GL:Tax, Mgmt→SubledgerOnly |
| **European Subsidiary** | IFRS (Weighted Avg), Local GAAP, Mgmt | Weighted Avg all | Freight, Warehouse | IFRS→GL:Current, Local→GL:Operations, Mgmt→SubledgerOnly |
| **Single-Country Distributor** | Primary (Weighted Avg), Mgmt (Standard) | Mixed | Warehouse OH | Primary→GL:Current, Mgmt→SubledgerOnly |
| **Retailer** | Primary (Weighted Avg), Analysis | Weighted Avg | Landed cost only | Primary→GL:Current, Analysis→SubledgerOnly |

**Book Posting Type Summary:**

| Book Purpose | Typical Posting Type | Rationale |
|--------------|---------------------|----------|
| **Primary Statutory (GAAP/IFRS)** | GL (Current layer) | Must appear in financial statements |
| **Secondary Statutory** | GL (Operations layer) | Secondary GAAP/IFRS for consolidation |
| **Tax Book** | GL (Tax layer) | Required for tax reporting |
| **Management/Internal** | SubledgerOnly | For decision support; not in financials |
| **What-If/Simulation** | SubledgerOnly | Scenario planning; temporary analysis |
| **Historical Comparison** | SubledgerOnly | Trend analysis; no GL needed |

### Change Management Considerations

| Stakeholder | Concern | Mitigation |
|-------------|---------|------------|
| **Finance team** | "Will this change our GL?" | Position as extension, not replacement; same GL structure |
| **IT team** | "Another module to support?" | Native D365; standard upgrade path; no add-on maintenance |
| **Existing GIA users** | "We invested in GIA already" | Migration tools; parallel run; honor existing value |
| **Cost accountants** | "Will this work for our complex scenarios?" | Progressive disclosure; advanced mode for edge cases |

---

# PART II: THE BLUEPRINT

---

## 8. Unified Architecture

### Conceptual Model

```
┌─────────────────────────────────────────────────────────────────┐
│                    USER EXPERIENCE LAYER                         │
│                                                                  │
│  • Unified Costing Workspace                                    │
│  • Cost Book Comparison Views                                   │
│  • Allocation Monitoring                                        │
│  • Period Close Checklist                                       │
│  • Variance Analysis Dashboard                                  │
└────────────────────────────────────────────────────────────────┘
                              ▲
                              │
┌─────────────────────────────────────────────────────────────────┐
│                    COSTING ENGINE                                │
│                                                                  │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐       │
│  │  Valuation    │  │  Allocation   │  │  Reporting    │       │
│  │  Engine       │  │  Engine       │  │  Engine       │       │
│  │               │  │               │  │               │       │
│  │ • FIFO/LIFO   │  │ • Overhead    │  │ • Book Views  │       │
│  │ • Weighted Avg│  │ • Freight     │  │ • Variance    │       │
│  │ • Standard    │  │ • Surcharge   │  │ • Profitability│      │
│  └───────────────┘  └───────────────┘  └───────────────┘       │
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    Cost Books                              │  │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐          │  │
│  │  │  GAAP   │ │  IFRS   │ │   Tax   │ │  Mgmt   │          │  │
│  │  │ Primary │ │Secondary│ │ Tertiary│ │ Shadow  │          │  │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘          │  │
│  └───────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
                              ▲
                              │
┌─────────────────────────────────────────────────────────────────┐
│                 D365 FINANCE & SCM FOUNDATION                    │
│                                                                  │
│  • General Ledger & Posting Layers                              │
│  • Subledger Journal Framework                                  │
│  • Inventory Transactions & Settlements                         │
│  • Inventory Posting Profiles                                   │
│  • Financial & Inventory Dimensions                             │
│  • Inventory Close & Recalculation                              │
└─────────────────────────────────────────────────────────────────┘
```

### Entity Relationship Summary

```
Ledger (existing) ──────────────┐
                                │
                                ▼
                         ┌─────────────┐
                         │  CostBook   │
                         │             │
                         │ ValuationMethod
                         │ PostsToGL   │
                         │ PostingLayer│
                         └──────┬──────┘
                                │
              ┌─────────────────┼─────────────────┐
              │                 │                 │
              ▼                 ▼                 ▼
       ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
       │CostingPolicy│  │AllocationRule│ │CostBookEntry│
       │  Template   │  │             │  │             │
       │             │  │ Pattern     │  │ Amount      │
       │ Treatments  │  │ Basis       │  │ Category    │
       │ Accounts    │  │ Timing      │  │ Dimensions  │
       └─────────────┘  └─────────────┘  └──────┬──────┘
                                                │
                                                ▼
                                         ┌─────────────┐
                                         │CostBookBalance│
                                         │             │
                                         │ Quantity    │
                                         │ Amount      │
                                         │ UnitCost    │
                                         └─────────────┘
```

---

## 9. Configuration Model

### Core Configuration Entities

| Entity | Purpose | Typical Count | Maintained By |
|--------|---------|---------------|---------------|
| **CostBook** | Defines one valuation perspective | 2-5 per LE | Finance leadership |
| **CostingPolicyTemplate** | Pre-built treatment rules | 5-10 system-wide | Microsoft (pre-built) |
| **PolicyOverride** | Book-specific exceptions | 0-10 per book | Finance/Costing team |
| **AllocationRule** | Overhead/freight allocation | 2-10 total | Costing team |

### CostBook Definition

```yaml
CostBook:
  # Identity
  bookId: "GAAP_PRIMARY"
  name: "US GAAP Primary Book"
  description: "Primary statutory book for US operations"
  legalEntity: "USMF"
  
  # Link to D365 Ledger (inherits currency, calendar, FX)
  ledgerId: "USMF"
  
  # Valuation
  valuationMethod: "WeightedAverage"  # FIFO | LIFO | WeightedAverage | Standard
  costObjectLevel: "ProductSiteWarehouse"  # Default; rarely changed
  
  # Posting Configuration (Subledger-First Architecture)
  postingType: "GL"              # GL | SubledgerOnly
  #   GL = Posts to Subledger AND flows to General Ledger
  #   SubledgerOnly = Posts to Subledger for reporting/analysis (no GL)
  
  postingLayer: "Current"         # Current | Operations | Tax (only if postingType = GL)
  
  # Book Purpose (for display/filtering)
  bookPurpose: "Statutory"        # Statutory | Tax | Management | Reporting
  
  # Policy
  policyTemplateId: "GAAP_STANDARD"
  
  # Processing
  processingMode: "RealTime"  # RealTime | Batch | Hybrid
  
  # Initialization
  initializationDate: "2026-01-01"
  initializationMode: "FromDate"  # FromDate | FromInventoryClose | Fresh
```

### Multi-Currency Support Per Book

Each Cost Book links to a D365 Ledger, inheriting its currency. This enables multi-currency inventory valuation:

```yaml
# Multi-Currency Book Configuration

# US Operations - USD
CostBook:
  bookId: "GAAP_PRIMARY"
  ledgerId: "USMF"          # USD functional currency
  # Inventory valued in USD; posts to GL in USD

# IFRS Reporting - EUR  
CostBook:
  bookId: "IFRS_REPORTING"
  ledgerId: "EURF"          # EUR reporting currency
  postingType: "SubledgerOnly"
  # Same inventory valued in EUR for consolidation

# Group Consolidation - GBP
CostBook:
  bookId: "GROUP_CONSOL"
  ledgerId: "GBPF"          # GBP group currency
  postingType: "SubledgerOnly"
  # Same inventory valued in GBP for UK parent
```

**Multi-Currency Behavior:**

| Transaction | GAAP Book (USD) | IFRS Book (EUR) | Group Book (GBP) |
|-------------|-----------------|-----------------|------------------|
| PO Receipt: €10,000 | $11,000 (@ 1.10) | €10,000 (native) | £8,500 (@ 0.85) |
| Unit Cost | $110/unit | €100/unit | £85/unit |
| Currency Source | Ledger USMF | Ledger EURF | Ledger GBPF |
| FX Rate | Spot at receipt | No conversion | Spot at receipt |

**Why Multi-Currency Per Book Matters:**
- **Eliminates runtime conversion:** Each book stores values in its native currency
- **Consistent with D365 model:** Uses existing ledger currency infrastructure
- **Supports consolidation:** Group reporting currency book for parent company
- **Management flexibility:** Budget-rate books for planning/analysis

**Posting Type Explanation:**

| Posting Type | Subledger | GL | Use Case |
|--------------|-----------|-----|----------|
| **GL** | ✅ Yes | ✅ Yes (via posting layer) | Statutory books (GAAP, IFRS, Tax) that must appear in financial statements |
| **SubledgerOnly** | ✅ Yes | ❌ No | Management/internal books for analysis, what-if, decision support |

**Why Subledger-Only Books Matter:**
- Full audit trail in D365 Finance subledger
- Queryable via standard subledger inquiries
- Reportable via Entity Store / Power BI
- Can be promoted to GL-posting later without data migration
- No GL clutter for internal analysis books

### CostingPolicyTemplate (Pre-Built)

| Template | Description | Key Treatments |
|----------|-------------|----------------|
| **GAAP_WEIGHTED_AVG** | US GAAP, Weighted Average | Capitalize freight, storage; no LIFO |
| **GAAP_LIFO** | US GAAP, LIFO | Same as above + LIFO valuation |
| **IFRS_FIFO** | IFRS, FIFO | Expense storage; require write-down reversal |
| **IFRS_WEIGHTED_AVG** | IFRS, Weighted Average | Same as FIFO but weighted average |
| **MANAGEMENT_FULL** | Full absorption | Capitalize all overhead |
| **TAX_AGGRESSIVE** | Aggressive capitalization | Maximize inventory value |

**Template Contents (Example: GAAP_WEIGHTED_AVG):**

```yaml
CostingPolicyTemplate:
  templateId: "GAAP_WEIGHTED_AVG"
  name: "US GAAP - Weighted Average"
  accountingStandard: "US_GAAP"
  
  treatments:
    - costCategory: "DirectMaterial"
      transactionType: "Receipt"
      treatment: "Capitalize"
      debitAccount: "INHERIT"  # From Inventory Posting Profile
      creditAccount: "INHERIT"
      
    - costCategory: "FreightInbound"
      transactionType: "Receipt"
      treatment: "Capitalize"
      debitAccount: "INHERIT"
      creditAccount: "211100"  # Accrued Freight
      
    - costCategory: "CustomsDuty"
      transactionType: "Receipt"
      treatment: "Capitalize"
      debitAccount: "INHERIT"
      creditAccount: "211200"  # Customs Payable
      
    - costCategory: "WarehouseOverhead"
      transactionType: "PeriodEnd"
      treatment: "Capitalize"
      debitAccount: "INHERIT"
      creditAccount: "540200"  # Overhead Applied
      
    - costCategory: "StoragePreSale"
      transactionType: "PeriodEnd"
      treatment: "Capitalize"  # GAAP allows
      
    - costCategory: "StoragePostSale"
      transactionType: "PeriodEnd"
      treatment: "Expense"
      debitAccount: "620100"  # Storage Expense
      creditAccount: "211300"  # Accrued Storage
      
    - costCategory: "AdminOverhead"
      transactionType: "PeriodEnd"
      treatment: "PolicyChoice"  # Customer decides; default Expense
      defaultTreatment: "Expense"
      
  writeDownPolicy:
    measurementBasis: "LowerOfCostOrMarket"
    reversalAllowed: false
    
  methodRestrictions:
    allowedMethods: ["WeightedAverage", "FIFO", "LIFO", "Standard"]
```

### PolicyOverride (Sparse Exceptions)

```yaml
PolicyOverride:
  bookId: "MGMT_FULL"
  overrides:
    - costCategory: "AdminOverhead"
      originalTreatment: "Expense"  # From template
      overrideTreatment: "Capitalize"  # This book capitalizes admin
      overrideDebitAccount: null  # Use default
      overrideCreditAccount: null
      
    - costCategory: "SellingOverhead"
      originalTreatment: "Expense"
      overrideTreatment: "Capitalize"  # Management book includes selling cost
```

### AllocationRule (Pattern-Based)

```yaml
AllocationRule:
  ruleId: "WH_OVERHEAD_001"
  name: "Warehouse Overhead to Products"
  pattern: "CostCenterToProducts"
  
  source:
    type: "CostCenter"
    values: ["WAREHOUSE_01", "WAREHOUSE_02"]
    costCategories: ["WarehouseRent", "WarehouseLabor", "WarehouseUtilities"]
    
  basis: "CubicMeterDays"  # Quantity | Value | Weight | Volume | CubicMeterDays | PalletDays
  
  target:
    type: "ProductsInSource"  # Products stored in source warehouses
    
  timing: "PeriodEnd"  # PeriodEnd | AtReceipt | OnDemand
  
  applicableBooks: ["GAAP_PRIMARY", "MGMT_FULL"]  # Which books get this allocation
  
  accounts:
    sourceRelief: "540200"  # Overhead Applied (credit)
    targetCapitalize: "INHERIT"  # Inventory (debit) from posting profile
```

---

## 10. User Experience

### Workspace: Unified Costing

```
┌─────────────────────────────────────────────────────────────────┐
│  UNIFIED COSTING WORKSPACE                            [USMF] ▼  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ COST BOOKS OVERVIEW                       Period: Jan 2026 ││
│  │                                                              ││
│  │  Book             Value          Posting     Status         ││
│  │  ──────────────────────────────────────────────────────││
│  │  GAAP Primary     $12,450,000    🟡 SL      Reporting       ││
│  │  IFRS Secondary   $12,380,000    🟡 SL      Reporting       ││
│  │  Tax Book         $11,950,000    🟡 SL      Reporting       ││
│  │  Management       $13,200,000    🟡 SL      Reporting       ││
│  │                                                              ││
│  │  🟡 SL = Subledger Only (MVP - all books)                     ││
│  │  🟢 GL = Posts to General Ledger (Phase 2+)                   ││
│  └─────────────────────────────────────────────────────────────┘│
│                                                                  │
│  ┌──────────────────────┐  ┌──────────────────────┐            │
│  │ SUBLEDGER STATUS   │  │ REPORTING            │            │
│  │                      │  │                      │            │
│  │ ✅ All books posted  │  │ ✅ Power BI ready    │            │
│  │ ✅ Balances current  │  │ ✅ Entity Store sync │            │
│  │ ℹ️  GL: Phase 2       │  │ ✅ Inquiries active │            │
│  │                      │  │                      │            │
│  │ [View Subledger]     │  │ [Open Reports]       │            │
│  └──────────────────────┘  └──────────────────────┘            │
│                                                                  │
│  QUICK ACTIONS                                                  │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐   │
│  │  Create    │ │  Compare   │ │  Inquire   │ │  Export    │   │
│  │  Book      │ │   Books    │ │   Costs    │ │  to Excel  │   │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Book Comparison View

```
┌─────────────────────────────────────────────────────────────────┐
│  COST BOOK COMPARISON                                           │
│                                                                  │
│  Product: LAPTOP-PRO-15 | Site: CENTRAL | Warehouse: WH-01     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  COST BREAKDOWN BY BOOK:                                        │
│                                                                  │
│  ┌─────────────────┬────────────┬────────────┬────────────┐    │
│  │ Cost Category   │ GAAP       │ IFRS       │ Management │    │
│  ├─────────────────┼────────────┼────────────┼────────────┤    │
│  │ Direct Material │   $850.00  │   $850.00  │   $850.00  │    │
│  │ Freight Inbound │    $45.00  │    $45.00  │    $45.00  │    │
│  │ Customs Duty    │    $22.00  │    $22.00  │    $22.00  │    │
│  │ Warehouse OH    │    $18.00  │    $18.00  │    $35.00  │    │
│  │ Storage         │    $12.00  │     $0.00  │    $12.00  │ ◄─ IFRS expenses │
│  │ Admin Overhead  │     $0.00  │     $0.00  │    $28.00  │ ◄─ Mgmt only     │
│  ├─────────────────┼────────────┼────────────┼────────────┤    │
│  │ TOTAL UNIT COST │  $947.00   │  $935.00   │  $992.00   │    │
│  └─────────────────┴────────────┴────────────┴────────────┘    │
│                                                                  │
│  VALUATION METHOD IMPACT:                                       │
│  • GAAP: Weighted Average → $947.00                            │
│  • IFRS: FIFO → $935.00 (older, lower cost layers)             │
│  • Tax: LIFO → $962.00 (newer, higher cost layers)             │
│                                                                  │
│  [View Transaction History] [Drill to GL] [Export]             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Wizard: Create Cost Book

```
┌─────────────────────────────────────────────────────────────────┐
│                    CREATE COST BOOK                             │
│                      Step 1 of 4                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  What accounting standard will this book follow?                │
│                                                                  │
│  ○ US GAAP                                                      │
│    Primary statutory reporting for US operations               │
│                                                                  │
│  ○ IFRS                                                         │
│    International Financial Reporting Standards                 │
│                                                                  │
│  ○ Local Statutory / Tax                                        │
│    Country-specific tax or statutory requirements              │
│                                                                  │
│  ○ Management / Internal                                        │
│    Full absorption costing for decision support                │
│                                                                  │
│                                     [Cancel]  [Next →]          │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    CREATE COST BOOK                             │
│                      Step 2 of 4                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Valuation Method:                                              │
│                                                                  │
│  ○ Weighted Average (recommended for most scenarios)           │
│  ○ FIFO (First-In, First-Out)                                  │
│  ○ LIFO (Last-In, First-Out) — US GAAP only                    │
│  ○ Standard Cost                                                │
│                                                                  │
│  Link to Ledger: [USMF ▼]                                       │
│    Currency: USD | Calendar: Fiscal | FX: Spot                 │
│                                                                  │
│                                     [← Back]  [Next →]          │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    CREATE COST BOOK                             │
│                      Step 3 of 4                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Where should this book post?                                   │
│                                                                  │
│  All books post to the D365 Finance SUBLEDGER for audit,       │
│  inquiry, and reconciliation. Choose whether this book also    │
│  flows to the General Ledger:                                   │
│                                                                  │
│  ○ Post to General Ledger (Statutory/Financial books)          │
│      Posting Layer: [Current ▼]                                 │
│      (Current | Operations | Tax)                               │
│                                                                  │
│      🟢 Use for: Primary GAAP, IFRS, Tax, or statutory books    │
│      that must appear in financial statements                   │
│                                                                  │
│  ○ Subledger Only (Management/Reporting books)                  │
│      Entries stored in subledger for analysis and reporting    │
│      but do NOT flow to General Ledger                          │
│                                                                  │
│      🟡 Use for: Management costing, what-if analysis,           │
│      internal decision support, simulation books                │
│                                                                  │
│  💡 Tip: You can change a book from Subledger-Only to GL-posting │
│     later without data migration.                               │
│                                                                  │
│                                     [← Back]  [Next →]          │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    CREATE COST BOOK                             │
│                      Step 4 of 4                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Review your configuration:                                     │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ Book Name:        US GAAP Primary                        │   │
│  │ Standard:         US GAAP                                │   │
│  │ Valuation:        Weighted Average                       │   │
│  │ Currency:         USD (from USMF ledger)                 │   │
│  │ Calendar:         Fiscal (from USMF ledger)              │   │
│  │                                                          │   │
│  │ Posting:          🟢 General Ledger (Current layer)       │   │
│  │                   + Subledger (always)                   │   │
│  │                                                          │   │
│  │ Policy Template:  GAAP_WEIGHTED_AVG                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ☑ Initialize from January 1, 2026                             │
│    (Process historical transactions from this date)            │
│                                                                  │
│                              [← Back]  [Create Cost Book]       │
└─────────────────────────────────────────────────────────────────┘
```

---

## 11. Critical Success Factors

### What Must Be True for This to Succeed

| Factor | Requirement | Validation |
|--------|-------------|------------|
| **Native D365** | No external dependencies | Deploys with standard D365 update |
| **Subledger-first** | All books post to D365 Finance subledger | All cost book entries visible in subledger inquiries |
| **Selective GL posting** | Only designated books flow to GL via layers | Prototype validates posting layer integration |
| **Clear book purpose** | Each book shows GL vs SubledgerOnly status | UI clearly indicates posting type |
| **Valuation accuracy** | FIFO/LIFO/Avg produce correct costs | Unit tests cover all scenarios |
| **Performance** | 100K+ transactions/day | Load test with realistic volumes |
| **Inventory close** | Participates in standard close | End-to-end close testing |
| **Migration path** | GIA customers can transition | Migration tools + parallel run |
| **Adoption simplicity** | Configure in days, not weeks | Pilot with real customers |

### What to Explicitly NOT Do

| Anti-Pattern | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| **Build a new GL** | Massive scope; existing GL works | Use existing GL with posting layers |
| **Replace inventory subledger** | Too risky; breaks too much | Extend subledger with book ID |
| **Complex formula engine** | Over-engineered; hard to maintain | Pre-built patterns with simple overrides |
| **Custom dimension system** | Duplicates existing dimensions | Reuse financial and inventory dimensions |
| **Separate reporting database** | Adds complexity; sync issues | Use existing Entity Store + Power BI |

---

## 12. Comparison: Draft Spec vs. This Blueprint

| Aspect | Draft Spec | This Blueprint (MVP) | This Blueprint (Phase 2+) | Delta |
|--------|------------|---------------------|--------------------------|-------|
| **Scope** | All features at once | GIA parity first | GL posting, allocation | Phased delivery |
| **GL posting** | One book only | Subledger-only | Multiple via layers | De-risked |
| **Valuation methods** | All at once | Weighted Avg only | +FIFO/LIFO/Std | Incremental |
| **Configuration entities** | 6+ types | 4 types | 4 types | 33% reduction |
| **Cost element records** | 20-50 manual | 0 (derived) | 0 (derived) | 100% reduction |
| **Cost object records** | 1000+ | 0 (reference existing) | 0 (reference existing) | 100% reduction |
| **Posting rules** | 200-500 | 5-10 overrides | 5-10 overrides | 95% reduction |
| **MVP setup time** | 2-4 weeks | 2-5 days | +5 days for GL | 80% reduction |
| **GIA migration** | Unclear | Day 1 priority | N/A | Clear path |
| **Time to market** | 6-8 months | 4-5 months | +3-4 months | Faster MVP |

---

## 13. Recommendation Summary

### For Product Leadership

1. **MVP = GIA Parity + Native** — Replace GIA's add-on friction with native capability; subledger-only first
2. **Phase GL posting** — De-risk by proving architecture before adding GL complexity
3. **Kill the complexity** — Template + override pattern; no formula engines
4. **Enable migration** — GIA customers must be able to move on Day 1
5. **Deprecate thoughtfully** — GIA and Cost Accounting get migration paths, not abrupt endings

### For Engineering

1. **MVP scope is smaller** — Weighted Avg only; no GL posting; no inventory close
2. **Spike subledger extension** — Adding BookId to subledger is the key technical risk
3. **Build migration first** — GIA migration tools are MVP-critical
4. **Phase 2 spikes early** — Start GL posting spike during MVP development
5. **Reuse aggressively** — Existing Weighted Avg engine; existing subledger framework

### For Go-to-Market

1. **Position MVP clearly** — "Native GIA: Multi-ledger inventory valuation, without the add-on"
2. **Target GIA customers first** — Easiest migration path; immediate value
3. **Set Phase 2 expectations** — "GL posting coming in [date]; MVP is reporting-ready"
4. **Train the channel** — MVP is even simpler than full solution; 1-day training
5. **Measure migration** — Track GIA customer adoption as primary MVP metric

---

## Appendix A: Detailed GAAP vs. IFRS Encoding

*See [D365_AI_ERP_Costing_Engine_Design.md](D365_AI_ERP_Costing_Engine_Design.md) Appendix for full treatment matrix*

## Appendix B: Migration from GIA

| GIA Entity | Maps To | Migration Approach |
|------------|---------|-------------------|
| GIA Ledger | CostBook | Direct mapping; add GL posting config |
| Convention | CostingPolicyTemplate | Map to closest template + overrides |
| Cost Element Policy | (Derived) | Auto-derive from GL account categories |
| Cost Object Policy | CostBook.costObjectLevel | Direct mapping |
| GIA Measurements | CostBookEntry | Data migration; historical balances |

## Appendix C: Deprecation Timeline

| Capability | Status in AI ERP | Status in Classic D365 | End of Support |
|------------|------------------|------------------------|----------------|
| GIA Add-In | Not available; replaced by Unified Costing | Maintained (no new features) | TBD (3+ years) |
| Cost Accounting | Available (frozen) | Available (frozen) | TBD (5+ years) |
| Classic Inventory Costing | Enhanced (multi-book extension) | Available | Never (core) |
| Unified Costing | Primary solution | Backported TBD | N/A (new) |

---

*Document Version: 1.2*  
*Date: January 20, 2026*  
*Status: Expert Blueprint for AI ERP Unified Costing*  
*Perspectives: Costing | Finance | Product Manager | Program Manager | Architecture | Engineering | Consulting*  
*Key Updates:*
- *v1.1: Subledger-first architecture; clear GL vs SubledgerOnly book designation*
- *v1.2: MVP = GIA parity + subledger-only; GL posting moved to Phase 2*
