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

**Why Subledger-First Matters:**

| Benefit | Description |
|---------|-------------|
| **Unified audit trail** | All books have subledger entries; consistent inquiry |
| **Reconciliation** | GL-posting books reconcile subledger ↔ GL; managerial books reconcile to subledger |
| **Flexibility** | Change a book from "Subledger-only" to "GL-posting" without data migration |
| **Performance** | Subledger handles volume; GL gets summarized postings |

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
PHASE 1: FOUNDATION (6 months)
├── Native multi-book architecture in D365 F&O
├── FIFO, LIFO, Weighted Average, Standard Cost
├── Multiple books posting to GL via posting layers
├── Pre-built policy templates (GAAP, IFRS, Management)
├── Basic overhead allocation (period-end, by quantity/value)
└── Inventory close integration

PHASE 2: ALLOCATION & LANDED COST (3 months)
├── Advanced allocation patterns (volume, weight, custom)
├── Landed Cost module integration
├── Freight/duty allocation to PO lines
└── Allocation versioning and what-if

PHASE 3: PROFITABILITY (3 months)
├── Customer costing
├── Channel costing
├── Project costing integration
└── Margin analysis workspaces

PHASE 4: AI ENHANCEMENT (6 months)
├── AI-driven allocation recommendations
├── Anomaly detection for cost variances
├── Predictive costing for what-if scenarios
└── Natural language cost inquiry
```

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

### Feature Prioritization (MoSCoW)

| Feature | Priority | Rationale |
|---------|----------|----------|
| **Multi-book valuation (FIFO, LIFO, Avg, Std)** | **Must Have** | Core value proposition; without this, no product |
| **Subledger integration for all books** | **Must Have** | Audit trail; reconciliation; foundational |
| **GL posting via posting layers** | **Must Have** | Statutory books must reach GL |
| **Pre-built policy templates** | **Must Have** | Simplicity; adoption driver |
| **Basic overhead allocation** | **Should Have** | Key differentiator from GIA |
| **Inventory close integration** | **Should Have** | Period-end is critical for finance |
| **Landed Cost integration** | **Could Have** | Important but can be Phase 2 |
| **Customer/channel profitability** | **Could Have** | Phase 3; extends value but not core |
| **AI-driven recommendations** | **Won't Have (Phase 1)** | Future differentiator; not MVP |

### Key Product Decisions

| Decision | Options Considered | Decision Made | Rationale |
|----------|-------------------|---------------|----------|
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

| Metric | Definition | Target | Measurement |
|--------|------------|--------|-------------|
| **Adoption rate** | % of new D365 AI ERP customers using Unified Costing | 60% by Year 2 | Telemetry |
| **Time to first book** | Days from project start to first cost book live | ≤ 5 days | Customer surveys |
| **Configuration complexity** | # of master data records created | ≤ 50 | Telemetry |
| **NPS** | Net Promoter Score from costing users | > 50 | Quarterly surveys |
| **Support tickets** | Tickets per 1000 active customers | < 10/month | Support data |
| **GIA migration rate** | % of GIA customers migrated within 2 years | 80% | CRM tracking |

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
┌─────────────────────────────────────────────────────────────────┐
│                    UNIFIED COSTING ROADMAP                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  NOW (Phase 1)              NEXT (Phase 2)         LATER        │
│  ─────────────              ──────────────         ─────        │
│                                                                  │
│  ✓ Multi-book valuation     • Landed Cost          • AI-driven  │
│  ✓ FIFO/LIFO/Avg/Std          integration            allocation │
│  ✓ Subledger integration    • Advanced             • Predictive │
│  ✓ GL posting via layers      allocation             costing    │
│  ✓ Policy templates         • What-if scenarios   • Natural     │
│  ✓ Basic allocation         • Customer costing      language    │
│  ✓ Inventory close                                   inquiry    │
│                                                                  │
│  6 months                   3-6 months             6-12 months  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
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

| Component | Effort | Dependencies |
|-----------|--------|--------------|
| **CostBook entity and management** | 4 weeks | None |
| **CostingPolicy templates** | 3 weeks | CostBook |
| **CostEvent capture** | 3 weeks | CostBook |
| **Valuation engine (FIFO/LIFO/Avg/Std)** | 8 weeks | CostEvent |
| **CostBookEntry generation** | 4 weeks | Valuation engine |
| **GL posting integration** | 6 weeks | CostBookEntry |
| **Allocation engine** | 6 weeks | CostBookEntry |
| **Inventory close integration** | 6 weeks | All above |
| **Workspaces and inquiries** | 4 weeks | All above |
| **Migration tools** | 4 weeks | All above |
| **Testing and stabilization** | 8 weeks | All above |

**Total: ~56 weeks of engineering effort** (not calendar time; parallelizable)

With a team of 6-8 engineers, **Phase 1 could be delivered in 6-8 months**.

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

```
WEEK 1: FOUNDATION
├── Day 1-2: Business requirements workshop
│   └── Identify: Books needed, valuation methods, key cost categories
├── Day 3-4: System configuration
│   └── Create: Cost Books, assign policy templates
└── Day 5: Validation
    └── Test: Sample transactions through each book

