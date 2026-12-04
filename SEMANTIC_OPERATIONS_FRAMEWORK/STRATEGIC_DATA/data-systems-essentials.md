# Analytics Data Systems Essentials

> The following is a practical framework for understanding modern data analytics systems.


**Goal:** The goal is to provide a clear explanation of a complex space to both technical and non-technical readers. I believe that data systems can be better explained with neutral and evergreen underlying principles, and by avoiding vendor or marketing language.

**Why Analytics Data Systems?** As a general rule, when the phrases data system, data architecture, big data, data pipelines, data platform are mentioned without further context, this is what is meant. These are the systems the cross-cut a business and provide intelligence for decision-making, whether humand or automated. For our purposes, this is also where the inputs to AI and ML live.



- [Analytics Data Systems Essentials](#analytics-data-systems-essentials)
  - [Three x Five x Seven Matrix](#three-x-five-x-seven-matrix)
  - [Instrumentation \& Ownership Lens](#instrumentation--ownership-lens)
  - [OLTP vs OLAP Lens](#oltp-vs-olap-lens)
  - [Evolution Lens](#evolution-lens)
  - [Events, Streams, and Tables Lens](#events-streams-and-tables-lens)
  - [Domain Dependence Lens](#domain-dependence-lens)
  - [Runtime Analytics Lens](#runtime-analytics-lens)
  - [Surface Analysis Lens](#surface-analysis-lens)
  - [Business Analytics Lens](#business-analytics-lens)
  - [Key Takeaways](#key-takeaways)
  - [Related Links](#related-links)
    - [Parent Concepts](#parent-concepts)
    - [Deep Dives](#deep-dives)
    - [Related Lenses](#related-lenses)
    - [Citations](#citations)


---

## Three x Five x Seven Matrix 

> This matrix combines core principles from multiple frameworks in an attempt to provide "everything you need to know" in a small package.

The matrix provides a compact set of core principles which explain what every data system has, does, and why.

| View | Abstraction | Question | Notes |
|------|-------------|----------|--------|
| **Components** (7) | System architecture | "What are the infrastructure components we need?" | This is the tooling, services, etc., and its important to understand it neutrally without commercial jargon |
| **Lifecycle** (5) | Data flow | "What happens to data?" | This explains every data and analytics system process. Even the fanciest systems still do one or more of these five things. |
| **Functions** (6) | Engineering discipline | "How do we do it well?" | This explains the complex and ever-expanding set of disciplines, roles, product segments, etc. Cutting through the jargon will help anyone navigate build, buy and budgeting decisions. |

```
                        Functions ("how")
   ┌─────────────────────────────────────────────────────────────┐
   │ Security │ Data Mgmt │ DataOps │ Arch │ Orch │ SWE          │
   └─────────────────────────────────────────────────────────────┘
                         ↕ ↕ ↕ ↕ ↕
   ┌─────────────────────────────────────────────────────────────┐
   │ Generation → Ingestion → Storage → Transform → Serving      │
   └─────────────────────────────────────────────────────────────┘
                    LIFECYCLE (process - the "what")
                         ↕ ↕ ↕ ↕ ↕
   ┌─────────────────────────────────────────────────────────────┐
   │ Ingestion │ Storage │ Table │ Compute │ Orch │ Catalog │ ML │
   └─────────────────────────────────────────────────────────────┘
                 COMPONENTS (layers - the "with what")
```

**Key insights:**

- Components define the architecture, lifecycle describes the data as it flows through those components, and functions explain the disciplines which align to job skillsets and systems and tooling categorization.
- Vendor differentiation is execution quality and or scaling capacity, and not any fundamental capability
- What practitioners call "the modern data stack" is an implementation of this framework

**For complete coverage:** See [Data Engineering Core Framework](data-engineering-core-framework.md) for deep dives on each of the 7 components.

---

## Instrumentation & Ownership Lens

> Analytics Data Systems are **instrumented with analytical intent** — explicitly capturing context, dimensions, and semantics needed for analysis, including ML and AI.

**The difference between operational and analytical instrumentation:**

| Aspect | Application Data (OLTP) | Analytics Data (OLAP) |
|--------|------------------------|----------------------|
| **Captures** | Minimal operational record | Rich contextual instrumentation |
| **Context** | What happened | What happened + why + how to slice it |
| **Schema** | Normalized for writes | Dimensional for reads |
| **Example** | `{order_id, user_id, amount, timestamp}` | `{...plus product_category, customer_segment, campaign_id, utm_source, device_type, session_context}` |

**The Source Ownership Problem:**

Analytics Data Systems uniquely cross organizational boundaries:

- **Created by** engineering (owns instrumentation codebase)
- **Consumed by** analytics (defines what to measure)
- **Governed by** data teams (enforces standards)

This makes analytics instrumentation a "political orphan" — analytics wants deeper events, engineering does not want analytics concerns polluting the product, and neither owns the boundary.

**Solution patterns:** Shared ownership model, analytics engineering at the boundary, self-service instrumentation frameworks, semantic layer enforcing definitions. See [Surface Analysis](surface-analysis.md) for a deeper framework on how data crosses organizational boundaries.

---

## OLTP vs OLAP Lens

> The foundational divide that spawned the modern data stack.

| Characteristic | **OLTP** (Transactional) | **OLAP** (Analytical) |
|----------------|--------------------------|----------------------|
| **Purpose** | Serve applications (insert/update individual records) | Analyze historical data (aggregate, join, summarize) |
| **Users** | Application code, live transactions | Analysts, data scientists, AI/ML models |
| **Typical systems** | Postgres, SQL Server, MySQL, Oracle | Snowflake, BigQuery, Redshift, Databricks SQL |
| **Data shape** | Highly normalized relational tables | Denormalized star/snowflake schemas or columnar files |
| **Query style** | Short, frequent updates (milliseconds) | Long-running, read-heavy aggregations (seconds to minutes) |
| **Scale model** | Vertical (bigger servers) | Horizontal (distributed compute) |

**Key insights:**

- All modern data architectures exist because OLTP systems do not scale or flex enough for analytics and AI
- Data is extracted from OLTP via ETL, ELT, or CDC into analytic systems built for scale and flexibility
- The term "Analytics Data System" refers to OLAP systems — the warehouses, lakehouses, and analytical engines that power BI, data science, and AI

**AI Lens:** OLTP systems are sources; OLAP systems are where models are trained, features are engineered, and analytics inform decisions.

---

## Evolution Lens

> How analytics data systems evolved — technically and organizationally.

| Dimension | Summary | Deep Dive |
|-----------|---------|-----------|
| **Technical Evolution** | Schema pendulum: relational → NoSQL → lakes → lakehouse. Storage commoditized; semantics differentiated. | [Analytics Systems Evolution](analytics-systems-evolution.md) |
| **Organizational Evolution** | Role fragmentation: DBA → DE/DS/BA silos → Analytics Engineer emergence. Skills shifted to tools, away from modeling. | [Data Roles Evolution](data-roles-evolution.md) |

**Key insight:** The current state of analytics data systems is the result of both technical paradigm shifts (how data is stored and queried) and organizational shifts (who owns what). Understanding both histories explains why semantic gaps exist today.

---

## Events, Streams, and Tables Lens

> The time-to-structure continuum.



| Concept | Temporal Focus | Data Shape | Example Systems | Analogy |
|---------|----------------|------------|-----------------|---------|
| **Event** | Instantaneous ("something happened") | Atomic JSON record | Kafka, Kinesis | A single heartbeat |
| **Stream** | Continuous ordered series of events | Append-only log | Kafka topic, Kinesis stream | The pulse itself |
| **Table** | Stable, structured state at a point in time | Columns and rows (Parquet, Delta, Iceberg) | Snowflake table, Delta Lake | A snapshot of the body's condition |

**Key insight:** Streams produce events in real time → Tables accumulate them into queryable state. This is the temporal aggregation pipeline.

---

## Domain Dependence Lens

> How the business model affects analytical challenges.

**If application data is core to the business** (SaaS, e-commerce, digital products):

- Organizations likely already have strong engineering focus on OLTP systems
- The challenge: **Getting that data into OLAP** for analytics and AI
- The problem: **Semantic alignment** between operational and analytical models

**If physical operations are core** (manufacturing, logistics, healthcare):

- Application data exists but is less central to business value
- Enterprise Record data (ERP, finance) dominates
- The challenge: **Integrating across legitimate domain boundaries**

**For more context:** See [Data System Classification](data-system-classification.md) for industry-specific patterns.

---

## Runtime Analytics Lens

> Where analytical and operational workloads overlap.

These patterns represent cases where the [Data System Classification](data-system-classification.md) types blur together.

Some analytical workloads happen at runtime in operational systems:

| Pattern | Operational Aspect | Analytical Aspect |
|---------|-------------------|-------------------|
| **A/B testing** | Serve variant to customer | Measure performance for decisions |
| **Real-time recommendations** | Show recommendation | Track engagement to retrain |
| **LLM with feedback** | Generate response | RLHF/ratings improve model |
| **Online learning** | Make prediction | Update model with outcome |

**Key insight:** These are BOTH operational AND analytical. The operational side delivers output to customers in real-time; the analytical side creates feedback loops to improve future outputs.

**AI Lens:** This is where inference/serving meets the analytical layer — relevant primarily for companies whose product is AI/ML-driven.

Many of today's most advanced and expensive solutions are advanced and expensive because they are solving for speed. "Real time", "event-based", and other terms like this are the clue, and these systems are only required, typically, if you are processing data in real-time or near-real-time as part of an application that requires this. Think Netflix recommendations loading on your TV, not a really good dashboard.

---

## Surface Analysis Lens

> Understanding where business actually happens by interpreting data sources in their lineage context.

**Surface Analysis** distinguishes between *sources* (technical data origins) and *surfaces* (business-meaningful interfaces). A source is a tuple of technical properties; a surface is that source positioned in the lineage graph with business context.

| Concept | Question | Nature |
|---------|----------|--------|
| **Source** | "Where exactly does data come from?" | Technical, precise, local |
| **Surface** | "What business interface does this source represent?" | Strategic, interpretive, contextual |

**Why this matters for Analytics Data Systems:**

- Analytics systems ingest from multiple sources — understanding their surfaces reveals actual business integration points
- The same source (e.g., web event stream) can represent different surfaces (product usage vs. marketing attribution vs. customer journey)
- Surface analysis helps diagnose why "data silos" exist — they're often legitimate surface boundaries, not integration failures
- **Ingestion patterns** (event streams, client-side tracking, ETL/CDC) determine whether the system captures boundary sources or internal sources — affecting semantic authority

**Key insight:** Sources are evidence of Surfaces. Understanding sources deeply reveals actual business surfaces — which may differ from what org charts or strategy decks claim.

**For complete coverage:** See [Surface Analysis](surface-analysis.md) — includes [Analytics Ingestion Surfaces](surface-analysis.md#analytics-ingestion-surfaces) for how data crosses into the analytical layer.

---

## Business Analytics Lens

> The family of analytics disciplines focused on understanding and optimizing business performance through dimensional analysis.

**Business Analytics** encompasses four function-based categories defined by the business questions they answer:

| Category | Core Question | Focus |
|----------|---------------|-------|
| **BI/Reporting** | "What happened?" | Historical business performance, KPIs, variance analysis |
| **Product Analytics** | "How do users interact?" | User behavior, engagement, feature adoption |
| **Marketing Analytics** | "Which efforts drive results?" | Campaign performance, attribution, channel ROI |
| **Customer Analytics** | "Who are our customers?" | Lifetime value, segmentation, retention |

**Why this matters for Analytics Data Systems:**

- These are the primary *consumers* of analytics data — understanding their patterns shapes how teams model and serve data
- All four share common patterns: dimensional modeling, time-series aggregation, cohort analysis
- Web/Digital Analytics cuts across all four as a *surface-based* measurement layer (WHERE data is captured vs. WHAT question is answered)

**Common patterns across all categories:**

- **Dimensional modeling** — Star schema, conformed dimensions, SCD Type 2
- **Time-series aggregations** — YoY, MoM, rolling averages, cumulative metrics
- **Grain considerations** — Transaction-level facts, daily snapshots, periodic snapshots

**For complete coverage:** See [Business Analytics Patterns](business-analytics-patterns.md)

---

## Key Takeaways

**The "what" of modern data tools can only be understood by the "why":**

1. **Three Forces** (volume, latency, structure) drive all design choices
2. **Seven Components** are universal — platforms differ only in implementation
3. **OLTP vs OLAP** is the foundational divide that spawned the modern data stack
4. **Events and streams** address immediacy; **tables and warehouses** address structure and governance
5. **The lakehouse** model is the industry's current synthesis: open storage, ACID tables, multi-engine access

**Bottom line:** Understanding these patterns enables practitioners to see through vendor marketing to the actual architectural choices that matter.

---

## Related Links

### Parent Concepts

- [Data System Classification](data-system-classification.md) - Where Analytics Data Systems fit in the typology

### Deep Dives

- [The Three Forces](three-forces.md) - Volume/Velocity, Latency, Structure
- [Data Engineering Core Framework](data-engineering-core-framework.md) - Components, Lifecycle, Functions

### Related Lenses

- [Surface Analysis](surface-analysis.md) - Source and surface integration patterns
- [Business Analytics Patterns](business-analytics-patterns.md) - Common analytical patterns

### Citations

- [Reis & Housley (2022)](https://www.oreilly.com/library/view/fundamentals-of-data/9781098108298/) - *Fundamentals of Data Engineering*, O'Reilly Media