WEEK 2: REFINEMENT
├── Day 1-2: Policy customization
│   └── Add: Book-specific overrides where needed
├── Day 3-4: Allocation setup
│   └── Configure: Overhead allocation rules
└── Day 5: Integration testing
    └── Validate: GL posting, subledger tie-out

WEEK 3: CUTOVER
├── Day 1-2: Historical data initialization
│   └── Run: Opening balance priming
├── Day 3-4: Parallel run
│   └── Compare: New costing vs. existing/Excel
└── Day 5: Go-live
    └── Enable: Production processing
```

**Total implementation: 15 working days** (vs. 60+ days for current Cost Accounting)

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
│  │  Book             Value          Posting     Layer          ││
│  │  ──────────────────────────────────────────────────────││
│  │  GAAP Primary     $12,450,000    🟢 GL      Current         ││
│  │  IFRS Secondary   $12,380,000    🟢 GL      Operations      ││
│  │  Tax (LIFO)       $11,950,000    🟢 GL      Tax             ││
│  │  Management       $13,200,000    🟡 SL      (Subledger)     ││
│  │                                                              ││
│  │  Legend: 🟢 GL = Posts to General Ledger                       ││
│  │          🟡 SL = Subledger Only (reporting/analysis)          ││
│  └─────────────────────────────────────────────────────────────┘│
│                                                                  │
│  ┌──────────────────────┐  ┌──────────────────────┐            │
│  │ PERIOD CLOSE STATUS  │  │ RECONCILIATION       │            │
│  │                      │  │                      │            │
│  │ ✅ Allocations run   │  │ ✅ GAAP: SL↔GL match │            │
│  │ ✅ Subledger posted  │  │ ✅ IFRS: SL↔GL match │            │
│  │ ✅ GL posted (3 books)│ │ ✅ Tax: SL↔GL match  │            │
│  │ ⏳ Pending: 3 items  │  │ ℹ️  Mgmt: SL only      │            │
│  │                      │  │                      │            │
│  │ [Complete Close]     │  │ [View Details]       │            │
│  └──────────────────────┘  └──────────────────────┘            │
│                                                                  │
│  QUICK ACTIONS                                                  │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐   │
│  │  Create    │ │   Run      │ │  Compare   │ │  Inquire   │   │
│  │  Book      │ │ Allocation │ │   Books    │ │   Costs    │   │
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

| Aspect | Draft Spec | This Blueprint | Delta |
|--------|------------|----------------|-------|
| **Configuration entities** | 6+ types | 4 types | 33% reduction |
| **Cost element records** | 20-50 manual | 0 (derived from GL) | 100% reduction |
| **Cost object records** | 1000+ | 0 (reference existing) | 100% reduction |
| **Posting rules** | 200-500 | 5-10 overrides | 95% reduction |
| **Setup time estimate** | 2-4 weeks | 2-5 days | 80% reduction |
| **Ongoing maintenance** | High | Low | Significant reduction |
| **Subledger integration** | Unclear | All books to subledger | Unified audit trail |
| **GL posting** | One book only | Multiple via layers (selective) | More capability |
| **Book visibility** | Shadow vs posted | Clear GL/SubledgerOnly indicator | Better UX |
| **GIA relationship** | Unclear | Replace with migration | Clear path |
| **Cost Accounting relationship** | Unclear | Deprecate for new | Clear path |

---

## 13. Recommendation Summary

### For Product Leadership

1. **Commit to native integration** — This must be in D365 Finance & SCM, not an add-on
2. **Kill the complexity** — Template + override pattern; no formula engines
3. **Use posting layers** — Multiple books posting to GL solves the core problem
4. **Deprecate thoughtfully** — GIA and Cost Accounting get migration paths, not abrupt endings
5. **Phase the delivery** — Foundation first (6 months), then allocation, then profitability

### For Engineering

1. **Spike early** — Posting layer integration, inventory close hooks, subledger extension
2. **Reuse aggressively** — Existing valuation engines, existing posting infrastructure
3. **Test at scale** — 10M+ transactions; 50+ cost books; parallel processing
4. **Build migration tools** — GIA data to new CostBook format

### For Go-to-Market

1. **Position clearly** — "Unified Costing: Multi-GAAP inventory valuation, simplified"
2. **Target distribution first** — Clearest use case; fastest adoption
3. **Train the channel** — This is simpler than Cost Accounting; retrain consultants
4. **Measure adoption** — Time to value, configuration complexity, customer satisfaction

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

*Document Version: 1.1*  
*Date: January 20, 2026*  
*Status: Expert Blueprint for AI ERP Unified Costing*  
*Perspectives: Costing | Finance | Product Manager | Program Manager | Architecture | Engineering | Consulting*  
*Key Update: Subledger-first architecture; clear GL vs SubledgerOnly book designation*
