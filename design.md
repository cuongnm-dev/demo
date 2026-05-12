# Vietnam Department of Taxation Taxpayer-Centered Tax Management Platform - Consolidated Design Package

**Date:** 2026-05-12\
**Audience:** Vietnam Department of Taxation business owners, enterprise architects, data architects, security/governance teams, delivery squads, test teams, and agentic AI implementation agents.\
**Scope:** A modern, future-proof, taxpayer-centered tax management platform covering registration, obligations, filing, assessment, tax accounting, payment, refund, debt, compliance, risk, audit, service, data, integration, security, migration, and AI-assisted implementation.

## Design north star

The platform shall make the tax system easier for taxpayers to understand and comply with, while giving DoT a stronger, data-driven, secure, auditable, and adaptable platform. The target model is not merely a replacement of legacy applications. It is a **tax administration platform** with clear system-of-record services, a data platform, an integration layer, taxpayer and officer experiences, rules-as-versioned-artifacts, and controlled AI support.

## Non-negotiable architecture decisions

| Decision | Required platform behavior |
|----------------|--------------------------------------------------------|
| Internal surrogate identity | All internal references use generated surrogate IDs. Tax IDs, national IDs, business registration numbers, invoice identifiers, bank references, and platform identifiers are external identifiers with privacy classification and lineage. |
| Accountable legal taxpayer | Individuals and companies/legal organizations are the default accountable legal taxpayers. Partnerships, trusts, branches, divisions, projects, funds, groups, payroll schemes, platform shops, and similar constructs are modeled as arrangements, scopes, relationships, or reporting/payment contexts unless Vietnam law explicitly assigns them independent taxpayer standing. |
| Obligation, assessment, compliance separation | Obligation determines whether something must be done or paid; assessment determines amount/credit/refund; compliance determines whether duties were met on time and what treatment follows. |
| Versioned rules | Obligation, assessment, due date, penalty, interest, refund, allocation, and compliance rules are versioned, effective-dated, auditable artifacts. Supersede rules; do not delete historical versions. |
| Life-event dispatch | Life events are immutable facts. A stable dispatcher chooses the applicable obligation/assessment rules based on the legally relevant event date and can replay historical events. |
| Prefill accountability | Prefill helps taxpayers, but a taxpayer or authorized declarer remains accountable for confirming, correcting, and signing declarations. |
| Taxpayer accounting before GL | Detailed taxpayer accounting is the operational source of balances. GL postings are generated one-to-one from immutable tax-accounting entries and may then be summarized for ERP/treasury. |
| Credit before cash refund | Refund credits are posted first. Cash release happens only after offset, risk, approval, and payment controls. |
| Data platform first | Build lakehouse/warehouse/ODS/graph capabilities immediately to support taxpayer 360, compliance, risk, portal facade, migration, and reconciliation before all new SOR services are complete. |
| Cohort migration | Prefer taxpayer/cohort-based migration with simulation and dual-run controls over tax-type-by-tax-type migration where feasible. |
| AI as controlled assistant | AI may draft, summarize, explain, test, classify, and recommend. Legally impactful decisions require governed rules, evidence, human accountability where required, technical gates that block AI-originated legal commands, and full auditability. |
| Vietnam data residency | Taxpayer master, ledger, case, notice, payment, e-invoice, document/evidence, AI-interaction, and audit data reside in Vietnamese data centres with in-country DR and tightly controlled legal exceptions. |
| Vendor-neutral procurement | Architecture specifies capabilities and benchmarks, not preferred products; product options are evaluated separately in `11a_technology_options_for_procurement.md`. |
| Quantified scale targets | Implementation and procurement use `01a_scale_and_performance_targets.md` for year-1/3/5 scale, latency, storage, and DR assumptions. |

## Recommended delivery sequence

1.  **Foundation data platform:** ingest legacy and partner data; create surrogate taxpayer identity; build taxpayer 360, account balance, obligation calendar, payment/refund/debt status, and data-quality dashboards.
2.  **Compliance/risk release:** deploy non-filing, non-payment, refund risk, fake-invoice/invoice-network, payroll mismatch, e-commerce/platform mismatch, and officer-integrity analytics.
3.  **Portal facade release:** expose consistent taxpayer read views and selected safe commands while hiding legacy/new coexistence.
4.  **Rules and obligation core:** implement obligation catalogue, life-event dispatcher, rule registry, filing calendar, and replay service.
5.  **Assessment and taxpayer ledger:** implement declaration intake, prefill data packs, assessment engine, immutable taxpayer accounting, payment advice, payment matching, refund/offset, and GL posting.
6.  **Debt, cases, disputes:** implement treatment orchestration, debt arrangements, enforcement workflows, objection/appeal/litigation lifecycle, and evidence management.
7.  **Cohort migration:** migrate complete taxpayers, not isolated tax types, after readiness scoring and dual-run simulation.
8.  **Scale and optimization:** expand cohorts, automate low-risk refunds/treatments, certify external software APIs, and continuously improve risk/tax-gap models.

## How implementation agents should use this package

Agents should not infer legal values. They should implement structural flexibility and create legal-rule placeholders where policy owners must supply official content. Every code change should reference a document section and `20b_traceability.md`, emit tests, update contract examples, and preserve the separation of party identity, legal taxpayer accountability, arrangements, obligations, assessment, compliance, and accounting. Agents should prefer append-only event/accounting design, deterministic rules, replayability, auditability, and data lineage over shortcuts that are hard to validate later.

# Executive Blueprint

## Vision

Vietnam should build a taxpayer-centered tax management platform that makes compliance easy when taxpayers want to comply, makes non-compliance visible when taxpayers try to avoid compliance, and makes administration efficient, explainable, secure, and resilient.

The target state is a national digital tax platform where taxpayers no longer experience tax as disconnected registrations, declarations, invoices, payments, notices, audits, and disputes. Instead, each taxpayer has a single trusted relationship with the Department of Taxation (DoT), visible through an account similar to a banking account: obligations, filing status, invoices, deductions, liabilities, payments, refunds, cases, messages, consent, and authorized representatives are shown in one place.

## Policy and modernization context

The design aligns to current Vietnamese and international directions:

- DoT was reorganized under Decision 381/QD-BTC in 2025, with a three-level operating structure from central to local administration and specialized capabilities such as large enterprise and e-commerce administration.
- Law on Tax Administration No. 108/2025/QH15 creates a new legal baseline, generally taking effect from 2026-07-01, with some business-household and individual-business provisions effective earlier.
- From 2025-07-01, personal identification numbers replace personal tax codes for individuals, households, business households, and dependents.
- Vietnam's Law on Data No. 60/2024/QH15 is effective from 2025-07-01 and creates a national data-governance context for digital data, the National Data Center, and data-related rights and obligations.
- Vietnam has already moved strongly toward e-invoicing and launched an e-invoice database analysis and management system in 2023.
- OECD Tax Administration 2025 shows that leading administrations are shifting toward self-service, e-filing, AI-enabled services, advanced compliance risk management, and digital transformation across taxpayer lifecycles.

## North-star outcomes

The platform should deliver outcomes in six dimensions.

### Taxpayer outcomes

- One taxpayer account across all tax types and channels.
- Pre-filled or no-touch returns wherever reliable third-party data exists.
- Context-aware guidance in Vietnamese and English, with accessible design for non-experts.
- Clear obligation calendar, filing countdowns, payment plans, refund status, notices, and appeal options.
- Secure delegation to tax agents, accountants, employers, payroll providers, and corporate officers.
- Digital-first but inclusive services, with assisted digital and local-office support for vulnerable or low-digital-literacy taxpayers.

### DoT operational outcomes

- One canonical taxpayer record and relationship graph.
- Consistent obligation, period, return, assessment, payment, refund, debt, notice, case, and audit model.
- Straight-through processing for low-risk taxpayers.
- Risk-tiered intervention for high-risk taxpayers.
- Audit trail from original declaration to amendment, assessment, payment, enforcement, dispute, and closure.
- Performance dashboards by office, segment, tax type, compliance behavior, revenue, arrears, and service quality.

### Policy outcomes

- Versioned, testable, explainable tax rules.
- Policy simulation before implementation.
- Fast configuration of rates, thresholds, forms, due dates, penalties, exemptions, risk indicators, and relief measures.
- Better visibility of revenue effects, compliance burden, equity, regional impact, sectoral risk, and digital-economy compliance.

### Data outcomes

- System of record for legal transactions.
- Operational data store for near-real-time current state.
- Analytical warehouse/lakehouse for historical analysis, compliance-risk modeling, forecasting, and public-finance reporting.
- Graph intelligence for relationships, beneficial ownership, family networks, nominee behavior, shell entities, platform sellers, and fraud rings.
- Metadata, lineage, quality, retention, and consent controls embedded from the start.

### AI outcomes

- AI improves service, productivity, and risk analysis without becoming the legal decision maker.
- Taxpayer-facing AI gives guidance with source traceability and disclaimers.
- Officer-facing AI summarizes cases, suggests next actions, drafts notices, explains legislation, and identifies missing evidence.
- Data/engineering AI agents generate service code, tests, migrations, rules, data-quality checks, and documentation under controlled patterns.
- Every AI output used for legal or enforcement action is reviewable, reproducible, logged, and attributable to a human decision owner.

### Resilience outcomes

- High availability for critical services: authentication, taxpayer account, filing, e-invoice ingestion, payment, officer casework, and data exchange.
- Disaster recovery across regions/data centers.
- Zero-trust security, least privilege, strong identity, immutable audit logs, encryption, and secure software supply chain.
- Progressive modernization path that can coexist with legacy systems while moving functions into the new platform safely.

## Guiding principles

1.  Taxpayer first, revenue protected. Service design must reduce burden, but never weaken evidence, auditability, or collection capability.
2.  Digital by default, assisted by design. Digital services should be primary, but non-digital exclusion must be explicitly managed.
3.  One taxpayer, many roles. A person may be an employee, business owner, dependent, director, shareholder, tax agent, landlord, e-commerce seller, or representative. The model must support multiple roles without duplicate identities.
4.  Obligations are explicit. Every tax obligation is created, versioned, assigned, suspended, ceased, and audited.
5.  Periods are first-class records. Filing, assessment, payment, refund, debt, interest, penalties, casework, and disputes should attach to obligation periods.
6.  Rules are data, not hidden code. Rates, thresholds, due dates, validation rules, penalty logic, and form schemas should be versioned and testable.
7.  Events connect the platform. Business events should drive workflow, ledgers, notices, risk scoring, analytics, and integration.
8.  The ledger is authoritative. Taxpayer balances should be derived from immutable postings with effective dates and legal dates.
9.  Risk drives friction. Low-risk taxpayers get straight-through service; higher risk triggers verification, education, audit, or enforcement.
10. AI assists, humans decide. AI can recommend and draft, but legal determinations require accountable human or legally authorized automated decision controls.
11. Privacy and security by design. Data minimization, purpose limitation, access control, retention, and monitoring must be designed into every domain.
12. Future-proof through modularity. The platform must add tax types, channels, jurisdictions, policies, and digital-economy business models without redesigning the core.

## Target platform at a glance

The platform should be delivered as a set of product domains rather than one application:

- Digital Identity and Access
- Taxpayer 360 and Master Data
- Registration and Lifecycle
- Obligation Management
- Filing, Returns, and Assessments
- E-Invoice and Transaction Data
- Withholding, Payroll, and Third-Party Reporting
- Payments, Treasury, and Reconciliation
- Taxpayer Account, Ledger, Revenue Accounting
- Refunds, Credits, and Offsets
- Notices, Communications, and Digital Mailbox
- Compliance Risk Management
- Audit, Investigation, and Case Management
- Debt Collection and Enforcement
- Objections, Appeals, Disputes, and Litigation Support
- Taxpayer Service, Contact Center, Knowledge, and Education
- Policy, Rules, Forms, and Simulation Workbench
- Data Platform, Analytics, AI, and Knowledge Graph
- Integration/API Marketplace and Developer Ecosystem
- Platform Operations, Security, Governance, and DevSecOps

## What makes the proposed design taxpayer-centered

A taxpayer-centered platform is not simply a public portal. It is an operating model where all internal and external capabilities are organized around the taxpayer's complete fiscal relationship with the state. The design therefore requires:

- a complete taxpayer profile, including roles, relationships, obligations, communication preferences, risk tier, service needs, and consent;
- a single obligation calendar showing what must be done, by when, why, and through which channel;
- contextual filing, where taxpayers start from known data rather than blank forms;
- explanation-first assessment, so taxpayers understand calculations, differences, penalties, and interest;
- proactive service: reminders, nudges, warnings, installment options, document checklists, and self-correction opportunities;
- consistent history: every interaction, notice, document, case, payment, and decision is visible according to role and permission;
- protected delegation: taxpayers can allow agents to act only within defined scopes, time periods, and tax types;
- lifecycle support: start business, grow, hire employees, trade online, cross thresholds, reorganize, suspend, cease, liquidate, inherit, or migrate.

## Strategic choices

### Choice A - Platform architecture rather than application replacement

The core tax system should be renovated as a platform with shared domains, APIs, event streams, ledgers, and data services. This reduces future replacement risk and supports multiple channels: taxpayer portal, officer portal, agent portal, mobile, call center, API marketplace, and embedded compliance in accounting/payroll systems.

### Choice B - Canonical data model with operational flexibility

The canonical model should be stable across tax types, but product domains may have optimized service stores. Legal records must be normalized and auditable; operational read models may be denormalized for speed; analytical models must preserve history.

### Choice C - Rules workbench as a core product

Vietnam's tax policy will continue changing. A rules workbench is therefore a first-class capability, not a utility. It should support rule authoring, simulation, automated tests, dual-run comparison, legal approval, publication, rollback, and version-specific explanations.

### Choice D - Embedded compliance as long-term direction

Singapore's IRAS API Marketplace, Australia's Single Touch Payroll, the UK's Making Tax Digital, and India's e-invoice APIs show that modern tax administrations move compliance closer to business systems. Vietnam should extend this idea through certified software providers, bank/payment integration, e-commerce-platform reporting, e-invoice APIs, and payroll/withholding data exchange.

### Choice E - Graph and AI as controlled accelerators

Graph analytics should reveal relationships that relational tables hide. AI should improve service and productivity, but must operate within controlled contexts, source-grounding, role permissions, privacy boundaries, and human review.

## Success metrics

The reform should be governed by a balanced scorecard.

| Dimension | Metrics |
|-----------------|-------------------------------------------------------|
| Voluntary compliance | On-time registration, on-time filing, on-time payment, self-correction rate, prefilled acceptance rate |
| Taxpayer service | Digital completion rate, first-contact resolution, average time to resolution, complaint rate, accessibility satisfaction |
| Revenue and debt | Net revenue collection, collectible debt, aged debt, payment-plan success, refund cycle time |
| Compliance risk | Risk model precision, high-risk case yield, false-positive rate, prevented revenue leakage, deterrence indicators |
| Operational efficiency | Straight-through processing rate, manual intervention rate, cases per officer, backlog, cycle time |
| Data quality | TIN/PIN match rate, duplicate taxpayer rate, address quality, invoice validation rate, reconciliation exception rate |
| Security and trust | Security incidents, unauthorized-access events, privacy incidents, audit-log coverage, model governance violations |
| Modernization delivery | Legacy decommission milestones, API adoption, system availability, deployment frequency, recovery time |

## Critical risks and mitigations

| Risk | Impact | Mitigation |
|-------------------|---------------------|--------------------------------|
| Attempting a big-bang replacement | Service disruption and reform failure | Strangler migration, coexistence layer, phased domains, dual-run ledgers |
| Weak master data | Duplicate taxpayers, wrong notices, failed analytics | Identity resolution, golden record stewardship, national ID/business registry integration |
| Hard-coded tax rules | Slow policy change and hidden defects | Versioned rule engine, rule tests, legal approval workflow |
| AI overreach | Trust loss, legal challenge, privacy breach | Human-in-the-loop, source grounding, model audit logs, red-team testing |
| Poor change management | Low adoption by officers and taxpayers | Product training, process redesign, assisted digital, operational champions |
| Integration sprawl | Fragile systems and security exposure | API gateway, canonical schemas, event standards, certification program |
| Cybersecurity incident | Revenue, trust, and national data risk | Zero trust, segmentation, SOC, encryption, least privilege, immutable logs |

## Minimum viable modernization path

The first nationally valuable release should not try to cover every advanced use case. It should establish the platform spine:

1.  Digital identity, role-based access, and delegation.
2.  Canonical taxpayer and obligation model.
3.  Period model and taxpayer account ledger.
4.  Return submission and assessment for priority tax types.
5.  Payment integration and reconciliation.
6.  Notices and digital mailbox.
7.  ODS current taxpayer view.
8.  Event bus and data lake ingestion.
9.  Basic compliance-risk scoring and case management.
10. Rules versioning and migration bridge to legacy systems.

Once the spine is reliable, domains can be added rapidly: e-commerce platform reporting, payroll/withholding, business household modernization, e-invoice advanced analytics, debt automation, dispute management, AI copilots, and API marketplace expansion.

# Scale and Performance Targets

## Design principle

The following are sizing targets for architecture, partitioning, non-functional tests, and procurement. They are not policy forecasts; programme leadership must validate and update them before procurement and before each release gate. Until validated, implementation teams must design for the year-5 target and performance-test at peak-day load.

## Taxpayer and account scale targets

| Metric | Year 1 target | Year 3 target | Year 5 target | Notes |
|---------------------|--------:|--------:|--------:|-------------------------|
| Registered individual taxpayers and dependents | 45 million | 65 million | 85 million | Includes persons with historical obligations or prefill data |
| Active individual taxpayers filing or receiving prefill | 12 million | 20 million | 30 million | PIT finalisation peak driver |
| Active enterprises/legal organisations | 1.0 million | 1.3 million | 1.6 million | Includes large, medium, small, and newly registered entities |
| Household / individual businesses | 3.5 million | 5.0 million | 7.0 million | Must support transition from presumptive to declaration-based regimes |
| Tax agents and authorised intermediaries | 25,000 | 40,000 | 60,000 | Includes delegated authority relationships |
| Operating divisions, branches, stores, sites | 5 million | 9 million | 14 million | Major VAT/payroll/local reporting driver |

## Transaction and concurrency targets

| Workload | Steady-state target | Peak target | Required design implication |
|-------------------|-------------:|--------------:|--------------------------|
| E-invoice ingestion | 80 million invoices/day | 250 million invoices/day | Partition by issuer, invoice date, tax authority area, and ingestion shard; dead-letter and replay are mandatory |
| E-invoice API burst | 5,000 events/sec | 25,000 events/sec for 4 hours | Back-pressure per issuer and national pool isolation |
| Portal concurrent users - monthly VAT due date | 150,000 | 750,000 | ODS facade and cache must absorb read spikes |
| Portal concurrent users - PIT finalisation peak | 300,000 | 1,500,000 | Filing submit path must degrade gracefully and never lose signed submissions |
| Filing submissions | 1,000/sec | 8,000/sec | Idempotent command gateway and append-only submission envelope |
| Payment receipts from banks/Treasury | 500 TPS | 5,000 TPS | Matching service must support suspense, replay, and duplicate detection |
| Taxpayer-360 ODS reads | 20,000 QPS | 120,000 QPS | ODS read model freshness and horizontal scale are mandatory |
| Officer search / case dashboard | 3,000 QPS | 20,000 QPS | Search index and security trimming required |

## Latency budgets

| User-visible operation | p95 | p99 | Hard rule |
|----------------------------|------:|------:|-------------------------------|
| Login/session validation | 500 ms | 1.5 s | No raw identifier in session token |
| Taxpayer-360 profile read | 700 ms | 2.0 s | May show freshness timestamp if a source is lagging |
| Obligation calendar read | 700 ms | 2.0 s | Must include source and rule version |
| Prefill pack retrieve | 2.0 s | 6.0 s | Large packs may return async-ready status |
| Filing submit accepted by command gateway | 1.5 s | 4.0 s | Returns durable receipt before downstream processing |
| Assessment calculation for common PIT/VAT case | 3.0 s | 10.0 s | Complex cases may be queued with receipt |
| Payment status query | 800 ms | 2.5 s | Must show reconciliation status |
| Refund query | 800 ms | 2.5 s | Must show offset/risk/approval state |
| Officer entity search | 1.2 s | 4.0 s | Security trimming is part of the budget |

## Storage growth planning targets

| Data area | Year 1 retained | Year 3 retained | Year 5 retained | Notes |
|---------------------|---------:|---------:|---------:|-----------------------|
| SOR legal records | 40 TB | 90 TB | 160 TB | Excludes document binaries |
| E-invoice raw and conformed lakehouse | 1.5 PB | 5 PB | 10 PB | Compression and partition pruning required |
| ODS read models | 20 TB | 45 TB | 80 TB | Rebuildable from SOR/events/lakehouse |
| Analytical warehouse/marts | 120 TB | 350 TB | 700 TB | Certified semantic marts only |
| Event store/outbox history | 80 TB | 250 TB | 500 TB | Retention policy by event class |
| Document/evidence store | 300 TB | 900 TB | 1.8 PB | WORM and legal hold capability |
| Graph analytics store | 20 TB | 80 TB | 200 TB | Vertices and edges from curated data only |

## Availability and DR targets

| Tier | Examples | Availability target | RPO | RTO |
|---------------|---------------------------|-----------:|---------:|--------:|
| Tier 0 national critical | identity, filing receipt, payment receipt, ledger posting, command gateway | 99.95% | \<= 5 minutes | \<= 1 hour |
| Tier 1 high criticality | portal read, ODS taxpayer 360, refund status, notice delivery | 99.9% | \<= 15 minutes | \<= 4 hours |
| Tier 2 operational | officer case workbench, warehouse marts, risk scoring | 99.5% | \<= 4 hours | \<= 24 hours |
| Tier 3 analytical / simulation | sandbox, model training, policy simulation | 99.0% | \<= 24 hours | \<= 72 hours |

DR for taxpayer master, ledger, case, notice, payment, e-invoice, and document evidence must remain inside Vietnamese territory unless a legally approved cross-border exchange is explicitly recorded.

## Performance-test gate

No release can enter production unless performance evidence shows at least 1.5x the relevant peak target for 2 continuous hours, with no data loss, no duplicate legal posting, and no breach of raw-identifier logging rules.

# Taxpayer-Centered Vision and Principles

**Status:** Consolidated design baseline for Vietnam Department of Taxation modernization.\
**Date:** 2026-05-12.\
**Purpose:** Provide implementation-ready guidance for business design, technical design, code generation, testing, migration, and governance using agentic AI-assisted delivery.

**Consolidation note:** Uses the revised v2 taxpayer-centered principles as the authoritative vision and vocabulary baseline.

------------------------------------------------------------------------

## Taxpayer-Centered Vision and Principles

### Vision

Vietnam Department of Taxation should operate a taxpayer-centered, data-driven, event-aware, rules-governed platform that makes compliance simpler for honest taxpayers and more difficult for intentional non-compliance.

The platform should provide:

- a single taxpayer account experience across individuals, companies, agents, representatives, and officers;
- clear obligations, due dates, payment references, refund status, and notices;
- prefilled returns and reports where reliable data exists, while preserving taxpayer accountability;
- consistent assessment and accounting based on versioned legal rules;
- real-time compliance tracking and risk-based intervention;
- privacy-preserving identifier management;
- deep analytics for e-invoice, payroll, platform economy, refund, debt, and connected-party risk;
- progressive migration away from fragmented legacy systems.

### Platform outcomes

| Outcome | Practical meaning |
|-------------------|-----------------------------------------------------|
| Taxpayer clarity | Every taxpayer can see what obligations exist, why they exist, which period they relate to, when action is due, and how to pay. |
| Legal defensibility | Every decision is traceable to taxpayer, obligation, period, event facts, rule version, declarer, and evidence. |
| Privacy protection | Private tax and identity numbers are not used as internal keys and are not exposed unnecessarily. |
| Operational agility | New obligations and assessment rules can be added without changing stable platform infrastructure. |
| Compliance effectiveness | The platform uses data, rules, models, and graph analysis to prioritize interventions. |
| Migration safety | New and legacy systems coexist behind canonical data and command facades. |
| AI implementability | Documents, schemas, tests, and backlogs are structured so coding agents can build components safely. |

### Legal and policy assumptions

The design is not legal advice. It provides a technology and data model that can be configured to Vietnam's enacted laws, decrees, circulars, and DoT policy decisions.

Important assumptions:

1.  Individuals and companies/legal organizations are the default accountable parties for income-tax obligations.
2.  Commercial constructs may carry VAT/reporting/withholding obligations where law requires, but legal accountability must resolve to one or more legal taxpayers.
3.  Some Vietnam-specific constructs may need special configuration. The model can accommodate future legal decisions by changing `arrangement_type`, `accountability_resolution_rule`, and obligation versions.
4.  Personal identifiers and tax identifiers are sensitive. They must be classified, masked, encrypted/tokenized, and separated from internal keys.
5.  The new Law on Tax Administration and Law on Data strengthen the need for digital, data-governed, auditable, privacy-aware administration.
6.  E-invoice, e-commerce, and digital-platform data should increasingly become life event or third-party fact sources, but prefill remains subject to taxpayer review.

### Architecture principles

#### Principle 1: Start from the taxpayer account

Every business capability answers one of these questions:

- Who is the accountable taxpayer?
- What obligation exists?
- What period does it cover?
- What facts determine it?
- What amount is assessed?
- What must the taxpayer do by when?
- What accounting entry resulted?
- What evidence supports the decision?

#### Principle 2: Keep legal accountability distinct from business context

A branch, project, trust, partnership, group, or platform account can be a context for filing, payment, reporting, or risk. It should not be the default target of income-tax pursuit.

#### Principle 3: Do not overload identifiers

A personal identity number, enterprise registration number, public invoice identifier, legacy tax code, portal user ID, payment reference, and internal key have different purposes. The platform keeps them separate.

#### Principle 4: Data platform first, SOR replacement progressive

The ODS/lakehouse/warehouse/graph layer can deliver value while the core SOR is still being built. This reduces migration risk and improves taxpayer experience early.

#### Principle 5: Rules are business assets

Obligation, assessment, compliance, penalty, interest, allocation, refund, and notice rules are versioned business assets with tests, approvals, simulation results, and audit trails.

#### Principle 6: Everything important is evented

Registrations, changes, life events, declarations, assessments, payments, offsets, refunds, notices, cases, decisions, rule execution, and migration state changes produce durable events.

#### Principle 7: Explain before enforcing

Taxpayers and officers should see why an obligation, amount, notice, refund hold, or case exists. Explanation is a product requirement, not an afterthought.

#### Principle 8: Machine assistance, human accountability

AI can prefill, summarize, detect risk, recommend treatment, draft notices, and find connections. Legal accountability remains with the taxpayer and authorized officers under governed workflow.

#### Principle 9: Reconciliation before cutover

No cohort goes live in the new SOR until identity, obligations, accounts, payments, refunds, open cases, notices, and balances are reconciled within approved tolerances.

### Target operating layers

| Layer | Capabilities |
|---------------------|---------------------------------------------------|
| Taxpayer experience | Portals, mobile, digital mailbox, payments, prefill, agents, representatives, support. |
| Core tax processing | registration, obligations, filing, assessment, accounting, payments, refunds, notices. |
| Compliance and enforcement | monitoring, risk, nudges, penalties, debt, audit, investigation, court/legal action. |
| Data and analytics | ODS, lakehouse, warehouse, feature store, graph, AI, quality, migration, policy analytics. |
| Platform governance | identity, access, privacy, audit, workflow, documents, rules, integration, observability. |

### North-star taxpayer journey

1.  A life event occurs: start work, register a company, issue invoices, hire employees, sell property, receive platform income, cross a turnover threshold, establish a branch, change representative, or stop business.
2.  Event facts are captured from taxpayer, third-party, or government sources.
3.  The obligation dispatcher determines whether a new obligation, reporting duty, or period requirement exists.
4.  The portal shows the obligation calendar and any missing information.
5.  Prefill packages are generated where reliable facts exist.
6.  The authorized declarer reviews, amends, supplements, and signs.
7.  Assessment engine calculates/accepts amounts and posts accounting instructions.
8.  Tax accounting creates entries and generates payment references.
9.  Payment matching, refunds, offsets, and GL integration occur.
10. Compliance engine tracks due dates and satisfaction.
11. Risk and graph models select only appropriate interventions.
12. Notices, service messages, or cases are created with evidence and explanation.
13. Data products feed policy evaluation and future prefill improvement.

# Business Capability and Operating Model

## Capability map overview

The platform should cover the complete tax administration lifecycle. The capability map below should be used as the master checklist for scope, product ownership, data ownership, and implementation planning.

    A. Strategy, policy, and governance
    B. Taxpayer identity and lifecycle
    C. Registration and obligations
    D. Filing, reporting, and assessment
    E. E-invoice, transaction, and third-party data
    F. Payments, accounting, refunds, and treasury
    G. Compliance risk, audit, investigation, and enforcement
    H. Debt management and collection
    I. Objections, appeals, dispute, litigation
    J. Taxpayer service and communication
    K. Analytics, forecasting, and performance management
    L. Platform, security, data, AI, and operations

## Taxpayer segmentation

The platform should support differentiated journeys and controls by segment. Segmentation should be rules-driven and historically tracked.

| Segment | Examples | Key needs | Key risks |
|-----------------|-----------------|--------------------|-------------------|
| Individuals | employees, dependents, landlords, investors, freelancers | PIN-based account, prefilled PIT, refunds, deductions, employer withholding | missing income, duplicate dependents, incorrect deductions |
| Business households | household businesses, individual businesses, micro-merchants | simple registration, threshold guidance, e-invoice/cash-register integration, education | under-reported revenue, threshold splitting, cash economy |
| Small and medium enterprises | domestic companies, partnerships, cooperatives | VAT/CIT filing, payroll withholding, payments, notices, agent support | late filing, invoice mismatch, debt accumulation |
| Large enterprises | major taxpayers, groups, banks, telecoms, energy, real estate | dedicated account team, complex rulings, transfer pricing, audit management, APIs | base erosion, transfer pricing, complex refund risk |
| Foreign contractors and non-resident digital suppliers | cross-border services, e-commerce suppliers | simplified registration, withholding/VAT support, platform reporting | under-registration, payment traceability, treaty issues |
| E-commerce sellers and platform participants | marketplace sellers, livestream sellers, delivery ecosystem | platform data prefill, turnover alerts, business transition guidance | undeclared income, multiple accounts, nominee sellers |
| Tax agents and representatives | licensed agents, accountants, payroll providers | client authority management, bulk lodgement, secure messaging | unauthorized actions, weak controls, mass filing errors |
| Employers and withholding agents | companies, government employers, payroll providers | payroll reporting, withholding reconciliation, employee prefill | non-remittance, misclassification, late reporting |
| Public agencies and data providers | business registry, social insurance, customs, banks, courts | secure data exchange, API standards, reconciliation | data mismatch, timeliness, legal basis |

## End-to-end taxpayer lifecycle

The platform must support the full lifecycle below.

1.  Discovery and education
    - Taxpayer searches or receives guidance about obligations.
    - Platform provides personalized journey: start business, hire employee, sell online, rent property, import goods, cease business.
2.  Identity proofing and account creation
    - Individual links account to personal identification number.
    - Organization links account to enterprise registration and legal representatives.
    - Foreign taxpayer uses approved digital identity or e-identification process.
3.  Registration
    - Taxpayer registers, or system creates registration from trusted source data.
    - Identity resolution detects duplicates and related records.
    - Registration captures addresses, contacts, business activities, bank accounts, representatives, beneficial ownership, and digital preferences.
4.  Obligation determination
    - Rules determine tax types, filing frequencies, effective dates, withholding duties, invoice duties, and reporting duties.
    - Officer or automated workflow confirms obligations where needed.
5.  Period generation
    - System creates obligation periods with due dates, legal deadlines, expected filings, expected payments, and penalty/interest rules.
6.  Transaction and third-party data collection
    - E-invoices, bank payments, payroll, platform data, customs data, and other reports are ingested.
    - Data is validated, matched, and made available for prefill and risk analysis.
7.  Filing and assessment
    - Taxpayer or agent files return, accepts prefilled return, or qualifies for no-return assessment where legally allowed.
    - System validates, calculates liability, posts assessment, and creates statement.
8.  Payment and reconciliation
    - Taxpayer pays through integrated channels.
    - Payment is matched to obligation/period, ledger is posted, revenue accounting is updated, and receipt is issued.
9.  Refund, credit, and offset
    - Overpayments or refundable credits are validated.
    - Low-risk refunds are processed quickly; high-risk refunds trigger verification.
    - Credits may be offset against debt according to law.
10. Communication

- Notices, reminders, warnings, decisions, account statements, payment plans, and case messages are delivered to digital mailbox and other approved channels.

11. Compliance monitoring

- System monitors missed obligations, invoice anomalies, payment gaps, platform revenue, related-party behavior, and risk indicators.
- Low-risk deviations trigger nudges; high-risk deviations trigger cases.

12. Audit, investigation, and correction

- Cases are scoped to tax type, period, issue, taxpayer, and related parties.
- Evidence, interviews, decisions, adjustments, penalties, and appeals are recorded.

13. Debt collection and enforcement

- Overdue liabilities enter debt workflow.
- System supports reminders, payment plans, offsets, bank-account enforcement, asset liens, insolvency, write-off, and legal escalation according to law.

14. Dispute and appeal

- Taxpayer can object to decisions.
- Case materials, timelines, statutory deadlines, decisions, settlements, and litigation documents are managed.

15. Lifecycle change or closure

- Taxpayer changes address, ownership, activity, tax agent, legal representative, business status, merger, split, death/inheritance, bankruptcy, or cessation.
- Obligations and periods are adjusted with audit trail.

## Detailed business capabilities

### A. Strategy, policy, and governance

| Capability | Description | Data objects | Outputs |
|----------------|-----------------------|--------------------|--------------|
| Tax policy modeling | Simulate revenue and compliance impacts of proposed policy changes | taxpayer segments, returns, invoices, economy indicators, rules | policy impact analysis |
| Rule authoring | Create and maintain rates, thresholds, deductions, due dates, penalties, validation | rule sets, legal references, test cases | approved executable rules |
| Form and schema management | Manage digital forms and data schemas by tax type/period | form schemas, field definitions, validations | published form versions |
| Guidance management | Publish official taxpayer guidance and officer procedures | legal content, FAQs, scenarios | knowledge base, chatbot corpus |
| Performance governance | Monitor revenue, service, compliance, staff productivity, risk programs | KPIs, targets, office hierarchy | executive dashboard |

### B. Taxpayer identity and lifecycle

| Capability | Description | Data objects | Outputs |
|----------------|------------------------|--------------------|-------------|
| Identity proofing | Verify person or organization identity using approved sources | identity credential, PIN, enterprise ID, representative evidence | verified identity |
| Golden taxpayer record | Resolve duplicates and maintain master record | taxpayer, alias, identifier, match confidence | taxpayer master |
| Role and relationship management | Track directors, shareholders, family, representatives, employers, dependents | relationship, role, effective dates | relationship graph |
| Address and contact management | Maintain physical, legal, correspondence, e-mail, mobile, digital mailbox | address, contact point, preference | current contact state |
| Lifecycle events | Capture creation, changes, suspension, cessation, death, merger, insolvency | lifecycle event | obligation updates |

### C. Registration and obligations

| Capability | Description | Data objects | Outputs |
|-----------------|---------------------|-------------------|-----------------|
| Tax registration | Register taxpayers and tax accounts | registration application, taxpayer, identifiers | TIN/PIN/account record |
| Obligation determination | Determine tax type and filing frequency | activity, segment, thresholds, rules | obligations |
| Period management | Generate filing/payment periods and due dates | obligation, period, calendar | period schedule |
| Tax agent authorization | Manage representative scopes | delegation, agent license, authority scope | authorized access |
| Business activity classification | Maintain activities and industry mapping | economic activity, sector code | risk and filing profile |

### D. Filing, reporting, and assessment

| Capability | Description | Data objects | Outputs |
|--------------|---------------------|--------------------|------------------|
| Return lodgement | Submit and validate returns | return, return line, attachment | accepted/rejected return |
| Prefill | Populate returns from trusted data | invoices, payroll, withholding, bank, customs | draft return |
| Assessment | Compute tax liability or credits | rule set, return data, assessment | ledger posting |
| Amendment | Correct previous returns | amended return, difference, reason | adjustment posting |
| Penalty and interest | Calculate administrative penalties and interest | due date, payment date, rules | penalty/interest posting |

### E. E-invoice, transaction, and third-party data

| Capability | Description | Data objects | Outputs |
|---------------|-----------------------|------------------|----------------|
| E-invoice ingestion | Receive and validate e-invoice data | invoice header, invoice line, signatures, seller, buyer | invoice repository |
| Cash-register invoices | Capture retail/cash-register generated invoices | sales stream, device, outlet | daily sales profile |
| Payroll and withholding | Receive employer withholding and employee income data | employer report, employee income, withholding | PIT prefill, employer reconciliation |
| Bank/payment data | Receive payment confirmations and selected fiscal data where legally allowed | payment instruction, receipt, bank report | reconciliation |
| Platform reporting | Receive e-commerce platform seller transactions | platform seller account, gross revenue, fees | turnover profile |
| Customs integration | Match import/export declarations to VAT, excise, CIT risk | customs declaration, duty/tax | trade risk profile |

### F. Payments, accounting, refunds, and treasury

| Capability | Description | Data objects | Outputs |
|--------------|-------------------------|---------------------|--------------|
| Payment initiation | Generate payable amount and payment reference | liability, payment request, QR/reference | payment instruction |
| Payment receipt | Record bank/Treasury confirmation | payment, receipt, channel | payment posting |
| Taxpayer ledger | Maintain account postings by obligation/period | posting, account, classification | balance, statement |
| Revenue accounting | Classify collections to budget/revenue codes | GL detail, treasury code | accounting reports |
| Refund processing | Determine eligibility and process refund | refund claim, verification, approval | refund payment |
| Credit and offset | Apply credits to debt or future obligations | credit, offset, priority rules | adjusted balances |

### G. Compliance risk, audit, investigation, and enforcement

| Capability | Description | Data objects | Outputs |
|---------------|----------------------------|----------------|---------------|
| Risk segmentation | Score taxpayers/obligations using indicators | risk features, risk score, model version | risk tier |
| Case selection | Select cases based on strategy and risk | risk event, campaign, case candidate | case creation |
| Audit casework | Scope, plan, execute, and close audits | case, scope, issue, evidence, action | audit decision |
| Investigation support | Handle serious fraud/evasion cases | investigation case, suspect network | enforcement referral |
| Compliance campaigns | Run targeted education/nudge/verification campaigns | campaign, cohort, message, outcome | compliance improvement |

### H. Debt management and collection

| Capability | Description | Data objects | Outputs |
|--------------|-----------------------|--------------------|----------------|
| Debt detection | Identify overdue liabilities | debt item, due date, balance | collection work item |
| Debt prioritization | Segment by age, amount, risk, collectability | debt score, taxpayer profile | collection strategy |
| Payment plan | Negotiate and monitor installment agreements | installment plan, schedule, breach | plan status |
| Enforcement | Apply legal enforcement actions | enforcement action, order, third party | collected debt or escalation |
| Write-off and relief | Manage legally permitted relief/write-off | write-off request, approval | accounting adjustment |

### I. Objections, appeals, dispute, litigation

| Capability | Description | Data objects | Outputs |
|---------------|------------------------|--------------------|---------------|
| Objection intake | Register taxpayer objection or complaint | objection, decision reference, grounds | dispute case |
| Review workflow | Assign reviewer, gather evidence, track deadlines | review task, evidence, decision | review result |
| Appeal/litigation | Support higher appeal and court workflow | appeal, court document, hearing | legal outcome |
| Settlement | Record negotiated outcomes where legally allowed | settlement agreement | adjusted assessment |

### J. Taxpayer service and communication

| Capability | Description | Data objects | Outputs |
|----------------|-----------------------|-----------------|-----------------|
| Digital mailbox | Secure delivery and read tracking | notice, message, receipt | communication record |
| Contact center | Manage calls, chats, visits, and service requests | interaction, ticket, transcript | resolution |
| Guidance and education | Provide official guidance and learning journeys | article, scenario, video, FAQ | taxpayer support |
| Appointment and queue | Book service appointments | appointment, office, queue | service event |
| Feedback and complaints | Capture satisfaction and complaints | complaint, feedback | service improvement |

### K. Analytics, forecasting, and performance management

| Capability | Description | Data objects | Outputs |
|--------------|--------------------|-----------------------|----------------|
| Revenue forecasting | Forecast collections by tax type/sector/region | historical revenue, macro indicators | forecast |
| Compliance gap analysis | Estimate underreporting and non-filing | returns, invoices, third-party data | tax gap indicators |
| Operational analytics | Monitor workloads and cycle times | case/return/refund/debt data | dashboards |
| Behavioral insights | Test nudges and service interventions | campaign, outcome, taxpayer segment | effectiveness analysis |
| Public reporting | Support transparency and aggregate reporting | aggregated metrics | public/statistical reports |

### L. Platform, security, data, AI, and operations

| Capability | Description | Data objects | Outputs |
|------------------|----------------------|------------------|--------------|
| Identity and access management | Manage users, roles, authorization, delegation | user, role, policy, token | secure access |
| API management | Expose and secure APIs | API product, client, credential, quota | developer integration |
| Event platform | Publish and consume business events | event, schema, topic | event-driven integration |
| Data governance | Manage catalog, lineage, quality, retention | metadata, data product, policy | trusted data |
| Responsible AI | Govern AI models and prompts | model card, prompt, evaluation, audit | controlled AI use |
| Observability and operations | Monitor logs, metrics, traces, incidents | telemetry, alert, incident | reliable service |

## Target operating model

### Product-domain ownership

Each product domain should have a named business owner, product manager, service owner, data owner, security owner, and operations lead.

| Domain | Business owner | Technical owner | Data owner | Key governance forum |
|-------------|-------------------|----------------|------------|-------------|
| Taxpayer Master | Registration/lifecycle leadership | Taxpayer platform team | Master data office | Identity and data quality board |
| Obligation and Period | Core processing leadership | Obligation team | Tax account data owner | Policy/rules board |
| Filing and Assessment | Tax-type process owners | Returns team | Return data owner | Filing governance board |
| Ledger and Payments | Accounting/revenue leadership | Ledger/payments team | Revenue accounting owner | Accounting controls board |
| Compliance Risk | Compliance leadership | Risk analytics team | Risk data owner | Risk model governance board |
| Audit Cases | Audit/investigation leadership | Case platform team | Case data owner | Case quality board |
| Debt | Debt management leadership | Collection platform team | Debt data owner | Collection governance board |
| Taxpayer Service | Service/channel leadership | Experience platform team | Interaction data owner | Service quality board |
| Rules Workbench | Policy/legal leadership | Rules platform team | Rules owner | Legal/policy rules board |
| Data Platform | Chief data office | Data platform team | Data stewards | Data governance council |
| AI Platform | AI governance lead | AI platform team | Model owners | Responsible AI board |

### Three lines of accountability

1.  Product line accountability: accountable for service outcomes and taxpayer/officer journeys.
2.  Control line accountability: legal, accounting, privacy, cybersecurity, records, internal audit, and risk controls.
3.  Technology line accountability: architecture, engineering, testing, operations, infrastructure, and DevSecOps.

### Central-local operating model

The platform must support central policy consistency and local operational execution.

- Central DoT owns policy configuration, national data, national risk models, common systems, and performance governance.
- Regional/local tax offices execute taxpayer service, casework, debt collection, verification, and local compliance programs.
- Specialized offices handle large enterprises, e-commerce, international taxation, digital platforms, and high-risk cases.
- The system should enforce common rules while allowing controlled workflow assignment, local office queues, local language templates, and regional risk overlays.

## Business process groups

### Registration and lifecycle

Core processes:

- Register individual taxpayer.
- Register household/business household.
- Register enterprise taxpayer from business registry.
- Register foreign contractor or digital supplier.
- Register tax agent and representative.
- Amend registration details.
- Merge duplicate records.
- Suspend, reactivate, or cease obligations.
- Close taxpayer account due to liquidation, death, merger, or migration.

Key controls:

- Identity proofing and duplicate detection.
- Legal representative verification.
- Address validation.
- Business activity classification.
- Beneficial ownership capture where legally required.
- Audit trail and evidence attachments.

### Obligation management

Core processes:

- Determine obligations from registration, activity, threshold, third-party data, or officer action.
- Generate tax periods and due dates.
- Update filing frequency.
- Apply exemptions or special regimes.
- Notify taxpayer of obligation changes.
- Monitor expected returns and payments.

Key controls:

- Rules traceability.
- Effective-date and transitional-rule handling.
- Officer approval for exceptions.
- Period-locking and reopening rules.

### Filing and assessment

Core processes:

- Create draft/pre-filled return.
- Validate filing data.
- Submit return.
- Calculate assessment.
- Post liability or credit.
- Process nil return.
- Process amended return.
- Process late filing and penalty.
- Generate filing receipt and account statement.

Key controls:

- Schema validation.
- Signature/authorization validation.
- Duplicate filing prevention.
- Idempotent submission.
- Amendment audit trail.
- Legal calculation explanation.

### E-invoice and transaction data

Core processes:

- Register invoice-issuing system/device.
- Issue or receive e-invoice data.
- Validate invoice identifiers, signatures, tax codes, dates, tax rates, line totals.
- Match seller/buyer and returns.
- Detect invoice cancellation/amendment.
- Analyze invoice chains and anomalies.
- Pre-fill VAT/CIT/PIT data.

Key controls:

- Real-time and batch ingestion.
- Non-repudiation and timestamping.
- Fraud indicators for fake invoices, circular trading, missing traders, abnormal refund claims.
- Data quality and reconciliation.

### Payments and ledger

Core processes:

- Generate payment references.
- Receive payment confirmation.
- Match payment to taxpayer/obligation/period.
- Allocate payment according to rules.
- Post payment to ledger.
- Reconcile with bank/Treasury.
- Generate receipt.
- Manage misallocated or unidentified payments.

Key controls:

- Unique payment reference.
- Bank/Treasury reconciliation.
- Segregation of duties for manual allocation.
- Immutable posting and reversal.

### Refunds and credits

Core processes:

- Identify refundable credit.
- Receive refund claim.
- Run refund risk checks.
- Request evidence if needed.
- Approve, offset, or reject refund.
- Send refund to Treasury/payment system.
- Notify taxpayer.

Key controls:

- Refund risk score.
- Mandatory offset against debts where applicable.
- Approval thresholds.
- Pre/post refund audit.
- Bank account validation.

### Compliance risk and audit

Core processes:

- Define compliance strategy and campaigns.
- Build risk rules and models.
- Generate case candidates.
- Approve case selection.
- Create audit scope.
- Gather evidence.
- Conduct audit actions.
- Calculate adjustments, penalties, and interest.
- Close case and update risk outcomes.

Key controls:

- Model governance.
- Explainable risk factors.
- Case selection approval.
- Evidence chain of custody.
- Officer conflict-of-interest check.
- Separation of audit and objection review.

### Debt collection

Core processes:

- Identify new debt.
- Send reminders and statements.
- Segment debt by collectability.
- Offer payment plan.
- Monitor plan compliance.
- Apply legal enforcement.
- Manage insolvency and write-off.
- Close debt case.

Key controls:

- Statutory notice timelines.
- Vulnerability and hardship consideration where policy allows.
- Enforcement approval.
- Write-off authority matrix.
- Accounting treatment.

### Disputes and appeals

Core processes:

- Register objection.
- Validate admissibility and deadlines.
- Assign independent reviewer.
- Collect case file and evidence.
- Decide, settle, uphold, vary, or cancel decision.
- Manage appeal/litigation.
- Post resulting adjustment.

Key controls:

- Deadline tracking.
- Independence controls.
- Legal privilege and restricted access.
- Complete case record.

### Taxpayer service

Core processes:

- Receive service request.
- Authenticate taxpayer or representative.
- Search taxpayer 360.
- Resolve question or escalate.
- Send official guidance or case response.
- Capture feedback.

Key controls:

- Identity verification.
- Reason-for-access logging.
- Consistent knowledge base.
- Service quality monitoring.

## Capability prioritization

### Foundation release

- Digital identity and delegation.
- Taxpayer master data.
- Registration and obligations.
- Periods and due dates.
- Returns and assessments for priority tax types.
- Payments and ledger.
- Notices and digital mailbox.
- ODS taxpayer 360.
- Initial rules workbench.

### Expansion release

- E-invoice deep integration.
- Payroll/withholding prefill.
- Refund risk workflow.
- Debt collection workflow.
- Compliance risk engine and graph.
- Audit case platform.
- Agent portal and bulk services.
- API marketplace pilot.

### Transformation release

- Embedded compliance with accounting/payroll/e-commerce software.
- Advanced AI copilots.
- Policy simulation workbench.
- Real-time compliance monitoring.
- Behavioral insights and automated nudge campaigns.
- Advanced revenue forecasting.
- Legacy system decommissioning.

## Business service catalog

Each capability should expose a defined business service. Examples:

| Service | Consumers | SLA priority | Primary SOR |
|-----------------|----------------------|----------------|------------------|
| Verify taxpayer identity | portals, officers, APIs | critical | Taxpayer Master |
| Register obligation | registration, officer, API | high | Obligation SOR |
| Generate periods | obligation service | high | Period SOR |
| Submit return | taxpayer portal, agent portal, software API | critical during due dates | Return SOR |
| Calculate assessment | return service, officer | critical | Rules/Assessment SOR |
| Post ledger transaction | assessment, payment, refund, case | critical | Ledger SOR |
| Match payment | bank/Treasury gateway | critical | Payment SOR |
| Issue notice | workflow, officer, rules | high | Notice SOR |
| Create case | risk engine, officer | high | Case SOR |
| Build AI context pack | case platform, service platform | medium/high | Data access service |
| Publish analytics data product | data platform | medium | Lakehouse/DWH |

## Operating KPIs by capability

| Capability | KPI examples |
|------------|------------------------------------------------------------|
| Registration | average registration time, duplicate rate, first-time-right rate, digital adoption |
| Obligation | obligation accuracy, period generation accuracy, overdue expected filings |
| Filing | e-filing rate, prefill acceptance, validation error rate, on-time filing |
| Payments | payment match rate, reconciliation exceptions, average posting latency |
| Refunds | cycle time, straight-through rate, post-refund adjustment rate |
| E-invoice | invoice validation rate, ingestion latency, match rate to returns, anomaly rate |
| Compliance | risk precision, yield, campaign conversion, audit cycle time |
| Debt | aged debt ratio, payment plan success, recovery rate, enforcement cycle time |
| Service | first-contact resolution, customer satisfaction, digital containment, complaint rate |
| Data | critical data element quality, lineage coverage, catalog coverage, policy compliance |

## Organization and staffing implications

The platform requires new or expanded capabilities in DoT:

- Product management for tax domains.
- Enterprise architecture and platform engineering.
- Data stewardship and data quality management.
- Rules engineering and legal-tech operations.
- API marketplace management and software-provider certification.
- AI governance, model risk management, and AI operations.
- Cybersecurity operations and privacy engineering.
- Behavioral insights and service design.
- Advanced analytics and graph science.
- Migration factory and legacy integration management.

## Policy and legal collaboration model

Policy owners, legal experts, business process owners, data owners, and engineers must work together through a controlled change lifecycle:

1.  Policy concept.
2.  Legal interpretation.
3.  Data availability assessment.
4.  Rule design.
5.  Form/schema design.
6.  Simulation with historical data.
7.  Operational impact assessment.
8.  Rule implementation.
9.  Automated tests and examples.
10. Legal sign-off.
11. Production publication.
12. Monitoring and defect handling.

## Business continuity requirements

The platform must be resilient for peak filing and payment periods.

Minimum requirements:

- National high-availability deployment for digital identity, filing, payments, ledgers, e-invoice ingestion, and officer workbench.
- Graceful degradation when non-critical services fail.
- Queue-based ingestion for high-volume e-invoice and API submissions.
- Offline-assisted processing for local offices during connectivity issues.
- Clear contingency rules for statutory deadlines if platform outage affects taxpayers.
- Disaster recovery exercises at least annually for critical services.

# Legal Entity, Identifier, and Arrangement Model

**Status:** Consolidated design baseline for Vietnam Department of Taxation modernization.\
**Date:** 2026-05-12.\
**Purpose:** Provide implementation-ready guidance for business design, technical design, code generation, testing, migration, and governance using agentic AI-assisted delivery.

**Consolidation note:** Uses the revised v2 model that resolves the core discussion point: legal taxpayers are separated from arrangements, groups, branches, divisions, and other commercial constructs.

------------------------------------------------------------------------

### Naming Convention Authority

This section is the canonical naming authority for implementation. When any document, schema, API, DDL, or data product uses a different term for the same concept, this table takes precedence.

| Concept | Concept class | Logical column | API/JSON field | SQL/DDL identifier | Lakehouse/warehouse object | Forbidden synonyms |
|-------|----------|-----------|-----------|-----------|--------------|----------|
| Accountable legal taxpayer | `LegalTaxpayer` | `legal_taxpayer_sk` | `legalTaxpayerId` | `LEGAL_TAXPAYER_SK` on table `LEGAL_TAXPAYER` | `conformed_legal_taxpayer`, `dim_legal_taxpayer` | `taxpayerId`, `partyId`, `mdm_taxpayer` as a substitute for legal taxpayer |
| External identifier | `ExternalIdentifier` | `external_identifier_sk` | `externalIdentifierId` | `EXTERNAL_IDENTIFIER_SK` on table `EXTERNAL_IDENTIFIER` | `conformed_external_identifier` | raw tax code as a join key |
| Tax arrangement | `TaxArrangement` | `tax_arrangement_sk` | `taxArrangementId` | `TAX_ARRANGEMENT_SK` on table `TAX_ARRANGEMENT` | `conformed_tax_arrangement`, `dim_tax_arrangement` | branch, group, shop, trust, or partnership used as a taxpayer unless law assigns taxpayer standing |
| Operating division | `OperatingDivision` | `division_sk` | `divisionId` | `DIVISION_SK` on table `OPERATING_DIVISION` | `conformed_operating_division`, `dim_operating_division` | `branch_taxpayer_id` |
| Obligation period | `ObligationPeriod` | `obligation_period_sk` | `obligationPeriodId` | `OBLIGATION_PERIOD_SK` on table `OBLIGATION_PERIOD` | `fact_obligation_period` | form period id as a taxpayer ledger key |
| Tax account entry | `TaxAccountEntry` | `tax_account_entry_sk` | `taxAccountEntryId` | `TAX_ACCOUNT_ENTRY_SK` on table `TAX_ACCOUNT_ENTRY` | `fact_tax_account_entry` | GL voucher id as operational balance key |

Rules for agents and implementers:

1.  PascalCase names are business concepts and class/entity names.
2.  `snake_case_sk` names are logical surrogate-key columns.
3.  camelCase names are API and JSON field names.
4.  UPPER_SNAKE names are SQL identifiers in the physical DDL catalogue.
5.  Lakehouse and warehouse tables use descriptive snake_case names beginning with `conformed_`, `dim_`, `fact_`, `bridge_`, or `xref_`.
6.  `mdm_taxpayer` is not a canonical table name in this package. Use `conformed_legal_taxpayer` or `LEGAL_TAXPAYER` according to layer.
7.  Raw tax code, personal ID, invoice number, or bank reference values must never be used as internal identifiers, cache keys, event keys, graph vertex IDs, or join keys outside an approved identifier-vault pattern.

## Legal Entity, Identifier, and Arrangement Model

### Purpose

The core model must be legally precise. Tax systems often fail when registration, identity, commercial structure, legal standing, invoicing identity, and accounting responsibility are mixed. This design separates them.

### Root party model

    LegalTaxpayer
      - IndividualTaxpayer
      - CompanyTaxpayer

    ContextObject
      - TaxArrangement
      - OperatingDivision
      - PaymentGroup
      - ReportingContext
      - DelegatedAuthority
      - Relationship

`LegalTaxpayer` is the aggregate root for income-tax pursuit, debt, enforcement, objection, appeal, and court action. Context objects are linked to taxpayers but are not the default legal root.

### LegalTaxpayer

| Attribute | Description |
|------------------------|------------------------------------------------|
| `legal_taxpayer_sk` | Immutable internal surrogate key. |
| `taxpayer_type_code` | `INDIVIDUAL` or `COMPANY`. |
| `registration_status_code` | proposed, verified, registered, suspended, closed, duplicate_review, migrated. |
| `legal_status_code` | active, deceased, dissolved, liquidating, struck_off, merged, under_administration, unknown. |
| `residency_status_code` | resident, non_resident, treaty_specific, unknown. |
| `primary_tax_office_sk` | Responsible office if needed. |
| `current_sor_code` | Legacy or new authoritative SOR during coexistence. |
| `data_confidence_score` | Master-data confidence. |
| `created_life_event_sk` | Event that created or first resolved the taxpayer. |
| `valid_from`, `valid_to` | Business valid time. |
| `recorded_from`, `recorded_to` | System transaction time. |

### IndividualTaxpayer

| Attribute | Description |
|-------------------------------|-----------------------------------------|
| `individual_taxpayer_sk` | Surrogate key. |
| `legal_taxpayer_sk` | Parent. |
| `birth_date_token` | Tokenized or encrypted date as permitted. |
| `death_date` | Date of death if known. |
| `identity_verification_level_code` | self_declared, population_verified, officer_verified, court_verified. |
| `individual_capacity_code` | adult, minor, dependent, executor_managed, guardian_managed, estate_context. |
| `citizenship_country_code` | Where required. |
| `personal_privacy_risk_code` | normal, sensitive, protected_person, high_risk. |

Personal identifiers must be external identifiers, not internal keys.

### CompanyTaxpayer

| Attribute | Description |
|----------------------------------|--------------------------------------|
| `company_taxpayer_sk` | Surrogate key. |
| `legal_taxpayer_sk` | Parent. |
| `legal_form_code` | enterprise, company, cooperative, organization, foreign_contractor, public_body, other. |
| `incorporation_date` | Formation date. |
| `dissolution_date` | Legal end date if applicable. |
| `industry_code` | Activity/industry code. |
| `accounting_year_end_month` | Fiscal/accounting year end if relevant. |
| `legal_representative_relationship_sk` | Current legal representative relationship. |
| `ultimate_parent_taxpayer_sk` | Convenience pointer only; relationship table remains authoritative. |

A company may have its own income-tax obligation, payroll reporting obligation, withholding obligation, invoice obligation, and VAT obligation. These are obligation records, not columns on the company.

### TaxArrangement

A `TaxArrangement` is a legally or commercially meaningful context that may carry filing, VAT, reporting, payment, or risk obligations.

Examples:

- partnership-like arrangement;
- trust-like arrangement;
- fund;
- joint venture;
- estate arrangement;
- construction project;
- platform seller account;
- payroll scheme;
- tax group;
- consolidated reporting arrangement;
- withholding arrangement.

| Attribute | Description |
|----------------------------------|--------------------------------------|
| `tax_arrangement_sk` | Surrogate key. |
| `arrangement_type_code` | trust_like, partnership_like, fund, joint_venture, project, estate, platform_account, payroll_scheme, tax_group, withholding_context. |
| `arrangement_status_code` | draft, active, suspended, closed, historical. |
| `public_reference_sk` | Optional public operational identifier. |
| `start_date`, `end_date` | Validity. |
| `primary_accountable_taxpayer_sk` | Optional default accountable legal taxpayer. |
| `accountability_resolution_rule_code` | How liability/pursuit resolves to legal taxpayers. |
| `vat_reporting_scope_flag` | Whether it can be VAT reporting context. |
| `income_tax_root_flag` | Default false; true only if law says arrangement is directly accountable. |
| `evidence_ref` | Source registration/contract/law/ruling. |

### ArrangementParticipant

| Attribute | Description |
|--------------------------|----------------------------------------------|
| `arrangement_participant_sk` | Surrogate key. |
| `tax_arrangement_sk` | Arrangement. |
| `legal_taxpayer_sk` | Participant legal taxpayer. |
| `participant_role_code` | trustee, partner, beneficiary, investor, operator, principal, agent, manager, employer, seller, nominee, member. |
| `liability_role_code` | liable, representative, reporting_only, payer_only, beneficiary, non_liable_participant. |
| `liability_share_percent` | Optional percentage. |
| `effective_from`, `effective_to` | Role period. |
| `source_confidence_score` | Evidence confidence. |

### Trust-like and partnership-like treatment

The design supports the expert's distinction:

- A trust-like or partnership-like arrangement may be a VAT/reporting context.
- It may have a public invoice or VAT-facing reference.
- It may have participants who are individuals or companies.
- It may require an authorized declarer.
- Income-tax accountability resolves to legal taxpayers unless Vietnam law says otherwise.

This approach keeps legal pursuit targeted to an accountable party while still allowing the administration of VAT, reporting, withholding, information exchange, and risk monitoring at arrangement level.

### OperatingDivision and branch scope

An `OperatingDivision` is a business unit, branch, store, factory, warehouse, project site, or regional office.

| Attribute | Description |
|------------------------|------------------------------------------------|
| `division_sk` | Surrogate key. |
| `owning_legal_taxpayer_sk` | Company or legal taxpayer owning the division. |
| `tax_arrangement_sk` | Optional arrangement context. |
| `division_type_code` | branch, store, factory, warehouse, project_site, representative_office, online_unit. |
| `location_sk` | Physical/digital location. |
| `active_from`, `active_to` | Validity. |
| `vat_scope_code` | none, branch_level, consolidated, mixed. |
| `payroll_scope_code` | none, local, consolidated. |
| `payment_scope_code` | none, local_payment, central_payment. |

A branch can file VAT while the company pays consolidated CIT. The obligation binds to the company taxpayer with division scope.

### Payment groups

A `PaymentGroup` allows one party to pay obligations for members, but payment authority is not automatically legal liability.

| Attribute | Description |
|--------------------------|----------------------------------------------|
| `payment_group_sk` | Surrogate key. |
| `group_type_code` | payment_group, fiscal_group, vat_group, parent_payment, fund_payment. |
| `lead_legal_taxpayer_sk` | Parent or nominated payer. |
| `start_date`, `end_date` | Validity. |
| `group_payment_allowed_flag` | Whether group payment is allowed. |
| `joint_liability_flag` | Whether law creates joint liability. |
| `allocation_rule_code` | percentage, obligation_specific, member_balance, manual, legal_share. |
| `approval_ref` | Legal/administrative approval evidence. |

#### PaymentGroupMember

| Attribute | Description |
|--------------------------|----------------------------------------------|
| `payment_group_member_sk` | Surrogate key. |
| `payment_group_sk` | Group. |
| `member_legal_taxpayer_sk` | Member. |
| `member_role_code` | parent, subsidiary, nominated_payer, beneficiary, branch_owner, fund_member. |
| `allocation_percent` | Optional. |
| `effective_from`, `effective_to` | Membership period. |

### Relationships

Relationships are facts. They are temporal, sourced, and can be legal, declared, externally reported, or inferred.

| Relationship type | Example use |
|--------------------------|------------------------------------------|
| employer/employee | payroll reports, PIT prefill, withholding compliance. |
| company/director | registration, risk, related-party analysis. |
| company/legal representative | portal signing and notice recipient. |
| beneficial owner/company | risk and enforcement context. |
| principal/agent | tax agent or platform operator. |
| payer/member | group payments. |
| division/company | branch obligations. |
| owner/property | property transaction obligations. |
| seller/platform | e-commerce reporting and compliance. |
| related-party | transfer pricing/risk analytics. |

### Identifier model

#### Identifier principles

- Identifiers from outside systems are not internal keys.
- Every external identifier has type, issuer, validity, verification status, sensitivity, and permitted-use rules.
- Sensitive identifiers are stored encrypted or tokenized; hash values support matching.
- Public identifiers and private identifiers are separated.
- Legacy identifiers remain for reconciliation but not for new core joins.

#### ExternalIdentifier

| Attribute | Description |
|--------------------------|----------------------------------------------|
| `external_identifier_sk` | Surrogate key. |
| `subject_type_code` | legal_taxpayer, arrangement, division, payment_group, declaration, payment, case. |
| `subject_sk` | Internal surrogate key. |
| `identifier_type_code` | personal_id, tax_code, enterprise_registration, public_vat_ref, public_invoice_ref, legacy_taxpayer_id, bank_ref, portal_user, certificate_serial. |
| `issuer_code` | Issuing authority/system. |
| `identifier_value_hash` | Hash for matching. |
| `identifier_value_encrypted` | Encrypted raw value where legal and necessary. |
| `masked_display_value` | Safe display. |
| `public_display_flag` | Whether public display is allowed. |
| `verification_status_code` | unverified, source_verified, officer_verified, disputed, expired. |
| `valid_from`, `valid_to` | Validity. |
| `classification_code` | public, internal, confidential, restricted, highly_restricted. |
| `permitted_use_json` | Allowed contexts. |

### ABN-style privacy pattern

Vietnam legislation may differ from Australia, but the platform should support a privacy-preserving pattern:

| Use | Public/private treatment |
|-------------------------|-----------------------------------------------|
| Invoice display | Use public operational reference where law permits. |
| VAT registration reference | Use public VAT/business reference where appropriate. |
| Personal tax identity | Keep private and masked. |
| Company protected tax identifier | Keep private unless law requires display. |
| Portal login | Use digital identity credential, not tax identifier as internal session key. |
| Bank payment | Use payment advice/reference tied to obligation + period. |
| Analytics/graph | Use surrogate keys and tokens, not raw identifiers. |

### Accountability resolver

The `AccountabilityResolver` is a service/rule component that determines who is legally accountable for a context.

Inputs:

- legal taxpayer;
- obligation version;
- arrangement participants;
- group membership;
- division scope;
- declared relationships;
- legal basis;
- period;
- life event facts;
- delegated authorities.

Outputs:

- accountable legal taxpayer(s);
- filing subject;
- payer;
- notice recipient;
- authorized declarer roles;
- liability allocation;
- enforcement route;
- explanation JSON.

### Delegated authority

| Attribute | Description |
|-------------------------|-----------------------------------------------|
| `delegated_authority_sk` | Surrogate key. |
| `grantor_legal_taxpayer_sk` | Taxpayer granting authority. |
| `authorized_actor_sk` | Individual, company, agent, representative. |
| `authority_type_code` | file, pay, view, amend, object, appeal, represent, group_pay. |
| `obligation_scope_json` | Covered obligations. |
| `period_scope_json` | Covered periods. |
| `start_date`, `end_date` | Validity. |
| `revoked_at` | Revocation timestamp. |
| `signature_policy_code` | Required signature strength. |
| `evidence_ref` | Power of attorney, registration, employment, certificate. |

### Entity implementation rules for agents

Coding agents must enforce:

1.  No table joins on raw business identifiers.
2.  No raw identifiers in URLs, cache keys, logs, message topics, graph IDs, or model features.
3.  All relationships are temporal.
4.  A context object cannot be pursued unless `AccountabilityResolver` returns a legal taxpayer target and legal basis.
5.  All public displays use `masked_display_value` or approved public reference.
6.  All APIs accept external identifiers only at boundaries and resolve them immediately to surrogate keys.

### Vietnam personal identifier and tax-code transition rules

The identifier model supports the transition in which personal identification numbers become the authoritative identifier for individuals, dependents, households, and household businesses while legacy personal tax codes remain evidence and reconciliation keys.

| Subject type | Authoritative external identifier from 2025-07-01 | Legacy identifier status | Matching and merge rule | Display rule |
|------------|--------------------|------------|------------------|-----------|
| Individual taxpayer | `personal_id` issued by the national population database authority | `tax_code` retained as historical external identifier | Match first by verified `personal_id` hash; if both records exist, merge into one `LegalTaxpayer` after evidence review and retain both identifiers with validity dates | Masked personal ID; tax code displayed only where legally required |
| Dependent | `personal_id` where available; temporary dependent reference only where not available | dependent tax code deprecated for new joins | Resolve to accountable individual or household relationship; do not create duplicate legal taxpayers | Masked display only |
| Household | household representative `personal_id` plus household/registration evidence | household tax code retained for historical filings | Household is an arrangement or accountable taxpayer only where law requires; otherwise model as `TaxArrangement` linked to accountable persons | Show public business reference where law requires |
| Business household / individual business | representative `personal_id` plus business household registration data | business household tax code retained for legacy liabilities and migration | Create `TaxArrangement` with participant and liability rules; migrate old balances to linked legal taxpayer/account arrangement | Public tax reference may be shown only if legally required |

Implementation rule: every identifier transition must create an `IdentifierTransitionDecision` audit record containing old identifier hash, new identifier hash, match confidence, evidence references, decision maker, decision date, and rollback path. Auto-merge requires confidence at or above 0.98 and no conflicting high-risk evidence; otherwise a manual merge case is required.

## Vietnam-Specific Tax Constructs

**Status:** Added to convert previously abstract arrangement placeholders into implementation-ready minimum models.

### Business household / individual business

Business households and individual businesses must be modelled explicitly because they can move between simplified, presumptive, and declaration-based regimes.

| Object | Grain | Required attributes |
|-------------------------|------------------|-----------------------------|
| `BusinessHouseholdArrangement` | one household/individual-business arrangement | `tax_arrangement_sk`, `representative_legal_taxpayer_sk`, `business_registration_ref`, `activity_code`, `location_sk`, `regime_code`, `regime_valid_from`, `regime_valid_to`, `threshold_band_code`, `declaration_required_flag`, `invoice_required_flag` |
| `HouseholdParticipant` | one person/entity role in the arrangement | `tax_arrangement_sk`, `legal_taxpayer_sk`, `participant_role_code`, `liability_role_code`, `effective_from`, `effective_to` |
| `RegimeTransitionDecision` | one decision to move regime | `transition_decision_sk`, `tax_arrangement_sk`, `from_regime_code`, `to_regime_code`, `trigger_event_sk`, `threshold_measure`, `effective_date`, `notice_ref`, `appeal_deadline_date` |

Minimum regime codes: `presumptive`, `simplified_declaration`, `full_declaration`, `temporary_suspended`, `closed`.

### Tax agents

Tax agents are licensed intermediaries with explicit authority scopes, suspension effects, and client-list reporting.

| Object | Grain | Required attributes |
|------------------------|-----------|--------------------------------------|
| `TaxAgentLicence` | one tax-agent licence version | `tax_agent_licence_sk`, `legal_taxpayer_sk`, `licence_number_hash`, `licence_status_code`, `licence_scope_code`, `valid_from`, `valid_to`, `suspension_reason_code`, `source_authority_ref` |
| `TaxAgentClientAuthority` | one client-scope authority | `delegation_sk`, `agent_legal_taxpayer_sk`, `client_legal_taxpayer_sk`, `authority_type_code`, `tax_type_scope_code`, `filing_period_scope`, `valid_from`, `valid_to`, `revocation_reason_code` |
| `TaxAgentClientListReport` | one periodic report | `report_sk`, `agent_legal_taxpayer_sk`, `report_period`, `submitted_at`, `client_count`, `exception_count`, `reconciliation_status_code` |

A suspended agent cannot file, pay, object, appeal, or view client data unless a transition grace rule is explicitly configured and approved.

### Foreign Contractor Tax

Foreign Contractor Tax must support withholding and direct-method flows, VAT/CIT split treatment, treaty evidence, and exchange-rate rules.

| Object | Grain | Required attributes |
|--------------------------|--------------|--------------------------------|
| `ForeignContractorArrangement` | one contractor contract/tax context | `tax_arrangement_sk`, `foreign_supplier_legal_taxpayer_sk`, `vietnam_payer_legal_taxpayer_sk`, `contract_ref_hash`, `method_code`, `treaty_claim_flag`, `currency_code`, `contract_start_date`, `contract_end_date` |
| `FCTComponentAssessment` | one VAT/CIT component per period/payment | `assessment_component_sk`, `tax_arrangement_sk`, `component_tax_type_code`, `taxable_base_amount`, `rate_rule_version`, `withheld_amount`, `declared_amount`, `currency_code`, `fx_rate_sk` |
| `TreatyEvidence` | one treaty claim evidence item | `treaty_evidence_sk`, `tax_arrangement_sk`, `residence_certificate_ref`, `beneficial_owner_evidence_ref`, `valid_from`, `valid_to`, `review_status_code` |

Minimum `method_code` values: `withholding`, `direct_declaration`, `hybrid`, `not_applicable_pending_review`.

### Registration fee, natural-resource tax, environmental-protection tax, and excise tax

These taxes must not be hidden under generic `other_tax` code paths. Each requires a tax-type configuration pack with taxable-object, valuation, exemption, and evidence models.

| Tax construct | Minimum taxable-object model | Minimum process model |
|----------------|--------------------------|-------------------------------|
| Registration fee | asset/transaction, owner, valuation basis, registration agency, exemption code | declare, validate asset evidence, assess, pay, reconcile with registration agency |
| Natural-resource tax | resource type, extraction location, production volume, royalty/price rule | declare volume/value, reconcile permits, assess, inspect high-risk extraction |
| Environmental-protection tax | taxable goods/quantity, producer/importer, rate band | import/domestic declaration, assess, reconcile customs/production evidence |
| Excise tax | excisable goods/service, production/import/sale quantity, rate band, exemption | declare, reconcile invoices/customs/production, assess, risk review |

### Resolved open-question mapping

The previous open question "Exact treatment" for business households is resolved as a model requirement: at minimum, the platform must support both presumptive and declaration-based regimes through effective-dated `regime_code` and `RegimeTransitionDecision`. Policy owners can configure thresholds and legal dates without changing the model.

## Vietnam Localisation and Administrative Geography Appendix

**Status:** Added to implement the priority recommendations dated 2026-05-12.

### Purpose

This appendix makes Vietnam-specific localisation requirements explicit so implementation agents do not treat address, language, collation, or identity-source rules as generic placeholders.

### Administrative geography model

The platform must model Vietnamese administrative units as effective-dated reference data. Administrative reorganisations, mergers, code changes, and boundary changes must never overwrite historical address evidence.

| Object | Grain | Required fields |
|--------------------------|------------|----------------------------------|
| ``` AdministrativeUnitVersio``n ``` | one unit code valid for a time range | `admin_unit_sk`, `admin_unit_code`, `admin_unit_level_code`, `official_name_vi`, `official_name_ascii`, `parent_admin_unit_sk`, `valid_from`, `valid_to`, `source_decision_ref`, `successor_admin_unit_sk` |
| `TaxpayerAddressVersion` | one address for one subject and purpose for a time range | `address_sk`, `subject_type_code`, `subject_sk`, `address_purpose_code`, `province_city_sk`, `district_county_sk`, `ward_commune_sk`, `street_name`, `house_number`, `address_line_text`, `geo_precision_code`, `valid_from`, `valid_to`, `evidence_ref` |
| `AddressResolutionEvent` | one address validation attempt | `address_resolution_event_sk`, `address_sk`, `resolution_status_code`, `normalised_address_text`, `matched_admin_unit_sks`, `confidence_score`, `source_system_code`, `resolved_at` |

Address levels must support at least province/city, district/county, ward/commune, street/hamlet, and house number. If national policy removes or changes a level, the model keeps the old level as historical evidence and maps it to successor units through `successor_admin_unit_sk`.

### Collation and text rules

1.  All systems must store Vietnamese text in Unicode.
2.  Databases must use a Vietnamese-aware ICU collation or an approved equivalent for search and sort. If the chosen database has no native Vietnamese collation, a normalized search column must be generated.
3.  Names are stored in both original script and normalized search form. Do not remove diacritics from the legal display name.
4.  Search must support exact, accent-insensitive, case-insensitive, and fuzzy modes with clear audit logging when a fuzzy match drives a case or merge decision.
5.  JSON and event payloads must be UTF-8.

### Language policy

| Communication type | Mandatory language | Optional language | Notes |
|-----------------|----------------|----------------|------------------------|
| Statutory notice | Vietnamese | English translation where policy allows | Vietnamese text is legally controlling unless a bilateral or statutory rule says otherwise |
| Portal help and explanations | Vietnamese | English and other languages as approved | Explain prefill and obligations in plain language |
| Officer workbench | Vietnamese | English technical labels where needed | Keep legal terms aligned to official wording |
| API error messages | Vietnamese code/message pair | English developer message | Machine-readable error code is authoritative for integration |

### National identity source of truth

The National Population Database integration is the source-of-truth verification path for individual identity where legally authorised. The tax platform stores verification assertions, hashes, tokens, and evidence references; it must not create uncontrolled copies of national identity source records.

Required fields for identity verification assertions:

| Field | Meaning |
|------------------------|------------------------------------------------|
| `identity_assertion_sk` | Surrogate key |
| `legal_taxpayer_sk` | Resolved taxpayer |
| `identifier_type_code` | `personal_id`, `legacy_tax_code`, `passport`, `temporary_ref` |
| `identifier_hash` | HMAC hash only |
| `source_authority_code` | Authorised source system |
| `verification_level_code` | none, self_asserted, document_checked, authoritative_match |
| `verification_result_code` | matched, mismatch, not_found, unavailable, manual_review |
| `verified_at` | Timestamp |
| `evidence_ref` | Audit evidence reference |

### Implementation acceptance checks

- Address history survives an administrative boundary change and can reproduce old notices exactly.
- Vietnamese names sort and search correctly in representative test data.
- No raw personal identifier appears in logs, cache keys, URLs, event topics, graph IDs, or analytics features.
- A statutory notice can be rendered in Vietnamese with optional English translation and immutable template/version evidence.

# Obligation, Assessment, and Compliance Model

## Why the separation matters

Tax administration has at least three legal/business questions:

1.  **Obligation**: must the taxpayer do or pay something?
2.  **Assessment**: how much is due, credited, accepted, amended, or refunded?
3.  **Compliance**: did the taxpayer do it by the required date, and what consequence follows?

A flexible system must separate these because each uses different facts, dates, rule versions, workflows, legal notices, and appeal rights.

## Obligation catalogue

### ObligationDefinition

| Attribute | Description |
|-----------------------------|-------------------------------------------|
| `obligation_definition_sk` | Surrogate key. |
| `obligation_code` | Stable code, e.g. `CIT_ANNUAL_DECL_PAY`, `VAT_PERIODIC_DECL_PAY`, `PAYROLL_REPORT`, `PIT_ANNUAL_DECL`, `EINVOICE_TRANSMIT`, `PLATFORM_SELLER_REPORT`. |
| `obligation_name` | Business name. |
| `obligation_category_code` | registration, declaration, payment, reporting, withholding, invoice, disclosure, information_report, respond_notice. |
| `tax_type_code` | CIT, PIT, VAT, withholding, fee, levy, none/report_only. |
| `default_accountable_party_type` | individual, company, either, arrangement_context_resolved. |
| `owner_department_code` | Policy/business owner. |
| `legal_basis_ref` | Law/decree/circular/regulation/policy. |
| `lifecycle_status_code` | draft, simulated, approved, active, superseded, retired. |

### ObligationVersion

| Attribute | Description |
|-----------------------------------|-------------------------------------|
| `obligation_version_sk` | Surrogate key. |
| `obligation_definition_sk` | Parent definition. |
| `version_no` | Sequential. |
| `legal_effective_from`, `legal_effective_to` | Legal validity for event/period. |
| `system_active_from`, `system_active_to` | System availability. |
| `trigger_event_type_list` | Life events that can trigger this obligation. |
| `eligibility_rule_ref` | Who must comply. |
| `period_generation_rule_ref` | How periods are created. |
| `frequency_code` | monthly, quarterly, annual, event, threshold, on_demand. |
| `due_date_rule_ref` | Filing/payment/reporting due dates. |
| `assessment_rule_ref` | Optional link to assessment rule. |
| `declaration_schema_ref` | Form/schema. |
| `prefill_policy_ref` | Prefill policy. |
| `payment_reference_policy_ref` | Payment reference rule. |
| `compliance_consequence_rule_ref` | Penalty/interest/notice rules. |
| `tests_ref` | Regression tests. |
| `approval_status_code` | draft, reviewed, approved, active, superseded. |

### TaxpayerObligation

| Attribute | Description |
|------------------------------------|------------------------------------|
| `taxpayer_obligation_sk` | Surrogate key. |
| `legal_taxpayer_sk` | Accountable taxpayer. |
| `obligation_version_sk` | Version that created/governs obligation. |
| `tax_arrangement_sk` | Optional context. |
| `division_sk` | Optional division scope. |
| `payment_group_sk` | Optional payment group context. |
| `obligation_start_date`, `obligation_end_date` | Legal period. |
| `status_code` | proposed, active, suspended, closed, under_review. |
| `source_life_event_sk` | Triggering life event. |
| `accountability_resolution_json` | Result from resolver. |

## ObligationPeriod

An `ObligationPeriod` is the recurring or event-based slice of an obligation.

| Attribute | Description |
|------------------------------|------------------------------------------|
| `obligation_period_sk` | Surrogate key. |
| `taxpayer_obligation_sk` | Parent obligation. |
| `period_type_code` | monthly, quarterly, annual, fiscal_year, event, threshold. |
| `period_start_date`, `period_end_date` | Legal period. |
| `period_label` | Human-readable label. |
| `declaration_due_date` | Filing/reporting due. |
| `payment_due_date` | Payment due. |
| `reporting_due_date` | Reporting due. |
| `period_status_code` | open, due, filed, paid, late, closed, under_dispute, amended. |
| `rule_selection_date` | Date used to select rule version. |

## Reporting vs payment obligations

| Obligation type | Example | Accountability |
|--------------------|-----------------------------|------------------------|
| Taxpayer payment obligation | Company pays CIT; individual pays PIT. | Legal taxpayer. |
| VAT declaration/payment | Company/branch/arrangement-context VAT filing. | Legal taxpayer plus possible division/arrangement scope. |
| Withholding obligation | Employer withholds/remits employee PIT. | Employer legal taxpayer; employee facts feed prefill/assessment. |
| Payroll reporting obligation | Company reports payroll. | Company legal taxpayer; report feeds employee obligations. |
| Platform reporting obligation | Platform reports sellers/gig workers. | Platform company taxpayer as reporter; sellers assessed separately. |
| Invoice obligation | Issue/transmit e-invoices. | Legal taxpayer or arrangement/division scope as configured. |
| Information response obligation | Respond to notice. | Notice recipient/legal taxpayer or representative. |

## Prefill and taxpayer accountability

Prefill helps taxpayers but does not shift legal responsibility. A prefilled form is only a draft or suggested declaration until reviewed and signed by an authorized declarer.

### PrefillDataPack

| Attribute | Description |
|-------------------------|-----------------------------------------------|
| `prefill_pack_sk` | Surrogate key. |
| `legal_taxpayer_sk` | Taxpayer. |
| `obligation_period_sk` | Period. |
| `form_schema_version` | Schema used. |
| `source_fact_refs_json` | E-invoice, payroll, bank, customs, prior filing, third-party report. |
| `field_confidence_json` | Field-level confidence. |
| `missing_fact_warning_json` | Warnings such as overseas income not known. |
| `generated_at` | Timestamp. |
| `prefill_status_code` | generated, viewed, used, superseded, expired. |

### DeclarationSubmission

| Attribute | Description |
|-------------------------|---------------------------------------------|
| `declaration_sk` | Surrogate key. |
| `legal_taxpayer_sk` | Accountable taxpayer. |
| `taxpayer_obligation_sk` | Obligation. |
| `obligation_period_sk` | Period. |
| `prefill_pack_sk` | Optional. |
| `submitted_payload_json` | Taxpayer-confirmed facts. |
| `taxpayer_adjustment_json` | Changes/additions against prefill. |
| `declarer_actor_sk` | Person/entity that signed. |
| `delegated_authority_sk` | Authority evidence. |
| `signature_ref` | Digital signature/confirmation. |
| `submitted_at` | Timestamp. |
| `acceptance_status_code` | received, accepted, rejected, under_review, amended. |

Required declaration UX:

- show prefilled sources;
- warn about missing facts;
- require review;
- record changes;
- require attestation;
- provide confirmation receipt;
- preserve the exact signed payload.

## Assessment model

Assessment calculates, accepts, amends, reverses, or credits amounts.

### AssessmentRequest

| Attribute | Description |
|------------------------|------------------------------------------------|
| `assessment_request_sk` | Surrogate key. |
| `trigger_type_code` | life_event, declaration, amendment, officer_action, court_decision, refund_review, audit_result. |
| `legal_taxpayer_sk` | Accountable taxpayer. |
| `taxpayer_obligation_sk` | Obligation. |
| `obligation_period_sk` | Period. |
| `declaration_sk` | Optional declaration. |
| `life_event_sk` | Optional event. |
| `facts_schema_ref` | Input schema. |
| `facts_payload_ref` | Facts document. |
| `rule_selection_date` | Date selecting assessment rule. |
| `requested_effective_date` | Legal/economic date. |
| `requested_posting_date` | Processing/posting date. |

### AssessmentRuleVersion

| Attribute | Description |
|---------------------------------|---------------------------------------|
| `assessment_rule_version_sk` | Surrogate key. |
| `assessment_rule_code` | Stable code. |
| `tax_type_code` | CIT, PIT, VAT, withholding, fee, penalty, interest. |
| `legal_effective_from`, `legal_effective_to` | Legal validity. |
| `system_active_from`, `system_active_to` | System validity. |
| `input_schema_ref` | Facts schema. |
| `output_schema_ref` | Result schema. |
| `rule_artifact_ref` | Rules, code, decision table, formula. |
| `special_case_rule_refs_json` | Subsidies, exemptions, remote area, treaty, incentive, loss carry-forward. |
| `tests_ref` | Test fixtures. |
| `approval_status_code` | Lifecycle. |

### AssessmentResult

| Attribute | Description |
|---------------------------|---------------------------------------|
| `assessment_result_sk` | Surrogate key. |
| `assessment_request_sk` | Request. |
| `assessment_rule_version_sk` | Rule used. |
| `taxable_base_amount` | Base. |
| `assessed_amount` | Liability or credit. |
| `credit_amount` | Credits. |
| `exemption_amount` | Exemption/subsidy. |
| `rationale_json` | Explanation and legal references. |
| `calculation_trace_json` | Formula steps. |
| `manual_review_required_flag` | Review need. |
| `accounting_instruction_json` | Entries to post. |
| `status_code` | proposed, accepted, posted, voided, disputed. |

## Compliance model

Compliance monitors whether obligations are satisfied and drives consequences.

### ComplianceRequirement

| Attribute | Description |
|-------------------------|-----------------------------------------------|
| `compliance_requirement_sk` | Surrogate key. |
| `legal_taxpayer_sk` | Taxpayer. |
| `taxpayer_obligation_sk` | Obligation. |
| `obligation_period_sk` | Period. |
| `requirement_type_code` | file, pay, report, issue_invoice, update_registration, respond_notice. |
| `due_date` | Due date. |
| `grace_date` | Optional. |
| `status_code` | open, satisfied, late, waived, extended, escalated, under_dispute. |
| `satisfied_event_sk` | Filing/payment/reporting event. |
| `late_days` | Derived. |
| `penalty_rule_ref` | Rule. |
| `interest_rule_ref` | Rule. |
| `notice_policy_ref` | Rule. |
| `case_policy_ref` | Escalation rule. |

### Compliance action types

- educational reminder;
- filing reminder;
- payment reminder;
- late filing notice;
- late payment notice;
- penalty/interest proposal;
- debt arrangement offer;
- payment plan;
- refund offset;
- officer review;
- audit case;
- investigation case;
- enforcement referral;
- court/legal action.

## Rule versioning lifecycle

    DRAFT -> TESTED -> SIMULATED -> LEGAL_REVIEWED -> APPROVED -> ACTIVE -> SUPERSEDED -> HISTORICAL_EXECUTABLE

Rules are added over time and superseded, not deleted. This is essential because a life event discovered today may legally belong to a prior year and must trigger the rule version that was valid then.

## Rule selection dates

| Scenario | Rule selection date |
|---------------------|---------------------------------------------------|
| Life event creates obligation | Life event effective date. |
| Periodic obligation | Period start or period end as defined by law. |
| Declaration assessment | Obligation period date, unless law uses filing date. |
| Amendment | Original assessment effective date for economic effect; current date for posting. |
| Penalty | Original due date and late period. |
| Interest | Outstanding balance effective dates. |
| Refund | Credit effective date and refund decision date. |
| Court decision | Effective date stated in decision. |

## Implementation boundaries

| Component | Owns | Must not own |
|---------------|-----------------------------------|-----------------------|
| Obligation catalogue | Obligation definitions and versions. | Assessment amounts. |
| Obligation dispatcher | Event-to-obligation decisions and period scheduling. | Final amount calculation. |
| Assessment engine | Amount calculation/acceptance/amendment. | Due-date compliance actions. |
| Compliance engine | Due-date monitoring and consequences. | Taxpayer master identity. |
| Tax accounting | Ledger entries and balances. | Rule interpretation beyond accounting instructions. |
| Portal | User experience and submissions. | Legal rule selection. |

## Acceptance mode fields for self-assessment

Each obligation version must declare whether submissions are accepted immediately or require pre-acceptance verification.

| Field | Purpose |
|---------------------------------------|---------------------------------|
| `acceptance_mode_code` | `accept_then_audit`, `pre_acceptance_verification`, `manual_review_required`, or `blocked_by_legal_validation` |
| `pre_acceptance_verification_required_flag` | statutory or policy trigger for verification before acceptance |
| `verification_rule_set_id` | rule set that decides evidence, officer queue, and deadline behaviour |
| `risk_suspicion_action_code` | allowed risk response: sample, hold, desk review, inspection, formal audit, or none |

This prevents agents from hard-coding a single universal self-assessment behaviour.

# Life Event Dispatcher, Rules, and Replay

## Purpose

The life event dispatcher is stable infrastructure. It receives immutable event facts, resolves parties, selects candidate obligation versions, creates or updates taxpayer obligations/periods/compliance requirements, and emits assessment requests where appropriate.

The dispatcher should change rarely. Tax obligations and assessment rules change often and are configured as governed rule artifacts.

## Life event examples

| Life event | Possible effect |
|----------------------------|--------------------------------------------|
| Individual starts employment | Payroll facts, PIT prefill, withholding relationship. |
| Individual receives foreign income | PIT obligation and missing-fact warning. |
| Individual sells property | Event-based PIT/capital gains/fee obligation. |
| Company incorporated | CIT, VAT, e-invoice, registration update obligations. |
| Company starts payroll | Payroll reporting and withholding obligations. |
| Company creates branch | Division-level VAT/payroll scope. |
| Turnover crosses threshold | VAT frequency or registration obligation. |
| E-invoice issued | VAT/output tax facts, buyer/seller graph edge. |
| Import/export transaction | Customs/VAT/excise facts. |
| Platform seller begins selling | Seller obligation discovery and platform reporting. |
| Representative changes | Delegated authority update and notice routing. |
| Payment received | Ledger payment matching and compliance satisfaction. |
| Refund claim submitted | Refund assessment/risk workflow. |
| Court decision issued | Assessment amendment or enforcement change. |

## LifeEventFact

| Attribute | Description |
|------------------------------|-------------------------------------|
| `life_event_sk` | Surrogate key. |
| `event_type_code` | Stable event type. |
| `event_effective_datetime` | Legal/economic time of event. |
| `event_observed_datetime` | When source observed it. |
| `event_received_datetime` | When tax platform received it. |
| `source_system_code` | Source. |
| `source_event_id` | Source event identifier. |
| `schema_ref` | JSON schema version. |
| `payload_json` | Immutable fact payload. |
| `subject_resolution_status_code` | resolved, ambiguous, unresolved, duplicate. |
| `legal_taxpayer_sk` | Resolved taxpayer if known. |
| `tax_arrangement_sk` | Optional arrangement context. |
| `division_sk` | Optional division context. |
| `evidence_ref` | Source evidence/document. |
| `payload_hash` | Tamper/evidence hash. |
| `supersedes_life_event_sk` | Correction chain. |

## Dispatcher algorithm

Pseudocode:

    on LifeEventFact received:
      validate schema
      classify sensitivity
      resolve subject identifiers to surrogate keys
      if unresolved or ambiguous:
          create data-quality exception
          stop high-impact action
      find candidate ObligationVersions where:
          event_type matches
          legal_effective_from <= event_effective_date < legal_effective_to
          system_active_from <= now < system_active_to OR historical executable
      for each candidate:
          run eligibility rule
          run accountability resolver
          if eligible:
              create or update TaxpayerObligation
              generate ObligationPeriods
              generate ComplianceRequirements
              generate PaymentAdvice placeholders if payment obligation
              emit AssessmentRequest if assessment rule is required
              emit Portal/ODS refresh event
      record dispatch decision, rule versions, explanations, and errors

## DispatchDecision

| Attribute | Description |
|------------------------------|------------------------------------|
| `dispatch_decision_sk` | Surrogate key. |
| `life_event_sk` | Input event. |
| `obligation_version_sk` | Candidate rule. |
| `eligibility_result_code` | eligible, not_eligible, manual_review, error. |
| `accountability_resolution_json` | Who is accountable and why. |
| `created_taxpayer_obligation_sk` | Output if created. |
| `created_period_count` | Number of periods. |
| `assessment_request_sk` | Output if emitted. |
| `explanation_json` | Rule trace. |
| `decision_at` | Timestamp. |

## Assessment trigger separation

The dispatcher may emit `AssessmentRequest`, but it does not calculate final tax. Assessment uses different facts and may require declaration, taxpayer confirmation, market value, exemption, subsidy, remote-area rule, audit results, or court decision.

## Replay requirements

Replay is needed for:

- late-arriving events;
- historical audits;
- legal amendments;
- migration validation;
- rule regression testing;
- disaster recovery;
- dispute evidence;
- recalculation after data correction.

Replay must:

1.  select the historical rule version valid at the event date;
2.  preserve original dispatch decisions;
3.  write a new replay run record;
4.  compare original vs replay output;
5.  require governance before taxpayer-impacting changes;
6.  never overwrite signed declarations or posted ledger entries.

## Rule artifact structure

Recommended rule package:

    rules/
      obligations/
        VAT_PERIODIC_DECL_PAY/
          v2026_07_01/
            obligation.yaml
            eligibility.jsonlogic
            period_generation.yaml
            due_dates.yaml
            tests/
            simulation_report.md
      assessments/
        CIT_ANNUAL_ASSESS/
          v2026_07_01/
            formula.yaml
            decision_tables/
            special_cases/
            tests/
      compliance/
        LATE_PAYMENT_INTEREST/
          v2026_07_01/
            rule.yaml
            tests/

### Required metadata

- rule code;
- semantic version;
- legal basis;
- legal effective dates;
- system active dates;
- owner;
- approver;
- input schema;
- output schema;
- test fixtures;
- simulation status;
- backward compatibility notes;
- known limitations;
- migration notes.

## Life event JSON design rules

- Use stable event type codes.
- Include source identifiers only under `external_identifiers`.
- Include event effective date and observed/received dates separately.
- Include actor, subject, and context separately.
- Include raw source reference and payload hash.
- Use schema versioning and compatibility tests.
- Never depend on raw identifier values as event keys.

## Example event flow: company opens a branch

1.  Business registration or taxpayer portal sends `COMPANY_BRANCH_CREATED` event.
2.  Identity service resolves company external identifier to `legal_taxpayer_sk`.
3.  Dispatcher finds obligation versions triggered by branch creation.
4.  `OperatingDivision` is created or updated.
5.  VAT branch-scope rule determines if division-level VAT declaration is required.
6.  Payroll rule determines whether local payroll reporting applies.
7.  CIT rule remains company-level consolidated unless law says otherwise.
8.  Portal obligation calendar updates.
9.  Compliance requirements are scheduled.
10. Data platform receives event for analytics and migration lineage.

## Example event flow: retroactive property sale discovered years later

1.  Land registry sends `PROPERTY_TRANSFER` event with effective date three years ago.
2.  Dispatcher selects obligation rule version valid on the transfer date.
3.  Assessment request selects assessment rule valid for that period.
4.  Accounting entry posts today but effective date relates to original legal period.
5.  Compliance engine determines late status according to historical due-date rules.
6.  Notice/case workflow applies current procedural policy while respecting historical tax rules.

## Governance controls

| Control | Requirement |
|-----------------|-------------------------------------------------------|
| Rule approval | Legal/policy owner approval before activation. |
| Test coverage | Unit, regression, boundary, historical, and negative tests. |
| Simulation | Historical impact simulation before production. |
| Separation of duties | Rule author cannot approve final activation alone. |
| Audit trail | Every rule execution stores rule version, input hash, output, and explanation. |
| Rollback | Supersede rule; do not delete. Disable only for new executions if needed. |
| Monitoring | Rule error rates, manual review rate, taxpayer impact volume. |

# Core Business Modules and Processes

## Purpose

This document is the implementation catalogue for the business modules. It combines the detailed v1 module design template with the revised v2 process flows. Each module should be owned by a product-domain squad and implemented behind stable APIs/events so that policy and process change can occur without destabilizing the whole platform.

## Module template for all squads

For every module, implementation agents must maintain:

- business purpose and accountable business owner;
- owned aggregate roots and read models;
- APIs, event topics, command handlers, and validation rules;
- rule artifacts and effective-date behavior;
- controls, audit events, and privacy classification;
- data products, lineage, quality checks, and reconciliation outputs;
- test suites for unit, contract, integration, replay, migration, security, and performance behavior;
- agent notes in `AGENT.md` explaining boundaries and anti-patterns.

## Detailed module catalogue

### Core Business Modules

### Module design template

Each module below is written in a form that can be used directly by implementation teams and AI agents. For every module, define:

- business purpose;
- primary users;
- key entities;
- workflows;
- APIs;
- events;
- rules;
- data products;
- controls;
- AI support opportunities;
- implementation notes.

### Digital identity, access, delegation, and consent

#### Purpose

Provide secure access for taxpayers, officers, agents, software providers, and partner systems. Support personal-ID-linked accounts, enterprise representatives, tax agents, delegated authorities, and system-to-system access.

#### Primary users

- individuals;
- business users;
- household business representatives;
- tax agents;
- DoT officers and supervisors;
- partner systems;
- certified software providers.

#### Key entities

- UserAccount;
- Credential;
- AuthenticationSession;
- TaxpayerUserLink;
- RoleAssignment;
- Delegation;
- Consent;
- AgentLicense;
- AccessPolicy;
- AccessDecision;
- PrivilegedAccessRequest;
- APIClientCredential.

#### Workflows

1.  Create or link personal taxpayer account.
2.  Link enterprise legal representative.
3.  Grant delegation to tax agent.
4.  Approve employee access within company account.
5.  Authenticate officer with MFA and device posture check.
6.  Officer accesses taxpayer record with reason code.
7.  Software provider obtains sandbox credentials.
8.  Certified software receives production API credentials.
9.  Revoke delegation or API credential.
10. Review privileged access and access anomalies.

#### APIs

- `POST /auth/link-taxpayer`
- `POST /delegations`
- `GET /delegations?taxpayerId=`
- `POST /delegations/{id}/revoke`
- `POST /access/decisions/evaluate`
- `POST /api-clients`
- `POST /api-clients/{id}/rotate-secret`

#### Events

- `UserLinkedToTaxpayer`
- `DelegationGranted`
- `DelegationRevoked`
- `OfficerAccessedTaxpayer`
- `PrivilegedAccessApproved`
- `APIClientCredentialIssued`
- `APIClientCredentialRevoked`

#### Controls

- MFA for officers and agents.
- Step-up authentication for sensitive taxpayer actions.
- Reason-for-access logging for officers.
- Scope-limited delegation by taxpayer, tax type, period, and action.
- Segregation of duties for high-risk actions.
- API client attestation and certification.
- Continuous access review.

#### AI support

- Explain permissions to taxpayers.
- Detect anomalous officer access.
- Summarize delegation history.
- Assist service desk with access issues.

### Taxpayer 360 and master data management

#### Purpose

Create a trusted, unified view of each taxpayer and related network.

#### Primary users

- registration officers;
- taxpayer service officers;
- compliance officers;
- debt officers;
- data stewards;
- taxpayers reviewing their own profile.

#### Key entities

Taxpayer, TaxpayerIdentifier, Address, ContactPoint, TaxpayerRole, TaxpayerRelationship, LifecycleEvent, MasterDataMatchCandidate, MergeRequest, DataQualityIssue.

#### Workflows

1.  Create taxpayer profile.
2.  Resolve identity against existing records.
3.  Add or verify identifier.
4.  Update address/contact.
5.  Add relationship/role.
6.  Merge duplicate taxpayers.
7.  Split incorrectly merged taxpayer.
8.  Create data-quality stewardship task.
9.  Publish taxpayer master update to domains.

#### APIs

- `GET /taxpayers/{id}/360`
- `POST /taxpayers/identity-resolution`
- `POST /taxpayers/{id}/identifiers`
- `POST /taxpayers/{id}/relationships`
- `POST /taxpayers/{id}/merge-requests`
- `GET /taxpayers/{id}/data-quality`

#### Events

- `TaxpayerCreated`
- `TaxpayerUpdated`
- `IdentifierVerified`
- `RelationshipCreated`
- `TaxpayerMerged`
- `TaxpayerSplit`
- `DataQualityIssueOpened`

#### Controls

- Master data stewardship for medium-confidence matches.
- Full audit of merges and splits.
- Restricted display of sensitive identifiers.
- Quality score for each taxpayer profile.
- Source priority rules for conflicting attributes.

#### AI support

- Suggest duplicate matches with explanation.
- Summarize taxpayer profile and recent changes.
- Suggest missing relationship data.
- Detect suspicious shared contacts/addresses.

### Registration and lifecycle

#### Purpose

Register taxpayers and manage changes from creation to cessation.

#### Key registration types

- individual;
- household/business household;
- domestic legal entity;
- branch/dependent unit;
- foreign contractor;
- foreign digital supplier;
- employer/withholding agent;
- tax agent;
- software provider;
- platform operator.

#### Workflows

1.  Start registration from portal, officer, API, or trusted source data.
2.  Validate identity and legal representative.
3.  Capture activities, locations, expected revenue, bank accounts, employees, e-invoice capability, and agent appointment.
4.  Run duplicate and risk checks.
5.  Determine obligations.
6.  Approve, reject, or request information.
7.  Generate taxpayer account and obligation periods.
8.  Issue registration confirmation and obligation calendar.
9.  Monitor first filing/payment and first invoice behavior.

#### Lifecycle change workflows

- change address;
- change representative;
- change business activity;
- add/remove branch;
- suspend operation;
- resume operation;
- cease obligation;
- liquidate/close;
- merger/split/reorganization;
- death/inheritance;
- foreign taxpayer exit;
- tax agent license change.

#### Rules

- Registration eligibility.
- Required evidence by taxpayer type.
- Obligation determination by activity and threshold.
- Tax office assignment.
- Effective date determination.
- Risk flags for suspicious registration.

#### AI support

- Guide taxpayers through registration.
- Explain required documents.
- Detect likely missing obligations.
- Summarize registration application for officers.

### Obligation, filing calendar, and period management

#### Purpose

Make all taxpayer duties explicit and visible.

#### Workflows

1.  Determine obligation from registration, law, third-party data, or officer action.
2.  Create obligation with regime and filing frequency.
3.  Generate periods and due dates.
4.  Publish obligation calendar to taxpayer.
5.  Monitor expected filings/payments.
6.  Update obligations when thresholds, activities, status, or laws change.
7.  Suspend or cease obligations.
8.  Reopen periods for amendments, audit, or dispute.

#### Business rules

- tax type applicability;
- filing frequency;
- due dates;
- extension rules;
- late filing detection;
- special periods;
- final returns at cessation;
- first-period and short-period rules.

#### Data products

- obligation current state;
- period calendar;
- expected filings;
- overdue obligations;
- obligation changes history.

#### Controls

- No return can be filed without a valid period unless an explicit exception exists.
- Periods cannot overlap incorrectly for an obligation.
- Changes must be effective-dated.
- Taxpayer must receive notice of obligation changes.

### Forms, filing, returns, and assessments

#### Purpose

Enable digital filing, validation, calculation, amendment, and assessment for all major taxes.

#### Tax types to support

- VAT;
- CIT;
- PIT;
- PIT withholding;
- CIT withholding/foreign contractor tax where applicable;
- excise/special consumption tax;
- natural resource tax;
- environmental protection tax/fees where administered;
- land/property related taxes and fees where applicable;
- business household simplified regimes;
- e-commerce/digital platform reporting;
- other taxes, fees, charges, and state budget revenues assigned to DoT.

#### Workflows

1.  Create return draft from obligation period and form schema.
2.  Prefill with e-invoice, payroll, withholding, platform, customs, previous period, and ledger data.
3.  Taxpayer reviews, adjusts, signs, and submits.
4.  System validates schema, arithmetic, thresholds, identity, authorization, duplicate, and risk checks.
5.  System calculates assessment using rule version applicable to period.
6.  Ledger receives assessment posting.
7.  Taxpayer receives receipt and account statement.
8.  Amendments create new return and adjustment postings.
9.  Officer assessments and audit adjustments follow supervised workflow.

#### Validation categories

- syntactic: schema, formats, mandatory fields;
- arithmetic: totals, rates, derived values;
- cross-field: consistency across fields;
- cross-period: carry-forward, prior period balances;
- cross-source: invoice/payroll/platform/customs match;
- authorization: filing user can act;
- legal: rule applicability;
- risk: anomalies needing warning or review.

#### Assessment explanation

Each assessment should produce a readable explanation:

- applicable law/rule references;
- input fields used;
- calculation steps;
- rates and thresholds;
- penalties/interest if any;
- differences from previous assessment;
- payment due date;
- objection/appeal rights where relevant.

#### AI support

- Explain form fields.
- Help taxpayer correct validation errors.
- Draft officer explanation of assessment differences.
- Generate rule test cases from form examples.

### E-invoice and transaction intelligence

#### Purpose

Use e-invoice and transaction data to reduce compliance burden and improve risk detection.

#### Workflows

1.  Onboard invoice issuer/software/device.
2.  Receive invoice data in real time or near real time.
3.  Validate digital signature, seller, buyer, tax rates, totals, status, and schema.
4.  Store invoice header and line details.
5.  Match invoice to taxpayer obligations and return periods.
6.  Detect amendments, replacements, cancellations, and invalid invoices.
7.  Produce taxpayer invoice dashboard and VAT/CIT/PIT prefill.
8.  Run anomaly detection and fraud analytics.
9.  Provide certified API access to taxpayers/software for authorized views.

#### Risk scenarios

- missing seller registration;
- invoice issued after cessation;
- buyer/seller mismatch;
- abnormal cancellation/replacement rates;
- circular invoice chains;
- fake input VAT claims;
- sudden revenue drop despite invoice volume;
- split transactions to remain below thresholds;
- platform sellers with inconsistent invoices;
- cash-register device anomalies.

#### Data controls

- invoice data lineage and status history;
- non-repudiation evidence;
- chain-of-custody for suspicious invoices;
- high-volume partitioning by date, tax office, taxpayer, and invoice type;
- retention according to legal records policy.

### Withholding, payroll, and third-party reporting

#### Purpose

Capture income and withholding data from employers, withholding agents, and other payers to prefill individual tax accounts and reconcile remittances.

#### Workflows

1.  Register employer/withholding obligation.
2.  Employer submits payroll/withholding report through portal, API, or certified payroll software.
3.  Validate employee identifiers and amounts.
4.  Match withholding report to employer payment.
5.  Prefill employee PIT account.
6.  Detect employer non-remittance, late remittance, employee mismatch, duplicate dependents, and income inconsistencies.
7.  Issue reminders or create compliance cases.

#### Data products

- employee annual income and withholding;
- employer withholding reconciliation;
- unmatched employee records;
- withholding arrears;
- PIT prefill dataset.

#### AI support

- Explain payroll validation errors.
- Help employers correct employee identifier issues.
- Assist officers with employer reconciliation cases.

### Payments, taxpayer ledger, and revenue accounting

#### Purpose

Provide a trustworthy taxpayer account that reflects all liabilities, payments, credits, penalties, interest, refunds, offsets, and adjustments.

#### Workflows

1.  Generate payment request with unique payment reference.
2.  Taxpayer pays through bank, payment intermediary, Treasury, portal, or other approved channel.
3.  Payment confirmation arrives.
4.  System matches payment to taxpayer, obligation, period, and liability.
5.  Allocation rules apply payment to debts/liabilities.
6.  Ledger posting is created.
7.  Revenue accounting entry is generated.
8.  Reconciliation with bank/Treasury is performed.
9.  Exceptions create work items.

#### Allocation rules

Allocation should be configurable by law and policy. It may consider:

- taxpayer instruction;
- oldest debt first;
- principal before penalty/interest or other legally specified order;
- period specificity;
- tax type specificity;
- enforcement restrictions;
- offset priority.

#### Ledger views

- taxpayer statement;
- obligation balance;
- period balance;
- debt balance;
- unapplied payment;
- credit balance;
- pending refund;
- disputed amount;
- under-audit amount.

#### Controls

- All ledger postings must have a source event and source document.
- Manual allocations require authority and reason.
- Reversals must link to original posting.
- Materialized balances are reconciled daily to posting detail.
- Treasury reconciliation exceptions are tracked to closure.

### Refunds, credits, and offsets

#### Purpose

Process legitimate refunds quickly while preventing fraudulent or erroneous refunds.

#### Workflows

1.  Identify credit or receive refund claim.
2.  Validate bank account and taxpayer status.
3.  Check outstanding debts and offset rules.
4.  Run refund risk scoring.
5.  Low-risk refund proceeds to approval/payment.
6.  Medium/high-risk refund enters verification.
7.  Officer requests evidence or starts audit if needed.
8.  Refund approved, partially approved, offset, rejected, or deferred.
9.  Ledger and Treasury records update.
10. Taxpayer receives decision with explanation and appeal rights.

#### Risk indicators

- newly registered taxpayer with large refund;
- invoices from high-risk sellers;
- mismatch with customs/export data;
- abnormal input VAT ratio;
- high cancellation/replacement invoice rate;
- bank account mismatch;
- related-party circular transactions;
- repeated refund amendments.

#### Controls

- Approval thresholds by amount/risk.
- Segregation of duties for high-value refunds.
- Automated offset rules.
- Post-refund audit sampling.
- Full evidence retention.

### Notices, digital mailbox, and communication

#### Purpose

Deliver legally valid, clear, trackable communications across digital and assisted channels.

#### Notice types

- registration confirmation;
- obligation notice;
- filing reminder;
- late filing notice;
- assessment notice;
- payment reminder;
- penalty/interest notice;
- refund decision;
- information request;
- audit notice;
- debt collection notice;
- enforcement notice;
- dispute decision;
- general education/nudge.

#### Workflows

1.  Event or officer triggers notice.
2.  Template is selected by tax type, period, language, channel, taxpayer segment, and legal status.
3.  Data fields are merged.
4.  Notice is generated and stored.
5.  Delivery is attempted through digital mailbox and approved backup channels.
6.  Read/delivery receipts are recorded.
7.  Follow-up deadlines and tasks are created.

#### Controls

- Template versioning and legal approval.
- Plain-language review.
- Delivery proof and read tracking.
- Accessibility compliance.
- Multi-language consistency.
- No sensitive data leakage in notification previews.

#### AI support

- Draft plain-language summaries.
- Translate approved templates with human/legal validation.
- Summarize taxpayer responses.
- Suggest next action based on notice response.

### Compliance risk management

#### Purpose

Move from reactive audits to proactive, risk-based compliance management.

#### Components

- compliance strategy and risk register;
- risk indicators and rules;
- statistical/ML models;
- graph analytics;
- campaign manager;
- case selection workflow;
- risk outcome feedback loop;
- model governance and monitoring.

#### Risk domains

- non-registration;
- non-filing;
- late payment;
- underreported sales;
- inflated expenses;
- invoice fraud;
- refund fraud;
- withholding non-remittance;
- transfer pricing/base erosion;
- e-commerce/platform income;
- business household threshold avoidance;
- related-party transactions;
- debt collectability;
- tax agent quality risk;
- software-provider/reporting quality.

#### Workflows

1.  Define compliance risk program.
2.  Select data sources and risk features.
3.  Run risk model/rules.
4.  Rank and segment taxpayers.
5.  Select treatment: education, nudge, reminder, verification, audit, enforcement.
6.  Create campaign or case.
7.  Monitor outcome and update model feedback.

#### Controls

- Model approvals.
- Explainability and feature documentation.
- Bias/fairness review where relevant.
- Drift monitoring.
- Human review of high-impact decisions.
- Appeals and complaint handling.

### Audit, investigation, and evidence case management

#### Purpose

Support legally robust, efficient, and intelligent casework.

#### Workflows

1.  Create case from risk engine, officer referral, refund hold, complaint, or external agency.
2.  Define case scope: taxpayer, tax type, obligation, period, issue, related parties.
3.  Build evidence plan.
4.  Gather data from returns, invoices, ledger, bank/payment, payroll, customs, documents, graph, third-party sources.
5.  Conduct actions: information request, interview, site visit, document review, related-party analysis.
6.  Record findings.
7.  Calculate proposed adjustment, penalty, interest.
8.  Send draft/notice to taxpayer where required.
9.  Receive response and revise if needed.
10. Issue decision.
11. Post adjustment.
12. Close case and feed outcomes to risk engine.

#### AI support

- Build case summary.
- Generate issue timeline.
- Identify missing evidence.
- Explain invoice anomalies.
- Map related-party network.
- Draft information request or notice.
- Compare taxpayer response to evidence.
- Create case closure summary.

#### Controls

- Evidence chain of custody.
- Scope control and in-scope data limitation.
- Supervisor approval for high-impact actions.
- Conflict-of-interest checks.
- Legal deadlines.
- Human review of AI-generated content.

### Debt collection and enforcement

#### Purpose

Recover overdue tax efficiently, fairly, and legally.

#### Workflows

1.  Debt item created from unpaid liability after due date.
2.  Debt segmented by amount, age, risk, history, collectability, vulnerability, legal status.
3.  Soft reminder and self-service payment options.
4.  Payment plan offer if eligible.
5.  Escalation to officer queue.
6.  Enforcement notice if conditions are met.
7.  Legal enforcement action according to law.
8.  Write-off/relief/insolvency handling where applicable.
9.  Closure and accounting.

#### Controls

- Statutory notice compliance.
- Vulnerable taxpayer handling.
- Payment-plan authority and monitoring.
- Enforcement approval matrix.
- Debt ageing and collectability reporting.
- Separation between debt write-off and collection staff.

#### AI support

- Summarize debt history.
- Suggest collection treatment.
- Draft payment-plan communication.
- Detect taxpayers at risk of default.

### Objections, appeals, and litigation

#### Purpose

Provide transparent and independent review of tax decisions.

#### Workflows

1.  Taxpayer files objection through portal, agent, or office.
2.  System validates deadline, decision reference, taxpayer authorization, and required grounds.
3.  Reviewer is assigned independent of original decision where required.
4.  Case file is assembled from notices, assessment, ledger, audit evidence, taxpayer submissions.
5.  Reviewer requests additional information if needed.
6.  Decision is drafted and approved.
7.  Assessment/ledger adjusted if outcome changes.
8.  Appeal/litigation tracked if taxpayer escalates.

#### Controls

- Deadline tracking.
- Legal privilege access restrictions.
- Independent reviewer control.
- Complete record of reasons.
- Audit trail of communications.

#### AI support

- Summarize disputed issues.
- Generate chronology.
- Compare assessment reasoning and taxpayer grounds.
- Draft non-binding review memo for human review.

### Taxpayer service, education, and behavioral nudges

#### Purpose

Improve voluntary compliance by providing proactive, personalized, accessible support.

#### Channels

- portal;
- mobile;
- chat;
- call center;
- local office;
- digital mailbox;
- email/SMS/push where permitted;
- social/education campaigns;
- API-integrated software messages.

#### Workflows

- taxpayer asks a question;
- chatbot or search provides official answer;
- unresolved issue becomes service request;
- officer handles request with taxpayer 360 context;
- reminders/nudges are sent for upcoming or missed obligations;
- education journeys guide business changes such as hiring staff or crossing thresholds;
- feedback is captured and used to improve guidance.

#### Nudge examples

- upcoming due date;
- missing invoice data;
- revenue approaching threshold;
- unusual deduction compared to similar taxpayers;
- payment plan breach warning;
- first-time business education;
- reminder to update representative/contact details.

#### Controls

- Official guidance source control.
- Avoid using sensitive risk labels in taxpayer nudges.
- Ensure messages are clear, fair, and not misleading.
- Measure effectiveness and unintended consequences.

### Policy, rules, forms, and simulation workbench

#### Purpose

Allow rapid but controlled implementation of legal and policy changes.

#### Workflows

1.  Create legal reference.
2.  Draft rule set and form schema.
3.  Build test cases.
4.  Run validation against synthetic and historical data.
5.  Compare with previous rule version.
6.  Simulate revenue/compliance impact.
7.  Obtain legal and business approval.
8.  Publish to sandbox.
9.  Publish to production by effective date.
10. Monitor errors, taxpayer questions, and operational impacts.

#### Artifacts

- legal reference;
- rule set;
- form schema;
- validation rules;
- calculation formula;
- guidance text;
- test examples;
- impact analysis;
- approval record;
- deployment package.

#### Controls

- Four-eyes approval for production rules.
- Immutable version history.
- Automated regression testing.
- Rollback and emergency patch process.
- Legal traceability.

### Document, evidence, and records management

#### Purpose

Store, retrieve, secure, and preserve records needed for tax administration and legal proof.

#### Document types

- registration evidence;
- return attachments;
- e-invoice files/signatures;
- payment receipts;
- notices;
- taxpayer correspondence;
- audit evidence;
- decision documents;
- dispute submissions;
- court documents;
- AI-generated narratives and review records;
- system-generated statements.

#### Controls

- document classification;
- retention schedule;
- legal hold;
- encryption;
- malware scanning;
- chain of custody;
- immutable hash;
- access log;
- redaction support;
- versioning.

### API marketplace and embedded compliance

#### Purpose

Move compliance closer to business operations by allowing certified software, payroll, banks, and platforms to integrate securely.

#### API product families

- identity and authorization;
- taxpayer profile read/update with consent;
- registration and obligation inquiry;
- return filing;
- e-invoice issuance/reporting;
- payroll/withholding reporting;
- payment initiation/status;
- notice retrieval;
- agent client management;
- software certification tests;
- sandbox data generation.

#### Certification workflow

1.  Provider registers.
2.  Provider accepts terms and security requirements.
3.  Provider gets sandbox access.
4.  Provider implements APIs.
5.  Provider runs conformance suite.
6.  DoT reviews security and functional results.
7.  Production credentials issued.
8.  Provider is monitored.
9.  Credentials can be suspended or revoked.

#### Controls

- OAuth2/OIDC or equivalent standards.
- Mutual TLS for high-risk APIs.
- API quotas and anomaly monitoring.
- Data minimization.
- Certification renewal.
- Incident reporting obligations.

### Data platform, analytics, and reporting

#### Purpose

Provide trusted operational and analytical data for management, compliance, policy, forecasting, and AI.

#### Data services

- ODS taxpayer 360;
- operational dashboards;
- enterprise data catalog;
- lakehouse ingestion;
- warehouse facts/dimensions;
- semantic metrics layer;
- graph features;
- ML feature store;
- public aggregate reporting;
- open data where legally permitted.

#### Analytics use cases

- revenue collection monitoring;
- tax gap estimation;
- filing/payment compliance;
- e-invoice anomaly detection;
- refund risk;
- debt prioritization;
- taxpayer service quality;
- policy simulation;
- workforce planning;
- digital adoption;
- regional/sectoral performance.

### Platform operations and DevSecOps

#### Purpose

Operate the platform reliably and safely.

#### Capabilities

- CI/CD pipelines;
- infrastructure as code;
- automated tests;
- contract tests;
- database migration controls;
- blue-green/canary deployment;
- feature flags;
- observability;
- incident management;
- problem management;
- security scanning;
- dependency management;
- backup and restore;
- disaster recovery;
- capacity planning;
- release governance.

#### Operational KPIs

- availability;
- error rate;
- API latency;
- event lag;
- queue depth;
- deployment frequency;
- change failure rate;
- mean time to restore;
- security vulnerability remediation time;
- data pipeline freshness;
- reconciliation exception backlog.

## End-to-end business flows aligned to the revised model

### Core Business Capability Model

### Capability map

| Domain | Capabilities |
|--------------------|----------------------------------------------------|
| Registration and identity | taxpayer registration, identifier resolution, legal entity lifecycle, arrangements, divisions, groups, representatives, authorities. |
| Obligations | obligation catalogue, life event dispatch, taxpayer obligations, period scheduling, due dates, reminders. |
| Filing and reporting | prefill, declarations, amendments, payroll reports, platform reports, third-party data, e-invoices. |
| Assessment | self-assessment acceptance, rule calculation, officer assessment, amendments, special cases, notices. |
| Accounting and payments | tax accounts, entries, payment advice, receipt matching, suspense, group/division allocation. |
| Refunds and credits | credit creation, offset, refund risk, auto approval, officer review, disbursement. |
| Compliance | non-filing, non-payment, late reporting, penalties, interest, nudges, notices, treatment plans. |
| Audit/investigation | case selection, case workbench, evidence, graph analytics, adjustments, dispute handoff. |
| Debt/enforcement | debt aging, payment plans, offset, enforcement, court referral. |
| Disputes and appeals | objections, review, appeal, court decisions, ledger impacts. |
| Taxpayer service | portal, contact center, digital mailbox, education, service requests, agent portal. |
| Data and analytics | ODS, lakehouse, warehouse, graph, AI/ML, policy simulation, migration quality. |
| Governance | rule governance, privacy, security, audit, data stewardship, operational monitoring. |

### Registration process

#### Flow

1.  Capture registration or receive external registry event.
2.  Resolve identifiers against existing taxpayers.
3.  Create or update `LegalTaxpayer` as individual or company.
4.  Capture external identifiers with classification.
5.  Capture arrangements, divisions, groups, representatives, and authorities separately.
6.  Emit life events for obligation discovery.
7.  Generate initial obligation calendar.
8.  Publish ODS taxpayer 360 update.

#### Key controls

- duplicate detection;
- source verification;
- personal identifier masking;
- legal representative validation;
- no direct creation of income-tax taxpayer from commercial construct unless legally configured;
- audit trail for merges/splits.

### Company with payroll obligations

A company may have both:

- a taxpayer obligation to declare and pay CIT/VAT;
- a reporting/withholding obligation for employees.

#### Flow

1.  `COMPANY_PAYROLL_STARTED` life event captured.
2.  Dispatcher creates payroll reporting/withholding obligations.
3.  Payroll reports generate employee income facts.
4.  Employee PIT prefill uses payroll facts.
5.  Employer compliance is tracked for payroll reporting and withholding payment.
6.  Employee remains accountable for personal declaration where required.

### Trust-like/partnership-like VAT context

#### Flow

1.  Arrangement is registered with participants.
2.  Public business/VAT reference may be assigned.
3.  VAT obligation is created with arrangement context.
4.  Accountability resolver identifies accountable legal taxpayer(s) or representative.
5.  VAT returns are filed by authorized declarer.
6.  Accounting entries bind to accountable legal taxpayer plus arrangement context.
7.  Income-tax obligations, if any, resolve to participants according to law.

### Branch/division VAT and corporate CIT

#### Flow

1.  Company creates branch/division.
2.  `OperatingDivision` is created.
3.  VAT rule decides whether branch-level VAT filing is needed.
4.  VAT obligation period includes division scope.
5.  Company-level CIT remains consolidated unless law/rule says otherwise.
6.  Portal shows branch VAT and corporate CIT separately but under the same company account.

### Filing and prefill

#### Flow

1.  ODS/lakehouse generates prefill data pack from trusted facts.
2.  Portal shows source, confidence, and missing-fact warnings.
3.  Declarer reviews, adjusts, adds missing information, and signs.
4.  Submission envelope records prefill version, adjusted payload, authority, signature.
5.  Assessment engine calculates or accepts declared amount.
6.  Tax accounting posts entries.
7.  Compliance requirement is satisfied if accepted.

#### Missing fact examples

- overseas income;
- cash income not reported by third parties;
- transactions outside e-invoice system;
- deductible expenses requiring taxpayer evidence;
- special exemptions/subsidies requiring documents;
- related-party adjustments.

### Assessment process

#### Flow

1.  Assessment request created by declaration/life event/audit/court/refund.
2.  Select assessment rule version by legal event/period date.
3.  Validate input facts schema.
4.  Apply calculation rules and special-case rules.
5.  Produce assessment result and rationale.
6.  Determine manual review needs.
7.  Post accounting instruction if accepted.
8.  Notify taxpayer and update ODS/warehouse.

### Payment process

#### Flow

1.  Payment advice is generated for obligation + period.
2.  Taxpayer pays through portal/bank/treasury with structured reference.
3.  Payment receipt is ingested.
4.  Matching service links receipt to tax account period.
5.  Tax account entry is posted.
6.  Compliance requirement is satisfied.
7.  GL instruction is exported.
8.  Portal shows confirmation.

#### Exception flow

1.  Receipt has no/invalid reference.
2.  Receipt goes to suspense.
3.  Candidate matching uses taxpayer, amount, date, payer text, bank account token, and open obligations.
4.  Low-confidence matches require officer/taxpayer confirmation.
5.  Allocation posts only after resolution.

### Refund process

#### Flow

1.  Credit balance arises from overpayment, amendment, withholding, refund assessment, or court decision.
2.  Offset engine checks debts and obligations.
3.  Taxpayer submits refund claim or auto-refund is proposed.
4.  Refund risk model evaluates claim.
5.  Small/straight/low-risk claims may be auto approved.
6.  Others go to officer review or investigation case.
7.  Approved refund is disbursed and posted.
8.  GL instruction and bank reconciliation occur.

### Compliance process

#### Flow

1.  Compliance requirements generated from obligation periods.
2.  Daily compliance evaluation checks filings, payments, reports, and responses.
3.  Data lake models provide risk context.
4.  Treatment policy selects reminder, service outreach, notice, penalty, debt action, or case.
5.  Notices/actions are generated through controlled templates.
6.  Outcomes feed models and policy analytics.

### Audit and investigation

#### Flow

1.  Risk signals from lakehouse/graph/warehouse generate case candidates.
2.  Case selection rules apply thresholds and exclusions.
3.  Officer workbench presents taxpayer 360, obligations, ledger, invoices, graph, prior cases, evidence.
4.  Officer records issues, evidence, interviews, analysis, and decisions.
5.  Assessment amendment or penalty request is generated if warranted.
6.  Taxpayer can respond, object, or appeal according to legal process.

### Debt and enforcement

#### Flow

1.  Debt episodes derive from overdue balances.
2.  Risk and ability-to-pay segmentation assign treatment.
3.  Taxpayer may receive reminder, payment plan offer, offset, notice, enforcement action, or court referral.
4.  Payment plan monitoring is automated.
5.  Enforcement decisions require legal controls and evidence.

### Dispute and appeal

#### Flow

1.  Taxpayer disputes assessment, penalty, notice, payment allocation, or refund decision.
2.  Dispute record freezes or flags relevant amount according to rule.
3.  Case workflow tracks arguments, evidence, decisions, due dates, and appeal rights.
4.  Accepted outcome posts ledger amendments/reversals with current posting date and legal effective date.
5.  ODS and portal status update.

### Taxpayer service

Capabilities:

- taxpayer 360;
- secure messaging;
- service request triage;
- status explanations;
- appointment/callback;
- assisted filing;
- agent/representative management;
- digital mailbox;
- educational nudges;
- complaint handling.

### Executive and policy analytics

Capabilities:

- revenue performance;
- compliance gap;
- filing/payment timeliness;
- refund leakage;
- debt aging;
- risk model effectiveness;
- portal adoption;
- taxpayer burden;
- policy simulation;
- cohort migration readiness;
- data quality.

### Vietnam-specific statutory flow additions

The following companion files are normative for implementation and must be read with this document:

- `07a_notice_and_appeal_statutory_timing.md` for delivery presumptions, objection/appeal timers, and enforcement prerequisites.
- `07b_einvoice_ingestion_topology.md` for e-invoice TPS, partitioning, DLQ, and SLA classes.
- `04a_vietnam_specific_tax_constructs.md` for business household, tax-agent, FCT, registration-fee, natural-resource, environmental-protection, and excise constructs.

#### Employee withholding credit protection

When an employer or withholding agent deducts PIT from an employee but fails to remit it, the employee account must not be pursued for the same amount if evidence shows the deduction occurred and law protects the employee from double collection.

Required flow:

1.  Employer payroll report, payslip, bank salary evidence, or other approved evidence creates an `employee_withholding_credit` candidate.
2.  The credit is posted to the employee's taxpayer ledger with `credit_origin_code = employee_withholding_credit_pending` until verified.
3.  Employer liability remains with the employer/withholding arrangement and is pursued through employer compliance/debt workflows.
4.  If evidence is verified, employee credit becomes final and can offset PIT liability or support refund calculation.
5.  If evidence is rejected, the taxpayer receives notice and appeal rights before the credit is removed.

#### Inspection and audit split

All generic audit/investigation flows in this document must implement the `inspection_verification` and `formal_audit` split defined in document 09. Formal audit cannot be represented as only a risk flag or generic case subtype.

# Notice Delivery, Deadlines, Appeals, and Enforcement Timing

**Status:** Added to make statutory timer behaviour concrete and testable. Legal values must be validated by Vietnam policy owners before production.

## Delivery cascade

| Step | Channel | Trigger | Evidence captured | Next step if not delivered |
|------|---------------|---------------|---------------------|----------------|
| 1 | Digital tax mailbox | notice generated | template version, message hash, recipient authority, sent timestamp | SMS/email alert |
| 2 | SMS/email alert | digital notice sent | masked destination, provider receipt, retry count | physical post if statutory class requires |
| 3 | Physical post/courier | unread or legally required paper delivery | address version, dispatch proof, return status | public posting / officer review |
| 4 | Public posting / office posting | failed delivery and legally permitted | publication location, start/end date, approval | deemed delivery or manual legal review |

The notice engine must store both actual delivery events and deemed-delivery dates. No downstream deadline may start from an unversioned or implicit date.

## Notice type timing matrix

| Notice class | Delivery presumption | Objection deadline | Appeal deadline | Enforcement prerequisite |
|---------------|---------------|------------:|------------:|-----------------|
| Assessment notice | digital read timestamp or deemed date after configured unread period | 30 working days default placeholder | 45 calendar days default placeholder | demand notice required before enforcement |
| Late filing/non-filing reminder | sent timestamp plus configured grace | not applicable unless assessment follows | not applicable | escalates to warning notice |
| Payment demand | read/deemed delivery date | 30 working days default placeholder | 45 calendar days default placeholder | enforcement decision after statutory interval |
| Refund risk hold notice | read/deemed delivery date | 30 working days default placeholder | 45 calendar days default placeholder | cannot deny refund without decision notice |
| Audit/inspection decision | actual or deemed legal delivery | statutory case-specific | statutory case-specific | no field action before valid decision notice |
| Enforcement decision | actual or deemed legal delivery | statutory case-specific | statutory case-specific | requires prior warning/demand chain unless exception approved |

All values in this table are rule artifacts and must be replaced with validated statutory values before production.

## Timer implementation rules

1.  `NoticeDeliveryEvent` is append-only and records sent, read, bounced, returned, deemed-delivered, withdrawn, and corrected states.
2.  `DeadlineComputation` stores the source event, legal rule version, timezone, holiday calendar version, computed date, and manual override evidence.
3.  Working-day calculations use an official Vietnamese holiday calendar version.
4.  Missed objection or appeal deadlines must generate a reviewable status, not silently close taxpayer rights.
5.  Enforcement workflow must check the complete prerequisite chain: warning notice, demand notice, enforcement decision, interval, authority approval, and active legal hold checks.

## Acceptance tests

- A digital notice that is read starts downstream deadlines from the read timestamp.
- An unread digital notice creates a deemed-delivery event only after the configured legal period and only for notice classes where this is allowed.
- Enforcement cannot start if any prerequisite notice is missing, withdrawn, or outside its statutory timing chain.
- Corrected notice versions suspend or recompute deadlines according to a versioned legal rule.

# E-Invoice Ingestion Topology

**Status:** Added to replace generic "high-volume" wording with testable ingestion topology.

## Ingestion classes

| Class | Examples | SLA | Partitioning | Isolation |
|-----------------|---------------|--------------|--------------|--------------|
| Class A real-time fiscal receipt | point-of-sale, large retailers, telecoms, banks | accept/reject \<= 2 seconds p95 | issuer + invoice date + shard | dedicated issuer quota and circuit breaker |
| Class B near-real-time bulk | accounting software, e-commerce platforms | available for prefill \<= 5 minutes p95 | issuer + upload batch + invoice date | tenant quota and DLQ per issuer |
| Class C batch correction/history | amendments, migration backfills | available \<= 24 hours | source system + period + batch | separate backfill pool so current-day traffic is not starved |
| Class D analytic copy | lakehouse replication | available \<= 60 minutes | invoice date + tax authority area + object-store partition | no direct portal dependency |

## Required topology

    Issuer/API Provider
      -> API gateway / file gateway
      -> issuer quota and schema validation
      -> national ingestion pool
      -> per-issuer ordered shard where required
      -> raw immutable landing
      -> canonical invoice event stream
      -> validation/enrichment service
      -> ODS prefill projection
      -> lakehouse conformed invoice facts
      -> graph/risk feature feeds

## Back-pressure and dead-letter rules

- Every issuer has a configured quota, burst allowance, and fairness policy.
- National pool saturation must throttle low-priority bulk classes before statutory real-time classes.
- Dead-letter records store full validation error code, schema version, issuer, batch, original receipt hash, and replay eligibility.
- DLQ age greater than 24 hours for production ingestion triggers an operator alert.
- Replay must be idempotent using issuer id, invoice series, invoice number hash, invoice date, and schema version.

## Multi-tenant controls

High-volume issuers such as banks, telecoms, retailers, platform operators, and accounting software providers must have tenant-level dashboards for throughput, error rate, DLQ age, duplicate rate, and schema-version adoption. One issuer's malformed or excessive feed must not degrade national portal filing or other issuers.

## SLA by downstream use case

| Use case | Data freshness target | Notes |
|----------------|----------------------------:|----------------------------|
| VAT prefill dashboard | \<= 5 minutes p95 for accepted Class A/B invoices | Show freshness timestamp |
| Refund risk scoring | \<= 15 minutes p95 | Batch features may supplement real-time risk |
| Officer invoice search | \<= 10 minutes p95 | Security trimmed |
| Warehouse analytics | \<= 60 minutes p95 | Certified marts can lag by batch window |
| Graph fraud analytics | \<= 4 hours p95 | Large graph rebuilds may run daily |

## Retention and pruning

Raw invoices are immutable and retained according to legal record policy. Lakehouse partitioning must support pruning by invoice date, issuer, tax authority area, tax type, and ingestion class. Indexes must not contain raw personal identifiers.

# Tax Accounting, Payment, Refund, Debt, and GL Model

**Status:** Consolidated design baseline for Vietnam Department of Taxation modernization.\
**Date:** 2026-05-12.\
**Purpose:** Provide implementation-ready guidance for business design, technical design, code generation, testing, migration, and governance using agentic AI-assisted delivery.

**Consolidation note:** Extends v2 tax-accounting/payment/refund/GL design with explicit debt, payment-arrangement, treatment, enforcement, and reconciliation guidance from the discussions.

------------------------------------------------------------------------

## Design intent

Taxpayer accounting, payment, refund, debt, and GL must be designed together. A tax authority cannot give a reliable taxpayer-centered account view unless all assessments, amendments, penalties, interest, payments, offsets, refunds, payment plans, enforcement actions, and write-offs are represented as auditable entries linked to the taxpayer, obligation, period, and legal basis.

The system must distinguish four layers:

| Layer | Purpose | Source of truth |
|----------------|--------------------------------|-------------------------|
| Taxpayer accounting | Operational balances by taxpayer, obligation, period, and accounting event | New tax accounting SOR |
| Payment operations | Payment advice, receipts, matching, suspense, allocation, refund disbursement | Payment SOR plus bank/payment gateway evidence |
| Debt management | Treatment strategy, payment arrangements, enforcement, remission, write-off | Debt/case SOR plus taxpayer accounting |
| General ledger / treasury | Government financial reporting, cash and revenue reconciliation | ERP/treasury, fed by one-to-one tax accounting postings |

## Consolidated tax-accounting model

Every financial event is an immutable `TaxAccountEntry` with:

- `taxAccountEntryId` surrogate key;
- `taxpayerId` surrogate key;
- `legalTaxpayerId` where different from party context;
- `obligationId` and `obligationPeriodId`;
- `taxType`, `revenueType`, `assessmentType`, `entryType`;
- `amount`, `currency`, debit/credit sign, and accounting classification;
- `postDate`: when the entry is posted to the system;
- `effectiveDate`: date for legal/economic consequence, interest, and amendment logic;
- `sourceEventId`, `sourceDocumentId`, `assessmentId`, `paymentId`, `refundId`, or `caseId`;
- `legalReferenceId` and `ruleVersionId`;
- `reversalOfEntryId` if the entry corrects another entry;
- audit fields, maker/checker fields where required, and immutable hash/sequence.

Implementation rule: never update an amount in place after posting. Correct by reversal and replacement. A taxpayer's period balance is derived from entries, not stored as the only truth. Cached balances are read models and must be reconcilable to entries.

## Period, posting, and effective-date behavior

An amendment discovered in 2026 for a 2022 CIT period must post in 2026 but may have an effective date in 2022 for legal interest or penalty calculation. Tests must verify that:

1.  the 2022 period history shows the original assessment, the amendment, and derived consequences;
2.  2026 financial reports show the posting occurred in 2026;
3.  interest/penalty rules use their own legally configured effective-date logic;
4.  taxpayer portal explanations distinguish posting date from effective date.

## Payments and structured references

The platform should make payment easy for taxpayers while preventing reconciliation disputes. Payment advice should include validated references, amount, due date, taxpayer, obligation, period, payment channel, and machine-readable QR/payment payload where permitted. Bank or payment-channel validation should reject structurally invalid references before settlement where legally and technically possible.

Payment matching states:

| State | Meaning | Required action |
|--------------------|--------------------------|--------------------------|
| `ADVISED` | Payment advice issued | Await receipt or expiry |
| `RECEIVED_MATCHED` | Bank receipt matched exactly | Allocate and post payment entries |
| `RECEIVED_PARTIAL` | Amount differs but reference is valid | Apply allocation rules and notify taxpayer if needed |
| `RECEIVED_OVERPAYMENT` | Excess amount after target obligation satisfied | Create credit, offset candidate, or refund workflow |
| `SUSPENSE_UNMATCHED` | No reliable taxpayer/obligation match | Suspense workflow, evidence search, officer decision |
| `SUSPENSE_CONFLICT` | Reference maps to conflicting taxpayers/periods | Hold, investigate, maker/checker resolution |
| `REVERSED` | Bank reversal or error | Reverse payment entries and restore debt/credit state |

## Payment allocation policy engine

Payments may target a specific obligation/period, a payment plan, a group payment context, or a general taxpayer account. Allocation must be rule-driven and legally approved. Rules should consider:

- explicit taxpayer instruction where allowed;
- statutory priority and any protected liabilities;
- oldest debt first or highest-risk debt first where policy allows;
- principal before penalty/interest, or legally prescribed order;
- payment plan installment mapping;
- debt under dispute, stay, court process, insolvency, or enforcement;
- withholding/payroll liabilities, if Vietnam law gives them priority;
- group/division allocations with participant accountability.

Open legal-policy item: payment priority for withholding/PAYE-like liabilities and other protected revenue must be confirmed by Vietnam policy/legal owners before automation.

## Refund and offset model

A credit balance is not cash leaving government. The sequence is:

1.  assessment/amendment creates a credit entry;
2.  offset engine searches eligible debts of the same taxpayer and legally connected parties where allowed;
3.  refund risk engine classifies low/medium/high risk;
4.  low-risk credits may be automatically approved under configured thresholds;
5.  medium/high-risk credits route to officer review, evidence request, or investigation;
6.  approved refund creates disbursement instruction;
7.  bank payment confirmation reconciles to the refund instruction and GL/cash records.

Refund controls:

- validate bank account ownership or authorized representative status;
- check open debts, enforcement restrictions, insolvency, duplicate claims, suspicious invoice networks, recently changed bank details, and unusual filing behavior;
- require maker/checker for manual override;
- record reason codes for hold, offset, approval, rejection, or investigation.

## Debt item model

A `DebtItem` is a collectible unpaid balance derived from tax-accounting entries. It is not a separate balance that can diverge from accounting. Key fields:

- `debtItemId`;
- `taxpayerId`, `obligationId`, `obligationPeriodId`;
- `principalOutstanding`, `penaltyOutstanding`, `interestOutstanding`, `costOutstanding`;
- `dueDate`, `ageBucket`, `legalStatus`, `collectionStatus`;
- `riskScore`, `hardshipFlag`, `disputeFlag`, `insolvencyFlag`, `enforcementRestrictionFlag`;
- `priorityClass` from legal-policy rules;
- links to notices, payment plans, cases, enforcement actions, and offsets.

Debt states:

`CURRENT_NOT_DUE` -\> `OVERDUE` -\> `REMINDER` -\> `DEMAND` -\> `CASE_SELECTED` -\> `ARRANGEMENT` or `ENFORCEMENT` or `DISPUTE_STAY` or `WRITE_OFF_CANDIDATE` -\> `RESOLVED`.

State transitions must be event-sourced and auditable.

## Debt treatment orchestration

Debt management should follow the same treatment strategy pattern as compliance:

| Treatment | Example use | Control |
|-------------------|--------------------------|----------------------------|
| Education / nudge | First small late payment after good history | Automated notice, no penalty escalation unless repeat |
| Reminder | Low risk, recent overdue | Digital mailbox/SMS/email, channel rules |
| Demand letter | Repeated or material overdue | Official notice template, due-date calculation |
| Payment arrangement | Willing but unable to pay immediately | Ability-to-pay assessment, plan approval, monitoring |
| Offset | Taxpayer has credit elsewhere | Legal eligibility and taxpayer notice |
| Field collection | Persistent debt or data anomaly | Case assignment, evidence pack |
| Enforcement | High-risk non-compliance after statutory process | Legal approval, segregation of duties |
| Hardship/remission | Legally valid hardship or force majeure | Evidence, delegated approval, audit trail |
| Write-off / uneconomic | Legally allowed but debt remains tracked if recoverable later | Senior approval and periodic review |

## Payment arrangements

A payment arrangement groups multiple `DebtItem`s under a plan while preserving links to original obligations. Do not collapse original debts into an opaque plan balance.

`PaymentPlan` fields:

- `paymentPlanId`, `taxpayerId`, `planType`, `status`;
- included `debtItemIds` and snapshots at plan creation;
- total agreed amount, installment schedule, interest/penalty treatment;
- approval basis, officer/team, taxpayer consent, start/end dates;
- breach conditions and cure periods;
- allocation rules for each installment;
- review date and completion conditions.

Payment plan tests must verify that a payment posted to a plan allocates back to the correct tax types and periods, and that default restores collection action without losing original legal history.

## Enforcement and legal action

The platform should support configurable enforcement action types rather than hard-coded assumptions. Examples include bank/account measures, invoice controls, public disclosure, temporary travel restrictions, asset liens/seizure, third-party garnishee, license interaction, court referral, and insolvency processes where permitted by Vietnam law.

Every enforcement action requires:

- legal authority reference;
- prerequisite checks;
- warning/notice requirements;
- approval level;
- generated documents;
- service/delivery evidence;
- status and outcome;
- appeal/dispute linkage;
- reversal/withdrawal process.

## GL and treasury integration

For each posted `TaxAccountEntry`, create one `GLPostingInstruction` in the same transaction or in an exactly-once outbox pattern. The GL instruction should include revenue account, receivable account, cash clearing account, refund payable account, cost center, office/region, tax type, period, and source event lineage. ERP may aggregate for financial reporting, but every aggregate must trace back to taxpayer accounting entries.

## Reconciliation controls

Required daily reconciliations:

- bank receipts to payment receipts;
- payment receipts to tax-accounting payment entries;
- tax-accounting entries to GL posting instructions;
- GL accepted postings to ERP balances;
- refund instructions to bank disbursements;
- suspense opening/closing and aging;
- migrated opening balances to legacy extract controls.

## APIs

Minimum APIs:

- `POST /payment-advices`
- `GET /payment-advices/{id}`
- `POST /payment-receipts`
- `POST /payment-receipts/{id}/match`
- `POST /payments/{id}/allocate`
- `GET /taxpayers/{id}/account-balance`
- `GET /taxpayers/{id}/account-periods/{periodId}/entries`
- `POST /credits/{id}/offset-evaluate`
- `POST /refund-claims`
- `POST /refund-claims/{id}/decide`
- `POST /debt-items/{id}/treatment-select`
- `POST /payment-plans`
- `POST /payment-plans/{id}/breach`
- `POST /enforcement-actions`

## Events

Minimum events:

- `TaxAccountEntryPosted`
- `GLPostingInstructionCreated`
- `PaymentAdviceIssued`
- `PaymentReceiptReceived`
- `PaymentMatched`
- `PaymentSuspended`
- `PaymentAllocated`
- `CreditBalanceCreated`
- `OffsetApplied`
- `RefundClaimCreated`
- `RefundApproved`
- `RefundHeldForReview`
- `RefundPaid`
- `DebtItemCreated`
- `DebtTreatmentSelected`
- `PaymentPlanCreated`
- `PaymentPlanBreached`
- `EnforcementActionStarted`
- `DebtResolved`

## Acceptance tests

1.  Original assessment posts liability, GL instruction, and taxpayer balance.
2.  Payment with valid obligation-period reference auto-matches and allocates.
3.  Payment with invalid reference enters suspense and cannot affect taxpayer balance until resolved.
4.  Amendment posts to old effective period with current posting date.
5.  Credit is offset against eligible debt before refund release.
6.  Refund approval can be automated for low-risk cases but manual override is logged.
7.  Payment plan includes multiple obligations and preserves original period balances.
8.  Plan breach reopens debt treatment without data loss.
9.  Enforcement action cannot start unless prerequisite notice/legal checks pass.
10. GL and taxpayer-accounting totals reconcile daily.

## Base accounting model from consolidated source

The following source material is retained and should be treated as the detailed accounting baseline.

### Consolidated source: Tax Accounting, Payment, Refund, Offset, and GL Model

### Design intent

Tax accounting must be an immutable event ledger. The ledger binds amounts to taxpayer + obligation + period and records multiple event entries: assessment, amendment, payment, penalty, interest, offset, refund, waiver, reversal, dispute adjustment, and court decision.

The ledger must support both **posting date** and **effective date**:

- `posting_date`: when the entry is created in the system.
- `effective_date`: when the entry has legal/economic effect.

These are often different, especially for amendments, late assessments, reversals, waivers, and court decisions.

### TaxAccountPeriod

Natural business grain: `legal_taxpayer + taxpayer_obligation + obligation_period`.

| Attribute | Description |
|-----------------------|-------------------------------------------------|
| `tax_account_period_sk` | Surrogate key. |
| `legal_taxpayer_sk` | Accountable taxpayer. |
| `taxpayer_obligation_sk` | Taxpayer obligation. |
| `obligation_period_sk` | Period. |
| `tax_arrangement_sk` | Optional context. |
| `division_sk` | Optional division scope. |
| `payment_group_sk` | Optional group context. |
| `currency_code` | Currency. |
| `opening_balance_amount` | Opening balance. |
| `current_balance_amount` | Derived/snapshotted current balance. |
| `credit_balance_amount` | Available credit. |
| `disputed_amount` | Amount under dispute. |
| `account_status_code` | open, closed, in_debt, in_credit, under_dispute, written_off. |
| `last_entry_posted_at` | Latest posting. |

### TaxAccountEntry

| Attribute | Description |
|---------------------|---------------------------------------------------|
| `tax_account_entry_sk` | Surrogate key. |
| `tax_account_period_sk` | Ledger account. |
| `entry_type_code` | assessment, self_assessment, amendment, payment, penalty, interest, waiver, offset_in, offset_out, refund, reversal, write_off, court_adjustment. |
| `entry_direction_code` | debit or credit. |
| `amount` | Positive amount. Direction gives sign. |
| `posting_date` | Creation/posting date. |
| `effective_date` | Legal/economic effect date. |
| `source_type_code` | declaration, assessment_engine, payment_gateway, officer, court, compliance_engine, refund_engine, migration. |
| `source_object_sk` | Source object. |
| `assessment_result_sk` | Optional. |
| `payment_receipt_sk` | Optional. |
| `refund_claim_sk` | Optional. |
| `rationale_json` | Explanation. |
| `reversal_of_entry_sk` | Original entry if reversal. |
| `status_code` | posted, reversed, suspended, disputed. |

### Accounting event examples

| Event | Posting date | Effective date | Entry |
|---------------|---------------|------------------------|------------------|
| On-time assessment | date assessment accepted | legal assessment/period date | debit. |
| Late original filing | date processed | due date or legal effect date | debit plus possible penalty/interest. |
| Amendment increases liability | current posting date | original assessment effective date | debit adjustment. |
| Amendment decreases liability | current posting date | original assessment effective date | credit adjustment. |
| Payment received on time | receipt posting date | payment due date or receipt date per law/rule | credit. |
| Payment received late | receipt posting date | receipt/effective settlement date | credit plus interest remains. |
| Waiver | approval posting date | original penalty/interest effective date | credit/reversal. |
| Refund issued | disbursement posting date | refund decision/disbursement date | debit to reduce credit. |
| Court decision | decision processing date | date stated by court/legal rule | adjustment. |

### Payment advice and structured reference

To reduce disputes, every payable obligation/period should have a structured payment reference.

#### PaymentAdvice

| Attribute | Description |
|----------------------------|-------------------------------------|
| `payment_advice_sk` | Surrogate key. |
| `legal_taxpayer_sk` | Taxpayer. |
| `tax_account_period_sk` | Target account. |
| `payment_group_sk` | Optional group payer. |
| `expected_amount` | Amount expected. |
| `due_date` | Payment due. |
| `structured_payment_reference` | Human/QR/bank reference with check digit. |
| `reference_status_code` | active, expired, cancelled, paid, superseded. |
| `qr_payload_json` | QR payload if used. |
| `valid_from`, `valid_to` | Validity. |

Reference should encode or map to:

- taxpayer surrogate reference token;
- obligation code;
- period;
- amount or amount policy;
- checksum;
- expiry;
- channel compatibility;
- payment group/division scope if relevant.

### Payment receipt and matching

#### PaymentReceipt

| Attribute | Description |
|---------------------------|---------------------------------------------|
| `payment_receipt_sk` | Surrogate key. |
| `source_channel_code` | bank, treasury, portal, counter, wallet, gateway. |
| `external_receipt_ref` | Bank/treasury reference. |
| `received_amount` | Amount received. |
| `received_datetime` | Receipt time. |
| `payer_name_raw` | Raw payer name, classified. |
| `payer_identifier_hash` | Optional hash. |
| `structured_payment_reference` | Submitted reference. |
| `match_status_code` | matched, partial, suspense, ambiguous, rejected, reversed. |
| `payload_hash` | Source hash. |

#### PaymentAllocation

| Attribute | Description |
|-------------------------|-----------------------------------------------|
| `payment_allocation_sk` | Surrogate key. |
| `payment_receipt_sk` | Receipt. |
| `tax_account_period_sk` | Target account. |
| `allocated_amount` | Amount allocated. |
| `allocation_method_code` | exact_reference, rule_based, taxpayer_selected, officer_resolved, group_allocation, auto_matching. |
| `matching_confidence_score` | Confidence. |
| `tax_account_entry_sk` | Ledger credit entry. |
| `allocation_status_code` | proposed, posted, reversed, disputed. |

### Suspense workflow

Unmatched or ambiguous payments go to suspense.

#### SuspenseItem

| Attribute | Description |
|----------------------|--------------------------------------------------|
| `suspense_item_sk` | Surrogate key. |
| `payment_receipt_sk` | Receipt. |
| `unmatched_amount` | Amount. |
| `reason_code` | missing_reference, invalid_reference, multiple_candidates, taxpayer_mismatch, amount_mismatch, duplicate_possible. |
| `candidate_matches_json` | Candidate obligations/periods. |
| `resolution_status_code` | open, taxpayer_contacted, officer_review, resolved, refunded, written_off. |
| `resolved_allocation_sk` | Resolution allocation. |

Controls:

- notify taxpayer where identifiable;
- show suspense in portal if legally allowed;
- do not satisfy compliance until allocation posted;
- preserve original payment message;
- report suspense aging to operations.

### Group payment

A parent or nominated payer may pay for multiple members.

#### Group payment flow

1.  Payment advice is generated for a group or parent.
2.  Payer submits group payment reference.
3.  Allocation rule distributes receipt to member tax accounts.
4.  Each member's `TaxAccountEntry` receives its own payment entry.
5.  Group payer receives confirmation and members see allocation.
6.  Legal liability remains according to `PaymentGroup` and obligation rules.

#### Group allocation controls

- group validity at payment date;
- member validity for period;
- allocation rule approved;
- over/underpayment handling;
- member dispute handling;
- audit trail for payer authority.

### Division accounting

A division may file/pay some obligations while the company remains the legal taxpayer.

| Scenario | Accounting treatment |
|------------------|------------------------------------------------------|
| Branch VAT payment | Tax account period includes company taxpayer + VAT obligation + period + division scope. |
| Corporate CIT consolidated | Tax account period uses company taxpayer + CIT obligation + annual period; no division scope unless allocation analytics. |
| Branch local payroll | Company taxpayer + payroll reporting/withholding obligation + division scope. |
| Centralized payment | Payment receipt from corporate payer allocated to division-scoped accounts. |

### Refund and offset model

Refunds are not simply negative payments. A credit must be established, checked for offsets, risk-scored, approved, and disbursed.

#### CreditBalance

| Attribute | Description |
|---------------------------|---------------------------------------------|
| `credit_balance_sk` | Surrogate key. |
| `legal_taxpayer_sk` | Taxpayer. |
| `source_tax_account_period_sk` | Source account. |
| `source_entry_sk` | Credit entry. |
| `credit_amount` | Original credit. |
| `available_amount` | Remaining. |
| `credit_origin_code` | overpayment, amendment, refund_assessment, withholding_credit, court_decision, migration. |
| `availability_status_code` | available, held, offset_pending, refunded, expired, disputed. |

#### OffsetAllocation

| Attribute | Description |
|----------------------------|-----------------------------------------|
| `offset_allocation_sk` | Surrogate key. |
| `credit_balance_sk` | Source credit. |
| `target_tax_account_period_sk` | Debt/obligation target. |
| `offset_amount` | Amount. |
| `offset_rule_version_sk` | Rule. |
| `approval_status_code` | auto, officer_approved, case_approved, rejected. |
| `tax_account_entry_out_sk` | Debit to credit account. |
| `tax_account_entry_in_sk` | Credit to debt account. |

#### RefundClaim

| Attribute | Description |
|---------------------|---------------------------------------------------|
| `refund_claim_sk` | Surrogate key. |
| `legal_taxpayer_sk` | Taxpayer. |
| `credit_balance_sk` | Credit. |
| `claimed_amount` | Requested amount. |
| `refund_channel_code` | bank, treasury, wallet, offset_only. |
| `bank_account_token_sk` | Tokenized account. |
| `claim_status_code` | submitted, auto_approved, officer_review, investigation, offset_applied, approved, rejected, disbursed. |
| `submitted_at` | Timestamp. |

#### RefundDecision

| Attribute | Description |
|-----------------------|-------------------------------------------------|
| `refund_decision_sk` | Surrogate key. |
| `refund_claim_sk` | Claim. |
| `decision_type_code` | auto_approve, auto_hold, officer_approve, officer_reject, case_escalate. |
| `risk_score` | Model score. |
| `risk_reason_json` | Reason codes. |
| `approved_amount` | Approved amount. |
| `offset_amount` | Offset amount. |
| `decision_rationale_json` | Rule/model/officer rationale. |
| `decided_by` | Service/officer. |
| `decided_at` | Timestamp. |

### Refund auto-approval rules

Auto-approval is allowed only for low-risk, policy-approved scenarios, such as small amounts with clean history, valid source credits, no outstanding debts, no suspicious invoice graph, verified bank account, and no active case.

Auto-approval must still record:

- rule version;
- risk model version;
- features snapshot;
- offset check;
- bank verification;
- rationale;
- post-payment monitoring.

### GL/SAP integration

Every `TaxAccountEntry` creates one `GLPostingInstruction`. The finance ERP may aggregate for financial reporting, but the tax platform must retain one-to-one traceability.

#### GLPostingInstruction

| Attribute | Description |
|-------------------------|-----------------------------------------------|
| `gl_posting_instruction_sk` | Surrogate key. |
| `tax_account_entry_sk` | One-to-one source entry. |
| `gl_event_type_code` | revenue, receivable, cash, refund_payable, penalty, interest, writeoff, suspense. |
| `debit_account_code` | Chart of accounts debit. |
| `credit_account_code` | Chart of accounts credit. |
| `amount` | Amount. |
| `currency_code` | Currency. |
| `posting_date` | ERP posting date. |
| `effective_date` | Tax effective date. |
| `dimension_json` | tax type, office, region, period, program. |
| `export_batch_id` | Batch. |
| `export_status_code` | pending, exported, acknowledged, rejected, corrected. |
| `erp_ack_ref` | SAP/ERP acknowledgement. |

### Reconciliation

Daily reconciliation:

- payment receipts vs bank/treasury statements;
- payment allocations vs tax ledger credits;
- tax ledger entries vs GL posting instructions;
- GL acknowledgements vs exported instructions;
- refunds approved vs disbursed;
- suspense aging;
- credits vs offsets/refunds;
- account balances vs ODS and warehouse snapshots.

### Accounting service APIs

- `POST /payment-advice` create or retrieve payment reference.
- `POST /payments/receipts` ingest receipt.
- `POST /payments/match` perform matching.
- `POST /tax-account-entries` post entry from approved source.
- `POST /credits/{id}/offset` allocate credit.
- `POST /refund-claims` submit claim.
- `POST /refund-decisions` approve/hold/reject/escalate.
- `GET /taxpayers/{ref}/accounts` read balances via facade.
- `GET /tax-account-periods/{ref}/entries` read ledger entries.
- `POST /gl/export-batches` export GL instructions.

### Agent implementation tests

Agents must generate tests for:

- amendment effective date differs from posting date;
- payment without reference goes to suspense;
- group payment allocates to member accounts;
- branch VAT account uses division scope but company taxpayer root;
- refund offset occurs before disbursement;
- auto refund blocked by risk/case/debt;
- each ledger entry has exactly one GL instruction;
- reversal does not delete original entry;
- balance is recomputed from entries and matches snapshot.

### Foreign currency and FX-rate treatment

The ledger is VND-first but must support foreign-currency source amounts for foreign contractors, cross-border payments, and legally permitted foreign-currency accounts.

| Object | Grain | Required fields |
|-------------------|-------------------------|-----------------------------|
| `FxRate` | one rate by source/currency/date/type | `fx_rate_sk`, `source_code`, `from_currency_code`, `to_currency_code`, `rate_date`, `rate_type_code`, `rate_value`, `published_at`, `valid_from`, `valid_to` |
| `DualCurrencyAmount` | amount attached to assessment/payment/credit line | `source_amount`, `source_currency_code`, `fx_rate_sk`, `vnd_amount`, `rounding_rule_version`, `fx_application_date_type` |

Default rules pending legal validation:

- `source_code`: State Bank of Vietnam or other legally approved rate source.
- `fx_application_date_type`: assessment date, payment date, contract date, invoice date, customs declaration date, or treaty-specific date according to rule version.
- Rounding is rule-versioned by tax type and component.
- Ledger entries store both original currency evidence and VND accounting amount.
- FX gains/losses are not inferred by agents; they require explicit rule artifacts.

### Signed reconciliation evidence

Daily reconciliation reports for bank/Treasury receipts, taxpayer ledger, suspense, refunds, GL exports, and ERP acknowledgements must be hashed, signed, and archived in WORM-capable evidence storage. A reconciliation is not complete until the signed report, exception list, source dataset versions, officer/service signature, and retention classification are stored.

# Compliance, Risk, Fraud, and Case Data Products

## Objective

The data platform must quickly improve compliance and risk management. It should generate treatment queues, risk scores, fraud signals, and case candidates using source data, ODS facts, lakehouse data products, graph analytics, and governed rules.

## Compliance product families

| Product | Grain | Purpose |
|---------------|---------------------------|-------------------------------|
| Non-filing monitor | taxpayer + obligation + period | Detect missing declarations/reports. |
| Non-payment monitor | tax account period | Detect unpaid amounts after due date. |
| Payroll reporting monitor | employer + period | Detect missing/late payroll reports and withholding gaps. |
| VAT filing monitor | taxpayer/arrangement/division + period | Detect missing VAT filing and payment. |
| E-invoice compliance | taxpayer + invoice event | Detect missing, amended, cancelled, suspicious invoices. |
| Registration update monitor | taxpayer + life event | Detect unreported address/representative/branch changes. |
| Notice response monitor | notice + taxpayer | Track required responses. |
| Payment suspense monitor | receipt/suspense item | Resolve unmatched payments. |
| Refund risk monitor | refund claim/credit | Prevent improper refunds while minimizing delay. |

## Risk model families

| Model | Outcome | Example features |
|-----------------|-----------------------|---------------------------------|
| Refund risk | auto approve/hold/review/case | invoice network anomalies, new bank account, large credit spike, prior cases, supplier risk. |
| Non-filing risk | treatment priority | prior compliance, estimated liability, sector, event facts, portal engagement. |
| Debt recovery | collection strategy | debt age, payment behavior, contactability, assets, prior plan success. |
| VAT carousel/network | investigation candidate | circular invoices, common directors, shared address, rapid credit claims. |
| Payroll mismatch | employer/employee review | payroll reports vs employee filings, social insurance mismatch, headcount anomalies. |
| Platform income gap | seller compliance | platform reports vs declarations/payments. |
| Identity/phoenix risk | registration review | director history, dissolved companies, shared contact/bank/address. |
| Officer integrity | internal control | unusual case assignment/outcomes/access patterns. |

## Treatment orchestration

Treatment selection should combine:

- legal compliance state;
- amount at risk;
- taxpayer segment;
- compliance history;
- risk score and reason codes;
- vulnerability/service indicators;
- active cases/disputes;
- cost-benefit policy;
- officer capacity;
- statutory notice requirements.

Treatment levels:

1.  no action;
2.  educational message;
3.  reminder;
4.  service outreach;
5.  formal notice;
6.  penalty/interest proposal;
7.  refund hold;
8.  audit/review case;
9.  investigation case;
10. enforcement/court referral.

## ComplianceActionQueue

| Attribute | Description |
|-----------------------------|-------------------------------------------|
| `compliance_action_candidate_sk` | Surrogate key. |
| `legal_taxpayer_sk` | Taxpayer. |
| `taxpayer_obligation_sk` | Obligation. |
| `obligation_period_sk` | Period. |
| `requirement_type_code` | file/pay/report/respond. |
| `compliance_status_code` | open, late, unsatisfied, high_risk, resolved. |
| `risk_score` | Model/rule risk. |
| `risk_reason_json` | Reason codes. |
| `recommended_action_code` | reminder, notice, case, hold, etc. |
| `treatment_policy_version_sk` | Policy used. |
| `priority_score` | Work allocation priority. |
| `source_data_lineage_json` | Evidence references. |
| `action_status_code` | queued, approved, sent, assigned, suppressed, completed. |

## Refund risk and automation

Refund risk flow:

1.  Credit balance exists.
2.  Offset engine checks outstanding obligations.
3.  Refund claim or auto-refund candidate created.
4.  Refund model evaluates claim.
5.  Rule policy classifies into auto approve, officer review, investigation, or reject/hold.
6.  Decision posts ledger entries and notices.
7.  Outcome feeds training data.

### Auto-approval requirements

Auto-approval should require:

- verified taxpayer identity;
- verified bank account token;
- valid credit source;
- no active high-risk case;
- no outstanding debts requiring offset;
- amount below threshold or normal for segment;
- low invoice network risk;
- stable filing/payment history;
- explainable rule/model reason codes;
- post-payment audit sampling.

## Graph fraud products

### Invoice network graph

Nodes:

- sellers;
- buyers;
- invoices;
- branches/divisions;
- bank tokens;
- addresses;
- directors/representatives.

Edges:

- issued invoice;
- received invoice;
- shares director;
- shares address;
- shares bank account;
- belongs to group;
- common representative.

Patterns:

- circular invoice chains;
- high input VAT credit with risky suppliers;
- newly registered entities with large invoices;
- split invoices across related parties;
- fast invoice cancellation/reissue loops;
- refund claim linked to suspicious cluster.

### Phoenix/company-control graph

Patterns:

- directors of dissolved/debt companies appearing in new companies;
- shared address/phone/bank across failed entities;
- asset movement before debt enforcement;
- repeated short-lived entities.

## Case management model

Case types:

- audit;
- refund review;
- debt collection;
- investigation;
- registration integrity;
- identity resolution;
- payment suspense;
- dispute/appeal;
- officer integrity.

### Case fields

| Attribute        | Description    |
|------------------|----------------|
| `case_sk`        | Surrogate key. |
| `case_type_code` | Case type.     |

## Inspection versus formal audit case taxonomy

Vietnam workflow must distinguish `inspection_verification` (kiem tra style verification/inspection) from `formal_audit` (thanh tra style formal audit). They are separate case types with different statutory powers, durations, taxpayer rights, approval levels, and evidence requirements.

| Case type code | Purpose | Start authority | Deadline model | Allowed outcomes |
|---------------------|----------------|---------------|----------|------------|
| `inspection_verification` | Verify return, refund, registration, invoice, or data inconsistency | configured officer/supervisor level | shorter statutory clock; remote or desk review supported | no-change, correction request, assessment adjustment, escalate to formal audit, risk hold release |
| `formal_audit` | Formal audit/investigation under higher statutory power | higher approval matrix and decision notice | formal statutory clock with extension rules | audit assessment, penalty, enforcement referral, criminal referral, no-change, dispute path |

The case service must enforce case-type-specific notice, deadline, evidence, approval, and taxpayer-rights rules. A formal audit may be opened from an inspection only through an explicit escalation decision with evidence and notice.

`legal_taxpayer_sk` \| Main taxpayer. \|\
`tax_arrangement_sk` \| Optional context. \|\
`division_sk` \| Optional context. \|\
`case_status_code` \| opened, assigned, in_review, awaiting_taxpayer, decision_pending, closed. \|\
`risk_score` \| Initial/current risk. \|\
`case_reason_json` \| Reasons. \|\
`case_scope_json` \| Obligations, periods, issues. \|\
`assigned_officer_sk` \| Officer. \|\
`created_from_action_candidate_sk` \| Source. \|\
`evidence_bundle_ref` \| Evidence. \|

## Evidence bundle

Evidence bundle should include:

- source facts;
- life events;
- rule execution traces;
- declarations;
- invoices;
- payments;
- ledger entries;
- graph extracts;
- model score and reason codes;
- officer notes;
- taxpayer submissions;
- notices;
- timestamps and hashes.

## Model governance controls

| Control | Requirement |
|----------------|--------------------------------------------------------|
| Explainability | Reason codes available to officers; taxpayer-facing explanation where legally appropriate. |
| Human review | Required for high-impact actions unless law and policy allow automation. |
| Drift monitoring | Monitor feature and score drift. |
| Outcome feedback | Capture decisions and outcomes for recalibration. |
| Bias/impact review | Check protected/vulnerable groups where applicable. |
| Access control | Limit who can see model features and raw sensitive data. |
| Auditability | Store model version, feature snapshot, threshold, and treatment policy. |
| Override tracking | Record officer overrides and reasons. |

## Operational dashboards

Dashboards should cover:

- due/late obligations;
- notices by treatment type;
- payments and suspense;
- refunds by risk band and SLA;
- cases by type/status/officer;
- debt aging;
- fraud network clusters;
- data quality exceptions;
- migration readiness;
- model performance;
- taxpayer service impact.

# Data Platform Architecture and Models

## Data-platform-first decision

Build the data platform immediately, even before every new core SOR service exists. The platform is required for taxpayer 360, compliance and fraud analytics, transition portal read views, migration reconciliation, policy analytics, and risk feedback loops.

## Data-platform-first architecture

### Data Platform First Architecture

### Strategic decision

The data platform is not a later reporting layer. It is Release 1 of modernization. It provides the canonical taxpayer view, portal facade, compliance and risk products, migration quality, and analytical evidence while legacy systems still hold some legal records.

### Platform roles

| Role | Description |
|-------------------|-----------------------------------------------------|
| Operational facade | ODS read APIs for portal, officer workbench, contact center, notices, payment/refund status, obligation calendar. |
| Intelligence foundation | Lakehouse, warehouse, graph, and feature store for compliance, fraud, debt, refund, policy analytics. |
| Migration control plane | Identity resolution, balance reconciliation, obligation gap analysis, data quality scoring, cutover monitoring. |
| Rule simulation environment | Test obligation and assessment rule versions against historical data before activation. |
| Evidence layer | Preserve source lineage, raw data, event facts, model outputs, and case evidence. |

### Reference architecture

    Sources
      -> Ingestion/CDC/Event Streaming/File Gateway/API Gateway
      -> Raw Immutable Zone
      -> Conformance and MDM
      -> ODS Operational Read Models
      -> Portal/Officer APIs
      -> Lakehouse Curated Data Products
      -> Warehouse Semantic Marts
      -> Graph Analytics
      -> Feature Store and Model Registry
      -> Compliance Action Queues / Case Management

### Source systems

Sources include:

- legacy taxpayer registration;
- legacy filing/returns;
- legacy assessment;
- legacy tax accounting and debt;
- bank and treasury receipts;
- refund processing;
- e-invoice/e-record platform;
- business registration;
- population identity services, where legally authorized;
- customs/import-export;
- land/property registries;
- social insurance/payroll;
- court/enforcement systems;
- digital platform/marketplace reports;
- new portal submissions and digital mailbox events;
- document/evidence management.

### Ingestion modes

| Mode | Use |
|-------------------|----------------------------------------------------|
| CDC | Legacy databases where source transaction history is needed. |
| API pull/push | Modern internal/external services. |
| Event streaming | New platform events and near-real-time updates. |
| Secure file | Banks, agencies, bulk third-party reports. |
| Document ingestion | Notices, attachments, court documents, declarations, evidence. |
| Batch snapshots | Migration baselines and reconciliation. |

Every ingested record must have source lineage, payload hash, classification, and ingestion timestamp.

### Raw immutable zone

The raw zone stores source-as-received payloads. No business correction is made here. Corrections are new records.

Recommended partitioning:

    raw/source_system=<code>/object_type=<type>/ingest_date=YYYY-MM-DD/
    raw_events/event_type=<type>/event_date=YYYY-MM-DD/
    raw_documents/source=<code>/document_type=<type>/received_date=YYYY-MM-DD/

### Conformance and MDM zone

Conformance resolves and standardizes:

- external identifiers to surrogate keys;
- individuals and companies;
- arrangements and divisions;
- obligation codes and periods;
- declaration versions;
- accounting event types;
- payment references;
- refund/credit states;
- addresses/geography;
- industry/activity codes;
- case status;
- notice status;
- classification and data quality.

### ODS facade

The ODS provides operational read models with strong freshness and lineage.

| ODS view | Grain | Purpose |
|--------------------------|---------------------|--------------------------|
| `ODS_TAXPAYER_360` | legal taxpayer | Portal/officer profile, roles, contacts, statuses. |
| `ODS_IDENTIFIER_MAP` | identifier mapping | Boundary resolution and masked display. |
| `ODS_OBLIGATION_CALENDAR` | taxpayer + obligation + period + requirement | Due dates and reminders. |
| `ODS_ACCOUNT_BALANCE` | taxpayer + obligation + period | Current balance and entry summary. |
| `ODS_PAYMENT_STATUS` | payment advice/receipt | Tracking and suspense resolution. |
| `ODS_REFUND_STATUS` | refund claim/credit | Portal refund tracking and review. |
| `ODS_NOTICE_MAILBOX` | taxpayer + notice | Digital mailbox. |
| `ODS_CASE_SUMMARY` | taxpayer + case | Service and officer context. |
| `ODS_PREFILL_DATA_PACK` | taxpayer + obligation + period | Prefill display. |
| `ODS_COMPLIANCE_ACTION_QUEUE` | action candidate | Notice/case/treatment queue. |

ODS records should expose source owner and freshness indicators.

### Lakehouse data products

| Data product | Purpose |
|--------------------|----------------------------------------------------|
| Taxpayer master history | Slowly changing legal taxpayer and relationship history. |
| Life event history | Immutable event facts and dispatch outcomes. |
| E-invoice network | Supplier/buyer/invoice graph feed, VAT anomaly analysis. |
| Filing behavior | Timeliness, amendments, prefill usage, declaration quality. |
| Tax accounting events | Ledger entries, balances, payment matching, debt. |
| Refund risk | Credit origin, invoice network, bank account, history, anomalies. |
| Payroll withholding | Employer reports vs employee prefill and PIT obligations. |
| Platform economy | Sellers, income, cross-platform behavior. |
| Debt treatment | Payment behavior, contact outcome, collection effectiveness. |
| Case outcomes | Labels for risk models and officer decisions. |
| Migration quality | Duplicate identities, account gaps, mismatches, cutover readiness. |
| Policy simulation | Historical data for rule impact analysis. |

### Warehouse semantic marts

The warehouse supports certified reporting and decision support:

- revenue mart;
- obligation and filing mart;
- compliance mart;
- taxpayer service mart;
- debt mart;
- refund mart;
- e-invoice mart;
- audit/investigation mart;
- migration quality mart;
- data quality mart;
- policy simulation mart;
- executive scorecard mart.

### Graph analytics

Graph is a derived analytical store. It should not be the SOR. It should use surrogate keys or tokens.

Graph use cases:

- invoice carousel/circular trading;
- refund fraud networks;
- shared bank/account/device/address risk;
- phoenix company/director patterns;
- related-party networks;
- payroll ghost employee anomalies;
- platform seller identity linking;
- debt avoidance and asset movement;
- officer integrity anomaly detection.

### Feature store and model registry

The feature store serves risk and compliance models. It must include:

- feature definition;
- source lineage;
- refresh schedule;
- allowed use;
- privacy classification;
- training/serving skew checks;
- drift metrics;
- model dependencies.

Model registry must track:

- model version;
- training period;
- feature snapshot;
- performance metrics;
- fairness/impact checks;
- reason-code generator;
- thresholds;
- approval status;
- monitoring metrics;
- retirement plan.

### Portal facade pattern

#### Read path

    Portal -> API Gateway -> Taxpayer Data Facade -> ODS Read Models -> Lineage -> Source References

#### Write path

    Portal -> Submission Envelope -> Command Gateway -> Authority Matrix -> Legacy Adapter or New Core Service -> Acknowledgement -> ODS Refresh

The portal should not call legacy systems directly. This hides coexistence and supports progressive migration.

### Authority matrix

The authority matrix decides which SOR owns a command based on:

- taxpayer cohort;
- obligation code;
- period;
- tax domain;
- migration status;
- dispute/case status;
- rollback status;
- source-system readiness;
- legal cutover approval.

### Release 1 data platform scope

Minimum production scope:

1.  landing zone and raw immutable storage;
2.  identity resolution and surrogate taxpayer keys;
3.  ODS taxpayer 360;
4.  ODS obligation calendar;
5.  ODS account balance and payment status;
6.  portal read APIs;
7.  e-invoice ingestion and anomaly dataset;
8.  bank/payment ingestion and suspense matching;
9.  refund risk triage;
10. compliance action queue for non-filing/non-payment;
11. migration quality dashboards;
12. initial graph pilot.

### Data quality controls

| Control        | Description                                 |
|----------------|---------------------------------------------|
| Completeness   | Required attributes present.                |
| Validity       | Values conform to domain/schema.            |
| Timeliness     | Data freshness SLA met.                     |
| Consistency    | Cross-source consistency.                   |
| Uniqueness     | Duplicate detection.                        |
| Accuracy       | Verified against authoritative source.      |
| Lineage        | Source traceability.                        |
| Reconciliation | Account/obligation/payment/refund matching. |
| Stewardship    | Human resolution workflow.                  |

### Operational SLAs

| Capability | Target behavior |
|----------------------|--------------------------------------------------|
| Portal profile read | Low-latency ODS/cache. |
| Obligation calendar | Near-real-time after event/filing/payment. |
| Payment status | Real-time or near-real-time for supported payment channels. |
| Refund status | Event-driven state updates. |
| Compliance action queue | Daily for standard actions; near-real-time for high-risk triggers. |
| Graph risk | Batch or streaming depending on use case. |
| Warehouse reporting | Daily certified loads, with monthly/quarterly close controls. |

### Data platform not-yet-SOR controls

When the data platform presents data before becoming the legal SOR, each record must show:

- legal source of truth;
- source system;
- source timestamp;
- freshness;
- reconciliation status;
- confidence;
- whether taxpayer-visible;
- whether officer-actionable;
- whether legally enforceable.

## Detailed SOR, ODS, lakehouse, warehouse, graph, and feature-store models

### SOR, ODS, Lakehouse, Warehouse, and Graph Data Models

### Design intent

This file defines the data model across operational system of record, operational data store, lakehouse, analytical warehouse, graph, and feature store. The same conceptual entities appear in multiple layers but with different purposes.

| Layer | Purpose | Update style | Legal standing |
|-----------|-----------------------|-----------------|----------------------|
| SOR | Authoritative transactional records. | Command/event driven. | Legal record. |
| ODS | Canonical operational read models. | Event/CDC refreshed. | Facade; may be derived from SOR or legacy. |
| Lakehouse | Raw, conformed, curated, feature, model, and evidence datasets. | Batch/stream. | Analytical/evidence depending on source lineage. |
| Warehouse | Certified BI and semantic facts/dimensions. | Scheduled, governed. | Management reporting. |
| Graph | Relationship analytics and risk detection. | Derived from lakehouse/ODS. | Signal/evidence aid, not SOR. |

### SOR model domains

#### Party and identity SOR

| Entity | Grain | Key attributes |
|------------------------|-------------------|------------------------------|
| `LegalTaxpayer` | one accountable taxpayer | taxpayer type, status, SOR owner, validity, privacy classification. |
| `IndividualTaxpayer` | one individual taxpayer subtype | verification level, personal capacity, residency. |
| `CompanyTaxpayer` | one company/legal organization subtype | legal form, industry, representative, lifecycle. |
| `ExternalIdentifier` | one identifier assignment | subject, type, issuer, hash, encrypted value, masked value, validity, classification. |
| `IdentifierResolutionLink` | one source-to-subject resolution | source ID, resolved subject, confidence, method, steward status. |
| `TaxpayerName` | temporal name | official/trading/alias name, language, source, validity. |
| `TaxpayerAddress` | temporal address | address type, location, verification, validity. |
| `TaxpayerContactPoint` | temporal contact | phone/email/digital mailbox, verification, consent/allowed use. |
| `TaxpayerRelationship` | temporal relationship | subject, object, relationship type, strength, evidence, validity. |
| `DelegatedAuthority` | one authority grant | grantor, authorized actor, action scope, obligation scope, signature policy, validity. |

#### Arrangement and context SOR

| Entity | Grain | Key attributes |
|----------------------|-------------------|--------------------------------|
| `TaxArrangement` | one arrangement context | type, status, accountability rule, public ref, VAT/reporting flags. |
| `ArrangementParticipant` | one participant role | arrangement, legal taxpayer, role, liability share, validity. |
| `OperatingDivision` | one division/branch/site | owner taxpayer, type, location, VAT/payroll/payment scope. |
| `PaymentGroup` | one group | lead taxpayer, group type, payment allowed, joint liability, allocation rule. |
| `PaymentGroupMember` | one membership | group, member taxpayer, role, allocation share, validity. |
| `ReportingContext` | one reporting context | reporter, report subject, report type, legal basis, scope. |

#### Obligation SOR

| Entity | Grain | Key attributes |
|---------------------|----------------|------------------------------------|
| `ObligationDefinition` | one stable obligation code | category, tax type, legal basis, owner. |
| `ObligationVersion` | one governed version | effective dates, trigger events, eligibility, frequency, due-date, assessment reference. |
| `TaxpayerObligation` | one taxpayer-bound obligation | taxpayer, version, arrangement/division/group scope, start/end, status. |
| `ObligationPeriod` | one period for an obligation | start/end, due dates, label, status. |
| `ComplianceRequirement` | one due action | file/pay/report/respond, due date, status, consequence rules. |
| `PrefillDataPack` | one generated prefill pack | source facts, confidence, warnings, generated timestamp. |
| `DeclarationSubmission` | one signed filing/report | signed payload, declarer, authority, signature, acceptance. |

#### Rules SOR

| Entity | Grain | Key attributes |
|------------------|--------------|----------------------------------------|
| `RulePackage` | one rule package | domain, code, owner, repository, status. |
| `RuleVersion` | one version | legal effective dates, system active dates, schemas, tests, approval. |
| `RuleExecution` | one execution | input hash, output hash, rule version, result, trace, actor/service. |
| `RuleSimulationRun` | one simulation | dataset, period, rule version, impact metrics. |
| `RuleApproval` | one approval step | reviewer, role, decision, timestamp. |

#### Life event SOR

| Entity | Grain | Key attributes |
|-----------------|-----------------|--------------------------------------|
| `LifeEventFact` | one immutable fact | type, effective/observed/received times, schema, payload, hash, source. |
| `LifeEventSubject` | one event subject link | subject type, subject key, role, resolution confidence. |
| `DispatchDecision` | one event-obligation decision | candidate version, eligibility, accountability resolution, outputs. |
| `ReplayRun` | one replay job | purpose, event set, rule baseline, outputs, approval. |
| `ReplayDifference` | one detected difference | original output, replay output, severity, treatment. |

#### Assessment SOR

| Entity | Grain | Key attributes |
|-------------------|-------------------|-----------------------------------|
| `AssessmentRequest` | one request | trigger, taxpayer, obligation, period, facts schema, rule selection date. |
| `AssessmentResult` | one result | assessed amount, base, credits, exemptions, rationale, accounting instruction. |
| `AssessmentRationale` | one explanation component | rule step, value, legal reference, source fact. |
| `AssessmentReview` | one manual review | reviewer, reason, decision, adjustments. |
| `AssessmentNotice` | one taxpayer assessment notice | result, notice, legal status. |

#### Tax accounting SOR

| Entity | Grain | Key attributes |
|--------------------|----------------------|------------------------------|
| `TaxAccountPeriod` | taxpayer + obligation + period ledger account | opening balance, current balance, status. |
| `TaxAccountEntry` | one ledger event | event type, amount, debit/credit, posting date, effective date, source. |
| `PaymentAdvice` | one payable reference | taxpayer, obligation, period, amount, due date, structured reference. |
| `PaymentReceipt` | one receipt from bank/treasury | payer, amount, channel, received timestamp, reference, status. |
| `PaymentAllocation` | one allocation of receipt | receipt, account entry/period, amount, confidence, status. |
| `SuspenseItem` | one unmatched receipt | reason, amount, candidate matches, resolution. |
| `CreditBalance` | one credit source | taxpayer, obligation, period, amount, origin, availability. |
| `OffsetAllocation` | one credit-to-debt allocation | credit, target obligation/period, amount, rule/approval. |
| `RefundClaim` | one claim/request | taxpayer, credit source, amount, channel, status. |
| `RefundDecision` | one decision | auto/officer/case, risk score, approved amount, rationale. |
| `RefundDisbursement` | one payment to taxpayer | bank/token, amount, status, treasury ref. |
| `GLPostingInstruction` | one row per ledger entry | account codes, dimension, amount, export status, ERP ack. |

#### Compliance and case SOR

| Entity | Grain | Key attributes |
|--------------------|-----------------------|------------------------------|
| `ComplianceEvaluation` | one evaluation run | requirement, facts, status, result. |
| `ComplianceAction` | one treatment action | action type, taxpayer, obligation/period, due, channel, status. |
| `Notice` | one notice | type, recipient, content version, channel, delivery, legal effect. |
| `Case` | one case | case type, taxpayer, status, risk score, officer, legal scope. |
| `CaseIssue` | one issue in case | obligation/period/fact, allegation/risk, evidence. |
| `CaseAction` | one case action | action type, actor, due date, outcome. |
| `CaseDecision` | one decision | decision type, rationale, approval, taxpayer impact. |
| `EvidenceItem` | one evidence record | source, document, hash, classification, chain of custody. |
| `Dispute` | one objection/appeal/dispute | taxpayer, assessment/notice/entry, status, decision. |

### ODS read models

ODS models are denormalized for operational consumption and include freshness, source, and confidence fields.

#### ODS_TAXPAYER_360

| Field group | Contents |
|------------|------------------------------------------------------------|
| Identity | surrogate key, taxpayer type, masked public identifiers, verification status. |
| Status | registration/legal status, current SOR, migration cohort, risk segment. |
| Contacts | verified address/contact/digital mailbox. |
| Roles | representative, agent, employer/employee, group membership, division owner. |
| Obligations | active obligations and next due actions. |
| Account | balances, unpaid amounts, credits, refund status. |
| Cases | open cases, disputes, debt arrangements. |
| Data quality | identity confidence, reconciliation status, last refresh. |

#### ODS_OBLIGATION_CALENDAR

Grain: `legal_taxpayer_sk + taxpayer_obligation_sk + obligation_period_sk + requirement_type`.

Fields:

- obligation code/version;
- period start/end/label;
- declaration due date;
- payment due date;
- requirement type;
- status;
- next action;
- payment reference;
- prefill availability;
- filing/submission status;
- source and freshness;
- dispute/extension flags.

#### ODS_ACCOUNT_BALANCE

Grain: `legal_taxpayer_sk + taxpayer_obligation_sk + obligation_period_sk`.

Fields:

- assessed amount;
- payments allocated;
- credits;
- offsets;
- refunds;
- penalties;
- interest;
- current balance;
- effective balance as of date;
- suspense amount linked;
- last ledger entry;
- reconciliation status.

#### ODS_PAYMENT_STATUS

- payment advice;
- payment QR/reference;
- expected amount;
- received amount;
- receipt status;
- allocation status;
- suspense reason;
- candidate matches;
- taxpayer-visible message.

#### ODS_REFUND_STATUS

- credit source;
- claim date;
- requested amount;
- offset amount;
- approved amount;
- disbursed amount;
- review status;
- risk band;
- case link;
- taxpayer-visible status.

### Lakehouse zones and tables

#### Raw zone

Table families:

- `raw_legacy_registration_*`
- `raw_legacy_returns_*`
- `raw_legacy_accounting_*`
- `raw_einvoice_*`
- `raw_bank_receipts_*`
- `raw_business_registry_*`
- `raw_population_identity_*`
- `raw_customs_*`
- `raw_social_insurance_*`
- `raw_portal_events_*`
- `raw_documents_*`

#### Conformed zone

- `conformed_legal_taxpayer_history`
- `conformed_external_identifier_history`
- `conformed_taxpayer_relationship_history`
- `conformed_arrangement_history`
- `conformed_obligation_history`
- `conformed_obligation_period_history`
- `conformed_declaration_history`
- `conformed_tax_account_entry`
- `conformed_payment_receipt`
- `conformed_refund_claim`
- `conformed_notice_history`
- `conformed_case_history`
- `conformed_life_event_fact`

#### Curated product zone

- `product_taxpayer_360_daily`
- `product_obligation_gap_analysis`
- `product_filing_compliance_daily`
- `product_payment_compliance_daily`
- `product_refund_risk_features`
- `product_einvoice_network_edges`
- `product_payroll_reconciliation`
- `product_platform_seller_income`
- `product_debt_priority`
- `product_case_outcomes`
- `product_migration_readiness`
- `product_policy_simulation_dataset`

### Warehouse dimensional model

#### Dimensions

| Dimension            | Grain                                          |
|----------------------|------------------------------------------------|
| `DimTaxpayer`        | taxpayer SCD2 row.                             |
| `DimLegalEntityType` | taxpayer type/legal form.                      |
| `DimIdentifierType`  | identifier classification.                     |
| `DimObligation`      | obligation definition/version.                 |
| `DimTaxType`         | tax type.                                      |
| `DimPeriod`          | calendar/fiscal/tax period.                    |
| `DimDate`            | date.                                          |
| `DimGeography`       | region/province/district/office.               |
| `DimIndustry`        | industry/activity.                             |
| `DimChannel`         | portal/bank/office/API.                        |
| `DimCaseType`        | audit/debt/refund/investigation/dispute.       |
| `DimNoticeType`      | notice/treatment type.                         |
| `DimRuleVersion`     | obligation/assessment/compliance rule version. |
| `DimMigrationCohort` | migration wave/cohort.                         |

#### Facts

| Fact | Grain | Measures |
|-------------------------|---------------------------|---------------------|
| `FactObligationPeriod` | taxpayer + obligation + period | count, status, due flags. |
| `FactDeclaration` | declaration | filed count, late days, prefill usage, amendments. |
| `FactAssessment` | assessment result | assessed amount, base, credits, exemptions. |
| `FactTaxAccountEntry` | ledger entry | debit/credit amount, balance effect. |
| `FactPayment` | receipt/allocation | paid amount, matched amount, suspense amount. |
| `FactRefund` | claim/decision/disbursement | claimed, offset, approved, disbursed, denied. |
| `FactComplianceRequirement` | due requirement | on-time/late/open, late days. |
| `FactComplianceAction` | action | sent count, response, conversion. |
| `FactCase` | case | opened, closed, outcome, assessed uplift. |
| `FactDebt` | taxpayer + obligation + period + day/month | outstanding, age, collection status. |
| `FactEInvoice` | invoice | taxable amount, VAT amount, anomaly flags. |
| `FactMigrationQuality` | taxpayer/cohort/snapshot | identity score, account diff, obligation gaps. |
| `FactDataQuality` | dataset/rule/date | pass/fail counts, severity. |

### Graph model

#### Vertices

| Vertex               | Key                             |
|----------------------|---------------------------------|
| `LegalTaxpayer`      | `legal_taxpayer_sk` token.      |
| `IndividualTaxpayer` | subtype token.                  |
| `CompanyTaxpayer`    | subtype token.                  |
| `TaxArrangement`     | arrangement token.              |
| `Division`           | division token.                 |
| `Invoice`            | invoice token.                  |
| `Payment`            | payment token.                  |
| `BankAccountToken`   | tokenized account.              |
| `AddressToken`       | tokenized/standardized address. |
| `DeviceToken`        | tokenized device/login signal.  |
| `PhoneEmailToken`    | tokenized contact.              |
| `Case`               | case token.                     |
| `Notice`             | notice token.                   |

#### Edges

| Edge | From -\> To | Attributes |
|-------------------|----------------------------|-------------------------|
| `OWNS` | taxpayer -\> company/asset | percent, dates, source. |
| `CONTROLS` | taxpayer -\> taxpayer/arrangement | role, dates. |
| `DIRECTOR_OF` | individual -\> company | dates. |
| `EMPLOYED_BY` | individual -\> company | dates, payroll source. |
| `REPRESENTS` | actor -\> taxpayer | authority type, dates. |
| `PARTICIPATES_IN` | taxpayer -\> arrangement | role, liability share. |
| `DIVISION_OF` | division -\> company | dates. |
| `GROUP_MEMBER_OF` | taxpayer -\> group | role, allocation. |
| `ISSUED_INVOICE_TO` | supplier -\> buyer | invoice count, amount, period. |
| `PAID` | payer -\> payment | amount, timestamp. |
| `RECEIVED_PAYMENT` | payment -\> taxpayer | amount, allocation. |
| `SHARES_ADDRESS` | taxpayer -\> address token | dates, confidence. |
| `SHARES_BANK_ACCOUNT` | taxpayer -\> bank token | dates, confidence. |
| `USES_DEVICE` | taxpayer -\> device token | dates, confidence. |
| `HAS_CASE` | taxpayer -\> case | case type/status. |

#### Graph analytics outputs

- network risk score;
- suspicious connected parties;
- invoice cycle detection;
- common control clusters;
- refund mule patterns;
- hidden related-party relationships;
- officer assignment anomalies;
- shell/phoenix company indicators.

### Feature store model

| Feature table | Grain | Examples |
|---------------------------|---------------|-------------------------------|
| `fs_taxpayer_behavior_monthly` | taxpayer + month | filings late, payments late, amendments, notices. |
| `fs_invoice_network_monthly` | taxpayer + month | supplier concentration, circularity score, invalid counterparties. |
| `fs_refund_claim` | refund claim | credit origin, amount ratio, risk score, history. |
| `fs_debt_recovery` | taxpayer + debt episode | prior payment plan success, contactability, asset indicators. |
| `fs_payroll_reconciliation` | employer + period | payroll mismatch, employee count changes. |
| `fs_migration_readiness` | taxpayer + snapshot | identity confidence, ledger diff, obligation gap. |

### Data retention and history

- SOR records: retain according to tax law, audit, litigation, archival, and data law requirements.
- Raw facts: retain with lineage and evidence controls.
- Warehouse aggregates: retain for policy and trend analysis.
- Graph tokens: expire or rotate where privacy policy requires.
- Model features: retain as needed for model audit, dispute, and re-performance.
- Sensitive identifiers: minimize retention of raw values; prefer token/hash and secure vault.

### Naming conventions

- Surrogate keys: `<entity>_sk`.
- External identifiers: never named `id` alone; use `external_identifier_sk` or `source_object_id`.
- Dates: distinguish `effective_date`, `posting_date`, `observed_date`, `received_date`, `recorded_date`.
- Periods: always include start and end dates, not only label.
- JSON: suffix `_json` and validate with schema reference.
- Status: use controlled domains with lifecycle diagrams.

## Additional implementation guidance from the broader architecture package

### Data Platform: SOR, ODS, Lakehouse, Warehouse, Graph, and AI Data

### Data platform vision

The data platform should turn tax administration from retrospective form processing into continuous, evidence-based administration. It must serve five audiences:

1.  Taxpayers and agents, who need clear current account data and prefilled services.
2.  Officers, who need reliable current operational data for service, casework, debt, and disputes.
3.  Managers, who need performance dashboards and workload management.
4.  Analysts and policy teams, who need historical and conformed analytical data.
5.  AI and risk systems, which need governed, high-quality, explainable data and features.

### Data architecture principles

1.  Legal SOR first. The system of record for legal data is owned by domains and protected by strict controls.
2.  ODS for current operations. Operational views should be optimized for fast read access and current-state decisions.
3.  Warehouse for official analytics. Conformed dimensions and facts should support consistent national reporting.
4.  Lakehouse for scale and flexibility. Raw and curated data should support high-volume invoices, logs, events, model training, and discovery.
5.  Graph for relationships. Network intelligence requires a graph layer with purpose-specific access controls.
6.  Metadata everywhere. Catalog, lineage, quality, retention, sensitivity, and ownership must be captured.
7.  Data products, not data dumps. Domains publish governed data products with service expectations.
8.  Privacy by design. Data minimization, masking, tokenization, and lawful-use controls are mandatory.
9.  Reconciliation by design. SOR, ODS, warehouse, and accounting summaries must reconcile to authoritative postings and events.
10. AI-ready but controlled. AI features use governed context packs and feature stores, not uncontrolled access.

### Data zones

| Zone | Name | Purpose | Typical storage | Access pattern |
|------|----------|-----------------|----------------------|-------------------|
| Z0 | Domain SOR | Legal records and transactions | relational DB, document store | domain APIs only |
| Z1 | Event log | Immutable business state changes | event streaming/log | producers/consumers, replay |
| Z2 | ODS | Current operational state | relational/columnar/search | portals, officers, operational reports |
| Z3 | Raw lake | Original extracts/events/files | object/lake storage | restricted data engineering |
| Z4 | Curated lake | cleaned, standardized data | lakehouse tables | analytics, risk, data science |
| Z5 | Feature store | ML/AI features | feature platform | models, risk scoring |
| Z6 | Enterprise DWH | official facts/dimensions | warehouse/lakehouse | BI, reporting, policy |
| Z7 | Semantic layer | governed metrics | semantic model | dashboards, self-service BI, AI query |
| Z8 | Graph | networks and relationships | graph DB/engine | risk, casework, investigation |
| Z9 | Archive | long-term legal/historical archive | WORM/object/archive | retention/legal retrieval |

### System of record design

#### SOR ownership

Each legal entity must have one owning domain. Other domains may hold references or read models, not competing records.

| SOR cluster | Owning domain | Examples |
|------------------|-------------------|------------------------------------|
| Taxpayer master | Taxpayer Master | taxpayer, identifiers, addresses, relationships |
| Registration | Registration | registration application, lifecycle event |
| Obligation/period | Obligation | obligation, obligation period, filing requirement |
| Rules/forms | Rules Workbench | rule set, rule version, form schema, legal reference |
| Return/assessment | Filing and Assessment | return filing, return line, assessment, assessment line |
| Invoice/third-party | E-invoice/Transaction | e-invoice, payroll report, platform report, customs link |
| Ledger/payment | Ledger and Payment | posting, payment, allocation, refund, offset |
| Notices | Communication | notice, template, delivery receipt, message |
| Service | Taxpayer Service | interaction, service request, appointment, complaint |
| Risk/case | Compliance | risk score, case, scope, evidence, action, decision |
| Debt | Debt Collection | debt item, collection case, payment plan, enforcement action |
| Dispute | Dispute/Appeal | objection, appeal, litigation record, decision |
| AI governance | AI Platform | context pack, AI interaction, model card, review record |

#### SOR technical controls

- ACID transactions for legal state changes.
- Foreign-key or equivalent integrity within domains.
- Idempotent command handling.
- Immutable audit logs for sensitive changes.
- Append-only records for postings, events, case actions, notices, and AI interactions.
- Strict deletion prohibition for legal records; use status, retention workflow, and archive.
- Encryption at rest and in transit.
- Data masking/tokenization for identifiers.
- Separation of production and non-production data.

#### SOR table families

The core table families are canonicalised below. Earlier `mdm_taxpayer` naming is retired in favour of `LEGAL_TAXPAYER` for SOR and `conformed_legal_taxpayer` / `dim_legal_taxpayer` for analytical layers:

    legal_taxpayer
    external_identifier
    taxpayer_address_version
    taxpayer_contact_point
    taxpayer_relationship
    reg_application
    reg_lifecycle_event
    obl_tax_obligation
    obl_period
    fil_return
    fil_return_line
    fil_assessment
    fil_assessment_line
    trx_einvoice
    trx_einvoice_line
    trx_payroll_report
    trx_withholding_record
    trx_platform_report
    fin_ledger_posting
    fin_payment
    fin_payment_allocation
    fin_refund_claim
    fin_offset
    com_notice
    com_notice_delivery
    svc_service_request
    svc_interaction
    risk_score
    case_compliance_case
    case_scope
    case_evidence
    case_action
    debt_item
    debt_payment_plan
    debt_enforcement_action
    disp_objection
    disp_appeal
    rules_legal_reference
    rules_rule_set
    rules_rule_version
    rules_form_schema
    ai_context_pack
    ai_interaction

### Operational Data Store design

#### ODS purpose

The ODS provides near-real-time current views needed by portals, officer workbenches, contact centers, operational dashboards, and workflow routing. It should not be the legal SOR, but it must be reconcilable to the SOR.

#### ODS update patterns

| Pattern | Use |
|-----------------|-------------------------------------------------|
| Event projection | preferred for current state from domain events |
| CDC replication | when event coverage is incomplete or for legacy coexistence |
| API materialization | for composite views like taxpayer 360 |
| Scheduled refresh | lower urgency views such as daily debt snapshots |
| Search indexing | taxpayer/case/document search |

#### Priority ODS views

##### `ods_taxpayer_360_current`

Fields:

- taxpayer_id;
- primary_identifier_masked;
- display_name;
- taxpayer_type;
- segment;
- status;
- managing_office;
- current_addresses;
- current_contacts;
- active_roles;
- active_relationship_count;
- active_obligation_count;
- open_period_count;
- overdue_filing_count;
- outstanding_balance;
- credit_balance;
- open_case_count;
- latest_notice_date;
- risk_tier;
- service_alerts;
- data_quality_score.

##### `ods_obligation_period_status_current`

Fields:

- taxpayer_id;
- obligation_id;
- tax_type;
- regime;
- period_id;
- period_label;
- period_start;
- period_end;
- filing_due_date;
- payment_due_date;
- filing_status;
- assessment_status;
- payment_status;
- balance;
- latest_return_id;
- latest_assessment_id;
- current_case_flag;
- dispute_flag.

##### `ods_taxpayer_account_balance_current`

Fields:

- taxpayer_id;
- tax_account_id;
- obligation_id;
- period_id;
- tax_type;
- principal_balance;
- penalty_balance;
- interest_balance;
- credit_balance;
- disputed_balance;
- collectible_balance;
- last_posting_date;
- reconciliation_status.

##### `ods_filing_work_queue`

Fields:

- period_id;
- taxpayer_id;
- tax_type;
- due_date;
- days_to_due;
- days_overdue;
- expected_return_flag;
- filed_flag;
- validation_error_flag;
- taxpayer_segment;
- assigned_office;
- risk_tier;
- recommended_treatment.

##### `ods_payment_reconciliation_exceptions`

Fields:

- exception_id;
- payment_id;
- taxpayer_candidate;
- amount;
- received_at;
- channel;
- exception_type;
- age_days;
- assigned_queue;
- status.

##### `ods_refund_queue_current`

Fields:

- refund_claim_id;
- taxpayer_id;
- period_id;
- claim_amount;
- eligible_amount;
- risk_tier;
- verification_status;
- offset_amount;
- assigned_officer;
- target_decision_date;
- status.

##### `ods_case_workbench_current`

Fields:

- case_id;
- taxpayer_id;
- case_type;
- status;
- priority;
- assigned_office;
- assigned_officer;
- scope_summary;
- current_deadline;
- next_action;
- risk_score;
- outcome_to_date;
- ai_summary_available_flag.

##### `ods_debt_inventory_current`

Fields:

- debt_id;
- taxpayer_id;
- period_id;
- tax_type;
- principal_balance;
- penalty_balance;
- interest_balance;
- total_balance;
- age_bucket;
- collection_stage;
- payment_plan_status;
- enforcement_status;
- collectability_score.

### Lakehouse design

#### Raw zone

Store source events and files unchanged, with metadata:

- source_system;
- ingestion_time;
- file/event hash;
- schema version;
- data classification;
- retention class;
- lineage ID;
- processing status.

Raw datasets:

- domain events;
- legacy extracts;
- e-invoice streams;
- payroll/withholding reports;
- platform reports;
- bank/Treasury files;
- customs extracts;
- portal clickstream/telemetry with privacy controls;
- call center transcripts where approved;
- document metadata;
- AI interaction metadata.

#### Curated zone

Curated datasets are cleaned, conformed, quality-checked, and partitioned.

Examples:

- `curated_taxpayer_identity_history`;
- `curated_obligation_period_history`;
- `curated_return_line_history`;
- `curated_assessment_history`;
- `curated_ledger_posting_history`;
- `curated_einvoice_header_line`;
- `curated_payroll_withholding`;
- `curated_platform_seller_transactions`;
- `curated_payment_reconciliation`;
- `curated_case_actions`;
- `curated_notice_delivery`;
- `curated_service_interactions`.

#### Feature store

Feature families:

| Feature family | Examples |
|-----------------|-------------------------------------------------------|
| Filing behavior | on-time filing rate, amendment frequency, nil return pattern |
| Payment behavior | on-time payment rate, partial payments, debt age, payment-plan default |
| Invoice behavior | sales volatility, input/output VAT ratio, cancellation rate, counterparty risk |
| Payroll/withholding | employer remittance gap, employee mismatch, income volatility |
| Platform activity | seller turnover, account linkage, payment method diversity |
| Relationship graph | degree centrality, shared address count, high-risk counterparty distance |
| Service behavior | contact frequency, unresolved complaints, guidance usage |
| Case outcomes | prior adjustments, penalty history, audit finding types |

Feature store controls:

- feature owner;
- lawful-use purpose;
- data lineage;
- training/serving consistency;
- drift monitoring;
- retention;
- access restrictions;
- exclusion of prohibited features if policy requires.

### Enterprise data warehouse model

#### Modeling approach

The warehouse should use conformed dimensions and facts, with Data Vault or equivalent raw history behind it if needed. The user-facing analytical model should be intuitive and stable.

Core conformed dimensions:

- DimTaxpayer;
- DimTaxpayerSegment;
- DimIdentifierType;
- DimTaxType;
- DimObligation;
- DimPeriod;
- DimDate;
- DimTaxOffice;
- DimAdministrativeUnit;
- DimEconomicActivity;
- DimChannel;
- DimForm;
- DimRuleVersion;
- DimPaymentMethod;
- DimNoticeType;
- DimCaseType;
- DimRiskTier;
- DimDebtStage;
- DimAgent;
- DimSoftwareProvider;
- DimPlatform;
- DimLegalReference.

Core facts:

- FactRegistration;
- FactObligationPeriod;
- FactReturnFiling;
- FactReturnLine;
- FactAssessment;
- FactLedgerPosting;
- FactPayment;
- FactPaymentAllocation;
- FactRefund;
- FactEInvoice;
- FactEInvoiceLine;
- FactPayrollWithholding;
- FactPlatformSellerTransaction;
- FactNoticeDelivery;
- FactServiceInteraction;
- FactRiskScore;
- FactComplianceCase;
- FactCaseAction;
- FactDebtInventoryDaily;
- FactDebtCollectionAction;
- FactDispute;
- FactRevenueDaily;
- FactOperationalSLA;
- FactDataQuality;
- FactAIInteraction.

#### Dimension examples

##### `DimTaxpayer`

- taxpayer_key;
- taxpayer_id;
- taxpayer_type;
- current_segment;
- residency_status;
- managing_office_key;
- administrative_unit_key;
- digital_service_level;
- status;
- effective_from;
- effective_to;
- is_current;
- privacy_classification.

Slowly changing type 2 for changes in segment, office, status, address region, and digital service level.

##### `DimObligation`

- obligation_key;
- obligation_id;
- taxpayer_id;
- tax_type_key;
- regime;
- filing_frequency;
- start_date;
- end_date;
- status;
- source_rule_version_key.

##### `DimPeriod`

- period_key;
- period_id;
- obligation_id;
- tax_type_key;
- period_type;
- period_label;
- start_date_key;
- end_date_key;
- filing_due_date_key;
- payment_due_date_key;
- fiscal_year;
- quarter;
- month.

#### Fact examples

##### `FactReturnFiling`

Grain: one return filing version.

Measures:

- filing_count;
- filed_on_time_flag;
- days_late;
- validation_error_count;
- amendment_sequence;
- tax_payable_reported;
- credit_reported;
- refund_requested;
- processing_time_minutes.

Foreign keys:

- taxpayer_key;
- obligation_key;
- period_key;
- tax_type_key;
- office_key;
- channel_key;
- form_key;
- rule_version_key;
- agent_key;
- software_provider_key;
- filing_date_key.

##### `FactAssessment`

Grain: one assessment version.

Measures:

- assessed_tax_amount;
- penalty_amount;
- interest_amount;
- credit_amount;
- total_payable;
- adjustment_amount;
- audit_adjustment_flag;
- assessment_count.

##### `FactLedgerPosting`

Grain: one ledger posting.

Measures:

- posting_amount;
- debit_amount;
- credit_amount;
- outstanding_effect_amount.

Dimensions:

- taxpayer;
- tax type;
- obligation;
- period;
- date;
- posting type;
- office;
- source document type;
- revenue code.

##### `FactEInvoiceLine`

Grain: one invoice line.

Measures:

- taxable_amount;
- tax_amount;
- total_amount;
- quantity;
- discount;
- line_count.

Dimensions:

- seller taxpayer;
- buyer taxpayer;
- date;
- tax type/rate;
- economic activity;
- product/service category;
- invoice status;
- source software.

##### `FactDebtInventoryDaily`

Grain: one debt item per day.

Measures:

- principal_balance;
- penalty_balance;
- interest_balance;
- total_balance;
- age_days;
- collectible_amount;
- disputed_amount;
- payment_plan_amount.

##### `FactComplianceCase`

Grain: one case.

Measures:

- case_count;
- days_open;
- adjustment_amount;
- penalty_amount;
- recovered_amount;
- evidence_count;
- action_count;
- outcome_success_flag.

### Analytical marts

#### Revenue mart

Questions answered:

- How much was collected by tax type, office, region, sector, and period?
- What is the gap between assessed and paid amounts?
- What is the revenue impact of policy changes?
- Which segments drive revenue growth or decline?

Facts:

- FactRevenueDaily;
- FactLedgerPosting;
- FactPayment;
- FactAssessment.

#### Compliance mart

Questions answered:

- Which taxpayers are late filing or late paying?
- Which sectors have abnormal invoice behavior?
- Which compliance campaigns work?
- What risk indicators predict audit yield?

Facts:

- FactReturnFiling;
- FactPayment;
- FactRiskScore;
- FactComplianceCase;
- FactEInvoiceLine.

#### Taxpayer service mart

Questions answered:

- Which channels are taxpayers using?
- Which questions create repeated contacts?
- Are taxpayers completing journeys digitally?
- Which offices have service backlogs?

Facts:

- FactServiceInteraction;
- FactNoticeDelivery;
- FactOperationalSLA;
- portal telemetry summaries.

#### Debt mart

Questions answered:

- How much debt is collectible?
- What is the age distribution of debt?
- Which collection treatments are effective?
- Which payment plans are at risk?

Facts:

- FactDebtInventoryDaily;
- FactDebtCollectionAction;
- FactPayment;
- FactLedgerPosting.

#### Refund mart

Questions answered:

- How fast are refunds processed?
- Which refund claims are high-risk?
- How much refund was offset to debt?
- What is the post-refund adjustment rate?

Facts:

- FactRefund;
- FactRiskScore;
- FactLedgerPosting;
- FactComplianceCase.

#### E-commerce and digital economy mart

Questions answered:

- Which platform sellers are approaching or crossing thresholds?
- Are platform reports consistent with invoices and payments?
- Which platform sectors show under-registration risk?
- How do platform operator reports affect compliance?

Facts:

- FactPlatformSellerTransaction;
- FactEInvoiceLine;
- FactReturnFiling;
- FactPayment;
- FactRiskScore.

#### Policy simulation mart

Questions answered:

- How would a new rate, threshold, exemption, or filing frequency affect revenue and taxpayers?
- Which taxpayer segments would be affected?
- What operational workload would be created?

Inputs:

- historical returns;
- invoices;
- payments;
- taxpayer segments;
- rules;
- macroeconomic assumptions.

Outputs:

- simulated revenue;
- affected taxpayer counts;
- burden estimates;
- risk changes;
- filing/refund/debt workload impacts.

### Knowledge graph model

#### Graph nodes

- Taxpayer;
- Individual;
- Organization;
- BusinessHousehold;
- Address;
- ContactPoint;
- BankAccount;
- Device;
- Invoice;
- PlatformAccount;
- Employer;
- Employee;
- CustomsDeclaration;
- Obligation;
- Period;
- Return;
- Payment;
- Case;
- Evidence;
- Notice;
- TaxAgent;
- SoftwareProvider.

#### Graph relationships

- HAS_IDENTIFIER;
- HAS_ADDRESS;
- SHARES_ADDRESS_WITH;
- HAS_CONTACT;
- SHARES_CONTACT_WITH;
- DIRECTOR_OF;
- SHAREHOLDER_OF;
- BENEFICIAL_OWNER_OF;
- EMPLOYED_BY;
- DEPENDENT_OF;
- SPOUSE_OF;
- AGENT_FOR;
- SELLS_ON_PLATFORM;
- ISSUED_INVOICE_TO;
- BOUGHT_FROM;
- PAID_FROM_BANK_ACCOUNT;
- OWNS_BANK_ACCOUNT;
- FILED_RETURN_FOR;
- HAS_OBLIGATION;
- HAS_PERIOD;
- UNDER_CASE;
- RELATED_TO_CASE;
- SUPPLIED_EVIDENCE;
- LINKED_TO_DEVICE;
- CUSTOMS_PARTY_TO;
- SUCCESSOR_OF;

#### Graph use cases

- detect business household splitting across family members;
- identify invoice fraud rings;
- link e-commerce platform accounts to taxpayers;
- reveal common bank accounts/addresses/devices;
- support related-party audits;
- prioritize debt collection by related entities/assets;
- enrich taxpayer 360 for officers;
- support case scope expansion with legal review;
- find high-risk tax agents/software providers by client outcomes.

#### Graph controls

- Graph edges must have source and confidence.
- Sensitive relationships require legal basis and restricted access.
- Risk scores using graph features must be explainable.
- Officers should see evidence behind graph links.
- Graph-derived suspicion alone should not be a final legal decision.

### Semantic metrics layer

The semantic layer should define official metrics once.

Examples:

| Metric | Definition |
|----------------------|--------------------------------------------------|
| On-time filing rate | filed expected returns on/before due date divided by expected returns |
| On-time payment rate | amount paid by due date divided by amount due by due date |
| E-filing rate | electronic returns divided by all returns |
| Straight-through processing rate | returns/refunds/payments processed without manual intervention divided by total |
| Refund cycle time | time from complete claim to decision/payment |
| Debt age | days from due date to reporting date for unpaid liability |
| Collectible debt ratio | collectible debt divided by total outstanding debt |
| Audit yield | net assessment/revenue impact per audit case or staff day |
| Contact resolution rate | resolved first contact divided by total contacts |
| Data quality score | weighted score of completeness, validity, uniqueness, timeliness |

Metrics must have owner, formula, grain, filters, source tables, refresh frequency, and certification status.

### Data governance operating model

#### Roles

- Chief Data Officer or equivalent.
- Domain data owner.
- Data steward.
- Data custodian/engineering owner.
- Privacy officer.
- Security officer.
- Records manager.
- Model owner.
- Data product consumer representative.

#### Governance forums

- Data Governance Council.
- Critical Data Element Board.
- Data Quality Working Group.
- Metadata and Lineage Forum.
- AI/Model Risk Board.
- Interagency Data Sharing Board.
- Records Retention and Legal Hold Board.

#### Data product checklist

Each data product must define:

- name;
- purpose;
- owner;
- source systems;
- schema;
- lineage;
- quality checks;
- data classification;
- access policy;
- refresh frequency;
- retention;
- known limitations;
- consumer support contact.

### Data lineage

Lineage should connect:

    source record -> event/extract -> raw lake -> curated table -> ODS projection -> warehouse fact/dimension -> report/dashboard/model/AI context pack

Lineage is especially critical for:

- assessments;
- penalties and interest;
- refund decisions;
- audit evidence;
- risk scores;
- AI outputs;
- public statistics;
- policy simulations.

### Data quality framework

#### Quality dimensions

- completeness;
- validity;
- consistency;
- uniqueness;
- timeliness;
- accuracy;
- referential integrity;
- reconciliation;
- lineage completeness;
- privacy classification coverage.

#### Quality levels

| Level    | Description                                                      |
|---------|-------------------------------------------------|
| Critical | failures can affect legal decisions, money, identity, or privacy |
| High     | failures affect service, operations, or reporting                |
| Medium   | failures affect analytics or convenience                         |
| Low      | minor data issues                                                |

#### Quality workflow

1.  Define critical data element.
2.  Define rule.
3.  Run checks automatically.
4.  Create issue when check fails.
5.  Assign steward or domain owner.
6.  Correct source if possible.
7.  Publish quality status.
8.  Track trend and root cause.

### Reconciliation framework

Required reconciliations:

- return assessments to ledger postings;
- ledger postings to taxpayer balances;
- payments received to bank/Treasury confirmations;
- payment allocations to posting totals;
- refund approvals to Treasury refund payments;
- invoice totals to return declarations;
- payroll withholding to employer payments;
- ODS current balances to ledger SOR;
- warehouse facts to SOR control totals;
- legacy and new platform balances during migration.

Reconciliation exceptions should have workflow, owner, aging, materiality, and closure reason.

### Data access and privacy controls

#### Access patterns

- Attribute-based access control for sensitive taxpayer data.
- Row-level security by office/jurisdiction/assignment where appropriate.
- Column masking for identifiers and sensitive data.
- Purpose-based access for analytics and AI.
- Just-in-time privileged access.
- Data-sharing agreements for external consumers.

#### Privacy techniques

- minimization;
- pseudonymization;
- tokenization;
- aggregation;
- differential privacy for public/statistical outputs where appropriate;
- retention and disposal;
- consent/delegation tracking;
- audit logs.

### AI and analytics data governance

AI/risk models must use governed datasets.

Model documentation should include:

- purpose;
- business owner;
- model owner;
- data sources;
- lawful basis;
- feature list;
- excluded/prohibited features;
- training period;
- validation metrics;
- fairness/bias review if applicable;
- explainability method;
- decision impact;
- human review process;
- monitoring metrics;
- retraining policy;
- retirement policy.

### Data retention and archival

Retention must be legally validated. The platform should support configurable retention by class:

- taxpayer master history;
- returns and assessments;
- ledger postings;
- payments;
- invoices;
- case evidence;
- notices and delivery receipts;
- service interactions;
- access logs;
- AI interactions;
- analytical aggregates;
- backups and archives.

Archive requirements:

- immutable storage for legal records;
- searchable metadata;
- legal hold;
- restoration process;
- disposal approval workflow;
- audit evidence of deletion/destruction where permitted.

### Data platform implementation roadmap

#### Phase 1 - Foundation

- Establish data catalog and critical data elements.
- Publish taxpayer, obligation, period, return, ledger, payment ODS views.
- Implement event schemas and schema registry.
- Build raw lake ingestion from new platform and key legacy systems.
- Create initial warehouse dimensions and facts for revenue, filing, payment, debt.
- Implement reconciliation dashboards.

#### Phase 2 - Advanced operations

- Add e-invoice curated datasets.
- Add payroll/withholding and platform reporting datasets.
- Build taxpayer 360 ODS and officer search.
- Build risk feature store.
- Build case and debt marts.
- Implement graph pilot for invoice and relationship risk.

#### Phase 3 - AI and transformation

- Implement AI context-pack data service.
- Implement policy simulation mart.
- Implement advanced tax gap analytics.
- Implement self-service semantic layer for authorized users.
- Implement automated data-quality remediation suggestions.
- Expand graph and ML features nationally.

### Data engineering standards for implementation

- Use schema registry for events and data products.
- Use partitioning for high-volume invoice/payment/event tables.
- Use late-arriving data handling.
- Use idempotent ingestion.
- Track processing status and data quality at batch/event level.
- Separate technical timestamps from business effective dates.
- Preserve source record hash.
- Implement replay and backfill process.
- Implement data contract tests.
- Never bypass domain APIs for legal state changes.

### Analytics and reporting catalog

Priority dashboards:

1.  National revenue collection dashboard.
2.  Filing compliance dashboard.
3.  Payment and arrears dashboard.
4.  Refund processing and risk dashboard.
5.  E-invoice anomaly dashboard.
6.  Business household and e-commerce dashboard.
7.  Compliance case performance dashboard.
8.  Audit yield and cycle-time dashboard.
9.  Debt collection dashboard.
10. Dispute and appeal dashboard.
11. Taxpayer service dashboard.
12. Data quality dashboard.
13. System availability and performance dashboard.
14. AI use and governance dashboard.
15. Policy simulation dashboard.

### Relationship between this document and the appendix

This document defines the target data platform architecture and operating model. The former reference to the missing legacy data-model appendix has been removed because that appendix is not included in this package. Any unique baseline inventory content has been absorbed into this document and the schema catalogue in `19_schema_and_contract_catalogue.md`.

### Signed reconciliation evidence

Daily, end-of-period, migration, and dual-run reconciliation outputs are legal-operational evidence. Each reconciliation report must be:

- generated from versioned input datasets with row counts, sums, control totals, and exception lists;
- hashed with SHA-256 or stronger;
- signed by the reconciliation service and accountable officer or approved service account;
- stored in WORM-capable evidence storage with legal hold;
- linked to source dataset versions, rule versions, and remediation cases;
- retained according to records policy and recoverable during audit defence.

# Reference Architecture and Technology

### Non-negotiable data sovereignty decision

All taxpayer master, identifier, ledger, case, notice, refund, debt, payment, e-invoice, document/evidence, AI-interaction, and security-audit data must reside in data centres physically located in the Socialist Republic of Vietnam. Disaster recovery for Tier 0 and Tier 1 services must use at least two Vietnamese geographies where available. Cross-border egress is prohibited except for narrowly scoped, legally authorised interagency, treaty, or support exchanges with explicit approval, minimisation, encryption, and audit evidence. This decision constrains all procurement and architecture choices.

## Reference architecture

### Reference Architecture

### Architecture objectives

The target architecture must support national-scale tax administration while allowing staged migration from existing systems. It should be modular, event-driven, API-first, data-rich, secure by design, AI-ready, and legally auditable.

The architecture is designed for the following characteristics:

- taxpayer-centered digital experience;
- service-based domain ownership;
- high-volume transaction ingestion, especially e-invoices and payments;
- high-availability core processing;
- strong auditability for legal records;
- historical analytical capability;
- flexible tax-rule evolution;
- agentic AI implementation and operations;
- integration with government and market ecosystems;
- secure central-local operating model.

### Layered architecture

    Experience layer
      Taxpayer portal | Business portal | Agent portal | Officer workbench | Mobile | Contact center | API marketplace

    Application/domain layer
      Taxpayer master | Registration | Obligation | Returns | Assessment | Ledger | Payments | Refunds
      Notices | Compliance risk | Audit cases | Debt | Disputes | Service requests | Rules | Documents

    Intelligence layer
      Operational risk scoring | Knowledge graph | AI copilots | RAG knowledge services | Decision support

    Integration layer
      API gateway | Event streaming | Batch/file exchange | Legacy adapters | Partner onboarding | Schema registry

    Data layer
      Domain SOR stores | ODS | Lakehouse | Data warehouse | Semantic layer | MDM | Metadata/catalog | Search

    Platform layer
      IAM | Secrets | Encryption | Observability | Workflow | DevSecOps | Kubernetes | Messaging | Object storage

    Governance layer
      Privacy | Cybersecurity | Records | Data quality | Model risk | Audit | Policy/rules approval

### Architectural styles

#### Domain-oriented modular services

Each major business capability should have a bounded context with owned data and APIs. A domain may contain multiple microservices, but domain ownership matters more than service count.

Recommended domain grouping:

| Domain group | Services |
|-------------------|-----------------------------------------------------|
| Identity and access | IAM adapter, taxpayer login, officer login, delegation, consent, session risk |
| Taxpayer master | taxpayer profile, identifiers, relationships, contact, address, lifecycle |
| Core processing | registration, obligations, periods, filing, returns, assessments, tax rules |
| Financial processing | ledger, payments, reconciliation, revenue accounting, refunds, offsets |
| Compliance | risk engine, case selection, audit, investigation, campaigns, evidence |
| Collection and dispute | debt, enforcement, objections, appeals, litigation |
| Communication | notices, digital mailbox, templates, service requests, contact center |
| Data and intelligence | ODS, lakehouse, DWH, graph, AI platform, semantic layer |
| Ecosystem | API marketplace, software provider certification, partner gateways |
| Platform operations | workflow, document storage, observability, configuration, feature flags |

#### Event-driven processing

Events are the backbone for decoupled processing. Every legal or operational state change should emit a business event.

Examples:

- `TaxpayerRegistered`
- `TaxpayerIdentifierChanged`
- `ObligationCreated`
- `PeriodOpened`
- `ReturnSubmitted`
- `ReturnAccepted`
- `AssessmentPosted`
- `PaymentReceived`
- `PaymentMatched`
- `RefundClaimed`
- `RefundApproved`
- `NoticeIssued`
- `RiskScoreChanged`
- `CaseOpened`
- `DebtCreated`
- `DisputeFiled`
- `DelegationGranted`
- `EInvoiceAccepted`
- `PayrollReportReceived`

Events should be immutable, schema-versioned, signed or otherwise tamper-evident for critical domains, and retained according to event-retention policy.

#### API-first integration

All channels and partners should use canonical APIs. User interfaces are API consumers, not owners of business logic. APIs should be versioned, documented, rate-limited, monitored, and tested through contract tests.

API categories:

- Internal domain APIs.
- Officer APIs.
- Taxpayer APIs.
- Agent APIs.
- Certified software APIs.
- Bank/payment APIs.
- Government agency APIs.
- Data provider/reporting APIs.
- Analytics and read-only APIs.

#### Rules-as-code

Tax law changes must be expressed through controlled rule artifacts where possible. Rules should be machine-executable, human-readable, testable, explainable, versioned, and legally referenced.

Rules should include:

- applicability rules;
- registration and obligation determination rules;
- tax calculation formulas;
- return validation rules;
- e-invoice validation rules;
- due-date rules;
- penalty and interest rules;
- refund eligibility rules;
- risk indicators;
- workflow routing rules;
- notice template selection rules.

#### Polyglot persistence with legal discipline

The platform may use different data stores for different needs, but SOR data must remain controlled and traceable.

| Store type | Use |
|--------------------|----------------------------------------------------|
| Relational SOR | legal taxpayer, obligation, return, assessment, ledger, payment, case records |
| Document/object store | evidence, attachments, forms, notices, AI narratives, large files |
| Search index | taxpayer search, document search, case search, knowledge search |
| Graph store | relationships, networks, risk graphs, case link analysis |
| Event log | immutable business event stream |
| ODS | current-state operational views |
| Lakehouse | raw, curated, and feature data for analytics/AI |
| Data warehouse | conformed facts/dimensions and official reporting |
| Cache | performance optimization only, never authoritative legal record |

### Experience architecture

#### Taxpayer portal

Audience: individuals, households, business households, small businesses.

Core journeys:

- create/link account;
- view taxpayer profile and obligations;
- update contact details;
- register/change/cease business activity;
- view filing calendar;
- file or accept prefilled return;
- view e-invoice and third-party data summary;
- pay tax and view receipts;
- apply for refund;
- view digital mailbox;
- ask for guidance;
- request correction;
- manage dependents;
- delegate to tax agent;
- view service requests and cases.

#### Business portal

Audience: companies, cooperatives, large enterprises, employers, platform operators.

Core journeys:

- manage enterprise profile and legal representatives;
- manage tax obligations by branch/outlet/project;
- submit returns and reports;
- view VAT/e-invoice reconciliation;
- manage payroll/withholding reports;
- make bulk payments;
- manage refund claims;
- manage notices and audit cases;
- authorize staff and agents;
- API credential management for approved systems.

#### Agent portal

Audience: tax agents, accountants, payroll providers, authorized representatives.

Core journeys:

- onboard and verify agent license;
- manage client list;
- request and accept authorization;
- perform scoped actions for clients;
- bulk file returns;
- receive client notices where authorized;
- manage evidence and case responses;
- track lodgement performance and exceptions.

#### Officer workbench

Audience: DoT officers at central, specialized, regional, and local offices.

Core journeys:

- search taxpayer;
- view taxpayer 360;
- manage registration and obligations;
- view periods, returns, assessments, ledger, payments, refunds;
- issue notices;
- work service requests;
- work audit/debt/dispute cases;
- view relationship graph;
- use AI copilot for summaries, evidence checklists, draft notices, and explanations;
- escalate, approve, and record decisions.

#### Contact center and assisted digital

The contact center should use the same APIs and taxpayer context as portals. It should support:

- authentication scripts;
- reason-for-access logging;
- guided workflows;
- call/chat transcript capture;
- knowledge-base search;
- service request creation;
- callback and appointment scheduling;
- escalation to local office or specialist team.

#### API marketplace and software-provider ecosystem

The platform should support certified external software for embedded compliance. Functions include:

- developer registration;
- sandbox environment;
- API documentation;
- sample code;
- schema validation;
- certification tests;
- production credentials;
- rate limits and quotas;
- monitoring;
- revocation and incident handling.

### Application architecture by domain

#### Taxpayer Master Domain

Responsibilities:

- golden taxpayer record;
- identifiers, including PIN, TIN, enterprise registration number, foreign identifiers;
- names and aliases;
- contact points and addresses;
- relationships and roles;
- master data quality and merge/split workflow;
- taxpayer lifecycle events.

Key APIs:

- `GET /taxpayers/{id}`
- `POST /taxpayers`
- `PATCH /taxpayers/{id}`
- `GET /taxpayers/{id}/relationships`
- `POST /taxpayers/{id}/relationships`
- `POST /taxpayers/resolve-identity`
- `POST /taxpayers/{id}/merge-request`

Key events:

- `TaxpayerCreated`
- `TaxpayerUpdated`
- `TaxpayerMerged`
- `RelationshipCreated`
- `AddressChanged`
- `IdentifierVerified`

#### Registration and Obligation Domain

Responsibilities:

- registration applications;
- tax account activation;
- obligation determination;
- period generation;
- filing frequency management;
- obligation lifecycle.

Key APIs:

- `POST /registrations`
- `GET /registrations/{id}`
- `POST /obligations/determine`
- `POST /taxpayers/{id}/obligations`
- `PATCH /obligations/{id}`
- `GET /obligations/{id}/periods`

Key events:

- `RegistrationSubmitted`
- `RegistrationApproved`
- `ObligationCreated`
- `ObligationChanged`
- `PeriodGenerated`
- `ObligationCeased`

#### Filing and Assessment Domain

Responsibilities:

- form schemas;
- return drafts and prefill;
- return lodgement;
- validation;
- assessment calculation;
- amendments;
- filing receipts.

Key APIs:

- `GET /periods/{periodId}/return-draft`
- `POST /returns`
- `POST /returns/{id}/validate`
- `POST /returns/{id}/submit`
- `POST /returns/{id}/amendments`
- `GET /assessments/{id}/explanation`

Key events:

- `ReturnDraftCreated`
- `ReturnSubmitted`
- `ReturnAccepted`
- `ReturnRejected`
- `AssessmentCalculated`
- `AssessmentPosted`
- `ReturnAmended`

#### Ledger, Payment, and Revenue Accounting Domain

Responsibilities:

- taxpayer account ledger;
- posting rules;
- payment initiation and receipt;
- payment matching and allocation;
- refunds, credits, offsets;
- revenue accounting and Treasury reconciliation.

Key APIs:

- `GET /taxpayers/{id}/account-statement`
- `POST /payments/initiate`
- `POST /payments/confirmations`
- `POST /ledger/postings`
- `POST /refunds`
- `POST /offsets`
- `GET /reconciliations/{id}`

Key events:

- `PaymentInitiated`
- `PaymentReceived`
- `PaymentMatched`
- `LedgerPostingCreated`
- `RefundClaimed`
- `RefundApproved`
- `OffsetApplied`
- `TreasuryReconciled`

#### Notice and Communication Domain

Responsibilities:

- notice templates;
- notice generation;
- digital mailbox;
- delivery tracking;
- taxpayer messages;
- reminders and nudges.

Key APIs:

- `POST /notices`
- `GET /taxpayers/{id}/mailbox`
- `POST /messages`
- `POST /reminders/schedule`
- `GET /notices/{id}/receipt`

Key events:

- `NoticeIssued`
- `NoticeDelivered`
- `NoticeRead`
- `MessageReceived`
- `ReminderSent`

#### Compliance Risk and Case Domain

Responsibilities:

- risk indicators;
- risk scoring;
- case selection;
- audit/investigation case management;
- evidence and document management;
- AI case assistant;
- outcome tracking.

Key APIs:

- `POST /risk/scores/calculate`
- `GET /risk/taxpayers/{id}`
- `POST /cases`
- `GET /cases/{id}`
- `POST /cases/{id}/scope`
- `POST /cases/{id}/actions`
- `POST /cases/{id}/ai/context-pack`
- `POST /cases/{id}/ai/draft-notice`

Key events:

- `RiskScoreCalculated`
- `RiskTierChanged`
- `CaseCandidateCreated`
- `CaseOpened`
- `CaseScopeChanged`
- `EvidenceAdded`
- `CaseDecisionRecorded`
- `CaseClosed`

#### Debt and Enforcement Domain

Responsibilities:

- debt inventory;
- collection segmentation;
- reminder workflow;
- payment plans;
- enforcement actions;
- insolvency/write-off.

Key APIs:

- `GET /taxpayers/{id}/debts`
- `POST /debts/{id}/payment-plans`
- `POST /debts/{id}/enforcement-actions`
- `POST /debts/{id}/writeoff-requests`

Key events:

- `DebtCreated`
- `DebtReminderSent`
- `PaymentPlanCreated`
- `PaymentPlanBreached`
- `EnforcementActionStarted`
- `DebtClosed`

#### Dispute and Appeal Domain

Responsibilities:

- objections;
- appeals;
- legal case files;
- deadlines;
- decisions;
- settlement and adjustment.

Key APIs:

- `POST /objections`
- `GET /objections/{id}`
- `POST /appeals`
- `POST /disputes/{id}/documents`
- `POST /disputes/{id}/decision`

Key events:

- `ObjectionFiled`
- `DisputeAccepted`
- `DisputeDecisionIssued`
- `AppealFiled`
- `SettlementRecorded`

### Data architecture

#### Data zones

| Zone | Purpose | Retention/control |
|---------------|-----------------------------|-----------------------------|
| SOR | Legal records owned by domains | strongest controls, legal retention |
| Event store | Business events and audit streams | immutable, schema versioned |
| ODS | Current operational views | near-real-time, role-filtered |
| Raw lake | Source extracts and event landing | lineage, access restricted |
| Curated lake | Cleaned, conformed data products | data quality checks |
| Feature store | ML/AI features | model governance, drift monitoring |
| Data warehouse | official analytics and reporting | conformed dimensions/facts |
| Semantic layer | business metrics and definitions | governed metrics catalog |
| Graph | relationship and network analytics | purpose-limited access |
| Search | indexed documents and records | security trimming |

#### Data product approach

Each domain should publish data products with:

- owner;
- schema;
- refresh frequency;
- quality rules;
- lineage;
- access classification;
- allowed purposes;
- retention rules;
- service-level expectations.

Examples:

- `taxpayer_master_current`
- `obligation_period_current`
- `return_filing_history`
- `taxpayer_account_balance_current`
- `payment_reconciliation_exceptions`
- `einvoice_transaction_curated`
- `risk_score_history`
- `audit_case_outcomes`
- `debt_inventory_daily`

### AI architecture

#### AI capabilities

| AI capability | Users | Examples |
|----------------|---------------|------------------------------------------|
| Taxpayer assistant | public users | explain obligation, guide filing, help find notices |
| Officer copilot | officers | summarize taxpayer 360, draft response, explain ledger movement |
| Audit copilot | auditors | build issue summary, evidence checklist, related-party map |
| Debt copilot | collectors | payment-plan recommendation, vulnerability checklist, draft reminder |
| Legal/rules assistant | policy/legal teams | compare law changes, draft rule tests, trace rule to legal source |
| Engineering agent | delivery teams | generate code, tests, schema migrations, API docs, data-quality checks |
| Analytics assistant | analysts | query semantic layer, explain KPIs, generate anomaly hypotheses |

#### Controlled AI context packs

AI should consume context packs rather than direct database access. A context pack includes:

- purpose and allowed use;
- requesting user and role;
- taxpayer/case identifiers;
- data sensitivity classification;
- source records with IDs and timestamps;
- relevant law/guidance citations;
- in-scope and out-of-scope boundaries;
- evidence reliability labels;
- redacted or minimized personal data where possible;
- instructions and output format;
- retention and audit policy.

#### AI guardrails

- No legal decision without authorization.
- No hidden data access outside context pack.
- No advice without source grounding for official guidance.
- No model training on protected taxpayer data unless explicitly approved and controlled.
- No production deployment without model card, risk assessment, testing, monitoring, and fallback.
- All AI-generated notices, assessments, penalties, audit conclusions, or dispute drafts must show human review status.

### Integration architecture

#### Integration patterns

| Pattern | Use |
|-------------------|-----------------------------------------------------|
| Synchronous API | identity check, return validation, payment initiation, taxpayer account query |
| Asynchronous event | return accepted, assessment posted, payment matched, notice issued |
| Bulk batch/file | legacy migration, partner reports, historical data loads |
| Streaming ingestion | high-volume e-invoice, cash-register sales, payment status, platform reports |
| RPA/adapter | temporary legacy integration only when APIs are unavailable |
| Data-sharing gateway | secure interagency data exchange |

#### Key external integrations

- National population/identity data.
- Enterprise/business registration.
- E-invoice systems and invoice software providers.
- Banks, payment intermediaries, State Treasury.
- Customs/import-export systems.
- Social insurance and payroll-related systems.
- E-commerce and digital platform operators.
- Tax agents and certified accounting software.
- Courts, enforcement agencies, land/asset registries where legally allowed.
- Other Ministry of Finance systems and public finance systems.

### Deployment architecture

#### Recommended production topology

- Container orchestration platform for services.
- Central national deployment with active-active or active-standby disaster recovery depending on service criticality.
- Separate environments: development, test, integration, pre-production, production, sandbox, training.
- Dedicated sandbox for external developers and certified software providers.
- API gateway and WAF at perimeter.
- Service mesh or equivalent for service-to-service security.
- Secrets management and key management.
- Central logging, metrics, tracing, and SIEM integration.
- Object storage with encryption and retention controls.
- Data platform with separated raw/curated/warehouse zones.

#### Availability tiers

| Tier | Services | Indicative expectation |
|----------------|---------------------------------------|-----------------|
| Tier 0 national critical | identity, filing intake, payment confirmation, ledger posting, e-invoice intake | highest availability and DR |
| Tier 1 operational critical | taxpayer account, officer workbench, notices, returns validation, ODS current view | high availability |
| Tier 2 important | case management, refunds, debt, risk scoring, contact center | resilient with queueing |
| Tier 3 analytical | DWH, model training, policy simulation, reporting | recoverable, scheduled |

### Technology selection principles

The final technology stack should be decided through enterprise architecture and procurement, but selection should follow these principles:

- prefer open standards and portable architectures;
- avoid vendor lock-in for core legal records;
- use proven relational databases for SOR transactions;
- use event streaming for integration and event history;
- use a lakehouse or equivalent for analytics and AI;
- use graph database/engine for relationship analytics;
- use search infrastructure for taxpayer, case, document, and knowledge discovery;
- use Kubernetes or equivalent for scalable deployment;
- use policy-as-code for security and infrastructure;
- require full observability and audit capability;
- require local regulatory compliance and data sovereignty.

### Legacy coexistence architecture

Modernization must not require all legacy systems to be replaced on day one.

Coexistence components:

- Legacy API adapter.
- Legacy data replication into ODS/lakehouse.
- Event bridge from legacy changes.
- Master data cross-reference table.
- Dual-run validation between legacy and new calculations.
- Cutover dashboard.
- Reconciliation and exception workflow.

Legacy retirement should happen by domain, not by arbitrary system boundary.

### Reference nonfunctional requirements

| Requirement | Target design response |
|--------------|----------------------------------------------------------|
| Scale | Horizontal service scaling, partitioned data, queue-based ingestion |
| Peak filing | capacity planning, throttling, queueing, priority flows, offline receipt |
| Latency | optimized read models in ODS and caches for non-authoritative views |
| Auditability | immutable events, ledger postings, document evidence, reason-for-access logs |
| Security | zero trust, MFA, least privilege, encryption, segmentation, SIEM |
| Privacy | purpose limitation, data minimization, consent/delegation, retention |
| Accessibility | inclusive design, mobile-responsive, assisted digital |
| Maintainability | domain ownership, tests, contract-first APIs, rules-as-code |
| Interoperability | canonical schemas, API marketplace, event standards |
| AI readiness | context packs, model governance, RAG, audit trails |

### Architecture governance

Architecture decisions should be recorded in Architecture Decision Records (ADRs). Required ADR topics include:

- taxpayer identifier strategy;
- legal SOR technology;
- event platform and schema registry;
- rules engine and rules authoring workflow;
- ledger accounting model;
- ODS and warehouse data architecture;
- graph platform and lawful-use boundaries;
- AI model hosting and context-pack model;
- API gateway and marketplace model;
- identity and delegation model;
- legacy coexistence approach;
- deployment and disaster recovery approach.

## Technology reference architecture

### Technology Reference Architecture

### Procurement-neutral technology direction

The reference architecture specifies capabilities, standards, and measurable workload requirements. It does not select or prefer a vendor product before procurement. Product names may appear only in the separate procurement options file `11a_technology_options_for_procurement.md`, where they are treated as candidate options to be evaluated against law, sovereignty, support, cost, portability, and benchmark results.

Required baseline capabilities:

- relational SOR with strong ACID transactions, partitioning, row/column security, point-in-time recovery, and high availability;
- open lakehouse storage using an approved open table format and portable object storage;
- analytical MPP warehouse or SQL serving layer for governed operational and policy analytics;
- ODS read serving with low-latency, security-trimmed taxpayer and officer views;
- graph analytics for relationship, invoice-network, and fraud use cases;
- Redis-protocol-compatible or equivalent cache/session/idempotency service with explicit TTL and failover;
- event streaming with schema registry, outbox/inbox, replay, and dead-letter operations;
- workflow/rules engines with versioned rule artifacts, approvals, and audit evidence;
- AI/ML platform with feature store, model registry, prompt/control registry, and governed serving.

### Logical deployment architecture

    Channels
      Portal / Mobile / API Partners / Officer Workbench

    Experience and API
      API Gateway / Identity / Consent-Authority / Rate Limit / WAF

    Core Services
      Registration / Obligation / Filing / Assessment / Accounting / Payment / Refund / Notice / Case / Rule / Workflow

    Data Platform
      Ingestion / CDC / Event Streaming
      Raw Object Store / Lakehouse Catalog / Curated Products
      ODS Read Store / Cache
      Analytical Warehouse / Semantic Marts
      Graph Analytics / Feature Store / Model Registry

    Integration
      Legacy Adapters / Bank / Treasury / ERP / Business Registry / E-invoice / Identity / Courts / Customs / Social Insurance

    Governance
      Security / Privacy / Metadata / Quality / Lineage / Audit / Observability / DevSecOps

### Workload placement

| Workload | Procurement-neutral requirement |
|--------------------------|----------------------------------------------|
| Transactional legal SOR | Enterprise relational database or equivalent ACID platform with strong consistency, partitioning, encryption, audit, online backup/restore, HA, and local support. |
| ODS canonical read models | Horizontally scalable read store or serving warehouse that meets taxpayer-360 p95/p99 targets and can be rebuilt from SOR/events/lakehouse. |
| Analytical warehouse | Governed MPP SQL warehouse or serving engine for certified marts, workload management, and semantic-layer integration. |
| Lakehouse raw/conformed/curated | Open table format over object storage with metadata catalog, lineage, retention, and engine portability. |
| Federated legacy access | Transitional virtualization/federation or CDC/file integration with security controls and decommission plan. |
| Graph risk/fraud | Scalable graph platform or graph-capable analytical engine with portable export and no master-data ownership. |
| Cache/session/idempotency | Redis-protocol-compatible or equivalent cache with active failover, encryption, TTL enforcement, and no legal truth stored only in cache. |
| Document/evidence storage | Object storage with retention, encryption, WORM/immutability, legal hold, and national data residency. |
| Event streaming | Kafka-compatible or equivalent enterprise event platform with schema registry, replay, DLQ, and quota controls. |
| Rules | Versioned rule service plus Git/registry/artifact repository, approvals, effective dating, and replay testing. |
| AI/ML | Feature store, model registry, governed serving, notebooks/workbenches with controlled data access, and audit logging. |

### Relational SOR requirements

The SOR tier must provide:

- ACID transactions for legal state changes;
- row-level and column-level access controls;
- partitioning strategy aligned to taxpayer, period, and workload;
- online schema migration patterns;
- point-in-time recovery and tested restore;
- encryption at rest and in transit;
- export path using open formats;
- local operational support and DR inside Vietnamese territory;
- no dependence on proprietary identifiers in APIs, events, or data products.

### Lakehouse and analytical serving requirements

The lakehouse should serve raw immutable landing, conformed history, e-invoice facts, ML features, graph feeds, document metadata, policy simulations, and cross-source data science. Data must be stored in open, documented formats with catalog metadata, lineage, partition pruning, and export capability.

The analytical warehouse or SQL serving layer must provide certified semantic marts, dashboard datasets, risk marts, migration quality marts, workload management, and performance controls.

### ODS requirements

ODS must provide low-latency operational reads. It is not the legal SOR unless explicitly designated. ODS records include source, freshness, confidence, reconciliation status, and security-trimming metadata. ODS is rebuilt from SOR, legacy, events, and lakehouse feeds and must support the latency budgets in `01a_scale_and_performance_targets.md`.

### Hot ODS / HTAP decision criteria

A specialised hot ODS or HTAP engine may be selected only if benchmark evidence shows that the baseline read-serving architecture cannot meet the published p95/p99 latency and concurrency targets.

| Criterion | Required evidence |
|------------------|------------------------------------------------------|
| Latency | Reproducible p95/p99 tests at 1.5x peak load |
| Consistency | Clear refresh lag, reconciliation, and stale-read behaviour |
| Portability | Export path and documented migration away from product-specific features |
| Sovereignty | Production and DR deployment inside Vietnam |
| Operations | Local support, observability, backup, restore, and failure-mode runbooks |
| Legal truth boundary | Read model only unless separately approved as SOR |

### Graph analytics requirements

Graph capability supports connected-party risk, invoice networks, refund fraud, related-party discovery, phoenix-company detection, shared bank/address/device patterns, and graph features for ML. The graph platform ingests from curated/lakehouse/ODS data and must not become the master taxpayer registry.

### Cache, session, and idempotency requirements

The cache layer supports sessions, API response caching, idempotency keys, short-lived deduplication windows, rate limiting, and safe distributed coordination. Rules:

- no legal truth only in cache;
- no raw identifiers in keys or values;
- explicit TTL by use case;
- encryption and network isolation;
- invalidation after taxpayer/account updates;
- failover and capacity testing;
- idempotency-key TTLs follow section 12.3.1.

### Integration patterns

| Pattern              | Use                                       |
|----------------------|-------------------------------------------|
| API-first            | Portal, vendors, external agencies.       |
| Event-driven         | New core state changes and ODS refresh.   |
| CDC                  | Legacy database integration.              |
| File gateway         | Banks/agencies requiring batch.           |
| Data virtualization  | Transitional queries/federated access.    |
| Command gateway      | Coexistence writes.                       |
| Outbox/inbox         | Reliable service event publication.       |
| Saga/process manager | Multi-step payment/refund/case workflows. |

### Resilience

- active-active or active-passive strategy per component;
- defined RPO/RTO by service;
- immutable backups and restore tests;
- message replay;
- schema registry compatibility;
- circuit breakers for external systems;
- graceful degradation of portal views;
- manual fallback for payments/refunds;
- operational runbooks.

### Observability

Track:

- API latency/error rate;
- event lag;
- ODS freshness;
- ingestion success/failure;
- rule execution errors;
- assessment calculation exceptions;
- payment matching rate;
- suspense aging;
- refund SLA;
- data quality score;
- model drift;
- graph load status;
- security/audit anomalies.

### Environment strategy

- development sandbox with synthetic data;
- integration environment with masked data;
- rule simulation environment;
- performance test environment;
- pre-production with production-like security;
- production;
- disaster recovery environment;
- secure data science environment.

### Vendor-neutral safeguards

For every candidate technology selection:

- define canonical schemas independent of database product;
- use open table formats for lakehouse where possible;
- keep APIs product-neutral;
- separate business rules from application code;
- use SQL and metadata standards;
- avoid raw proprietary identifiers in domain events;
- document migration/export paths.

# Technology Options for Procurement

**Status:** Candidate options only. This file intentionally separates product names from the normative architecture in document 11.

## Procurement rule

The binding architecture is vendor-neutral. This options file lists product and hosting candidates to support market sounding, benchmarking, and procurement documentation. Candidate inclusion is not endorsement. Final selection requires competitive process, sovereignty validation, legal review, security review, benchmark evidence, total-cost evaluation, and exit-plan approval.

## Hosting and data-centre candidates

| Capability | Candidate categories |
|---------------------|---------------------------------------------------|
| In-country hosting / cloud / data centre | Viettel IDC, VNG Cloud, FPT Cloud, CMC Cloud, state/private data-centre providers, on-premise government data centres |
| Disaster recovery | Second Vietnamese geography, second operator, or government-approved DR facility |
| Secure connectivity | Government network, dedicated leased links, agency VPN, encrypted partner gateways |

## Data platform candidate categories

| Workload | Candidate categories and examples to benchmark |
|-------------------|-----------------------------------------------------|
| Relational SOR | PostgreSQL-compatible enterprise distributions, MariaDB/MySQL enterprise variants, Oracle, Db2, SQL Server, other ACID RDBMS platforms meeting sovereignty and support rules |
| Lakehouse | Apache Iceberg/Delta/Hudi-compatible stacks using Spark, Trino, Flink, Doris, or equivalent engines over approved object storage |
| Analytical warehouse | MPP SQL warehouse, lakehouse SQL engine, columnar analytic database, or enterprise warehouse meeting workload-management and governance rules |
| ODS/serving | Relational read replicas, search/serving stores, HTAP engines, or warehouse serving layers benchmarked against taxpayer-360 latency targets |
| Graph | Graph database, graph processing framework, or graph-capable analytics stack with exportable data model |
| Cache/idempotency | Redis-compatible or equivalent cache with active failover, security controls, and long-term maintenance evidence |
| Event streaming | Kafka-compatible or equivalent enterprise event platform with schema registry and DLQ operations |

## Required evaluation scorecard

| Dimension | Minimum evidence |
|---------------------|---------------------------------------------------|
| Legal/procurement neutrality | Open competitive specification with no mandatory proprietary product name |
| Data sovereignty | Production, backup, DR, support access, and telemetry remain inside Vietnam unless legally approved |
| Performance | Passes `01a` targets at 1.5x peak for two hours |
| Portability | Export path, open APIs/formats, and documented migration plan |
| Security | Encryption, HSM/KMS integration, audit, identity integration, vulnerability management |
| Operations | Local support model, RPO/RTO evidence, observability, patching, incident response |
| Cost | 5-year total cost including licences, compute, storage, DR, support, exit |
| Long-term viability | Maintenance roadmap, community/vendor health, local skills availability |

## Special caution

Cache, graph, HTAP, and AI platforms must not become the only holder of legal truth. All legal state must be recoverable from SOR, events, evidence store, and approved backups.

# Reference Architecture Application Split

## Reference architecture

### Reference Architecture

### Architecture objectives

The target architecture must support national-scale tax administration while allowing staged migration from existing systems. It should be modular, event-driven, API-first, data-rich, secure by design, AI-ready, and legally auditable.

The architecture is designed for the following characteristics:

- taxpayer-centered digital experience;
- service-based domain ownership;
- high-volume transaction ingestion, especially e-invoices and payments;
- high-availability core processing;
- strong auditability for legal records;
- historical analytical capability;
- flexible tax-rule evolution;
- agentic AI implementation and operations;
- integration with government and market ecosystems;
- secure central-local operating model.

### Layered architecture

    Experience layer
      Taxpayer portal | Business portal | Agent portal | Officer workbench | Mobile | Contact center | API marketplace

    Application/domain layer
      Taxpayer master | Registration | Obligation | Returns | Assessment | Ledger | Payments | Refunds
      Notices | Compliance risk | Audit cases | Debt | Disputes | Service requests | Rules | Documents

    Intelligence layer
      Operational risk scoring | Knowledge graph | AI copilots | RAG knowledge services | Decision support

    Integration layer
      API gateway | Event streaming | Batch/file exchange | Legacy adapters | Partner onboarding | Schema registry

    Data layer
      Domain SOR stores | ODS | Lakehouse | Data warehouse | Semantic layer | MDM | Metadata/catalog | Search

    Platform layer
      IAM | Secrets | Encryption | Observability | Workflow | DevSecOps | Kubernetes | Messaging | Object storage

    Governance layer
      Privacy | Cybersecurity | Records | Data quality | Model risk | Audit | Policy/rules approval

### Architectural styles

#### Domain-oriented modular services

Each major business capability should have a bounded context with owned data and APIs. A domain may contain multiple microservices, but domain ownership matters more than service count.

Recommended domain grouping:

| Domain group | Services |
|-------------------|-----------------------------------------------------|
| Identity and access | IAM adapter, taxpayer login, officer login, delegation, consent, session risk |
| Taxpayer master | taxpayer profile, identifiers, relationships, contact, address, lifecycle |
| Core processing | registration, obligations, periods, filing, returns, assessments, tax rules |
| Financial processing | ledger, payments, reconciliation, revenue accounting, refunds, offsets |
| Compliance | risk engine, case selection, audit, investigation, campaigns, evidence |
| Collection and dispute | debt, enforcement, objections, appeals, litigation |
| Communication | notices, digital mailbox, templates, service requests, contact center |
| Data and intelligence | ODS, lakehouse, DWH, graph, AI platform, semantic layer |
| Ecosystem | API marketplace, software provider certification, partner gateways |
| Platform operations | workflow, document storage, observability, configuration, feature flags |

#### Event-driven processing

Events are the backbone for decoupled processing. Every legal or operational state change should emit a business event.

Examples:

- `TaxpayerRegistered`
- `TaxpayerIdentifierChanged`
- `ObligationCreated`
- `PeriodOpened`
- `ReturnSubmitted`
- `ReturnAccepted`
- `AssessmentPosted`
- `PaymentReceived`
- `PaymentMatched`
- `RefundClaimed`
- `RefundApproved`
- `NoticeIssued`
- `RiskScoreChanged`
- `CaseOpened`
- `DebtCreated`
- `DisputeFiled`
- `DelegationGranted`
- `EInvoiceAccepted`
- `PayrollReportReceived`

Events should be immutable, schema-versioned, signed or otherwise tamper-evident for critical domains, and retained according to event-retention policy.

#### API-first integration

All channels and partners should use canonical APIs. User interfaces are API consumers, not owners of business logic. APIs should be versioned, documented, rate-limited, monitored, and tested through contract tests.

API categories:

- Internal domain APIs.
- Officer APIs.
- Taxpayer APIs.
- Agent APIs.
- Certified software APIs.
- Bank/payment APIs.
- Government agency APIs.
- Data provider/reporting APIs.
- Analytics and read-only APIs.

#### Rules-as-code

Tax law changes must be expressed through controlled rule artifacts where possible. Rules should be machine-executable, human-readable, testable, explainable, versioned, and legally referenced.

Rules should include:

- applicability rules;
- registration and obligation determination rules;
- tax calculation formulas;
- return validation rules;
- e-invoice validation rules;
- due-date rules;
- penalty and interest rules;
- refund eligibility rules;
- risk indicators;
- workflow routing rules;
- notice template selection rules.

#### Polyglot persistence with legal discipline

The platform may use different data stores for different needs, but SOR data must remain controlled and traceable.

| Store type | Use |
|------------------------------------|------------------------------------|
| Relational SOR | legal taxpayer, obligation, return, assessment, ledger, payment, case records |
| Document/object store | evidence, attachments, forms, notices, AI narratives, large files |
| Search index | taxpayer search, document search, case search, knowledge search |
| Graph store | relationships, networks, risk graphs, case link analysis |
| Event log | immutable business event stream |
| ODS | current-state operational views |
| Lakehouse | raw, curated, and feature data for analytics/AI |
| Data warehouse | conformed facts/dimensions and official reporting |
| Cache | performance optimization only, never authoritative legal record |

### Experience architecture

#### Taxpayer portal

Audience: individuals, households, business households, small businesses.

Core journeys:

- create/link account;
- view taxpayer profile and obligations;
- update contact details;
- register/change/cease business activity;
- view filing calendar;
- file or accept prefilled return;
- view e-invoice and third-party data summary;
- pay tax and view receipts;
- apply for refund;
- view digital mailbox;
- ask for guidance;
- request correction;
- manage dependents;
- delegate to tax agent;
- view service requests and cases.

#### Business portal

Audience: companies, cooperatives, large enterprises, employers, platform operators.

Core journeys:

- manage enterprise profile and legal representatives;
- manage tax obligations by branch/outlet/project;
- submit returns and reports;
- view VAT/e-invoice reconciliation;
- manage payroll/withholding reports;
- make bulk payments;
- manage refund claims;
- manage notices and audit cases;
- authorize staff and agents;
- API credential management for approved systems.

#### Agent portal

Audience: tax agents, accountants, payroll providers, authorized representatives.

Core journeys:

- onboard and verify agent license;
- manage client list;
- request and accept authorization;
- perform scoped actions for clients;
- bulk file returns;
- receive client notices where authorized;
- manage evidence and case responses;
- track lodgement performance and exceptions.

#### Officer workbench

Audience: DoT officers at central, specialized, regional, and local offices.

Core journeys:

- search taxpayer;
- view taxpayer 360;
- manage registration and obligations;
- view periods, returns, assessments, ledger, payments, refunds;
- issue notices;
- work service requests;
- work audit/debt/dispute cases;
- view relationship graph;
- use AI copilot for summaries, evidence checklists, draft notices, and explanations;
- escalate, approve, and record decisions.

#### Contact center and assisted digital

The contact center should use the same APIs and taxpayer context as portals. It should support:

- authentication scripts;
- reason-for-access logging;
- guided workflows;
- call/chat transcript capture;
- knowledge-base search;
- service request creation;
- callback and appointment scheduling;
- escalation to local office or specialist team.

#### API marketplace and software-provider ecosystem

The platform should support certified external software for embedded compliance. Functions include:

- developer registration;
- sandbox environment;
- API documentation;
- sample code;
- schema validation;
- certification tests;
- production credentials;
- rate limits and quotas;
- monitoring;
- revocation and incident handling.

### Application architecture by domain

#### Taxpayer Master Domain

Responsibilities:

- golden taxpayer record;
- identifiers, including PIN, TIN, enterprise registration number, foreign identifiers;
- names and aliases;
- contact points and addresses;
- relationships and roles;
- master data quality and merge/split workflow;
- taxpayer lifecycle events.

Key APIs:

- `GET /taxpayers/{id}`
- `POST /taxpayers`
- `PATCH /taxpayers/{id}`
- `GET /taxpayers/{id}/relationships`
- `POST /taxpayers/{id}/relationships`
- `POST /taxpayers/resolve-identity`
- `POST /taxpayers/{id}/merge-request`

Key events:

- `TaxpayerCreated`
- `TaxpayerUpdated`
- `TaxpayerMerged`
- `RelationshipCreated`
- `AddressChanged`
- `IdentifierVerified`

#### Registration and Obligation Domain

Responsibilities:

- registration applications;
- tax account activation;
- obligation determination;
- period generation;
- filing frequency management;
- obligation lifecycle.

Key APIs:

- `POST /registrations`
- `GET /registrations/{id}`
- `POST /obligations/determine`
- `POST /taxpayers/{id}/obligations`
- `PATCH /obligations/{id}`
- `GET /obligations/{id}/periods`

Key events:

- `RegistrationSubmitted`
- `RegistrationApproved`
- `ObligationCreated`
- `ObligationChanged`
- `PeriodGenerated`
- `ObligationCeased`

#### Filing and Assessment Domain

Responsibilities:

- form schemas;
- return drafts and prefill;
- return lodgement;
- validation;
- assessment calculation;
- amendments;
- filing receipts.

Key APIs:

- `GET /periods/{periodId}/return-draft`
- `POST /returns`
- `POST /returns/{id}/validate`
- `POST /returns/{id}/submit`
- `POST /returns/{id}/amendments`
- `GET /assessments/{id}/explanation`

Key events:

- `ReturnDraftCreated`
- `ReturnSubmitted`
- `ReturnAccepted`
- `ReturnRejected`
- `AssessmentCalculated`
- `AssessmentPosted`
- `ReturnAmended`

#### Ledger, Payment, and Revenue Accounting Domain

Responsibilities:

- taxpayer account ledger;
- posting rules;
- payment initiation and receipt;
- payment matching and allocation;
- refunds, credits, offsets;
- revenue accounting and Treasury reconciliation.

Key APIs:

- `GET /taxpayers/{id}/account-statement`
- `POST /payments/initiate`
- `POST /payments/confirmations`
- `POST /ledger/postings`
- `POST /refunds`
- `POST /offsets`
- `GET /reconciliations/{id}`

Key events:

- `PaymentInitiated`
- `PaymentReceived`
- `PaymentMatched`
- `LedgerPostingCreated`
- `RefundClaimed`
- `RefundApproved`
- `OffsetApplied`
- `TreasuryReconciled`

#### Notice and Communication Domain

Responsibilities:

- notice templates;
- notice generation;
- digital mailbox;
- delivery tracking;
- taxpayer messages;
- reminders and nudges.

Key APIs:

- `POST /notices`
- `GET /taxpayers/{id}/mailbox`
- `POST /messages`
- `POST /reminders/schedule`
- `GET /notices/{id}/receipt`

Key events:

- `NoticeIssued`
- `NoticeDelivered`
- `NoticeRead`
- `MessageReceived`
- `ReminderSent`

#### Compliance Risk and Case Domain

Responsibilities:

- risk indicators;
- risk scoring;
- case selection;
- audit/investigation case management;
- evidence and document management;
- AI case assistant;
- outcome tracking.

Key APIs:

- `POST /risk/scores/calculate`
- `GET /risk/taxpayers/{id}`
- `POST /cases`
- `GET /cases/{id}`
- `POST /cases/{id}/scope`
- `POST /cases/{id}/actions`
- `POST /cases/{id}/ai/context-pack`
- `POST /cases/{id}/ai/draft-notice`

Key events:

- `RiskScoreCalculated`
- `RiskTierChanged`
- `CaseCandidateCreated`
- `CaseOpened`
- `CaseScopeChanged`
- `EvidenceAdded`
- `CaseDecisionRecorded`
- `CaseClosed`

#### Debt and Enforcement Domain

Responsibilities:

- debt inventory;
- collection segmentation;
- reminder workflow;
- payment plans;
- enforcement actions;
- insolvency/write-off.

Key APIs:

- `GET /taxpayers/{id}/debts`
- `POST /debts/{id}/payment-plans`
- `POST /debts/{id}/enforcement-actions`
- `POST /debts/{id}/writeoff-requests`

Key events:

- `DebtCreated`
- `DebtReminderSent`
- `PaymentPlanCreated`
- `PaymentPlanBreached`
- `EnforcementActionStarted`
- `DebtClosed`

#### Dispute and Appeal Domain

Responsibilities:

- objections;
- appeals;
- legal case files;
- deadlines;
- decisions;
- settlement and adjustment.

Key APIs:

- `POST /objections`
- `GET /objections/{id}`
- `POST /appeals`
- `POST /disputes/{id}/documents`
- `POST /disputes/{id}/decision`

Key events:

- `ObjectionFiled`
- `DisputeAccepted`
- `DisputeDecisionIssued`
- `AppealFiled`
- `SettlementRecorded`

### Data architecture

#### Data zones

| Zone | Purpose | Retention/control |
|---------------|-----------------------------|-----------------------------|
| SOR | Legal records owned by domains | strongest controls, legal retention |
| Event store | Business events and audit streams | immutable, schema versioned |
| ODS | Current operational views | near-real-time, role-filtered |
| Raw lake | Source extracts and event landing | lineage, access restricted |
| Curated lake | Cleaned, conformed data products | data quality checks |
| Feature store | ML/AI features | model governance, drift monitoring |
| Data warehouse | official analytics and reporting | conformed dimensions/facts |
| Semantic layer | business metrics and definitions | governed metrics catalog |
| Graph | relationship and network analytics | purpose-limited access |
| Search | indexed documents and records | security trimming |

#### Data product approach

Each domain should publish data products with:

- owner;
- schema;
- refresh frequency;
- quality rules;
- lineage;
- access classification;
- allowed purposes;
- retention rules;
- service-level expectations.

Examples:

- `taxpayer_master_current`
- `obligation_period_current`
- `return_filing_history`
- `taxpayer_account_balance_current`
- `payment_reconciliation_exceptions`
- `einvoice_transaction_curated`
- `risk_score_history`
- `audit_case_outcomes`
- `debt_inventory_daily`

### AI architecture

#### AI capabilities

| AI capability | Users | Examples |
|----------------|---------------|------------------------------------------|
| Taxpayer assistant | public users | explain obligation, guide filing, help find notices |
| Officer copilot | officers | summarize taxpayer 360, draft response, explain ledger movement |
| Audit copilot | auditors | build issue summary, evidence checklist, related-party map |
| Debt copilot | collectors | payment-plan recommendation, vulnerability checklist, draft reminder |
| Legal/rules assistant | policy/legal teams | compare law changes, draft rule tests, trace rule to legal source |
| Engineering agent | delivery teams | generate code, tests, schema migrations, API docs, data-quality checks |
| Analytics assistant | analysts | query semantic layer, explain KPIs, generate anomaly hypotheses |

#### Controlled AI context packs

AI should consume context packs rather than direct database access. A context pack includes:

- purpose and allowed use;
- requesting user and role;
- taxpayer/case identifiers;
- data sensitivity classification;
- source records with IDs and timestamps;
- relevant law/guidance citations;
- in-scope and out-of-scope boundaries;
- evidence reliability labels;
- redacted or minimized personal data where possible;
- instructions and output format;
- retention and audit policy.

#### AI guardrails

- No legal decision without authorization.
- No hidden data access outside context pack.
- No advice without source grounding for official guidance.
- No model training on protected taxpayer data unless explicitly approved and controlled.
- No production deployment without model card, risk assessment, testing, monitoring, and fallback.
- All AI-generated notices, assessments, penalties, audit conclusions, or dispute drafts must show human review status.

### Integration architecture

#### Integration patterns

| Pattern | Use |
|-------------------|-----------------------------------------------------|
| Synchronous API | identity check, return validation, payment initiation, taxpayer account query |
| Asynchronous event | return accepted, assessment posted, payment matched, notice issued |
| Bulk batch/file | legacy migration, partner reports, historical data loads |
| Streaming ingestion | high-volume e-invoice, cash-register sales, payment status, platform reports |
| RPA/adapter | temporary legacy integration only when APIs are unavailable |
| Data-sharing gateway | secure interagency data exchange |

#### Key external integrations

- National population/identity data.
- Enterprise/business registration.
- E-invoice systems and invoice software providers.
- Banks, payment intermediaries, State Treasury.
- Customs/import-export systems.
- Social insurance and payroll-related systems.
- E-commerce and digital platform operators.
- Tax agents and certified accounting software.
- Courts, enforcement agencies, land/asset registries where legally allowed.
- Other Ministry of Finance systems and public finance systems.

### Deployment architecture

#### Recommended production topology

- Container orchestration platform for services.
- Central national deployment with active-active or active-standby disaster recovery depending on service criticality.
- Separate environments: development, test, integration, pre-production, production, sandbox, training.
- Dedicated sandbox for external developers and certified software providers.
- API gateway and WAF at perimeter.
- Service mesh or equivalent for service-to-service security.
- Secrets management and key management.
- Central logging, metrics, tracing, and SIEM integration.
- Object storage with encryption and retention controls.
- Data platform with separated raw/curated/warehouse zones.

#### Availability tiers

| Tier | Services | Indicative expectation |
|----------------|---------------------------------------|-----------------|
| Tier 0 national critical | identity, filing intake, payment confirmation, ledger posting, e-invoice intake | highest availability and DR |
| Tier 1 operational critical | taxpayer account, officer workbench, notices, returns validation, ODS current view | high availability |
| Tier 2 important | case management, refunds, debt, risk scoring, contact center | resilient with queueing |
| Tier 3 analytical | DWH, model training, policy simulation, reporting | recoverable, scheduled |

### Technology selection principles

The final technology stack should be decided through enterprise architecture and procurement, but selection should follow these principles:

- prefer open standards and portable architectures;
- avoid vendor lock-in for core legal records;
- use proven relational databases for SOR transactions;
- use event streaming for integration and event history;
- use a lakehouse or equivalent for analytics and AI;
- use graph database/engine for relationship analytics;
- use search infrastructure for taxpayer, case, document, and knowledge discovery;
- use Kubernetes or equivalent for scalable deployment;
- use policy-as-code for security and infrastructure;
- require full observability and audit capability;
- require local regulatory compliance and data sovereignty.

### Legacy coexistence architecture

Modernization must not require all legacy systems to be replaced on day one.

Coexistence components:

- Legacy API adapter.
- Legacy data replication into ODS/lakehouse.
- Event bridge from legacy changes.
- Master data cross-reference table.
- Dual-run validation between legacy and new calculations.
- Cutover dashboard.
- Reconciliation and exception workflow.

Legacy retirement should happen by domain, not by arbitrary system boundary.

### Reference nonfunctional requirements

| Requirement | Target design response |
|--------------|----------------------------------------------------------|
| Scale | Horizontal service scaling, partitioned data, queue-based ingestion |
| Peak filing | capacity planning, throttling, queueing, priority flows, offline receipt |
| Latency | optimized read models in ODS and caches for non-authoritative views |
| Auditability | immutable events, ledger postings, document evidence, reason-for-access logs |
| Security | zero trust, MFA, least privilege, encryption, segmentation, SIEM |
| Privacy | purpose limitation, data minimization, consent/delegation, retention |
| Accessibility | inclusive design, mobile-responsive, assisted digital |
| Maintainability | domain ownership, tests, contract-first APIs, rules-as-code |
| Interoperability | canonical schemas, API marketplace, event standards |
| AI readiness | context packs, model governance, RAG, audit trails |

### Architecture governance

Architecture decisions should be recorded in Architecture Decision Records (ADRs). Required ADR topics include:

- taxpayer identifier strategy;
- legal SOR technology;
- event platform and schema registry;
- rules engine and rules authoring workflow;
- ledger accounting model;
- ODS and warehouse data architecture;
- graph platform and lawful-use boundaries;
- AI model hosting and context-pack model;
- API gateway and marketplace model;
- identity and delegation model;
- legacy coexistence approach;
- deployment and disaster recovery approach.

# Platform Capability Requirements Split

## Technology reference architecture

### Technology Reference Architecture

### Procurement-neutral technology direction

The reference architecture specifies capabilities, standards, and measurable workload requirements. It does not select or prefer a vendor product before procurement. Product names may appear only in the separate procurement options file `11a_technology_options_for_procurement.md`, where they are treated as candidate options to be evaluated against law, sovereignty, support, cost, portability, and benchmark results.

Required baseline capabilities:

- relational SOR with strong ACID transactions, partitioning, row/column security, point-in-time recovery, and high availability;
- open lakehouse storage using an approved open table format and portable object storage;
- analytical MPP warehouse or SQL serving layer for governed operational and policy analytics;
- ODS read serving with low-latency, security-trimmed taxpayer and officer views;
- graph analytics for relationship, invoice-network, and fraud use cases;
- Redis-protocol-compatible or equivalent cache/session/idempotency service with explicit TTL and failover;
- event streaming with schema registry, outbox/inbox, replay, and dead-letter operations;
- workflow/rules engines with versioned rule artifacts, approvals, and audit evidence;
- AI/ML platform with feature store, model registry, prompt/control registry, and governed serving.

### Logical deployment architecture

    Channels
      Portal / Mobile / API Partners / Officer Workbench

    Experience and API
      API Gateway / Identity / Consent-Authority / Rate Limit / WAF

    Core Services
      Registration / Obligation / Filing / Assessment / Accounting / Payment / Refund / Notice / Case / Rule / Workflow

    Data Platform
      Ingestion / CDC / Event Streaming
      Raw Object Store / Lakehouse Catalog / Curated Products
      ODS Read Store / Cache
      Analytical Warehouse / Semantic Marts
      Graph Analytics / Feature Store / Model Registry

    Integration
      Legacy Adapters / Bank / Treasury / ERP / Business Registry / E-invoice / Identity / Courts / Customs / Social Insurance

    Governance
      Security / Privacy / Metadata / Quality / Lineage / Audit / Observability / DevSecOps

### Workload placement

| Workload | Procurement-neutral requirement |
|--------------------------|----------------------------------------------|
| Transactional legal SOR | Enterprise relational database or equivalent ACID platform with strong consistency, partitioning, encryption, audit, online backup/restore, HA, and local support. |
| ODS canonical read models | Horizontally scalable read store or serving warehouse that meets taxpayer-360 p95/p99 targets and can be rebuilt from SOR/events/lakehouse. |
| Analytical warehouse | Governed MPP SQL warehouse or serving engine for certified marts, workload management, and semantic-layer integration. |
| Lakehouse raw/conformed/curated | Open table format over object storage with metadata catalog, lineage, retention, and engine portability. |
| Federated legacy access | Transitional virtualization/federation or CDC/file integration with security controls and decommission plan. |
| Graph risk/fraud | Scalable graph platform or graph-capable analytical engine with portable export and no master-data ownership. |
| Cache/session/idempotency | Redis-protocol-compatible or equivalent cache with active failover, encryption, TTL enforcement, and no legal truth stored only in cache. |
| Document/evidence storage | Object storage with retention, encryption, WORM/immutability, legal hold, and national data residency. |
| Event streaming | Kafka-compatible or equivalent enterprise event platform with schema registry, replay, DLQ, and quota controls. |
| Rules | Versioned rule service plus Git/registry/artifact repository, approvals, effective dating, and replay testing. |
| AI/ML | Feature store, model registry, governed serving, notebooks/workbenches with controlled data access, and audit logging. |

### Relational SOR requirements

The SOR tier must provide:

- ACID transactions for legal state changes;
- row-level and column-level access controls;
- partitioning strategy aligned to taxpayer, period, and workload;
- online schema migration patterns;
- point-in-time recovery and tested restore;
- encryption at rest and in transit;
- export path using open formats;
- local operational support and DR inside Vietnamese territory;
- no dependence on proprietary identifiers in APIs, events, or data products.

### Lakehouse and analytical serving requirements

The lakehouse should serve raw immutable landing, conformed history, e-invoice facts, ML features, graph feeds, document metadata, policy simulations, and cross-source data science. Data must be stored in open, documented formats with catalog metadata, lineage, partition pruning, and export capability.

The analytical warehouse or SQL serving layer must provide certified semantic marts, dashboard datasets, risk marts, migration quality marts, workload management, and performance controls.

### ODS requirements

ODS must provide low-latency operational reads. It is not the legal SOR unless explicitly designated. ODS records include source, freshness, confidence, reconciliation status, and security-trimming metadata. ODS is rebuilt from SOR, legacy, events, and lakehouse feeds and must support the latency budgets in `01a_scale_and_performance_targets.md`.

### Hot ODS / HTAP decision criteria

A specialised hot ODS or HTAP engine may be selected only if benchmark evidence shows that the baseline read-serving architecture cannot meet the published p95/p99 latency and concurrency targets.

| Criterion | Required evidence |
|------------------|------------------------------------------------------|
| Latency | Reproducible p95/p99 tests at 1.5x peak load |
| Consistency | Clear refresh lag, reconciliation, and stale-read behaviour |
| Portability | Export path and documented migration away from product-specific features |
| Sovereignty | Production and DR deployment inside Vietnam |
| Operations | Local support, observability, backup, restore, and failure-mode runbooks |
| Legal truth boundary | Read model only unless separately approved as SOR |

### Graph analytics requirements

Graph capability supports connected-party risk, invoice networks, refund fraud, related-party discovery, phoenix-company detection, shared bank/address/device patterns, and graph features for ML. The graph platform ingests from curated/lakehouse/ODS data and must not become the master taxpayer registry.

### Cache, session, and idempotency requirements

The cache layer supports sessions, API response caching, idempotency keys, short-lived deduplication windows, rate limiting, and safe distributed coordination. Rules:

- no legal truth only in cache;
- no raw identifiers in keys or values;
- explicit TTL by use case;
- encryption and network isolation;
- invalidation after taxpayer/account updates;
- failover and capacity testing;
- idempotency-key TTLs follow section 12.3.1.

### Integration patterns

| Pattern              | Use                                       |
|----------------------|-------------------------------------------|
| API-first            | Portal, vendors, external agencies.       |
| Event-driven         | New core state changes and ODS refresh.   |
| CDC                  | Legacy database integration.              |
| File gateway         | Banks/agencies requiring batch.           |
| Data virtualization  | Transitional queries/federated access.    |
| Command gateway      | Coexistence writes.                       |
| Outbox/inbox         | Reliable service event publication.       |
| Saga/process manager | Multi-step payment/refund/case workflows. |

### Resilience

- active-active or active-passive strategy per component;
- defined RPO/RTO by service;
- immutable backups and restore tests;
- message replay;
- schema registry compatibility;
- circuit breakers for external systems;
- graceful degradation of portal views;
- manual fallback for payments/refunds;
- operational runbooks.

### Observability

Track:

- API latency/error rate;
- event lag;
- ODS freshness;
- ingestion success/failure;
- rule execution errors;
- assessment calculation exceptions;
- payment matching rate;
- suspense aging;
- refund SLA;
- data quality score;
- model drift;
- graph load status;
- security/audit anomalies.

### Environment strategy

- development sandbox with synthetic data;
- integration environment with masked data;
- rule simulation environment;
- performance test environment;
- pre-production with production-like security;
- production;
- disaster recovery environment;
- secure data science environment.

### Vendor-neutral safeguards

For every candidate technology selection:

- define canonical schemas independent of database product;
- use open table formats for lakehouse where possible;
- keep APIs product-neutral;
- separate business rules from application code;
- use SQL and metadata standards;
- avoid raw proprietary identifiers in domain events;
- document migration/export paths.

# Portal, API, Integration, and Event Model

**Status:** Consolidated design baseline for Vietnam Department of Taxation modernization.\
**Date:** 2026-05-12.\
**Purpose:** Provide implementation-ready guidance for business design, technical design, code generation, testing, migration, and governance using agentic AI-assisted delivery.

**Consolidation note:** Combines the v2 portal/command-gateway design with v1 API/event integration catalogue.

------------------------------------------------------------------------

## Portal and external API model

### Portal and External API Design

### Design goals

The new portal must present one coherent taxpayer experience while legacy and new systems coexist. It should consume ODS facade APIs for reads and submit commands through a command gateway that routes to the correct SOR.

### Portal personas

| Persona | Capabilities |
|-----------------|-------------------------------------------------------|
| Individual taxpayer | profile, obligations, PIT prefill, payments, refunds, notices, disputes, representatives. |
| Company taxpayer | company profile, branches/divisions, obligations, filing, payroll, VAT, CIT, payments, refunds, cases. |
| Tax agent | authorized clients, filings, messages, payments, status. |
| Legal representative | company signing, delegation, notices, disputes. |
| Group payer | group payment dashboard, allocations, member status if authorized. |
| Officer | taxpayer 360, work queues, cases, notices, accounting, risk context. |
| Data steward | identity/quality exceptions. |
| Policy/rule analyst | rule simulations and impact analysis. |

### Portal read APIs

| API | Purpose |
|-----------------------------------------|------------------------------|
| `GET /taxpayers/{publicRef}/profile` | taxpayer 360 from ODS. |
| `GET /taxpayers/{publicRef}/identifiers` | masked/public identifiers only. |
| `GET /taxpayers/{publicRef}/relationships` | authorized relationships and roles. |
| `GET /taxpayers/{publicRef}/obligations` | active obligations. |
| `GET /taxpayers/{publicRef}/calendar` | due dates and actions. |
| `GET /taxpayers/{publicRef}/accounts` | balances by obligation/period. |
| `GET /taxpayers/{publicRef}/payments` | payment advice and receipt status. |
| `GET /taxpayers/{publicRef}/refunds` | refund/credit status. |
| `GET /taxpayers/{publicRef}/notices` | digital mailbox. |
| `GET /taxpayers/{publicRef}/cases` | visible case/dispute status. |
| `GET /filings/{obligationPeriodRef}/prefill` | prefill pack. |

Read APIs return:

- data;
- freshness;
- source authority;
- confidence;
- reconciliation status;
- taxpayer-visible messages;
- action links.

### Portal command gateway

Command types:

- register/update taxpayer profile;
- create/update arrangement;
- create/update branch/division;
- delegate/revoke authority;
- submit declaration/report;
- submit amendment;
- create payment advice;
- submit refund claim;
- respond to notice;
- lodge dispute/objection;
- upload evidence;
- request payment plan.

The command gateway must:

1.  validate user identity and authority;
2.  resolve external references to surrogate keys;
3.  validate schema;
4.  check authority matrix;
5.  route to legacy adapter or new core service;
6.  capture acknowledgement;
7.  publish event for ODS refresh;
8.  provide taxpayer receipt.

### SubmissionEnvelope

| Field | Description |
|--------------------------|----------------------------------------------|
| `submission_id` | Idempotent submission UUID. |
| `submission_type` | declaration, amendment, report, refund_claim, profile_update, notice_response. |
| `channel_code` | portal, API, agent, officer, batch. |
| `presented_external_ref` | Taxpayer-facing reference. |
| `resolved_legal_taxpayer_sk` | Internal after resolution. |
| `taxpayer_obligation_sk` | If applicable. |
| `obligation_period_sk` | If applicable. |
| `schema_ref` | Payload schema. |
| `payload_json` | Submitted payload. |
| `prefill_pack_sk` | If used. |
| `adjustment_summary_json` | Taxpayer changes. |
| `declarer_actor_sk` | Declarer. |
| `delegated_authority_sk` | Authority. |
| `signature_ref` | Signature/confirmation. |
| `idempotency_key` | Duplicate protection. |
| `routing_decision_json` | Authority matrix result. |
| `sor_ack_ref` | SOR acknowledgement. |
| `status_code` | received, routed, accepted, rejected, pending, failed. |

### Event topics

Recommended canonical events:

- `taxpayer.legal.created`
- `taxpayer.identifier.verified`
- `taxpayer.relationship.changed`
- `arrangement.created`
- `division.created`
- `obligation.created`
- `obligation.period.created`
- `compliance.requirement.created`
- `declaration.submitted`
- `assessment.requested`
- `assessment.posted`
- `tax_account.entry.posted`
- `payment.advice.created`
- `payment.receipt.received`
- `payment.allocated`
- `payment.suspense.created`
- `credit.created`
- `refund.claim.submitted`
- `refund.decision.made`
- `notice.created`
- `case.created`
- `migration.cohort.status_changed`

### API principles

- APIs use public references at the boundary and resolve to surrogate keys internally.
- No raw personal identifiers in URL paths.
- Use idempotency keys for writes.
- Use versioned schemas.
- Use OAuth/OIDC and certificate-based trust where appropriate.
- Use attribute-based access control.
- Return clear taxpayer messages for coexistence states.
- Record all commands and responses for evidence.

### External integrations

| Integration | Pattern |
|------------------------|------------------------------------------------|
| Banks/payment gateways | payment advice, QR, receipt notification, reconciliation files. |
| Treasury/ERP/SAP | GL posting instructions and acknowledgements. |
| Business registry | registration/changes/events. |
| Identity authority | verification, personal ID mapping under legal controls. |
| E-invoice system | invoice facts, status, cancellation/amendment events. |
| Social insurance/payroll | employee and wage facts where authorized. |
| Customs | import/export facts. |
| Courts/enforcement | legal decisions and enforcement status. |
| Digital platforms | seller income and platform reporting. |
| Tax agents/software vendors | API filing, status, payment, authority checks. |

### API security

- mutual TLS for system-to-system critical APIs;
- JWT/OIDC for user context;
- delegated authority claims;
- scope by taxpayer, obligation, period, and action;
- payload signing for legal submissions;
- replay protection;
- request/response hashing;
- audit logging with masked identifiers;
- rate limiting and fraud detection;
- data loss prevention on downloads.

### Portal UX for prefill accountability

Every prefilled form must show:

- sources used;
- fields with low confidence;
- missing-fact warnings;
- taxpayer's editable fields;
- declarations and attestation text;
- digital signature/confirmation;
- submission receipt;
- amendment path.

### Portal UX for payments

Payment screens should show:

- obligation and period;
- amount due;
- due date;
- structured payment reference;
- QR/payment code;
- group/division context;
- payment status;
- suspense warning if reference missing;
- confirmation once allocated.

### Portal UX for migration coexistence

During transition:

- do not expose legacy system names unnecessarily;
- show unified status;
- show freshness when data is pending;
- use clear statuses: received, processing, accepted, reconciled, action required;
- avoid legal finality until SOR acknowledgement exists;
- provide service support for discrepancies.

## Integration, API, and event model

### Integration, API, and Event Model

### Integration vision

The platform should not be isolated. It should become the trusted tax integration layer for Vietnam's digital economy and digital government. The long-term direction is embedded compliance: taxpayers comply through the systems they already use, including accounting software, payroll software, e-invoice systems, bank/payment applications, e-commerce platforms, and enterprise systems.

### Integration principles

1.  API first for new integration.
2.  Events for business state changes.
3.  Batch only where necessary for legacy or high-volume periodic reporting.
4.  Canonical schemas with versioning.
5.  Idempotent writes.
6.  Strong authentication and authorization.
7.  Data minimization and purpose limitation.
8.  Full observability and audit logging.
9.  Partner certification for high-risk or high-volume APIs.
10. Sandbox before production.

### Integration actors

| Actor | Examples | Integration needs |
|-----------------|----------------------------|----------------------------|
| Taxpayers | individuals, businesses, households | portal, mobile, payment, account data |
| Tax agents | accountants, licensed agents | delegated API/portal access, bulk filing |
| Employers | businesses, government bodies | payroll/withholding reporting |
| Software providers | accounting, payroll, ERP, e-invoice vendors | filing, invoice, payment, sandbox, conformance |
| Banks/payment providers | banks, e-wallets, payment intermediaries | payment initiation, confirmation, reconciliation |
| E-commerce platforms | marketplaces, delivery/livestream platforms | seller reports, withholding/collection if legally required |
| Government agencies | identity, business registry, customs, social insurance, courts | secure data exchange |
| Internal DoT systems | legacy systems, local systems, analytics | adapters, events, data replication |

### API product catalog

#### Public reference APIs

Purpose: low-risk public data.

Examples:

- tax types and forms;
- public filing calendars;
- administrative units;
- tax office locator;
- public guidance metadata;
- API status.

#### Taxpayer account APIs

Purpose: allow authorized taxpayers and software to view account information.

APIs:

- `GET /taxpayer-account/profile`
- `GET /taxpayer-account/obligations`
- `GET /taxpayer-account/periods`
- `GET /taxpayer-account/balances`
- `GET /taxpayer-account/notices`
- `GET /taxpayer-account/payments`

Controls:

- taxpayer authorization;
- consent/delegation;
- masking;
- rate limits;
- audit logging.

#### Registration APIs

APIs:

- `POST /registrations/individual`
- `POST /registrations/business-household`
- `POST /registrations/foreign-supplier`
- `POST /registrations/changes`
- `GET /registrations/{id}/status`
- `POST /registrations/{id}/documents`

#### Obligation and calendar APIs

APIs:

- `GET /taxpayers/{id}/obligations`
- `GET /obligations/{id}/periods`
- `GET /periods/{id}/requirements`
- `GET /taxpayers/{id}/calendar`
- `POST /obligations/determination-preview`

#### Filing APIs

APIs:

- `GET /forms/{formCode}/schema?version=`
- `GET /periods/{id}/return-draft`
- `POST /returns/validate`
- `POST /returns/submit`
- `GET /returns/{id}/status`
- `POST /returns/{id}/amend`
- `GET /assessments/{id}/explanation`

Requirements:

- idempotency key;
- digital signature or authorized credential;
- schema version;
- rule version trace;
- field-level validation errors;
- receipt generation.

#### E-invoice APIs

APIs:

- `POST /einvoices`
- `POST /einvoices/bulk`
- `GET /einvoices/{id}/status`
- `POST /einvoices/{id}/adjustment`
- `POST /einvoices/{id}/cancellation`
- `GET /taxpayers/{id}/einvoice-summary`
- `POST /devices/cash-register/register`
- `POST /devices/cash-register/sales-events`

Requirements:

- high-volume ingestion;
- schema validation;
- signature validation;
- duplicate detection;
- status lifecycle;
- replay and error handling;
- certification for providers.

#### Payroll and withholding APIs

APIs:

- `POST /payroll/reports`
- `POST /payroll/reports/bulk`
- `GET /payroll/reports/{id}/status`
- `GET /employers/{id}/withholding-reconciliation`
- `GET /individuals/{id}/income-prefill`

#### Payment APIs

APIs:

- `POST /payments/initiate`
- `GET /payments/{reference}/status`
- `POST /payments/confirmations`
- `POST /payments/reversals`
- `GET /payments/reconciliation-files`
- `POST /payments/reconciliation-results`

Requirements:

- unique payment reference;
- bank/payment provider authentication;
- idempotency;
- reconciliation;
- fraud monitoring;
- non-repudiation.

#### Notice and mailbox APIs

APIs:

- `GET /mailbox/messages`
- `GET /notices/{id}`
- `POST /notices/{id}/acknowledge`
- `POST /messages`
- `GET /messages/{id}/thread`

#### Compliance and case APIs

Internal/officer APIs:

- `POST /risk/scores/calculate`
- `GET /risk/taxpayers/{id}`
- `POST /cases`
- `GET /cases/{id}/scope`
- `POST /cases/{id}/evidence`
- `POST /cases/{id}/actions`
- `POST /cases/{id}/decision`
- `POST /cases/{id}/ai/context-pack`

#### Debt and dispute APIs

APIs:

- `GET /taxpayers/{id}/debts`
- `POST /debts/{id}/payment-plan-request`
- `POST /debts/{id}/enforcement-action`
- `POST /objections`
- `GET /objections/{id}/status`
- `POST /appeals`

### API design standards

#### URL style

- Resource-oriented.
- Plural nouns.
- Version at base path: `/v1/returns`.
- Avoid exposing internal database keys when external reference is needed.

#### HTTP methods

- GET for read.
- POST for create/commands.
- PATCH for partial update.
- DELETE rarely; prefer status transitions for legal records.

#### Headers

- `X-Request-Id`;
- `X-Correlation-Id`;
- `Idempotency-Key` for commands;
- `Accept-Language`;
- `API-Version` if not in URL;
- authentication headers;
- client certificate for high-risk APIs.

#### Errors

Use stable error codes and field-level details.

Error categories:

- authentication_failed;
- authorization_failed;
- validation_failed;
- duplicate_submission;
- business_rule_failed;
- resource_not_found;
- conflict;
- rate_limited;
- service_unavailable;
- partner_suspended;
- legal_review_required.

### Event catalog

#### Taxpayer and identity events

| Event               | Producer        | Consumers                          |
|---------------------|-----------------|------------------------------------|
| TaxpayerCreated     | taxpayer master | ODS, registration, risk, data lake |
| TaxpayerUpdated     | taxpayer master | ODS, notifications, data lake      |
| IdentifierVerified  | taxpayer master | registration, risk, analytics      |
| TaxpayerMerged      | taxpayer master | all domains, ODS, warehouse        |
| RelationshipCreated | taxpayer master | graph, risk, case                  |
| DelegationGranted   | identity        | portals, API gateway, audit        |
| DelegationRevoked   | identity        | portals, API gateway, audit        |

#### Registration and obligation events

| Event | Producer | Consumers |
|--------------------|------------------|------------------------------|
| RegistrationSubmitted | registration | workflow, ODS, risk |
| RegistrationApproved | registration | taxpayer master, obligation, notices |
| ObligationCreated | obligation | period, ODS, notices, risk |
| ObligationChanged | obligation | ODS, notices, warehouse |
| PeriodGenerated | obligation | filing, ODS, calendar |
| PeriodOverdue | obligation/workflow | notices, debt/risk |

#### Filing and assessment events

| Event                | Producer          | Consumers                  |
|----------------------|-------------------|----------------------------|
| ReturnDraftCreated   | filing            | portal, ODS                |
| ReturnSubmitted      | filing            | validation, ODS, risk      |
| ReturnAccepted       | filing            | assessment, ODS, warehouse |
| ReturnRejected       | filing            | portal, service analytics  |
| AssessmentCalculated | assessment        | ledger, notices            |
| AssessmentPosted     | assessment/ledger | ODS, payment, warehouse    |
| ReturnAmended        | filing            | assessment, risk, case     |

#### Transaction data events

| Event | Producer | Consumers |
|--------------------------|---------------|-------------------------------|
| EInvoiceReceived | e-invoice | validation, raw lake |
| EInvoiceAccepted | e-invoice | ODS, prefill, risk, warehouse |
| EInvoiceRejected | e-invoice | provider, data quality |
| EInvoiceCancelled | e-invoice | risk, warehouse |
| PayrollReportReceived | payroll | validation, PIT prefill, employer reconciliation |
| WithholdingMismatchDetected | payroll | notices, risk, case |
| PlatformReportReceived | platform reporting | risk, prefill, warehouse |

#### Financial events

| Event                | Producer           | Consumers                  |
|----------------------|--------------------|----------------------------|
| PaymentInitiated     | payment            | portal, bank gateway       |
| PaymentReceived      | payment            | matching, ledger, ODS      |
| PaymentMatched       | payment            | ledger, notices, warehouse |
| LedgerPostingCreated | ledger             | ODS, warehouse, debt       |
| RefundClaimed        | refund             | risk, workflow, ODS        |
| RefundApproved       | refund             | Treasury, ledger, notices  |
| OffsetApplied        | ledger/refund/debt | ODS, notices, warehouse    |
| TreasuryReconciled   | accounting         | dashboards, audit          |

#### Compliance, debt, and dispute events

| Event                    | Producer | Consumers                             |
|-----------------------|----------|---------------------------------|
| RiskScoreCalculated      | risk     | case selection, ODS, warehouse        |
| CaseCandidateCreated     | risk     | case management                       |
| CaseOpened               | case     | ODS, graph, notices                   |
| EvidenceAdded            | case     | document store, AI context service    |
| CaseDecisionRecorded     | case     | assessment, notices, warehouse        |
| DebtCreated              | debt     | notices, ODS, warehouse               |
| PaymentPlanCreated       | debt     | payment, notices                      |
| EnforcementActionStarted | debt     | notices, audit                        |
| ObjectionFiled           | dispute  | workflow, ODS, notices                |
| DisputeDecisionIssued    | dispute  | assessment/ledger, notices, warehouse |

### Event design rules

- Events are facts about something that happened, not commands.
- Event names use past tense.
- Events contain only data needed by consumers; sensitive data is minimized.
- Events are immutable.
- Consumers are idempotent.
- Schema changes are backward-compatible where possible.
- Events include correlation and causation IDs.
- Critical events have replay support.
- Event retention is defined by class.

### Batch and file integration

Batch integration remains necessary for legacy and some partners. Standards:

- file naming convention;
- manifest file with hash and record counts;
- schema version;
- encryption;
- secure transfer;
- acknowledgement file;
- error file with row-level errors;
- reconciliation totals;
- rerun/idempotency controls;
- retention and deletion rules.

Use cases:

- legacy migration;
- historical invoice loads;
- bank/Treasury reconciliation files;
- interagency data extracts;
- warehouse backfills;
- bulk taxpayer notices;
- partner transitional reporting.

### Legacy integration model

#### Legacy adapter responsibilities

- expose legacy functions through canonical APIs where possible;
- transform legacy data into canonical events;
- maintain cross-reference identifiers;
- support dual-run comparison;
- handle legacy downtime gracefully;
- isolate new systems from legacy schema changes.

#### Strangler pattern

1.  Place API gateway and integration layer in front of old and new systems.
2.  Build ODS across legacy and new data.
3.  Move one domain capability at a time to new platform.
4.  Publish canonical events from both legacy and new systems.
5.  Dual-run critical calculations.
6.  Migrate legal SOR for one domain.
7.  Decommission old function after reconciliation and acceptance.

### External partner onboarding

#### Steps

1.  Partner classification and risk tiering.
2.  Legal/data-sharing agreement.
3.  Technical registration.
4.  Sandbox credentials.
5.  Schema and API implementation.
6.  Conformance testing.
7.  Security review.
8.  Production credentials.
9.  Monitoring and support.
10. Recertification.

#### Partner risk questions

- Does the partner access taxpayer personal data?
- Can the partner submit legal filings?
- Can the partner initiate payments?
- Is the partner high volume?
- Does the partner aggregate many taxpayers?
- Is the partner foreign or cross-border?
- Does the partner use subcontractors/cloud providers?
- What incident notification commitments exist?

### API marketplace sandbox

The sandbox should include:

- synthetic taxpayers;
- synthetic obligations and periods;
- e-invoice test issuer;
- payroll reporting tests;
- filing validation tests;
- payment simulation;
- error scenarios;
- conformance test suite;
- API documentation;
- sample code;
- developer support and Q&A;
- status page.

Sandbox must not contain real taxpayer data.

### Interagency integration details

#### National identity/population data

Use cases:

- PIN verification;
- identity proofing;
- death notification;
- address verification where allowed;
- dependent/family relationship verification where allowed.

Controls:

- strict legal basis;
- purpose limitation;
- minimal data fields;
- audit logs;
- reconciliation and correction workflow.

#### Business registration

Use cases:

- enterprise registration;
- legal representative updates;
- business activity updates;
- status changes;
- branch/dependent unit data;
- mergers/liquidations.

#### Customs

Use cases:

- import VAT/excise matching;
- export refund verification;
- trade-based risk analysis;
- customs duty/tax reconciliation;
- related-party trade risk.

#### Banks/payment providers/Treasury

Use cases:

- payment initiation;
- payment confirmation;
- reconciliation;
- refund payment;
- enforcement actions where legally authorized;
- validated bank account for refunds.

#### Social insurance/payroll-related systems

Use cases:

- employer/employee consistency;
- wage/income verification;
- withholding reconciliation;
- prefill and risk indicators.

#### E-commerce/digital platforms

Use cases:

- seller identification;
- transaction reporting;
- platform fees and net settlement;
- withholding/collection if legally required;
- threshold alerts;
- non-registration detection.

### Integration security

Controls:

- OAuth2/OIDC or government-approved equivalent;
- mTLS for high-risk APIs;
- signed requests for financial/legal submissions;
- IP allow-listing where appropriate;
- API gateway threat protection;
- rate limiting;
- anomaly detection;
- key rotation;
- partner-specific scopes;
- audit logging;
- data encryption;
- incident kill switch/revocation.

### Integration observability

Every integration should be observable.

Metrics:

- request count;
- success/error rate;
- latency;
- retry count;
- idempotency conflicts;
- validation errors;
- schema version usage;
- event lag;
- queue depth;
- partner availability;
- data quality errors;
- reconciliation exceptions.

Dashboards:

- API gateway health;
- partner performance;
- e-invoice ingestion;
- payment confirmations;
- payroll reports;
- platform reports;
- interagency data exchange;
- legacy adapter health.

### Canonical schema governance

Schemas should be registered and governed for:

- APIs;
- events;
- batch files;
- ODS projections;
- warehouse tables;
- AI context packs.

Schema lifecycle:

1.  Draft.
2.  Review.
3.  Compatibility test.
4.  Publish to sandbox.
5.  Production publish.
6.  Deprecation notice.
7.  Retirement.

Compatibility rules:

- adding optional fields is usually compatible;
- removing fields is breaking;
- changing field meaning is breaking;
- changing legal semantics requires major version and stakeholder approval;
- high-risk schema changes require partner notification and transition period.

### Example event-driven workflows

#### Return filing to payment

    ReturnSubmitted
      -> validation service validates
      -> ReturnAccepted
      -> assessment service calculates
      -> AssessmentPosted
      -> ledger service posts liability
      -> NoticeIssued or AccountStatementUpdated
      -> taxpayer initiates payment
      -> PaymentReceived
      -> PaymentMatched
      -> LedgerPostingCreated
      -> PeriodPaymentStatusUpdated

#### E-invoice to VAT prefill

    EInvoiceReceived
      -> invoice validation
      -> EInvoiceAccepted
      -> invoice repository update
      -> VAT prefill projection update
      -> taxpayer sees invoice summary
      -> return draft includes invoice totals
      -> anomalies feed risk engine

#### Refund risk workflow

    RefundClaimed
      -> refund eligibility validation
      -> risk score calculation
      -> low risk: RefundApproved
      -> medium/high risk: RefundVerificationCaseOpened
      -> evidence review
      -> RefundApproved/RefundRejected/OffsetApplied
      -> ledger and Treasury update

#### Debt workflow

    AssessmentPosted
      -> due date passes without payment
      -> DebtCreated
      -> ReminderSent
      -> PaymentPlanCreated or EnforcementQueue
      -> PaymentReceived or EnforcementActionStarted
      -> DebtClosed or Escalated

### API implementation checklist

For each API:

- owner domain;
- consumer type;
- data classification;
- legal purpose;
- OpenAPI spec;
- request/response schema;
- validation rules;
- authorization policy;
- idempotency behavior;
- rate limit;
- audit log;
- error codes;
- sample payloads;
- contract tests;
- sandbox support;
- monitoring metrics;
- runbook.

### Event implementation checklist

For each event:

- producer;
- consumers;
- event schema;
- schema version;
- triggering transaction;
- publication guarantee;
- idempotency key;
- retention;
- data classification;
- replay policy;
- dead-letter handling;
- consumer lag SLO;
- tests.

### Integration migration roadmap

#### Phase 1

- API gateway.
- Identity/delegation API.
- Taxpayer account APIs.
- Payment initiation and confirmation.
- Return filing APIs for pilot tax types.
- Event bus and schema registry.
- Legacy adapters for taxpayer, obligations, returns, ledger.

#### Phase 2

- E-invoice high-volume APIs and streams.
- Payroll/withholding APIs.
- Agent bulk filing APIs.
- Bank/Treasury reconciliation automation.
- API marketplace sandbox.
- Partner certification program.

#### Phase 3

- Platform reporting APIs.
- Embedded compliance APIs for certified accounting/payroll systems.
- Advanced interagency data APIs.
- Real-time risk event integration.
- Public/open aggregate data APIs where legally permitted.

### Enforceable idempotency, schema-versioning, and dead-letter rules

| Rule area | Mandatory behaviour |
|--------------------|----------------------------------------------------|
| Taxpayer-facing command idempotency | Idempotency key TTL \>= 14 days. Duplicate key with identical payload returns original receipt/status; duplicate key with different payload returns conflict. |
| Payment command and receipt idempotency | TTL \>= 90 days because bank/Treasury reconciliation can arrive late. Matching uses structured payment reference, payer hash, amount, currency, receipt timestamp, and source. |
| E-invoice idempotency | TTL follows invoice retention and at minimum covers legal correction window. Dedup uses issuer, invoice series, invoice number hash, invoice date, and schema version. |
| Event versioning | `eventVersion` uses semantic versioning. Minor versions are backward-compatible; major versions require consumer migration plan, dual publish where needed, and explicit deprecation notice. |
| Schema compatibility | Registry enforces backward compatibility for minor versions. Breaking changes require major version and migration acceptance tests. |
| Dead-letter age | Production DLQ items older than 24 hours trigger operator alert. Items older than 7 days require incident review and remediation plan. |
| Event replay | Consumers must be idempotent and store last processed event id/version. Replay must not create duplicate ledger postings, notices, or case actions. |
| Contract tests | Every command/event schema has producer and consumer contract tests before deployment. |

Required envelope fields for all events: `eventId`, `eventType`, `eventVersion`, `occurredAt`, `recordedAt`, `producerService`, `schemaId`, `correlationId`, `causationId`, `subjectType`, `subjectSk`, `privacyClassCode`, `sourceSystemCode`, and `payloadHash`.

# Security, Privacy, Data Governance, and AI Controls

## Security, privacy, data governance, and AI controls

### Security posture

The platform handles sensitive taxpayer data, legal decisions, payments, refunds, identity data, case evidence, and risk models. Security and privacy must be designed into every component.

### Data classification

| Classification | Examples | Controls |
|--------------|------------------------------------|-----------------------|
| Public | public business reference, public ABN-like reference, public status where allowed. | Integrity controls. |
| Internal | non-sensitive operational metadata. | Access control. |
| Confidential | taxpayer profile, filing status, balances. | RBAC/ABAC, encryption, audit. |
| Restricted | personal identifiers, bank tokens, assessments, cases. | Tokenization, masking, strict need-to-know. |
| Highly restricted | investigation evidence, protected persons, raw identity documents, officer integrity signals. | Segregated access, approvals, enhanced audit. |

### Identifier protection

Rules:

- Raw personal identifiers are not primary keys.
- Raw identifiers are not used in URLs, message topics, logs, graph IDs, or cache keys.
- Use hash for matching and encrypted storage for authorized retrieval.
- Use tokenized identifiers in analytics.
- Use masked display values in UI.
- Separate public invoice/business references from private tax identifiers.
- Keep identifier lineage and verification status.

### Access model

Use attribute-based access control with:

- user role;
- organization/office;
- taxpayer relationship;
- delegated authority;
- purpose of access;
- case assignment;
- data classification;
- obligation/period scope;
- emergency access flag;
- export permission.

### Taxpayer portal privacy

Portal must support:

- multi-factor authentication;
- delegated authority;
- consent/authorization management where applicable;
- masked identifiers;
- clear visibility of who can act for a taxpayer;
- notification of authority changes;
- digital mailbox security;
- secure document upload;
- session risk detection.

### Officer integrity controls

Controls:

- need-to-know access;
- case assignment enforcement;
- taxpayer access logging;
- unusual access alerts;
- privileged account monitoring;
- maker-checker for high-impact decisions;
- reason-required access for sensitive records;
- segregation of duties for refunds, write-offs, rule approvals, and identity merges.

### Data governance operating model

| Role | Responsibility |
|---------------------|------------------------------------------|
| Data owner | Owns semantic definition and quality for a domain. |
| Data steward | Resolves quality and identity issues. |
| Platform owner | Operates lakehouse/ODS/warehouse/graph. |
| Security officer | Defines access and monitoring controls. |
| Privacy officer | Reviews data uses and privacy impacts. |
| Rule owner | Owns business/legal rule definition. |
| Model owner | Owns model purpose, monitoring, and approvals. |
| Product owner | Owns portal/officer experience. |
| Migration control office | Owns cutover data readiness and reconciliation. |

### Data quality governance

Every data product has:

- owner;
- business definition;
- source lineage;
- refresh SLA;
- quality rules;
- allowed uses;
- retention policy;
- security classification;
- exception workflow;
- monitoring dashboard.

### AI governance

Agentic AI and analytical AI have different risks.

#### Analytical AI controls

- model registry;
- training data lineage;
- feature definitions;
- explainability;
- approval workflow;
- monitoring;
- drift detection;
- override tracking;
- taxpayer impact assessment;
- retirement criteria.

#### Agentic AI development controls

- agents operate on one service/task at a time;
- agents read service context and design docs before coding;
- generated code must include tests;
- no secrets in code;
- no raw identifiers in logs;
- changes to shared schemas require review;
- database migrations require rollback scripts;
- legal/rule logic requires approval by rule owner;
- AI-generated notices require template approval.

### Audit trails

Audit must capture:

- authentication and authorization;
- taxpayer record access;
- identifier lookup;
- rule execution;
- data changes;
- declaration submission;
- assessment result;
- ledger posting;
- refund decision;
- payment allocation;
- notice generation/delivery;
- case action;
- AI/model recommendation;
- officer override;
- data export.

### Encryption and tokenization

- encryption at rest for databases, object stores, backups;
- encryption in transit for all APIs and streams;
- envelope encryption for highly restricted data;
- tokenization for bank accounts, personal identifiers, device IDs;
- key rotation and key access audit;
- separate vault for secrets and encryption keys.

### Data retention and minimization

- collect only what legal/business purpose requires;
- store raw identifiers only where necessary;
- define retention by data class and legal requirement;
- delete or anonymize non-record data when permitted;
- preserve legal evidence and audit trails as required;
- handle model features and graph tokens according to approved retention.

### Privacy impact review triggers

Require privacy review when:

- adding new external data source;
- using personal identifiers in a new context;
- creating a new graph feature;
- deploying a model that changes taxpayer treatment;
- exposing new portal data;
- sharing data with another agency;
- changing retention;
- using AI to summarize or generate taxpayer communication.

### Security architecture controls

- API gateway with mTLS/OIDC;
- service mesh or equivalent internal identity;
- centralized policy decision point;
- data access proxy for lake/warehouse;
- row/column masking;
- immutable audit log;
- SIEM integration;
- vulnerability scanning;
- software supply-chain controls;
- disaster recovery and backup tests;
- chaos and failover exercises.

## Additional governance architecture detail

### Security, Privacy, Governance, and Responsible AI

### Governance objective

A national tax platform handles some of the most sensitive data in government: identity, income, invoices, assets, payments, business relationships, investigations, debt, disputes, and legal decisions. The platform must therefore be designed as a trusted digital public infrastructure with strong governance, privacy, cybersecurity, auditability, and accountability.

### Legal and regulatory alignment areas

The platform should be validated against Vietnamese laws and subordinate regulations, including but not limited to:

- tax administration law and implementing decrees/circulars;
- e-invoice and electronic document regulations;
- personal data protection regulations;
- data law and national data governance requirements;
- electronic transaction law;
- cybersecurity and information security laws;
- state budget and accounting requirements;
- archive/records management requirements;
- administrative procedure and complaint/appeal requirements;
- sector-specific data-sharing rules for banks, customs, social insurance, business registry, courts, and other agencies.

This document does not provide legal advice. It provides a control architecture to be reviewed by DoT legal, policy, cybersecurity, data, and audit teams.

### Governance bodies

| Governance body | Responsibilities |
|-----------------------|-------------------------------------------------|
| Platform Steering Committee | strategy, funding, priorities, cross-agency decisions |
| Enterprise Architecture Board | architecture standards, ADRs, technology choices, interoperability |
| Data Governance Council | data ownership, quality, catalog, lineage, sharing, retention |
| Privacy and Personal Data Board | privacy impact assessments, data minimization, consent, breach response |
| Cybersecurity Board | security architecture, risk acceptance, incident response, SOC priorities |
| Tax Rules Board | legal interpretation, rule approval, form/schema approval, simulation sign-off |
| Accounting Controls Board | ledger, reconciliation, revenue accounting, payment/refund controls |
| Compliance Risk Model Board | risk strategy, model approval, fairness/explainability, monitoring |
| Responsible AI Board | AI use-case approvals, model risk, prompt governance, human review |
| Records and Evidence Board | retention, legal hold, chain of custody, archival and disposal |
| API Ecosystem Board | external developer certification, API policy, partner onboarding |

### Security architecture principles

1.  Zero trust. Do not trust network location. Verify identity, device, context, and policy for each access.
2.  Least privilege. Users and services receive only the minimum permissions needed.
3.  Defense in depth. Combine IAM, network segmentation, encryption, monitoring, secure coding, and operational controls.
4.  Segregation of duties. Separate roles for assessment, payment adjustment, refund approval, debt write-off, rule publication, and privileged administration.
5.  Secure by default. New services inherit secure templates and baseline controls.
6.  Audit everything sensitive. Taxpayer data access, legal decisions, identity changes, ledger postings, AI context creation, and rule publication must be logged.
7.  Encrypt sensitive data. Use encryption in transit and at rest; tokenize/mask personal identifiers.
8.  Prepare for breach. Incident response, containment, communication, and recovery plans must be tested.

### Identity and access control

#### User types

- public taxpayer user;
- business user;
- household representative;
- tax agent;
- certified software user;
- DoT officer;
- supervisor/approver;
- system administrator;
- data analyst;
- AI/risk analyst;
- partner agency user;
- service account/API client.

#### Access-control model

Use a combination of:

- role-based access control for general duties;
- attribute-based access control for context: office, assignment, taxpayer segment, case role, tax type, period, sensitivity;
- relationship-based access control for taxpayer-agent and enterprise-user permissions;
- purpose-based controls for analytics and AI;
- just-in-time privileged access for administration and emergency cases.

#### Reason-for-access

Officer access to taxpayer data should require reason codes such as:

- assigned case;
- service request;
- registration processing;
- debt collection;
- audit review;
- supervisor review;
- quality assurance;
- emergency/legal request.

Reason, timestamp, user, taxpayer, scope, and session must be logged and reviewed.

### Delegation and consent governance

#### Delegation types

- agent can view only;
- agent can file returns;
- agent can make payments;
- agent can receive notices;
- agent can respond to audit requests;
- employer payroll provider can submit payroll reports;
- software provider can submit e-invoice/return data;
- company staff can manage specified tax types.

#### Delegation controls

- explicit taxpayer authorization;
- scope by action, tax type, period, channel, and validity dates;
- MFA for granting high-risk delegation;
- revocation workflow;
- taxpayer-visible audit trail;
- notification on grant/revocation;
- periodic re-confirmation for long-running authorities.

### Privacy by design

#### Privacy principles

- collect only data needed for lawful tax administration purposes;
- use data only for approved purposes;
- keep data accurate and up to date;
- protect data with appropriate security;
- retain data only as long as legally required;
- make access transparent to authorized taxpayers where appropriate;
- support correction and dispute processes;
- assess privacy impact for new data sources and AI use cases.

#### Privacy impact assessment triggers

- new external data source;
- new sensitive data class;
- new AI/risk model;
- new interagency data sharing;
- new API for external software;
- graph analytics expansion;
- change in retention or access policy;
- use of biometric/eID or high-assurance identity;
- taxpayer-facing automated decisions.

#### Data minimization examples

- AI context pack for notice drafting includes only relevant period and issue, not entire taxpayer history.
- Software-provider API returns only authorized obligations, not unrelated taxpayer data.
- Analytics dashboard aggregates data where individual-level data is not required.
- Officer search results mask identifiers until record is opened with reason.

### Data classification

| Classification | Description | Example | Minimum controls |
|-------------|----------------------------|---------------|----------------|
| Public | approved for public release | guidance, forms, aggregate statistics | integrity, publication approval |
| Internal | internal operations, low sensitivity | office directory, internal manuals | authenticated access |
| Restricted | taxpayer and business data | returns, payments, invoices | RBAC/ABAC, encryption, audit logs |
| Highly restricted | sensitive personal, investigation, identity, high-value decisions | PIN, investigation evidence, legal case strategy | masking, privileged access, enhanced monitoring |
| Legal hold | records under dispute/litigation/investigation | court documents, evidence bundles | deletion blocked, chain of custody |

### Audit logging

#### Must-log events

- login/logout and failed authentication;
- MFA changes;
- taxpayer identity link/unlink;
- taxpayer master updates;
- identifier changes;
- delegation grant/revoke;
- officer taxpayer record access;
- return submission/amendment;
- assessment creation/change;
- ledger posting/reversal;
- payment allocation/manual adjustment;
- refund approval/rejection;
- notice generation/delivery/read;
- case creation/scope change/evidence access;
- debt enforcement action;
- dispute decision;
- rule publication;
- data export;
- AI context-pack creation and AI output review;
- privileged access and admin changes.

#### Audit log requirements

- immutable or tamper-evident;
- centralized and searchable;
- timestamp synchronized;
- includes user, role, taxpayer, action, object, reason, source IP/device, correlation ID;
- protected from unauthorized modification;
- monitored for anomalies;
- retained according to legal policy.

### Cybersecurity controls

#### Application security

- secure coding standards;
- threat modeling for critical services;
- input validation;
- output encoding;
- protection against injection, XSS, CSRF, SSRF, deserialization, IDOR;
- authentication and authorization tests;
- dependency scanning;
- software composition analysis;
- secrets scanning;
- static and dynamic application security testing;
- penetration testing before major releases.

#### Infrastructure security

- network segmentation;
- WAF and API gateway protections;
- DDoS protection;
- secure container images;
- Kubernetes admission controls;
- runtime protection;
- secrets management;
- key management;
- database encryption;
- backup encryption;
- immutable backups;
- vulnerability management;
- patch management.

#### Security operations

- SOC monitoring;
- SIEM integration;
- incident response playbooks;
- forensic logging;
- insider threat monitoring;
- privileged access monitoring;
- tabletop exercises;
- red-team testing for high-risk services;
- breach notification workflow aligned to Vietnamese requirements.

### Secure software supply chain

Requirements:

- source code repository protection;
- branch protection and mandatory review;
- signed commits for critical repositories where feasible;
- dependency lock files;
- artifact signing;
- container image signing;
- SBOM generation;
- vulnerability scanning;
- CI/CD secret isolation;
- environment separation;
- approval gates for production deployment;
- emergency change process.

### Records, retention, and evidence governance

#### Records principles

- Legal records must be discoverable, authentic, reliable, and usable.
- Retention schedules must be configurable by record type and legal requirement.
- Disposal must be controlled and auditable.
- Legal hold must override disposal.
- Evidence chain of custody must be preserved.

#### Evidence requirements

- source record reference;
- collected by and collected at;
- hash at collection;
- storage location;
- access history;
- transformations/redactions;
- legal hold status;
- admissibility notes;
- link to case and issue.

### Responsible AI governance

#### AI use-case tiers

| Tier | Description | Examples | Controls |
|-------------|-------------------|-------------------------|----------------|
| Tier 0 low impact | internal productivity, no taxpayer data | code documentation, generic knowledge search | standard review |
| Tier 1 assisted service | taxpayer guidance with approved knowledge | chatbot explaining deadlines | source grounding, disclaimers, monitoring |
| Tier 2 operational support | officer summaries using taxpayer data | case summary, ledger explanation | context pack, access logs, human review |
| Tier 3 high-impact decision support | recommendations affecting money/cases | refund risk, audit selection, debt treatment | model governance, explainability, human approval |
| Tier 4 automated legal action | direct legal decisions or enforcement | automated assessment/penalty/refund rejection | only if explicitly authorized, strongest controls |

#### AI controls

- approved use-case registry;
- model cards;
- prompt-template registry;
- context-pack policy;
- source grounding;
- output review workflow;
- hallucination and leakage testing;
- monitoring of quality and harm;
- taxpayer complaint/escalation path;
- model retirement and rollback.

#### AI output labels

AI output shown to officers should be labeled:

- generated by AI;
- sources used;
- confidence/limitations;
- requires human review or not;
- not a legal decision unless approved through workflow;
- timestamp and model version.

### Model risk management

#### Model lifecycle

1.  Use-case proposal.
2.  Risk tiering.
3.  Data assessment.
4.  Model design.
5.  Training/validation.
6.  Explainability assessment.
7.  Bias/fairness review where applicable.
8.  Security/privacy review.
9.  Pilot with human review.
10. Production approval.
11. Monitoring.
12. Periodic validation.
13. Retirement or replacement.

#### Monitoring metrics

- accuracy/precision/recall;
- false-positive rate;
- false-negative rate;
- outcome yield;
- drift;
- feature stability;
- subgroup performance where legally and ethically appropriate;
- human override rate;
- complaint rate;
- model latency;
- prompt injection attempts for GenAI.

### Legal explainability

Taxpayers and officers should be able to understand:

- why an obligation exists;
- why a due date applies;
- how an assessment was calculated;
- how penalties and interest were calculated;
- why a refund was held or offset;
- why a case or information request was opened, at the level legally appropriate;
- what data sources were used;
- what rights and next steps the taxpayer has.

Explainability artifacts:

- calculation trace;
- legal references;
- rule version;
- input data references;
- notice explanation;
- officer decision memo;
- AI source list where AI contributed.

### Interagency data-sharing governance

Each data-sharing arrangement should define:

- legal basis;
- purpose;
- dataset;
- fields;
- frequency;
- transmission method;
- quality requirements;
- retention;
- access control;
- onward sharing restrictions;
- incident notification;
- audit rights;
- responsible contacts;
- review cycle.

Priority data-sharing partners:

- national population/identity authority;
- business registration authority;
- customs;
- State Treasury;
- banks/payment intermediaries;
- social insurance/payroll-related agencies;
- e-commerce/platform regulators where applicable;
- courts/enforcement authorities;
- local government and administrative-unit data owners.

### API ecosystem governance

#### API risk tiers

| Tier | Examples | Controls |
|------------------|-----------------------|--------------------------------|
| Public information | guidance, forms, reference data | API key optional, rate limits |
| Taxpayer-authorized read | account status, obligations | OAuth, consent/delegation, audit logs |
| Taxpayer-authorized write | return filing, registration update | strong auth, idempotency, validation, non-repudiation |
| Financial | payment initiation/status | strong auth, mTLS, reconciliation, fraud monitoring |
| High-volume reporting | e-invoice, payroll, platform reports | certification, schema validation, throttling, monitoring |
| Partner government | interagency data | legal agreement, secure network/API, audit |

#### Software provider governance

- onboarding checks;
- sandbox testing;
- conformance suite;
- security attestation;
- production certification;
- monitoring and incident response;
- periodic recertification;
- taxpayer complaint handling;
- revocation process.

### Operational risk controls

#### Change management

- standard changes through CI/CD;
- high-risk changes require change advisory review;
- emergency changes require post-implementation review;
- feature flags for controlled rollout;
- rollback plans;
- taxpayer impact assessment for changes during filing peaks.

#### Incident management

Incident playbooks:

- filing system outage;
- payment reconciliation failure;
- e-invoice ingestion backlog;
- data breach;
- unauthorized officer access;
- AI harmful output;
- rule calculation defect;
- incorrect assessment posting;
- refund payment error;
- partner API compromise.

#### Business continuity

- critical-service recovery time and recovery point objectives;
- regular backup restore tests;
- disaster recovery drills;
- peak-period readiness exercises;
- communications plan for taxpayers and partners;
- legal contingency process for missed statutory deadlines due to system outage.

### Compliance assurance and internal audit

Internal audit should periodically review:

- access control effectiveness;
- taxpayer data access logs;
- rule change process;
- ledger posting and reconciliation controls;
- refund approvals;
- debt write-offs;
- case selection and audit outcomes;
- AI governance compliance;
- data quality and lineage;
- API provider controls;
- cybersecurity posture;
- incident response.

### Governance implementation roadmap

#### Phase 1 - Establish controls

- Establish governance boards.
- Define data classification and access model.
- Implement audit logging baseline.
- Implement secure SDLC and CI/CD gates.
- Establish rules workbench approval workflow.
- Establish privacy impact assessment process.

#### Phase 2 - Operationalize

- Implement data catalog and lineage.
- Implement access review dashboards.
- Implement model registry and AI use-case registry.
- Implement API provider certification.
- Implement reconciliation and control dashboards.
- Conduct first security and privacy audits.

#### Phase 3 - Optimize

- Automate control evidence collection.
- Use AI for anomaly detection in access logs and controls.
- Expand privacy-enhancing technologies.
- Mature model monitoring.
- Conduct red-team exercises for AI and platform security.
- Publish transparency metrics where appropriate.

### Cryptographic control specification for sensitive identifiers

| Control area | Mandatory rule |
|--------------|----------------------------------------------------------|
| Hashing | Personal ID, tax code, passport, bank-account, invoice reference, and other sensitive identifiers are matched using HMAC-SHA-256 or stronger with a per-environment pepper. Plain deterministic hash without pepper is forbidden. |
| Pepper and keys | Peppers and content-encryption keys are held in HSM or approved KMS with dual-control administration, rotation, access logging, and break-glass workflow. |
| Raw value storage | Raw values are stored only in an encrypted identifier vault where legally necessary. Operational domains store hashes, tokens, masked display values, and surrogate keys. |
| Tokenisation | Bank-account and payment-routing values use tokenisation or format-preserving encryption where operational format is required. |
| Key separation | Development, test, performance, pre-production, production, and analytics environments use separate keys and peppers. Production keys never leave approved HSM/KMS boundary. |
| Analytics joins | Analytical zones use surrogate keys, scoped tokens, or HMACs with analytics-specific peppers. Do not reuse production operational HMAC as a universal cross-zone join key. |
| Rotation | Key rotation occurs at least annually, immediately after suspected compromise, and on custodian change. Encrypted columns carry `key_version_id`. |
| Logging | Raw identifiers, secrets, keys, peppers, and decrypted values are forbidden in logs, prompts, traces, cache keys, URL paths, event topics, and graph IDs. |

Implementation acceptance test: a synthetic personal ID must not appear in plaintext in any application log, database audit log, API trace, event payload, cache key, graph export, model feature file, or AI context pack after a complete end-to-end test.

### AI tier guardrails and enforceable gates

| AI tier | Allowed use | Required technical gate | Auto-post legal effect? |
|------|----------------------|---------------------------------|-------------|
| Tier 0 | No AI; deterministic rules only | Rule engine and schema validation | No AI involved |
| Tier 1 | Drafting, summarisation, translation, help text | Approved prompt, approved source pack, output watermark, officer/user review | No |
| Tier 2 | Classification, triage, anomaly explanation | Registered model/prompt, feature snapshot, confidence score, human-visible rationale, audit log | No |
| Tier 3 | Officer-facing recommendation for case/refund/risk | Structured JSON schema, server-side rule check, policy threshold check, conflict-of-interest check, human decision record | No |
| Tier 4 | Fully automated legally impactful decision | Not implemented in first release | Prohibited |

Technical gates:

1.  Every officer-facing AI output must conform to a registered JSON schema before it is shown.
2.  No AI service account may call ledger-posting, notice-issuing, refund-release, enforcement-start, or taxpayer-master-merge APIs directly.
3.  The command gateway rejects AI-originated legal commands unless a human accountable actor, rule version, evidence reference, and authority check are present.
4.  Prompt-injection tests must include malicious taxpayer text, attached documents, emails, invoices, and URLs that attempt to override system instructions.
5.  AI context packs must contain only authorised, minimised, masked data and must cite source records.

Required `AI_INTERACTION_LOG` fields: `ai_interaction_sk`, `actor_sk`, `actor_role_code`, `taxpayer_scope_sk`, `case_sk`, `ai_tier_code`, `model_id`, `model_version`, `prompt_template_id`, `input_context_hash`, `output_schema_id`, `output_hash`, `confidence_score`, `rule_check_status_code`, `human_decision_ref`, `created_at`, `retention_class_code`.

### Data residency and cross-border egress control

The architecture decision in section 11.0 is binding for this security control set. Security architecture must enforce in-country storage, backup, DR, logs, telemetry, AI context packs, model features containing taxpayer data, and support access. Any exception requires legal authorisation, minimisation, encryption, named approval, expiry date, audit trail, and revocation path.

### Officer authority matrix reference

Financial-impact and taxpayer-rights-impact decisions must use the authority matrix in `13a_authority_matrix.md`. Services must call an authority-check API before approving refunds, debt write-offs, penalty waivers, manual payment allocation overrides, case closure without recovery, taxpayer merge/split, enforcement action, or public posting. The API response is stored as immutable decision evidence.

# Authority Matrix for Financial and Case Decisions

**Status:** Added to make officer-integrity and segregation-of-duties controls enforceable. Values are baseline configuration placeholders and must be validated by Vietnam DoT policy owners.

## Common controls

- All decisions require authenticated officer identity, role, organisational unit, delegation status, conflict-of-interest check, and immutable audit event.
- Four-eyes approval is mandatory for all high-value, high-risk, refund-release, write-off, penalty-remission, enforcement, and case-closure-without-recovery decisions.
- Assignment for high-value or high-risk cases must be randomised or rules-based, with supervisor override evidence.
- Thresholds are VND-denominated and evaluated on the larger of claim amount, exposure amount, or write-off/remission amount.

## Refund approval and cash release

| Amount / risk band | Required approver | Extra controls |
|--------------------|------------------------|----------------------------|
| \<= 10 million VND and low risk | automated offset plus officer sample review | post-payment sampling \>= 5% |
| \> 10 million to 100 million VND or medium risk | refund officer + supervisor | evidence checklist, offset proof |
| \> 100 million to 1 billion VND or high risk | senior officer + independent risk reviewer | mandatory case note and anti-fraud check |
| \> 1 billion VND or very high risk | provincial/national approval level | four-eyes, legal review, payment release hold until final approval |

## Debt write-off / remission / penalty waiver

| Decision | Low threshold | Medium threshold | High threshold | Mandatory evidence |
|----------------|---------:|---------:|---------:|---------------------------|
| Debt write-off | \<= 5 million | \> 5 million to 100 million | \> 100 million | insolvency/death/uncollectable evidence, legal basis, supervisor approval |
| Penalty waiver/remission | \<= 2 million | \> 2 million to 50 million | \> 50 million | statutory ground, taxpayer evidence, approval chain |
| Interest remission | \<= 2 million | \> 2 million to 50 million | \> 50 million | cause, period, legal basis, calculation proof |

## Manual payment allocation override

Manual allocation override is allowed only when automated matching fails or a taxpayer/legal correction is required. The officer must record reason code, source payment reference, affected obligations, before/after allocation, taxpayer notification requirement, and supervisor approval for amounts above 50 million VND.

## Case closure without recovery

Closure without recovery requires recovery-action summary, debt/enforcement status, legal expiry check, taxpayer-rights impact, supervisor approval, and random quality review. High-value closures require independent integrity review.

## Review rates

| Area                                     | Minimum random review rate |
|------------------------------------------|---------------------------:|
| Low-risk automated refunds               |                         5% |
| Manual refund approvals                  |                        10% |
| Penalty/interest waivers                 |                        15% |
| Payment allocation overrides             |                        20% |
| Case closure without recovery            |                        20% |
| High-value/high-risk financial decisions |    100% independent review |

# Transition, Migration, and Coexistence Strategy

## Strategic approach

Migration should proceed by controlled taxpayer cohorts, not by a traditional cutover of entire tax types. Tax-type migration alone can break taxpayer account coherence, group payments, refunds, obligations, and compliance case handling.

A cohort-led approach migrates taxpayers when their identity, obligations, periods, ledger, payments, refunds, cases, and portal experience are ready.

## Coexistence architecture

    New Portal
      -> ODS Read Facade
      -> Command Gateway
      -> Authority Matrix
           -> Legacy SOR Adapter
           -> New Core SOR Service
      -> Event Bus
      -> ODS/Lakehouse Refresh

The taxpayer sees one portal. The authority matrix decides which backend owns each command.

## Migration states

| State | Meaning |
|---------------------|---------------------------------------------|
| `DISCOVERY` | Taxpayer data profiled from legacy sources. |
| `QUALITY_REVIEW` | Identity, obligations, balances, cases reviewed. |
| `SHADOW_READY` | New model can replay without legal authority. |
| `DUAL_RUN` | Legacy remains legal SOR; new core shadows. |
| `CONTROLLED_AUTHORITY` | Selected commands/periods authoritative in new core. |
| `FULL_AUTHORITY` | New core is authoritative for taxpayer cohort. |
| `STABILIZED` | Reconciliation stable after cutover. |
| `LEGACY_ARCHIVE` | Legacy read-only archive/evidence. |

## Cohort selection dimensions

| Dimension | Low-risk first examples |
|-----------------------|-----------------------------------------|
| Identity certainty | single verified identifier, no duplicates. |
| Obligation complexity | few obligations, standard frequency. |
| Ledger quality | balances reconcile within tolerance. |
| Payment quality | structured references, low suspense. |
| Refund complexity | no high-risk open refunds. |
| Case complexity | no major active audit/dispute/enforcement. |
| Group/division complexity | no complex group allocation initially. |
| Portal readiness | active digital users, clear representative authority. |
| Business criticality | avoid high-risk peak filing windows initially. |

## Cohort examples

1.  **Pilot individual wage earners** with verified personal identifier, payroll prefill, no open debt/case.
2.  **Small companies** with standard VAT/CIT, clean ledgers, no branches/groups.
3.  **Employers with payroll reporting** after payroll schema and prefill controls are ready.
4.  **Companies with branches** after division accounting and branch VAT tested.
5.  **Payment groups** after allocation and group authority mature.
6.  **High-value/refund-heavy taxpayers** only after risk and officer workflows are stable.

## Migration readiness score

Readiness score components:

- identity confidence;
- identifier conflicts;
- relationship completeness;
- obligation completeness;
- period gap score;
- balance reconciliation difference;
- payment suspense exposure;
- refund/case/dispute complexity;
- data quality error count;
- portal authority readiness;
- taxpayer communication readiness.

## Data migration pattern

1.  Extract legacy snapshot.
2.  Land raw data unchanged.
3.  Resolve identifiers to surrogate keys.
4.  Convert to canonical entities.
5.  Run data quality rules.
6.  Build opening tax account periods.
7.  Reconstruct or summarize ledger history according to policy.
8.  Reconcile balances and open items.
9.  Generate migration exception list.
10. Steward exceptions.
11. Run shadow obligations/assessments.
12. Obtain business sign-off.
13. Cut over cohort.
14. Monitor and reconcile post-cutover.

## Opening balance strategy

Options:

| Option | Use |
|---------------------------|---------------------------------------------|
| Full ledger reconstruction | High-value taxpayers, open disputes, detailed audit need. |
| Opening balance plus open items | Standard migration with certified balance. |
| Hybrid | Reconstruct recent years and summarize older periods. |
| Legacy reference only | Closed historical data where law permits. |

Every opening balance must include:

- source system;
- snapshot date;
- reconciliation status;
- certifying officer/team;
- supporting evidence;
- taxpayer-visible explanation if needed.

## Dual-run controls

During dual-run:

- legacy remains legal SOR unless authority matrix says otherwise;
- new core runs shadow obligations/assessments/accounting;
- differences are measured daily;
- no taxpayer-impacting action from shadow without approval;
- portal shows SOR-acknowledged status;
- rollback path is defined.

## Cutover entry criteria

A cohort can cut over only when:

- identity match rate meets threshold;
- all critical identifiers verified;
- obligations and periods reconciled;
- account balances certified;
- open payments/refunds/cases mapped;
- portal read APIs pass tests;
- command routing tested;
- support runbooks ready;
- rollback criteria approved;
- taxpayer communication issued if needed.

## Cutover exit criteria

Post-cutover success requires:

- no material balance drift;
- payment allocation SLA met;
- refund SLA met;
- filing submissions accepted;
- ODS freshness met;
- support tickets below threshold;
- no critical privacy/security incidents;
- reconciliation sign-off.

## Rollback strategy

Rollback may be:

- command routing rollback to legacy;
- portal feature disablement;
- cohort state revert to dual-run;
- data correction and replay;
- compensation entries for accounting differences;
- incident communication.

Do not physically delete new records during rollback. Mark them reversed/superseded/non-authoritative as appropriate.

## Legacy archive

Legacy archive must preserve:

- raw source records;
- source identifiers;
- source balances;
- declarations;
- assessments;
- notices;
- cases;
- documents;
- audit trails;
- migration mapping;
- reconciliation evidence.

## Migration dashboards

Dashboards:

- cohort readiness;
- identity conflicts;
- obligation gaps;
- account differences;
- suspense payments;
- refund/case mapping;
- dual-run differences;
- portal errors;
- taxpayer support volume;
- cutover incidents.

## eTax Mobile and existing portal coexistence decision

The new portal facade initially federates with the existing public portal and eTax Mobile rather than forcing an immediate replacement. The migration path is:

1.  **Federate:** expose consistent taxpayer-360, obligation calendar, payment/refund/debt status, and notices through ODS facade APIs while existing channels continue to operate.
2.  **Progressive command routing:** route safe commands through the new command gateway when the target taxpayer/cohort/function is ready; otherwise route to legacy with durable receipt and reconciliation.
3.  **Feature parity and cutover:** migrate functions only after acceptance tests show equivalent or better taxpayer experience, legal correctness, accessibility, performance, and support readiness.
4.  **Decommission:** retire old functions by taxpayer cohort/function after dual-run reconciliation, open case handling, communication plan, and rollback window.
5.  **Decision 108/QD-TCT style automatic PIT refund processes:** preserve current automated/refund direction by modelling it as a refund rule pack with offset, risk hold, authority matrix, and payment release controls; do not hard-code it into a single channel.

The coexistence register must state for each function whether the target state is replace, retain, federate, or decommission, with owner, date, readiness criteria, and taxpayer communication plan.

# Agentic AI Implementation Guide

## Agentic implementation guide

### Agentic AI Implementation Guide

### Purpose

This modernization can be implemented faster with agentic AI, but only if agents receive precise boundaries, schemas, tests, and review gates. This guide defines how AI coding agents should work.

### Agent operating rules

1.  Work on one service or task package at a time.
2.  Read this design package and the service context before coding.
3.  Use surrogate keys internally.
4.  Never log raw identifiers or secrets.
5.  Treat rules as versioned artifacts.
6.  Write unit tests and integration tests for every component.
7.  Generate migration scripts with rollback/forward recovery.
8.  Generate API schemas before implementation.
9.  Do not make legal-rule assumptions without explicit configuration.
10. Flag unclear policy questions as decision records, not hidden code choices.

### Recommended repository structure

    vntax-platform/
      docs/
        architecture/
        decisions/
        domain-model/
        api-contracts/
      services/
        identity-registration/
        arrangement-context/
        obligation-catalog/
        life-event-dispatcher/
        filing-prefill/
        assessment-engine/
        compliance-engine/
        tax-accounting/
        payment-matching/
        refund-offset/
        notice-service/
        case-management/
        portal-facade/
        command-gateway/
        rule-registry/
      data-platform/
        ingestion/
        mdm/
        ods/
        lakehouse/
        warehouse/
        graph/
        feature-store/
        data-quality/
      schemas/
        events/
        commands/
        rules/
        data-products/
      rules/
        obligations/
        assessments/
        compliance/
        accounting/
        refunds/
      infrastructure/
        helm/
        terraform/
        pipelines/
        observability/
      tests/
        contract/
        integration/
        performance/
        security/
        replay/

### Service context files

Each service should maintain:

- `SERVICE_CONTEXT.md`: purpose, current state, dependencies, known issues.
- `CODE_MAP.md`: modules and responsibilities.
- `API_CONTRACT.md`: endpoints/events/commands.
- `DATA_CONTRACT.md`: tables/events/schemas owned.
- `DECISIONS.md`: local design decisions.
- `TEST_PLAN.md`: required tests.
- `RUNBOOK.md`: operations and troubleshooting.

### Agent prompt template

    You are implementing <service/task> for Vietnam DoT tax platform.
    Read:
    - 00_README.md
    - relevant domain file(s)
    - schema files
    - service SERVICE_CONTEXT.md

    Constraints:
    - Use surrogate keys internally.
    - Do not store/log raw identifiers outside approved identifier module.
    - Validate JSON schema.
    - Version all rules.
    - Emit audit events.
    - Include tests for legal date selection, replay, idempotency, and privacy.
    - Do not change shared schemas without creating a decision record.

    Deliver:
    - code
    - tests
    - migration
    - API docs
    - runbook update
    - context update

### Critical implementation patterns

#### Boundary identifier resolution

    API receives public/external reference
      -> identifier service validates, hashes, resolves
      -> internal command uses surrogate key
      -> raw identifier removed from logs/context

#### Rule execution

    request includes rule_selection_date
      -> rule registry selects version by legal effective date
      -> schema validates facts
      -> execution records input hash, rule version, output, trace
      -> result persists with rationale

#### Accounting posting

    approved source event
      -> create TaxAccountEntry
      -> update balance snapshot
      -> create one GLPostingInstruction
      -> publish tax_account.entry.posted
      -> refresh ODS

#### Portal command routing

    submission envelope
      -> authority check
      -> authority matrix route
      -> legacy adapter/new core
      -> ack recorded
      -> event published
      -> portal status updated

### Test strategy

| Test type | Examples |
|-------------|--------------------------------------------------|
| Unit | rule version selection, due date calculation, account balance. |
| Contract | API schemas, event compatibility. |
| Integration | declaration -\> assessment -\> ledger -\> GL -\> ODS. |
| Replay | historical event uses historical rule. |
| Privacy | raw identifier not in logs/cache/events. |
| Security | unauthorized access denied by taxpayer/action scope. |
| Migration | legacy snapshot converts and reconciles. |
| Performance | portal calendar/account reads at peak. |
| Failure | legacy adapter down, bank duplicate receipt, event retry. |
| Explainability | assessment/risk rationale present. |

### Decision records agents should create

- new obligation code;
- new assessment rule;
- new external data source;
- change to identifier policy;
- new public identifier display;
- new model affecting taxpayer treatment;
- change to accounting event type;
- change to migration tolerance;
- change to API schema;
- new graph feature using sensitive data.

### Safe AI use cases

- generate boilerplate service code;
- generate API/schema validators;
- generate tests from rule examples;
- summarize case evidence for officer review;
- draft notices from approved templates;
- identify data quality anomalies;
- propose migration mappings;
- generate documentation and runbooks;
- explain ledger entries to officers/taxpayers.

### Restricted AI use cases

Require enhanced governance:

- automatic legal assessment without approved rules;
- automatic enforcement action;
- automatic high-value refund approval;
- identity merge with low confidence;
- graph-based taxpayer accusation;
- officer discipline decision;
- generating legal notices outside approved templates;
- using raw personal identifiers in prompts.

## Detailed agentic AI implementation playbooks

### Agentic AI Implementation Playbooks

### Purpose

This document translates the platform design into an implementation style that can be executed by teams using agentic AI models. The goal is to make future implementation safer, faster, and more consistent by giving AI agents bounded contexts, domain contracts, test expectations, and governance guardrails.

Agentic AI should be treated as an engineering accelerator, not an uncontrolled autonomous builder. Every generated artifact must pass human review, automated tests, security checks, and architecture conformance.

### Agentic implementation principles

1.  Work in bounded contexts. An agent should know the domain it is changing and should not modify unrelated domains without explicit task scope.
2.  Contracts first. APIs, events, database migrations, and data products should be specified before implementation code.
3.  Tests before or with code. Agents should generate unit, contract, integration, migration, and data-quality tests.
4.  Small changes. Agents should produce small pull requests with clear purpose.
5.  Traceability. Each change should reference requirement, domain, rule, and test evidence.
6.  No silent legal logic. Any tax calculation or validation rule must link to a rule artifact, not hidden application code.
7.  No uncontrolled data access. Agents must never embed production credentials or use production taxpayer data in development prompts.
8.  Human approval for high-impact changes. Identity, ledger, rules, security, AI, and data-sharing changes require named human reviewers.

### Repository structure authority

The canonical repository structure is section 15.3. This previous alternative root layout is retired and must not be used by implementation agents. Domain-specific `AGENT.md` files extend the section 15.3 structure without creating a second repository layout.

### Domain `AGENT.md` template

Each domain repository should include an `AGENT.md` file with the following sections.

    ## AGENT.md - <Domain Name>

    ### Domain purpose
    Describe the business purpose and what this domain owns.

    ### Owned entities
    List SOR entities owned by this domain.

    ### Not owned
    List entities and logic that must not be changed here.

    ### APIs
    List API contracts and links to OpenAPI specs.

    ### Events produced
    List events, schemas, and semantic meaning.

    ### Events consumed
    List consumed events and expected handling.

    ### Data products
    List ODS, lakehouse, and warehouse outputs.

    ### Rules
    List rule sets used by this domain and where rule artifacts live.

    ### Security and privacy
    Data classifications, access rules, logging requirements.

    ### Nonfunctional requirements
    SLOs, performance, availability, resilience.

    ### Testing requirements
    Unit, integration, contract, migration, performance, security, data quality.

    ### Forbidden actions
    Examples: do not change ledger postings destructively; do not hard-code tax rates.

    ### Common tasks
    Examples with commands and expected outputs.

    ### Reviewers
    Required human reviewers by change type.

### Global agent guardrails

Agents should follow these rules in all domains.

#### Data protection

- Do not use real taxpayer data in prompts, logs, tests, demos, screenshots, or examples.
- Use synthetic data generated from approved schemas.
- Mask or tokenize identifiers in development and analytics samples.
- Do not copy secrets into code, docs, prompts, or test fixtures.

#### Legal logic

- Do not invent tax rates, thresholds, penalties, or legal deadlines.
- If a legal value is needed, create a placeholder rule with `LEGAL_VALIDATION_REQUIRED` and a failing test until policy owner approves.
- Link all rule artifacts to legal references.
- Preserve historical rule versions.

#### Ledger logic

- Never update or delete posted ledger records.
- Corrections use reversal and reposting.
- Every posting requires source event and source document.
- Balances are derived or materialized from postings; materialized balances must be reconcilable.

#### AI features

- Use context packs, not arbitrary database access.
- Log model, prompt template, sources, output hash, and reviewer status.
- Require human review for enforcement, assessment, penalty, refund rejection, audit finding, or dispute output.
- Include source-grounded explanations.

#### Security

- Enforce authorization at API and data levels.
- Add reason-for-access logging for officer access to taxpayer data.
- Use least privilege for service accounts.
- Add audit events for sensitive actions.
- Run security tests and dependency scans.

### Service scaffold specification

Each backend service should include:

    service/
      app/
        api/
        domain/
        persistence/
        events/
        rules/
        security/
        observability/
        config/
      migrations/
      tests/
        unit/
        integration/
        contract/
        data-quality/
      docs/
        openapi.yaml
        events.md
        data-model.md
        runbook.md
        adr/
      AGENT.md
      README.md
      Dockerfile
      ci.yaml

### API contract standards

#### Request envelope

For external APIs:

    {
      "requestId": "client-generated-idempotency-key",
      "requestedAt": "2026-05-04T10:00:00Z",
      "actor": {
        "actorType": "taxpayer|agent|officer|software|partner",
        "actorId": "...",
        "delegationId": "optional"
      },
      "data": {}
    }

#### Response envelope

    {
      "data": {},
      "meta": {
        "requestId": "...",
        "correlationId": "...",
        "schemaVersion": "1.0",
        "processedAt": "2026-05-04T10:00:02Z"
      },
      "error": null
    }

For errors:

    {
      "data": null,
      "meta": {
        "requestId": "...",
        "correlationId": "..."
      },
      "error": {
        "code": "RETURN_VALIDATION_FAILED",
        "message": "The return contains validation errors.",
        "details": [
          {
            "field": "line_21",
            "ruleCode": "VAT_TOTAL_MISMATCH",
            "humanMessage": "Line 21 must equal lines 18 plus 19 minus 20."
          }
        ]
      }
    }

#### API requirements

- Idempotency keys for submissions and payments.
- Correlation IDs for tracing.
- API versioning.
- OpenAPI documentation.
- Contract tests.
- Rate limiting.
- Audit logs for sensitive operations.
- Consistent error codes.
- Localization support for human-facing messages.

### Event contract standards

Event envelope:

    {
      "eventId": "evt_...",
      "eventType": "ReturnSubmitted",
      "eventVersion": "1.0",
      "occurredAt": "2026-05-04T10:00:00Z",
      "publishedAt": "2026-05-04T10:00:01Z",
      "producer": "filing-assessment-service",
      "correlationId": "...",
      "causationId": "...",
      "actor": {
        "actorType": "taxpayer",
        "actorId": "user_..."
      },
      "dataClassification": "restricted",
      "payload": {}
    }

Event requirements:

- immutable;
- schema-versioned;
- backward-compatible where possible;
- no unnecessary sensitive data;
- includes correlation and causation IDs;
- idempotent consumers;
- dead-letter queue and replay process;
- event catalog ownership.

### Database migration standards

Agents must generate migration scripts with:

- forward migration;
- rollback or compensating migration where feasible;
- data migration plan;
- index strategy;
- constraints;
- seed/reference data;
- performance notes;
- migration test;
- production backout plan for high-risk changes.

Forbidden migration behavior:

- dropping columns with legal data without archival and approval;
- changing tax calculation data without rule migration;
- mutating posted ledger detail;
- changing identifier semantics without master-data review.

### Testing strategy for agent-generated changes

#### Unit tests

- domain services;
- validators;
- calculation wrappers;
- state transitions;
- API mappers;
- event mappers.

#### Contract tests

- OpenAPI request/response;
- event schemas;
- partner API conformance;
- backward compatibility.

#### Integration tests

- end-to-end: registration -\> obligation -\> period -\> return -\> assessment -\> ledger -\> payment;
- e-invoice -\> prefill -\> return validation;
- refund claim -\> risk -\> approval -\> ledger -\> Treasury;
- risk score -\> case -\> evidence -\> notice -\> assessment adjustment;
- debt -\> reminder -\> payment plan -\> payment.

#### Data-quality tests

- critical field completeness;
- referential integrity;
- duplicate identifiers;
- invalid periods;
- ledger imbalance;
- stale ODS projection;
- warehouse reconciliation.

#### Security tests

- access control;
- delegation scopes;
- injection tests;
- secret scanning;
- dependency vulnerabilities;
- audit log coverage;
- unauthorized direct object reference.

#### AI tests

- prompt injection resistance;
- source-grounding check;
- data leakage check;
- hallucination benchmark;
- role-boundary test;
- refusal/redirect for prohibited actions;
- human review workflow.

### Synthetic data scenarios

A national synthetic data library should be created. It must contain no real taxpayer data.

Core scenarios:

1.  Good individual employee with employer withholding and prefilled PIT.
2.  Individual with two employers and dependent deduction conflict.
3.  Business household below threshold receiving education nudges.
4.  Business household crossing threshold and becoming e-invoice obligated.
5.  SME VAT filer with normal invoices and timely payment.
6.  SME late filer with penalty and interest.
7.  Company submitting amended CIT return.
8.  Large enterprise with multiple branches and complex obligations.
9.  Foreign digital supplier with simplified registration.
10. Platform operator reporting seller revenue.
11. Employer withholding report mismatch with payment.
12. VAT refund claimant with low risk.
13. VAT refund claimant with suspicious invoice chain.
14. E-commerce seller with multiple linked accounts.
15. Debt case with payment plan.
16. Debt case escalated to enforcement.
17. Audit case with related-party network.
18. Objection against assessment.
19. Tax agent bulk filing for multiple clients.
20. Identity duplicate merge and split correction.

Each scenario should include:

- taxpayer records;
- obligations;
- periods;
- returns;
- invoices/third-party data;
- payments;
- ledger postings;
- notices;
- cases where applicable;
- expected outcomes;
- test assertions.

### Rules-as-code implementation playbook

#### Rule artifact example

    ruleSetId: vat-return-validation
    ruleVersion: 2026.1.0
    status: draft
    legalReferences:
      - instrument: "LEGAL_REFERENCE_REQUIRED"
        article: "LEGAL_REFERENCE_REQUIRED"
    effectiveFrom: 2026-07-01
    appliesToTaxPeriodsStartingFrom: 2026-07-01
    rules:
      - ruleCode: VAT_TOTAL_MISMATCH
        severity: error
        description: Output VAT total must equal sum of line components.
        expression: line.output_vat_total == sum(line.output_vat_components)
        messageKey: vat.error.totalMismatch

    tests:
      - name: valid totals
        input: samples/vat_valid_001.json
        expect: pass
      - name: invalid totals
        input: samples/vat_invalid_total_001.json
        expect:
          failRule: VAT_TOTAL_MISMATCH

#### Rule lifecycle

1.  Draft by rules engineer.
2.  Review by policy/legal owner.
3.  Validate against schema.
4.  Run automated tests.
5.  Run simulation against synthetic and historical anonymized data.
6.  Publish to sandbox.
7.  Pilot with selected users/providers.
8.  Approve for production.
9.  Monitor post-release.
10. Patch through controlled emergency process if needed.

### AI context-pack playbook

#### Context-pack generation steps

1.  Receive AI task request.
2.  Determine purpose and user role.
3.  Evaluate access policy.
4.  Determine minimal required data.
5.  Retrieve records through domain APIs or data services.
6.  Redact/mask fields not required.
7.  Attach source references and timestamps.
8.  Attach relevant law/guidance from approved knowledge base.
9.  Add explicit instructions and output schema.
10. Store context-pack metadata and hash.
11. Send to AI model.
12. Store output hash and review requirement.

#### Example context-pack outline

    {
      "purpose": "audit_case_summary",
      "requester": {"userId": "usr_...", "role": "audit_officer"},
      "caseId": "case_...",
      "taxpayerId": "tp_...",
      "scope": {
        "taxTypes": ["VAT"],
        "periods": ["2026-Q1", "2026-Q2"],
        "issues": ["input_vat_invoice_chain"]
      },
      "sources": [
        {"type": "return", "id": "ret_...", "timestamp": "..."},
        {"type": "invoice_summary", "id": "invset_...", "timestamp": "..."},
        {"type": "ledger", "id": "ledger_snapshot_...", "timestamp": "..."}
      ],
      "redactionPolicy": "mask_personal_identifiers",
      "instructions": "Summarize facts only. Distinguish evidence from hypothesis. Do not make a legal decision.",
      "outputSchema": "audit_case_summary_v1"
    }

### Engineering agent task templates

#### Create a new API endpoint

Task prompt template:

    You are implementing in domain <domain>. Read AGENT.md, OpenAPI standards, and event standards.
    Create endpoint <method/path> for <business purpose>.
    Do not change entities outside <domain>.
    Implement request validation, authorization, audit logging, idempotency if mutating, service logic, persistence, event publication if state changes, unit tests, contract tests, and documentation.
    Return a summary of files changed and tests run.

#### Add a new rule version

    Create a new rule version for <tax type>/<rule set> effective <date>.
    Use existing schema. Do not hard-code legal values in application code.
    Add legal reference placeholder if exact reference is not provided.
    Add at least one positive and one negative test.
    Update rule changelog and simulation notes.

#### Add ODS projection

    Create ODS projection <projection name> from events/tables <sources>.
    Include schema, refresh mechanism, access classification, data-quality checks, and lineage documentation.
    Add tests for late-arriving events, duplicate events, and deleted/superseded source records.

#### Add AI-assisted case feature

    Implement AI feature <feature name> for <case workflow>.
    Use AI context-pack service only.
    Define purpose, input sources, redaction, prompt template, output schema, review requirement, audit logging, and tests for prompt injection and data leakage.
    No AI output may directly post a legal decision or ledger transaction.

### Human review checklist

#### Architecture review

- Does the change belong to the correct domain?
- Are APIs/events backward-compatible?
- Is SOR ownership clear?
- Are transactions and idempotency handled?
- Is migration/replay safe?

#### Business/legal review

- Are tax rules legally validated?
- Are due dates/rates/thresholds externally configurable?
- Are explanations clear and source-linked?
- Are taxpayer rights and appeal pathways preserved?

#### Security/privacy review

- Is access least-privilege?
- Is sensitive data masked/tokenized where needed?
- Is reason-for-access logged?
- Are audit logs tamper-evident?
- Are secrets absent from code and docs?

#### Data review

- Are data quality rules defined?
- Is lineage captured?
- Are ODS/DWH impacts documented?
- Is retention classification assigned?
- Are identifiers handled safely?

#### AI review

- Is context minimized and authorized?
- Are sources attached?
- Is human review required for high-impact output?
- Are model/prompt/output logged?
- Are safety tests included?

### Continuous delivery gates

A change cannot move to production unless all relevant gates pass.

| Gate                | Required evidence                          |
|---------------------|--------------------------------------------|
| Build               | reproducible build, dependency lock        |
| Unit tests          | pass with coverage threshold               |
| Contract tests      | API/event compatibility                    |
| Security scan       | no critical unresolved findings            |
| Data migration test | migration and rollback/compensation tested |
| Performance test    | meets SLO for critical path                |
| Data-quality test   | critical rules pass                        |
| Rule test           | legal rule test suite pass                 |
| AI safety test      | if AI feature, safety suite pass           |
| Human review        | named reviewers approve                    |
| Runbook             | operational runbook updated                |

### Observability standards for agents

Every service must emit:

- structured logs with correlation ID;
- metrics for request count, error rate, latency;
- business metrics for key events;
- distributed traces;
- audit events for sensitive actions;
- health checks;
- readiness checks;
- dependency status;
- queue lag metrics;
- data pipeline freshness where applicable.

Do not log:

- full PINs or personal identifiers;
- passwords/secrets/tokens;
- full return payloads unless explicitly routed to secure audit storage;
- AI prompts containing taxpayer data in general application logs.

### Agentic backlog generation

For each domain, create backlog items in this order:

1.  Domain charter and AGENT.md.
2.  SOR entity model and migrations.
3.  API contracts.
4.  Event contracts.
5.  Core business services.
6.  ODS projections.
7.  Unit and contract tests.
8.  Data-quality rules.
9.  Portal integration.
10. Analytics data products.
11. AI support features where appropriate.
12. Operational dashboards and runbooks.

### Example domain backlog - Filing and Assessment

Epics:

1.  Form schema registry.
2.  Return draft and prefill.
3.  Return submission API.
4.  Validation engine.
5.  Assessment calculation wrapper.
6.  Ledger posting integration.
7.  Amendment workflow.
8.  Filing receipt and taxpayer explanation.
9.  Filing ODS projection.
10. Return warehouse fact table.
11. AI validation-error assistant.

User stories:

- As a taxpayer, I can view a prefilled return for a period.
- As a taxpayer, I can submit a return with a digital signature.
- As the system, I reject invalid filings with field-level explanations.
- As a tax officer, I can view the original return and all amendments.
- As a ledger service, I receive an assessment posting event exactly once.
- As a data steward, I can monitor validation errors by form field.

Acceptance criteria:

- Return cannot be submitted without active obligation period.
- Duplicate submission with same idempotency key returns original result.
- Assessment references rule version.
- Ledger posting event is emitted only after return accepted.
- ODS view updates within target freshness.
- All tests pass.

### Example domain backlog - Compliance Risk

Epics:

1.  Risk indicator catalog.
2.  Feature data product.
3.  Risk scoring API.
4.  Risk model registry.
5.  Case candidate queue.
6.  Campaign treatment manager.
7.  Model monitoring dashboard.
8.  Graph features.
9.  AI risk analyst assistant.

Acceptance criteria:

- Every risk score has model version and top factors.
- High-impact case selection requires human approval or documented automated-decision authority.
- Risk features have lineage and lawful-use classification.
- Model drift metrics are computed.
- Outcomes feed back to model monitoring.

### Agent failure modes to prevent

| Failure mode | Prevention |
|----------------------------|--------------------------------------------|
| Agent invents legal values | Rule placeholders and legal review gate |
| Agent changes unrelated domain | AGENT.md bounded-context checks and CODEOWNERS |
| Agent breaks API clients | Contract tests and versioning gate |
| Agent leaks sensitive data | secret scanning, log scanning, synthetic data only |
| Agent updates ledger records | database permissions and tests preventing updates/deletes |
| Agent adds AI without governance | AI feature template and review gate |
| Agent optimizes away audit logs | mandatory audit test cases |
| Agent duplicates business logic in UI | architecture tests and code review |

### Implementation definition of done

A feature is done only when:

- business owner accepts workflow;
- legal/rules owner accepts rule behavior if applicable;
- API and event contracts are documented;
- SOR schema and migrations are applied;
- tests pass;
- data products and quality rules are updated;
- security/privacy review is complete;
- observability and audit logs are implemented;
- runbook is updated;
- user documentation or guidance is updated;
- feature is deployed through approved pipeline;
- monitoring shows no critical errors after release.

### AI implementation controls added by recommendation review

- Agents must read `01a_scale_and_performance_targets.md` before generating performance-sensitive code.
- Agents must use the naming authority in section 4.0 and must not introduce `taxpayerId`, `mdm_taxpayer`, or raw identifier joins.
- Agents must not add product-specific database syntax unless the target adapter is explicitly scoped; shared DDL remains ANSI-oriented.
- Agents must implement Tier 3 AI outputs as registered JSON schemas plus server-side rule checks and human decision records.
- Agents must include idempotency, schema-version, DLQ, and replay tests from section 12.3.1 in every event/command task.
- Agents must link stories to `20b_traceability.md` and add/update tests when contracts or schemas change.

# Agentic Backlog and Acceptance Criteria

## Epic 1: Data platform foundation

### Story 1.1: Raw landing zone

Build raw immutable ingestion for legacy registration, returns, accounting, e-invoice, and payment receipts.

Acceptance criteria:

- source payload stored unchanged;
- payload hash generated;
- lineage metadata captured;
- classification assigned;
- ingestion dashboard available;
- replay from raw possible.

### Story 1.2: Identifier resolution

Build identifier mapping and surrogate-key resolution.

Acceptance criteria:

- raw identifiers are hashed/encrypted;
- surrogate keys created;
- ambiguous matches routed to stewardship;
- no raw identifiers appear in logs;
- duplicate/merge history preserved.

### Story 1.3: ODS taxpayer 360

Build canonical taxpayer profile read model.

Acceptance criteria:

- includes identity, status, contacts, relationships, obligations, balances;
- includes freshness and confidence;
- portal API returns masked identifiers only;
- data quality exceptions surfaced.

## Epic 2: Legal entity and arrangement SOR

### Story 2.1: LegalTaxpayer aggregate

Acceptance criteria:

- supports individual and company subtypes;
- all internal references use surrogate keys;
- external identifiers stored separately;
- lifecycle transitions audited.

### Story 2.2: Arrangement and participants

Acceptance criteria:

- trust-like/partnership-like arrangement can be created;
- participants have roles and validity;
- arrangement cannot be pursued directly unless explicit legal flag/rule;
- VAT/reporting context is supported.

### Story 2.3: Division and group model

Acceptance criteria:

- company branch/division can be scoped to VAT/payroll/payment;
- payment group can allocate payments;
- group payment authority does not imply liability unless configured.

## Epic 3: Obligation catalogue and dispatcher

### Story 3.1: Obligation rule registry

Acceptance criteria:

- obligation definitions and versions stored;
- legal/system effective dates enforced;
- rule tests and approval status tracked;
- superseded versions remain executable.

### Story 3.2: Life event dispatcher

Acceptance criteria:

- validates event schema;
- resolves subject to taxpayer surrogate;
- selects historical rule by event effective date;
- creates taxpayer obligation, periods, compliance requirements;
- emits assessment request where applicable;
- records dispatch rationale.

### Story 3.3: Replay service

Acceptance criteria:

- replay run can reprocess historical events;
- differences captured;
- no posted ledger entries overwritten;
- governance approval required for taxpayer-impacting changes.

## Epic 4: Filing, prefill, and declaration

### Story 4.1: Prefill data pack

Acceptance criteria:

- prefill sources and confidence tracked;
- missing-fact warnings displayed;
- prefill version preserved;
- taxpayer can adjust/supplement.

### Story 4.2: Declaration submission envelope

Acceptance criteria:

- declarer authority validated;
- digital signature recorded;
- exact signed payload preserved;
- command routed by authority matrix;
- SOR acknowledgement captured.

## Epic 5: Assessment engine

### Story 5.1: Assessment request/result

Acceptance criteria:

- separate schema from obligation;
- rule selected by legal date;
- rationale and calculation trace stored;
- special cases supported;
- accounting instruction produced only after acceptance.

### Story 5.2: Amendment support

Acceptance criteria:

- amendment links to original assessment;
- effective date can be original date;
- posting date is current date;
- ledger entry posted as adjustment, not overwrite.

## Epic 6: Tax accounting and payments

### Story 6.1: TaxAccountPeriod and ledger

Acceptance criteria:

- grain is taxpayer + obligation + period;
- multiple event entries supported;
- posting/effective dates stored;
- balance derives from entries;
- reversal keeps original entry.

### Story 6.2: Payment advice and matching

Acceptance criteria:

- structured payment reference generated;
- exact reference match posts automatically;
- missing/invalid reference goes to suspense;
- matching confidence stored;
- taxpayer/officer resolution flow exists.

### Story 6.3: GL posting

Acceptance criteria:

- one GL instruction per ledger entry;
- ERP/SAP acknowledgement captured;
- rejected postings retried/corrected;
- reconciliation dashboard exists.

## Epic 7: Refund and offset

### Story 7.1: Credit and offset

Acceptance criteria:

- credit origin tracked;
- debts checked before refund;
- offset entries posted both sides;
- taxpayer-visible status updated.

### Story 7.2: Refund risk workflow

Acceptance criteria:

- risk score/reasons stored;
- auto-approval threshold configurable;
- officer review/case escalation supported;
- decision rationale stored;
- disbursement reconciled.

## Epic 8: Compliance and cases

### Story 8.1: Compliance action queue

Acceptance criteria:

- non-filing/non-payment detected;
- risk and treatment policy applied;
- notice/case actions generated;
- suppression rules exist for disputes/extensions.

### Story 8.2: Case workbench

Acceptance criteria:

- taxpayer 360, obligations, ledger, notices, evidence shown;
- graph/risk signals shown with reasons;
- officer actions audited;
- decisions generate downstream assessment/accounting where approved.

## Epic 9: Portal facade and coexistence

### Story 9.1: ODS read facade

Acceptance criteria:

- portal reads profile, calendar, account, payment, refund, notices;
- source/freshness shown;
- no direct legacy calls from portal UI.

### Story 9.2: Command gateway

Acceptance criteria:

- authority matrix routes commands;
- legacy/new adapter selected;
- command state machine visible;
- taxpayer receives receipt;
- failure retry and support flow exist.

## Epic 10: Migration by cohort

### Story 10.1: Migration readiness score

Acceptance criteria:

- readiness score calculated;
- identity/obligation/balance/case exceptions listed;
- dashboards by cohort;
- cutover gate report generated.

### Story 10.2: Dual-run monitoring

Acceptance criteria:

- legacy and new outputs compared;
- differences classified;
- no shadow result impacts taxpayer automatically;
- rollback criteria monitored.

# Test Strategy and Quality Gates

**Status:** Consolidated design baseline for Vietnam Department of Taxation modernization.\
**Date:** 2026-05-12.\
**Purpose:** Provide implementation-ready guidance for business design, technical design, code generation, testing, migration, and governance using agentic AI-assisted delivery.

**Consolidation note:** New consolidated test strategy added to make the design directly actionable for design, code, migration, and agentic AI-assisted testing.

------------------------------------------------------------------------

## Test strategy objectives

The platform must be testable as a legal, financial, data, and public-service system. Testing must prove correctness, auditability, privacy, resilience, and maintainability under changing legislation. A passing feature is not only one that works on a happy path; it must replay historical rules, explain decisions, reconcile finances, respect taxpayer rights, and generate trustworthy evidence for disputes.

## Test pyramid adapted for tax administration

| Layer | Purpose | Examples |
|---------------------|-------------------------|---------------------------|
| Unit tests | Validate pure functions and small components | due date calculation, identifier validation, allocation ordering |
| Rule tests | Validate obligation, assessment, penalty, refund, and allocation rules | CIT obligation start, VAT threshold, late-payment interest |
| Contract tests | Validate API/event compatibility | `LifeEventFact`, `AssessmentResult`, `TaxAccountEntryPosted` |
| Integration tests | Validate service collaboration | declaration -\> assessment -\> ledger -\> GL -\> notice |
| Data tests | Validate ingestion, MDM, lineage, quality, reconciliation | duplicate taxpayer detection, bank-receipt matching |
| Replay/simulation tests | Validate historical behavior and migration | replay prior-year filings/payments and compare old/new outputs |
| Security/privacy tests | Validate access, masking, consent/delegation, audit | officer reason-for-access, PII redaction |
| Performance/resilience tests | Validate national-scale operations | mass filing day, e-invoice ingestion, refund batch, failover |
| User journey tests | Validate taxpayer-centered experience | register, file, pay, refund, dispute, service request |
| AI governance tests | Validate AI use boundaries | hallucination checks, refusal to invent legal values, traceability |

## Golden data sets

Create version-controlled test packs:

1.  **Individual taxpayer pack:** employment income, dependent deductions, withholding, finalization, refund, address change, bank change.
2.  **Household business pack:** revenue threshold changes, e-invoice/POS data, transition from presumptive to declaration-based treatment if applicable.
3.  **Company pack:** registration, CIT, VAT, payroll withholding, branch/division, amendments, late filing, payment plan.
4.  **Foreign contractor/digital supplier pack:** cross-border identifier, withholding/reporting, foreign bank/payment channel, representative/delegation.
5.  **Platform/gig economy pack:** platform reporting, worker income matching, withholding/reporting responsibilities.
6.  **Fake invoice/fraud pack:** invoice carousel, missing supplier capacity, circular trading, refund risk, connected-party graph.
7.  **Debt pack:** multiple debts, payment allocation, installment plan, breach, enforcement, offset.
8.  **Dispute pack:** objection, amended assessment, stayed debt, evidence, final outcome.
9.  **Migration pack:** old-system taxpayer with history across tax types and periods, opening balance, duplicate identifiers, suspense payments.
10. **Privacy pack:** sensitive identifiers, delegated agent, officer access, redacted analytics, consent revocation where applicable.

Each pack should have expected outputs for APIs, events, taxpayer-accounting entries, GL instructions, notices, ODS views, data products, and portal views.

## Rule testing

Rules must be tested as artifacts, not only through application screens. For each rule version, maintain:

- legal reference and policy owner approval;
- effective start/end dates and publication date;
- scenario examples and counterexamples;
- expected input schema and output schema;
- boundary cases around thresholds, dates, cessation, leap years, holidays, amended laws, and retroactive events;
- migration/replay examples for old periods;
- explanation text for taxpayers and officers.

Agents must not create final legal rates or thresholds unless supplied by approved policy data. Placeholder rules must fail with `LEGAL_VALIDATION_REQUIRED` until approved.

## Obligation and life-event replay tests

For every `LifeEventFact`:

1.  store immutable input fact;
2.  select rule version by event/effective date;
3.  dispatch obligation decisions;
4.  create/update obligation periods and due dates;
5.  record dispatcher decision and explanation;
6.  replay the same event and prove idempotency;
7.  replay with a newer processing date and prove the same historical rule is selected unless law explicitly says otherwise.

## Assessment tests

Assessment tests must verify:

- taxpayer self-assessment is accepted and posted unless blocked by legal validation, not by risk suspicion alone;
- risk flags can hold refunds or create cases without silently changing declared facts;
- original assessment, amendment, officer assessment, default assessment, and court outcome use distinct assessment types;
- calculation happens outside long database locks and posts atomically at the end;
- assessment explanations are traceable to rule versions and input facts.

## Accounting, payment, refund, and debt tests

Minimum financial controls:

- every assessment/payment/refund/debt event creates immutable entries;
- post date and effective date are both tested;
- every `TaxAccountEntry` creates a GL instruction exactly once;
- payment references match obligation/period or go to suspense;
- suspense aging and manual resolution require evidence and approval;
- credits offset debts before cash refund when legally eligible;
- payment plans allocate back to original debts;
- enforcement actions require prerequisite notices and approvals;
- daily reconciliation reports can be regenerated from source events.

## Compliance, risk, and model tests

Risk models should be evaluated for effectiveness and governance, not treated as deterministic legal rules. Required tests:

- data completeness and freshness checks;
- feature lineage and leakage checks;
- bias/fairness monitoring where personal or regional variables may affect treatment;
- champion/challenger model comparison;
- treatment outcome measurement;
- false positive/false negative review workflow;
- officer override monitoring;
- graph explainability for invoice and connected-party risk.

## Data-platform tests

The data platform must publish measurable data quality:

| Dimension | Test |
|--------------|----------------------------------------------------------|
| Completeness | Required source fields present by data product and source system |
| Validity | Identifiers, dates, tax periods, amounts, codes conform to reference data |
| Timeliness | Ingestion latency within SLA for portal, compliance, and reporting use cases |
| Consistency | Balances reconcile across SOR, ODS, lakehouse, warehouse, and GL |
| Uniqueness | Duplicate parties, filings, invoices, payments detected and stewarded |
| Lineage | Every curated value traces to source record and transformation version |
| Privacy | Masking/tokenization enforced by role, environment, and use case |

## Migration and dual-run tests

Cohort migration must pass entry criteria:

- identity resolution confidence above threshold;
- tax-accounting opening balances reconciled;
- active obligations and periods generated correctly;
- open refunds, debts, disputes, and cases mapped;
- payment references and suspense items handled;
- taxpayer portal views match legacy communications;
- simulation replay of prior-year lodgements/payments produces expected results;
- rollback and legacy reactivation rehearsed.

During dual-run, compare:

- filings received;
- assessment outcomes;
- taxpayer balances;
- refunds and offsets;
- debt statuses;
- notices sent;
- payment receipts and GL postings;
- compliance selections.

## API and event contract tests

All APIs and event schemas require:

- JSON schema validation;
- backwards-compatible evolution rules;
- mandatory idempotency key on commands;
- correlation ID and causation ID;
- authorization scope tests;
- negative tests for missing/invalid identifiers;
- replay tests for duplicate events;
- consumer-driven contract tests for portal, data platform, and partner systems.

## Security and privacy tests

Required controls:

- authentication strength and MFA;
- delegation scope enforcement;
- officer role and reason-for-access checks;
- least privilege and segregation of duties;
- PII masking and tokenization;
- audit log immutability;
- break-glass access with post-event review;
- encryption and key rotation;
- vulnerability and penetration testing;
- privacy impact assessment before new data source/model/use case.

## AI-assisted implementation tests

When agents generate code or test cases:

- every generated artifact must cite a design section in comments or metadata;
- agents must create tests before or with code;
- agents must not invent legal thresholds, forms, penalties, or priorities;
- agents must produce migration/replay tests for rule changes;
- generated explanations must be factual and traceable;
- code review must check for privacy leaks and external identifier misuse;
- hallucination checks must compare generated contract fields to approved schemas.

## Release quality gates

A release cannot proceed unless:

1.  all P0/P1 tests pass;
2.  security/privacy review is complete;
3.  legal-policy rule approvals are recorded;
4.  reconciliation reports are green;
5.  data quality thresholds are met;
6.  operational runbooks are updated;
7.  rollback plan is rehearsed;
8.  taxpayer communications are approved;
9.  monitoring dashboards are live;
10. open risks are accepted by named owners.

### Quantitative quality gates and reconciliation tolerances

| Area | Gate |
|--------------------------|---------------------------------------------:|
| Duplicate taxpayer rate after MDM auto-merge | \< 0.1% sampled confirmed duplicates |
| Auto-accepted identity match confidence | \>= 0.95 standard, \>= 0.98 for merge without manual review |
| Manual review queue for identity conflicts | 100% sampled before merge/split release |
| Opening-balance reconciliation | difference \< 1,000 VND or \< 0.001% of balance, whichever is greater; otherwise exception case required |
| Payment receipt matching | \>= 99.5% auto-match by value within 24 hours; 100% unmatched in suspense queue with owner |
| ODS taxpayer-360 freshness | \< 5 seconds p95 for Tier 0/1 fields; slower fields must show freshness timestamp |
| E-invoice accepted-to-prefill freshness | \< 5 minutes p95 for Class A/B invoices |
| Refund offset correctness | 100% of sampled refunds prove credit-before-cash and offset-before-release |
| AI structured-output validation | 100% schema conformity before officer display |
| Raw identifier leak tests | 0 occurrences in logs, URLs, cache keys, events, graph IDs, AI context packs |
| Signed reconciliation reports | 100% daily reports hashed, signed, and stored in WORM evidence store |

### Self-assessment acceptance mode configuration

Self-assessment defaults to accept-then-audit only where law and policy allow. Each `ObligationVersion` must include `acceptance_mode_code` and `pre_acceptance_verification_required_flag`.

| Field | Allowed values / meaning |
|---------------------------------------|---------------------------------|
| `acceptance_mode_code` | `accept_then_audit`, `pre_acceptance_verification`, `manual_review_required`, `blocked_by_legal_validation` |
| `pre_acceptance_verification_required_flag` | true when a statutory or policy rule requires verification before acceptance |
| `risk_suspicion_action_code` | risk may trigger hold/review only according to configured legal mode; risk alone must not silently reject a filing |

Acceptance tests must cover both accept-then-audit and pre-acceptance-verification flows for the same tax type under different rule versions.

# Mermaid Diagrams

## Legal taxpayer and context model

    erDiagram
        LEGAL_TAXPAYER ||--o| INDIVIDUAL_TAXPAYER : subtype
        LEGAL_TAXPAYER ||--o| COMPANY_TAXPAYER : subtype
        LEGAL_TAXPAYER ||--o{ EXTERNAL_IDENTIFIER : has
        LEGAL_TAXPAYER ||--o{ TAXPAYER_RELATIONSHIP : subject
        LEGAL_TAXPAYER ||--o{ TAXPAYER_RELATIONSHIP : object
        LEGAL_TAXPAYER ||--o{ ARRANGEMENT_PARTICIPANT : participates
        TAX_ARRANGEMENT ||--o{ ARRANGEMENT_PARTICIPANT : has
        COMPANY_TAXPAYER ||--o{ OPERATING_DIVISION : owns
        PAYMENT_GROUP ||--o{ PAYMENT_GROUP_MEMBER : has
        LEGAL_TAXPAYER ||--o{ PAYMENT_GROUP_MEMBER : member

        LEGAL_TAXPAYER {
          bigint legal_taxpayer_sk PK
          string taxpayer_type_code
          string registration_status_code
          string legal_status_code
          string current_sor_code
        }
        INDIVIDUAL_TAXPAYER {
          bigint individual_taxpayer_sk PK
          bigint legal_taxpayer_sk FK
          string identity_verification_level_code
          string individual_capacity_code
        }
        COMPANY_TAXPAYER {
          bigint company_taxpayer_sk PK
          bigint legal_taxpayer_sk FK
          string legal_form_code
          string industry_code
        }
        TAX_ARRANGEMENT {
          bigint tax_arrangement_sk PK
          string arrangement_type_code
          string accountability_resolution_rule_code
          boolean income_tax_root_flag
          boolean vat_reporting_scope_flag
        }
        OPERATING_DIVISION {
          bigint division_sk PK
          bigint owning_legal_taxpayer_sk FK
          string division_type_code
          string vat_scope_code
        }
        PAYMENT_GROUP {
          bigint payment_group_sk PK
          bigint lead_legal_taxpayer_sk FK
          string allocation_rule_code
          boolean joint_liability_flag
        }

## Obligation, assessment, compliance separation

    flowchart TD
        LE[Life Event Fact] --> DISP[Obligation Dispatcher]
        CAT[Obligation Catalogue] --> DISP
        DISP --> TO[Taxpayer Obligation]
        DISP --> OP[Obligation Period]
        DISP --> CR[Compliance Requirement]
        DISP --> AR[Assessment Request]
        DECL[Declaration Submission] --> AR
        AR --> AE[Assessment Engine]
        RULE[Assessment Rule Version] --> AE
        AE --> RES[Assessment Result + Rationale]
        RES --> ACC[Tax Accounting Instruction]
        ACC --> LEDGER[Tax Account Entry]
        CR --> CE[Compliance Engine]
        LEDGER --> CE
        CE --> ACT[Notice / Action / Case]

## Life event dispatch and historical replay

    sequenceDiagram
        participant Source
        participant EventStore as Life Event Store
        participant Resolver as Identifier Resolver
        participant Dispatcher
        participant RuleReg as Rule Registry
        participant ObligationDB
        participant Assess as Assessment Engine
        participant ODS

        Source->>EventStore: submit immutable LifeEventFact
        EventStore->>Resolver: resolve external identifiers
        Resolver-->>EventStore: legal_taxpayer_sk / exception
        EventStore->>Dispatcher: event ready
        Dispatcher->>RuleReg: get obligation versions valid at event_effective_date
        RuleReg-->>Dispatcher: candidate versions
        Dispatcher->>Dispatcher: eligibility + accountability resolver
        Dispatcher->>ObligationDB: create TaxpayerObligation / Period / ComplianceRequirement
        Dispatcher->>Assess: emit AssessmentRequest if needed
        Dispatcher->>ODS: publish refresh event

## Tax accounting and GL one-to-one posting

    flowchart LR
        A[Assessment Result] --> I[Accounting Instruction]
        I --> E[TaxAccountEntry]
        P[Payment Receipt] --> M[Payment Matching]
        M --> E
        R[Refund Decision] --> E
        E --> B[Balance Snapshot]
        E --> G[GLPostingInstruction 1:1]
        G --> SAP[SAP / ERP]
        SAP --> ACK[ERP Acknowledgement]
        ACK --> G

## Payment suspense and matching

    flowchart TD
        PR[Payment Receipt] --> REF{Valid structured reference?}
        REF -->|Yes| MATCH[Exact match]
        MATCH --> ALLOC[Post PaymentAllocation]
        ALLOC --> ENTRY[TaxAccountEntry credit]
        REF -->|No| CAND[Candidate matching]
        CAND --> CONF{Confidence high?}
        CONF -->|Yes| ALLOC
        CONF -->|No| SUSP[SuspenseItem]
        SUSP --> OFF[Officer or taxpayer resolution]
        OFF --> ALLOC

## Refund offset and risk workflow

    flowchart TD
        CREDIT[CreditBalance] --> OFFSET[Offset Check]
        OFFSET --> DEBT{Outstanding debt?}
        DEBT -->|Yes| OA[OffsetAllocation]
        OA --> LEDGER1[Ledger offset entries]
        DEBT -->|No / remaining credit| CLAIM[RefundClaim]
        CLAIM --> RISK[Refund Risk Model]
        RISK --> DEC{Decision}
        DEC -->|Low risk| AUTO[Auto approve]
        DEC -->|Medium| OFF[Officer review]
        DEC -->|High| CASE[Investigation case]
        AUTO --> DISB[RefundDisbursement]
        OFF --> DISB
        CASE --> HOLD[Hold / investigate]
        DISB --> LEDGER2[Refund ledger entry]

## Data platform first architecture

    flowchart TB
        subgraph SRC[Sources]
          LEG[Legacy Tax Systems]
          EIN[E-Invoice]
          BANK[Bank/Treasury]
          REG[Business/Identity Registries]
          PORTAL[New Portal Events]
        end
        SRC --> ING[Ingestion: CDC / API / Events / Files]
        ING --> RAW[Raw Immutable Zone]
        RAW --> CONF[Conformance + MDM]
        CONF --> ODS[ODS Operational Read Models]
        ODS --> FACADE[Portal/Officer Data Facade]
        CONF --> LAKE[Lakehouse Curated Products]
        LAKE --> DWH[Db2 Warehouse Semantic Marts]
        LAKE --> GRAPH[Graph Analytics]
        LAKE --> FS[Feature Store]
        FS --> MODELS[Risk/Fraud Models]
        MODELS --> ACTIONS[Compliance Action Queue]
        GRAPH --> ACTIONS
        ACTIONS --> CASES[Notices / Cases / Treatments]

## Portal coexistence

    sequenceDiagram
        participant Portal
        participant Facade as ODS Data Facade
        participant Gateway as Command Gateway
        participant Matrix as Authority Matrix
        participant Legacy
        participant NewCore
        participant EventBus
        participant ODS

        Portal->>Facade: read profile/calendar/account
        Facade-->>Portal: canonical view + freshness
        Portal->>Gateway: submit command envelope
        Gateway->>Matrix: route decision
        alt Legacy authority
          Matrix-->>Gateway: route to legacy adapter
          Gateway->>Legacy: submit
          Legacy-->>Gateway: acknowledgement
        else New core authority
          Matrix-->>Gateway: route to new service
          Gateway->>NewCore: submit
          NewCore-->>Gateway: acknowledgement
        end
        Gateway->>EventBus: command accepted/rejected event
        EventBus->>ODS: refresh read model
        Gateway-->>Portal: receipt/status

## Cohort migration

    stateDiagram-v2
        [*] --> Discovery
        Discovery --> QualityReview
        QualityReview --> ShadowReady
        ShadowReady --> DualRun
        DualRun --> ControlledAuthority
        ControlledAuthority --> FullAuthority
        FullAuthority --> Stabilized
        Stabilized --> LegacyArchive
        QualityReview --> Discovery: data defects
        DualRun --> QualityReview: differences above tolerance
        ControlledAuthority --> DualRun: rollback

# Schema and Contract Catalogue

**Status:** Consolidated design baseline for Vietnam Department of Taxation modernization.\
**Date:** 2026-05-12.\
**Purpose:** Provide implementation-ready guidance for business design, technical design, code generation, testing, migration, and governance using agentic AI-assisted delivery.

**Consolidation note:** Converts the v2 JSON schemas and SQL skeleton into a markdown catalogue for convenient review and later implementation.

------------------------------------------------------------------------

## Purpose

This catalogue preserves the starter contracts from the revised design and converts them into markdown so the delivered package is consistently markdown-based. Implementation teams should promote these starter schemas into versioned source-control artifacts and bind them to API/event contract tests.

## Contract evolution rules

- Additive optional fields are allowed in minor versions.
- Removing fields, changing semantics, or changing requiredness requires a major version and migration plan.
- Every contract must carry ``` sche``maVersion ```, `correlationId`, `causationId`, `sourceSystem`, and timestamps where applicable.
- External identifiers may appear only at boundary contracts and must be classified.
- Internal service-to-service contracts use surrogate keys.
- Amounts must include currency and precision rules.
- Dates must distinguish event date, effective date, due date, posting date, and processing timestamp.
- Contracts that affect legal or financial outcomes require legal-policy owner review and replay tests.

## JSON schema starter catalogue

> assessment_request.schema.json

    {
      "$schema": "https://json-schema.org/draft/2020-12/schema",
      "$id": "https://vntax.gov.vn/schemas/assessment-request/v1",
      "title": "AssessmentRequest",
      "type": "object",
      "required": [
        "assessment_request_id",
        "trigger_type_code",
        "legal_taxpayer_ref",
        "taxpayer_obligation_ref",
        "obligation_period_ref",
        "facts_schema_ref",
        "rule_selection_date"
      ],
      "properties": {
        "assessment_request_id": {
          "type": "string"
        },
        "trigger_type_code": {
          "type": "string"
        },
        "legal_taxpayer_ref": {
          "type": "string",
          "description": "Surrogate reference token, not raw identifier."
        },
        "taxpayer_obligation_ref": {
          "type": "string"
        },
        "obligation_period_ref": {
          "type": "string"
        },
        "declaration_ref": {
          "type": [
            "string",
            "null"
          ]
        },
        "life_event_ref": {
          "type": [
            "string",
            "null"
          ]
        },
        "facts_schema_ref": {
          "type": "string"
        },
        "facts_payload": {
          "type": "object",
          "additionalProperties": true
        },
        "rule_selection_date": {
          "type": "string",
          "format": "date"
        },
        "requested_effective_date": {
          "type": "string",
          "format": "date"
        },
        "requested_posting_date": {
          "type": "string",
          "format": "date"
        },
        "correlation_id": {
          "type": "string"
        }
      },
      "additionalProperties": false
    }

> assessment_result.schema.json

    {
      "$schema": "https://json-schema.org/draft/2020-12/schema",
      "$id": "https://vntax.gov.vn/schemas/assessment-result/v1",
      "title": "AssessmentResult",
      "type": "object",
      "required": [
        "assessment_result_id",
        "assessment_request_id",
        "assessment_rule_version_ref",
        "assessed_amount",
        "rationale",
        "status_code"
      ],
      "properties": {
        "assessment_result_id": {
          "type": "string"
        },
        "assessment_request_id": {
          "type": "string"
        },
        "assessment_rule_version_ref": {
          "type": "string"
        },
        "taxable_base_amount": {
          "type": "number"
        },
        "assessed_amount": {
          "type": "number"
        },
        "credit_amount": {
          "type": "number"
        },
        "exemption_amount": {
          "type": "number"
        },
        "calculation_trace": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": true
          }
        },
        "rationale": {
          "type": "object",
          "additionalProperties": true
        },
        "manual_review_required": {
          "type": "boolean"
        },
        "accounting_instruction": {
          "type": "object",
          "additionalProperties": true
        },
        "status_code": {
          "type": "string"
        }
      },
      "additionalProperties": false
    }

> life_event_fact.schema.json

    {
      "$schema": "https://json-schema.org/draft/2020-12/schema",
      "$id": "https://vntax.gov.vn/schemas/life-event-fact/v1",
      "title": "LifeEventFact",
      "type": "object",
      "required": [
        "event_id",
        "event_type_code",
        "event_effective_datetime",
        "source",
        "schema_version",
        "subjects",
        "payload"
      ],
      "properties": {
        "event_id": {
          "type": "string",
          "description": "Idempotent source or platform event UUID."
        },
        "event_type_code": {
          "type": "string"
        },
        "event_effective_datetime": {
          "type": "string",
          "format": "date-time"
        },
        "event_observed_datetime": {
          "type": "string",
          "format": "date-time"
        },
        "event_received_datetime": {
          "type": "string",
          "format": "date-time"
        },
        "schema_version": {
          "type": "string"
        },
        "source": {
          "type": "object",
          "required": [
            "source_system_code"
          ],
          "properties": {
            "source_system_code": {
              "type": "string"
            },
            "source_event_id": {
              "type": "string"
            },
            "source_payload_hash": {
              "type": "string"
            }
          }
        },
        "subjects": {
          "type": "array",
          "items": {
            "type": "object",
            "required": [
              "role_code",
              "subject_type_code"
            ],
            "properties": {
              "role_code": {
                "type": "string"
              },
              "subject_type_code": {
                "type": "string",
                "enum": [
                  "legal_taxpayer",
                  "arrangement",
                  "division",
                  "payment_group",
                  "unknown_external"
                ]
              },
              "external_identifiers": {
                "type": "array",
                "items": {
                  "type": "object",
                  "required": [
                    "identifier_type_code",
                    "identifier_value"
                  ],
                  "properties": {
                    "identifier_type_code": {
                      "type": "string"
                    },
                    "identifier_value": {
                      "type": "string"
                    },
                    "issuer_code": {
                      "type": "string"
                    }
                  }
                }
              },
              "resolved_subject_ref": {
                "type": "string",
                "description": "Surrogate reference token after resolution; raw identifiers must not be propagated."
              }
            }
          }
        },
        "context": {
          "type": "object",
          "additionalProperties": true
        },
        "payload": {
          "type": "object",
          "additionalProperties": true
        },
        "classification_code": {
          "type": "string"
        },
        "evidence_refs": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      },
      "additionalProperties": false
    }

> obligation_version.schema.json

    {
      "$schema": "https://json-schema.org/draft/2020-12/schema",
      "$id": "https://vntax.gov.vn/schemas/obligation-version/v1",
      "title": "ObligationVersion",
      "type": "object",
      "required": [
        "obligation_code",
        "version_no",
        "legal_effective_from",
        "trigger_event_types",
        "eligibility_rule_ref",
        "period_generation_rule_ref",
        "due_date_rule_ref"
      ],
      "properties": {
        "obligation_code": {
          "type": "string"
        },
        "version_no": {
          "type": "string"
        },
        "legal_basis_ref": {
          "type": "string"
        },
        "legal_effective_from": {
          "type": "string",
          "format": "date"
        },
        "legal_effective_to": {
          "type": [
            "string",
            "null"
          ],
          "format": "date"
        },
        "system_active_from": {
          "type": "string",
          "format": "date-time"
        },
        "system_active_to": {
          "type": [
            "string",
            "null"
          ],
          "format": "date-time"
        },
        "trigger_event_types": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "accountability_scope_code": {
          "type": "string"
        },
        "frequency_code": {
          "type": "string"
        },
        "eligibility_rule_ref": {
          "type": "string"
        },
        "period_generation_rule_ref": {
          "type": "string"
        },
        "due_date_rule_ref": {
          "type": "string"
        },
        "assessment_rule_ref": {
          "type": [
            "string",
            "null"
          ]
        },
        "declaration_schema_ref": {
          "type": [
            "string",
            "null"
          ]
        },
        "prefill_policy_ref": {
          "type": [
            "string",
            "null"
          ]
        },
        "payment_reference_policy_ref": {
          "type": [
            "string",
            "null"
          ]
        },
        "compliance_consequence_rule_ref": {
          "type": [
            "string",
            "null"
          ]
        },
        "test_fixture_refs": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "approval_status_code": {
          "type": "string"
        }
      },
      "additionalProperties": false
    }

> payment_receipt.schema.json

    {
      "$schema": "https://json-schema.org/draft/2020-12/schema",
      "$id": "https://vntax.gov.vn/schemas/payment-receipt/v1",
      "title": "PaymentReceipt",
      "type": "object",
      "required": [
        "payment_receipt_id",
        "source_channel_code",
        "received_amount",
        "received_datetime"
      ],
      "properties": {
        "payment_receipt_id": {
          "type": "string"
        },
        "source_channel_code": {
          "type": "string"
        },
        "external_receipt_ref": {
          "type": "string"
        },
        "received_amount": {
          "type": "number",
          "minimum": 0
        },
        "currency_code": {
          "type": "string",
          "default": "VND"
        },
        "received_datetime": {
          "type": "string",
          "format": "date-time"
        },
        "structured_payment_reference": {
          "type": [
            "string",
            "null"
          ]
        },
        "payer_name_raw": {
          "type": [
            "string",
            "null"
          ]
        },
        "payer_identifier_hash": {
          "type": [
            "string",
            "null"
          ]
        },
        "payload_hash": {
          "type": "string"
        }
      },
      "additionalProperties": false
    }

> submission_envelope.schema.json

    {
      "$schema": "https://json-schema.org/draft/2020-12/schema",
      "$id": "https://vntax.gov.vn/schemas/submission-envelope/v1",
      "title": "SubmissionEnvelope",
      "type": "object",
      "required": [
        "submission_id",
        "submission_type",
        "channel_code",
        "schema_ref",
        "payload",
        "declarer",
        "idempotency_key"
      ],
      "properties": {
        "submission_id": {
          "type": "string"
        },
        "submission_type": {
          "type": "string"
        },
        "channel_code": {
          "type": "string"
        },
        "presented_external_ref": {
          "type": "string"
        },
        "resolved_legal_taxpayer_ref": {
          "type": "string"
        },
        "taxpayer_obligation_ref": {
          "type": [
            "string",
            "null"
          ]
        },
        "obligation_period_ref": {
          "type": [
            "string",
            "null"
          ]
        },
        "schema_ref": {
          "type": "string"
        },
        "payload": {
          "type": "object",
          "additionalProperties": true
        },
        "prefill_pack_ref": {
          "type": [
            "string",
            "null"
          ]
        },
        "adjustment_summary": {
          "type": "object",
          "additionalProperties": true
        },
        "declarer": {
          "type": "object",
          "required": [
            "actor_ref",
            "attestation_accepted"
          ],
          "properties": {
            "actor_ref": {
              "type": "string"
            },
            "delegated_authority_ref": {
              "type": [
                "string",
                "null"
              ]
            },
            "signature_ref": {
              "type": [
                "string",
                "null"
              ]
            },
            "attestation_accepted": {
              "type": "boolean"
            }
          }
        },
        "idempotency_key": {
          "type": "string"
        },
        "correlation_id": {
          "type": "string"
        }
      },
      "additionalProperties": false
    }

> tax_account_entry.schema.json

    {
      "$schema": "https://json-schema.org/draft/2020-12/schema",
      "$id": "https://vntax.gov.vn/schemas/tax-account-entry/v1",
      "title": "TaxAccountEntry",
      "type": "object",
      "required": [
        "tax_account_entry_id",
        "tax_account_period_ref",
        "entry_type_code",
        "entry_direction_code",
        "amount",
        "posting_date",
        "effective_date",
        "source"
      ],
      "properties": {
        "tax_account_entry_id": {
          "type": "string"
        },
        "tax_account_period_ref": {
          "type": "string"
        },
        "entry_type_code": {
          "type": "string"
        },
        "entry_direction_code": {
          "type": "string",
          "enum": [
            "debit",
            "credit"
          ]
        },
        "amount": {
          "type": "number",
          "minimum": 0
        },
        "currency_code": {
          "type": "string",
          "default": "VND"
        },
        "posting_date": {
          "type": "string",
          "format": "date"
        },
        "effective_date": {
          "type": "string",
          "format": "date"
        },
        "source": {
          "type": "object",
          "required": [
            "source_type_code"
          ],
          "properties": {
            "source_type_code": {
              "type": "string"
            },
            "source_object_ref": {
              "type": "string"
            }
          }
        },
        "rationale": {
          "type": "object",
          "additionalProperties": true
        },
        "reversal_of_entry_ref": {
          "type": [
            "string",
            "null"
          ]
        },
        "status_code": {
          "type": "string"
        }
      },
      "additionalProperties": false
    }

## ANSI SQL-oriented DDL skeleton

    -- Vietnam DoT Taxpayer-Centered Platform consolidated baseline 2026-05-12
    -- ANSI SQL-oriented DDL skeleton. This is a starter model; implementation teams must add partitioning,
    -- constraints, indexes, encryption/tokenization, row/column access controls, and tablespace choices.

    CREATE TABLE LEGAL_TAXPAYER (
      LEGAL_TAXPAYER_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      TAXPAYER_TYPE_CODE VARCHAR(30) NOT NULL,
      REGISTRATION_STATUS_CODE VARCHAR(40) NOT NULL,
      LEGAL_STATUS_CODE VARCHAR(40),
      RESIDENCY_STATUS_CODE VARCHAR(40),
      CURRENT_SOR_CODE VARCHAR(80),
      DATA_CONFIDENCE_SCORE DECIMAL(5,2),
      CREATED_LIFE_EVENT_SK BIGINT,
      VALID_FROM DATE NOT NULL,
      VALID_TO DATE,
      RECORDED_FROM TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
      RECORDED_TO TIMESTAMP
    );

    CREATE TABLE INDIVIDUAL_TAXPAYER (
      INDIVIDUAL_TAXPAYER_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      LEGAL_TAXPAYER_SK BIGINT NOT NULL,
      IDENTITY_VERIFICATION_LEVEL_CODE VARCHAR(40),
      INDIVIDUAL_CAPACITY_CODE VARCHAR(40),
      PERSONAL_PRIVACY_RISK_CODE VARCHAR(40),
      CONSTRAINT FK_INDIVIDUAL_LEGAL_TAXPAYER FOREIGN KEY (LEGAL_TAXPAYER_SK) REFERENCES LEGAL_TAXPAYER(LEGAL_TAXPAYER_SK)
    );

    CREATE TABLE COMPANY_TAXPAYER (
      COMPANY_TAXPAYER_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      LEGAL_TAXPAYER_SK BIGINT NOT NULL,
      LEGAL_FORM_CODE VARCHAR(60),
      INCORPORATION_DATE DATE,
      DISSOLUTION_DATE DATE,
      INDUSTRY_CODE VARCHAR(60),
      ACCOUNTING_YEAR_END_MONTH SMALLINT,
      CONSTRAINT FK_COMPANY_LEGAL_TAXPAYER FOREIGN KEY (LEGAL_TAXPAYER_SK) REFERENCES LEGAL_TAXPAYER(LEGAL_TAXPAYER_SK)
    );

    CREATE TABLE EXTERNAL_IDENTIFIER (
      EXTERNAL_IDENTIFIER_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      SUBJECT_TYPE_CODE VARCHAR(40) NOT NULL,
      SUBJECT_SK BIGINT NOT NULL,
      IDENTIFIER_TYPE_CODE VARCHAR(60) NOT NULL,
      ISSUER_CODE VARCHAR(80),
      IDENTIFIER_VALUE_HASH VARCHAR(256) NOT NULL,
      IDENTIFIER_VALUE_ENCRYPTED BLOB,
      MASKED_DISPLAY_VALUE VARCHAR(120),
      PUBLIC_DISPLAY_FLAG CHAR(1) NOT NULL DEFAULT 'N',
      VERIFICATION_STATUS_CODE VARCHAR(40),
      CLASSIFICATION_CODE VARCHAR(40) NOT NULL,
      VALID_FROM DATE NOT NULL,
      VALID_TO DATE,
      SOURCE_SYSTEM_CODE VARCHAR(80),
      RECORDED_FROM TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
      RECORDED_TO TIMESTAMP
    );

    CREATE TABLE TAX_ARRANGEMENT (
      TAX_ARRANGEMENT_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      ARRANGEMENT_TYPE_CODE VARCHAR(60) NOT NULL,
      ARRANGEMENT_STATUS_CODE VARCHAR(40) NOT NULL,
      PRIMARY_ACCOUNTABLE_TAXPAYER_SK BIGINT,
      ACCOUNTABILITY_RESOLUTION_RULE_CODE VARCHAR(120),
      VAT_REPORTING_SCOPE_FLAG CHAR(1) NOT NULL DEFAULT 'N',
      INCOME_TAX_ROOT_FLAG CHAR(1) NOT NULL DEFAULT 'N',
      START_DATE DATE NOT NULL,
      END_DATE DATE,
      EVIDENCE_REF VARCHAR(256),
      CONSTRAINT FK_ARR_PRIMARY_TAXPAYER FOREIGN KEY (PRIMARY_ACCOUNTABLE_TAXPAYER_SK) REFERENCES LEGAL_TAXPAYER(LEGAL_TAXPAYER_SK)
    );

    CREATE TABLE ARRANGEMENT_PARTICIPANT (
      ARRANGEMENT_PARTICIPANT_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      TAX_ARRANGEMENT_SK BIGINT NOT NULL,
      LEGAL_TAXPAYER_SK BIGINT NOT NULL,
      PARTICIPANT_ROLE_CODE VARCHAR(60) NOT NULL,
      LIABILITY_ROLE_CODE VARCHAR(60),
      LIABILITY_SHARE_PERCENT DECIMAL(7,4),
      EFFECTIVE_FROM DATE NOT NULL,
      EFFECTIVE_TO DATE,
      SOURCE_CONFIDENCE_SCORE DECIMAL(5,2),
      CONSTRAINT FK_AP_ARR FOREIGN KEY (TAX_ARRANGEMENT_SK) REFERENCES TAX_ARRANGEMENT(TAX_ARRANGEMENT_SK),
      CONSTRAINT FK_AP_TAXPAYER FOREIGN KEY (LEGAL_TAXPAYER_SK) REFERENCES LEGAL_TAXPAYER(LEGAL_TAXPAYER_SK)
    );

    CREATE TABLE OPERATING_DIVISION (
      DIVISION_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      OWNING_LEGAL_TAXPAYER_SK BIGINT NOT NULL,
      TAX_ARRANGEMENT_SK BIGINT,
      DIVISION_TYPE_CODE VARCHAR(60) NOT NULL,
      LOCATION_SK BIGINT,
      VAT_SCOPE_CODE VARCHAR(60),
      PAYROLL_SCOPE_CODE VARCHAR(60),
      PAYMENT_SCOPE_CODE VARCHAR(60),
      ACTIVE_FROM DATE NOT NULL,
      ACTIVE_TO DATE,
      CONSTRAINT FK_DIV_TAXPAYER FOREIGN KEY (OWNING_LEGAL_TAXPAYER_SK) REFERENCES LEGAL_TAXPAYER(LEGAL_TAXPAYER_SK),
      CONSTRAINT FK_DIV_ARR FOREIGN KEY (TAX_ARRANGEMENT_SK) REFERENCES TAX_ARRANGEMENT(TAX_ARRANGEMENT_SK)
    );

    CREATE TABLE PAYMENT_GROUP (
      PAYMENT_GROUP_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      GROUP_TYPE_CODE VARCHAR(60) NOT NULL,
      LEAD_LEGAL_TAXPAYER_SK BIGINT NOT NULL,
      GROUP_PAYMENT_ALLOWED_FLAG CHAR(1) NOT NULL DEFAULT 'Y',
      JOINT_LIABILITY_FLAG CHAR(1) NOT NULL DEFAULT 'N',
      ALLOCATION_RULE_CODE VARCHAR(80),
      START_DATE DATE NOT NULL,
      END_DATE DATE,
      APPROVAL_REF VARCHAR(256),
      CONSTRAINT FK_PG_LEAD FOREIGN KEY (LEAD_LEGAL_TAXPAYER_SK) REFERENCES LEGAL_TAXPAYER(LEGAL_TAXPAYER_SK)
    );

    CREATE TABLE PAYMENT_GROUP_MEMBER (
      PAYMENT_GROUP_MEMBER_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      PAYMENT_GROUP_SK BIGINT NOT NULL,
      MEMBER_LEGAL_TAXPAYER_SK BIGINT NOT NULL,
      MEMBER_ROLE_CODE VARCHAR(60),
      ALLOCATION_PERCENT DECIMAL(7,4),
      EFFECTIVE_FROM DATE NOT NULL,
      EFFECTIVE_TO DATE,
      CONSTRAINT FK_PGM_GROUP FOREIGN KEY (PAYMENT_GROUP_SK) REFERENCES PAYMENT_GROUP(PAYMENT_GROUP_SK),
      CONSTRAINT FK_PGM_TAXPAYER FOREIGN KEY (MEMBER_LEGAL_TAXPAYER_SK) REFERENCES LEGAL_TAXPAYER(LEGAL_TAXPAYER_SK)
    );

    CREATE TABLE OBLIGATION_DEFINITION (
      OBLIGATION_DEFINITION_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      OBLIGATION_CODE VARCHAR(80) NOT NULL UNIQUE,
      OBLIGATION_NAME VARCHAR(255) NOT NULL,
      OBLIGATION_CATEGORY_CODE VARCHAR(60) NOT NULL,
      TAX_TYPE_CODE VARCHAR(40),
      DEFAULT_ACCOUNTABLE_PARTY_TYPE VARCHAR(40),
      OWNER_DEPARTMENT_CODE VARCHAR(80),
      LEGAL_BASIS_REF VARCHAR(512),
      LIFECYCLE_STATUS_CODE VARCHAR(40) NOT NULL
    );

    CREATE TABLE OBLIGATION_VERSION (
      OBLIGATION_VERSION_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      OBLIGATION_DEFINITION_SK BIGINT NOT NULL,
      VERSION_NO VARCHAR(40) NOT NULL,
      LEGAL_EFFECTIVE_FROM DATE NOT NULL,
      LEGAL_EFFECTIVE_TO DATE,
      SYSTEM_ACTIVE_FROM TIMESTAMP NOT NULL,
      SYSTEM_ACTIVE_TO TIMESTAMP,
      TRIGGER_EVENT_TYPE_LIST CLOB,
      ELIGIBILITY_RULE_REF VARCHAR(256),
      PERIOD_GENERATION_RULE_REF VARCHAR(256),
      FREQUENCY_CODE VARCHAR(40),
      DUE_DATE_RULE_REF VARCHAR(256),
      ASSESSMENT_RULE_REF VARCHAR(256),
      DECLARATION_SCHEMA_REF VARCHAR(256),
      PREFILL_POLICY_REF VARCHAR(256),
      PAYMENT_REFERENCE_POLICY_REF VARCHAR(256),
      COMPLIANCE_CONSEQUENCE_RULE_REF VARCHAR(256),
      APPROVAL_STATUS_CODE VARCHAR(40),
      CONSTRAINT FK_OV_DEF FOREIGN KEY (OBLIGATION_DEFINITION_SK) REFERENCES OBLIGATION_DEFINITION(OBLIGATION_DEFINITION_SK)
    );

    CREATE TABLE TAXPAYER_OBLIGATION (
      TAXPAYER_OBLIGATION_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      LEGAL_TAXPAYER_SK BIGINT NOT NULL,
      OBLIGATION_VERSION_SK BIGINT NOT NULL,
      TAX_ARRANGEMENT_SK BIGINT,
      DIVISION_SK BIGINT,
      PAYMENT_GROUP_SK BIGINT,
      OBLIGATION_START_DATE DATE NOT NULL,
      OBLIGATION_END_DATE DATE,
      STATUS_CODE VARCHAR(40) NOT NULL,
      SOURCE_LIFE_EVENT_SK BIGINT,
      ACCOUNTABILITY_RESOLUTION_JSON CLOB,
      CONSTRAINT FK_TO_TAXPAYER FOREIGN KEY (LEGAL_TAXPAYER_SK) REFERENCES LEGAL_TAXPAYER(LEGAL_TAXPAYER_SK),
      CONSTRAINT FK_TO_OV FOREIGN KEY (OBLIGATION_VERSION_SK) REFERENCES OBLIGATION_VERSION(OBLIGATION_VERSION_SK)
    );

    CREATE TABLE OBLIGATION_PERIOD (
      OBLIGATION_PERIOD_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      TAXPAYER_OBLIGATION_SK BIGINT NOT NULL,
      PERIOD_TYPE_CODE VARCHAR(40) NOT NULL,
      PERIOD_START_DATE DATE NOT NULL,
      PERIOD_END_DATE DATE NOT NULL,
      PERIOD_LABEL VARCHAR(120),
      DECLARATION_DUE_DATE DATE,
      PAYMENT_DUE_DATE DATE,
      REPORTING_DUE_DATE DATE,
      PERIOD_STATUS_CODE VARCHAR(40) NOT NULL,
      RULE_SELECTION_DATE DATE NOT NULL,
      CONSTRAINT FK_OP_TO FOREIGN KEY (TAXPAYER_OBLIGATION_SK) REFERENCES TAXPAYER_OBLIGATION(TAXPAYER_OBLIGATION_SK)
    );

    CREATE TABLE COMPLIANCE_REQUIREMENT (
      COMPLIANCE_REQUIREMENT_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      LEGAL_TAXPAYER_SK BIGINT NOT NULL,
      TAXPAYER_OBLIGATION_SK BIGINT NOT NULL,
      OBLIGATION_PERIOD_SK BIGINT NOT NULL,
      REQUIREMENT_TYPE_CODE VARCHAR(40) NOT NULL,
      DUE_DATE DATE NOT NULL,
      GRACE_DATE DATE,
      STATUS_CODE VARCHAR(40) NOT NULL,
      SATISFIED_EVENT_SK BIGINT,
      LATE_DAYS INTEGER,
      PENALTY_RULE_REF VARCHAR(256),
      INTEREST_RULE_REF VARCHAR(256),
      NOTICE_POLICY_REF VARCHAR(256),
      CASE_POLICY_REF VARCHAR(256)
    );

    CREATE TABLE LIFE_EVENT_FACT (
      LIFE_EVENT_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      EVENT_TYPE_CODE VARCHAR(80) NOT NULL,
      EVENT_EFFECTIVE_DATETIME TIMESTAMP NOT NULL,
      EVENT_OBSERVED_DATETIME TIMESTAMP,
      EVENT_RECEIVED_DATETIME TIMESTAMP NOT NULL,
      SOURCE_SYSTEM_CODE VARCHAR(80) NOT NULL,
      SOURCE_EVENT_ID VARCHAR(160),
      SCHEMA_REF VARCHAR(256) NOT NULL,
      PAYLOAD_JSON CLOB NOT NULL,
      PAYLOAD_HASH VARCHAR(256) NOT NULL,
      LEGAL_TAXPAYER_SK BIGINT,
      TAX_ARRANGEMENT_SK BIGINT,
      DIVISION_SK BIGINT,
      SUBJECT_RESOLUTION_STATUS_CODE VARCHAR(40),
      SUPERSEDES_LIFE_EVENT_SK BIGINT
    );

    CREATE TABLE ASSESSMENT_REQUEST (
      ASSESSMENT_REQUEST_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      TRIGGER_TYPE_CODE VARCHAR(60) NOT NULL,
      LEGAL_TAXPAYER_SK BIGINT NOT NULL,
      TAXPAYER_OBLIGATION_SK BIGINT NOT NULL,
      OBLIGATION_PERIOD_SK BIGINT NOT NULL,
      DECLARATION_SK BIGINT,
      LIFE_EVENT_SK BIGINT,
      FACTS_SCHEMA_REF VARCHAR(256) NOT NULL,
      FACTS_PAYLOAD_JSON CLOB,
      RULE_SELECTION_DATE DATE NOT NULL,
      REQUESTED_EFFECTIVE_DATE DATE NOT NULL,
      REQUESTED_POSTING_DATE DATE NOT NULL
    );

    CREATE TABLE ASSESSMENT_RESULT (
      ASSESSMENT_RESULT_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      ASSESSMENT_REQUEST_SK BIGINT NOT NULL,
      ASSESSMENT_RULE_VERSION_REF VARCHAR(256) NOT NULL,
      TAXABLE_BASE_AMOUNT DECIMAL(19,2),
      ASSESSED_AMOUNT DECIMAL(19,2) NOT NULL,
      CREDIT_AMOUNT DECIMAL(19,2),
      EXEMPTION_AMOUNT DECIMAL(19,2),
      RATIONALE_JSON CLOB,
      CALCULATION_TRACE_JSON CLOB,
      MANUAL_REVIEW_REQUIRED_FLAG CHAR(1) NOT NULL DEFAULT 'N',
      ACCOUNTING_INSTRUCTION_JSON CLOB,
      STATUS_CODE VARCHAR(40) NOT NULL,
      CONSTRAINT FK_AR_REQ FOREIGN KEY (ASSESSMENT_REQUEST_SK) REFERENCES ASSESSMENT_REQUEST(ASSESSMENT_REQUEST_SK)
    );

    CREATE TABLE TAX_ACCOUNT_PERIOD (
      TAX_ACCOUNT_PERIOD_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      LEGAL_TAXPAYER_SK BIGINT NOT NULL,
      TAXPAYER_OBLIGATION_SK BIGINT NOT NULL,
      OBLIGATION_PERIOD_SK BIGINT NOT NULL,
      TAX_ARRANGEMENT_SK BIGINT,
      DIVISION_SK BIGINT,
      PAYMENT_GROUP_SK BIGINT,
      CURRENCY_CODE VARCHAR(3) NOT NULL DEFAULT 'VND',
      OPENING_BALANCE_AMOUNT DECIMAL(19,2) NOT NULL DEFAULT 0,
      CURRENT_BALANCE_AMOUNT DECIMAL(19,2) NOT NULL DEFAULT 0,
      CREDIT_BALANCE_AMOUNT DECIMAL(19,2) NOT NULL DEFAULT 0,
      DISPUTED_AMOUNT DECIMAL(19,2) NOT NULL DEFAULT 0,
      ACCOUNT_STATUS_CODE VARCHAR(40) NOT NULL,
      LAST_ENTRY_POSTED_AT TIMESTAMP
    );

    CREATE TABLE TAX_ACCOUNT_ENTRY (
      TAX_ACCOUNT_ENTRY_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      TAX_ACCOUNT_PERIOD_SK BIGINT NOT NULL,
      ENTRY_TYPE_CODE VARCHAR(60) NOT NULL,
      ENTRY_DIRECTION_CODE VARCHAR(10) NOT NULL,
      AMOUNT DECIMAL(19,2) NOT NULL,
      CURRENCY_CODE VARCHAR(3) NOT NULL DEFAULT 'VND',
      POSTING_DATE DATE NOT NULL,
      EFFECTIVE_DATE DATE NOT NULL,
      SOURCE_TYPE_CODE VARCHAR(60) NOT NULL,
      SOURCE_OBJECT_SK BIGINT,
      ASSESSMENT_RESULT_SK BIGINT,
      PAYMENT_RECEIPT_SK BIGINT,
      REFUND_CLAIM_SK BIGINT,
      RATIONALE_JSON CLOB,
      REVERSAL_OF_ENTRY_SK BIGINT,
      STATUS_CODE VARCHAR(40) NOT NULL,
      CONSTRAINT FK_TAE_PERIOD FOREIGN KEY (TAX_ACCOUNT_PERIOD_SK) REFERENCES TAX_ACCOUNT_PERIOD(TAX_ACCOUNT_PERIOD_SK)
    );

    CREATE TABLE PAYMENT_ADVICE (
      PAYMENT_ADVICE_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      LEGAL_TAXPAYER_SK BIGINT NOT NULL,
      TAX_ACCOUNT_PERIOD_SK BIGINT NOT NULL,
      PAYMENT_GROUP_SK BIGINT,
      EXPECTED_AMOUNT DECIMAL(19,2),
      DUE_DATE DATE,
      STRUCTURED_PAYMENT_REFERENCE VARCHAR(160) NOT NULL UNIQUE,
      REFERENCE_STATUS_CODE VARCHAR(40) NOT NULL,
      QR_PAYLOAD_JSON CLOB,
      VALID_FROM TIMESTAMP NOT NULL,
      VALID_TO TIMESTAMP
    );

    CREATE TABLE PAYMENT_RECEIPT (
      PAYMENT_RECEIPT_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      SOURCE_CHANNEL_CODE VARCHAR(60) NOT NULL,
      EXTERNAL_RECEIPT_REF VARCHAR(160),
      RECEIVED_AMOUNT DECIMAL(19,2) NOT NULL,
      CURRENCY_CODE VARCHAR(3) NOT NULL DEFAULT 'VND',
      RECEIVED_DATETIME TIMESTAMP NOT NULL,
      PAYER_NAME_RAW VARCHAR(512),
      PAYER_IDENTIFIER_HASH VARCHAR(256),
      STRUCTURED_PAYMENT_REFERENCE VARCHAR(160),
      MATCH_STATUS_CODE VARCHAR(40) NOT NULL,
      PAYLOAD_HASH VARCHAR(256)
    );

    CREATE TABLE PAYMENT_ALLOCATION (
      PAYMENT_ALLOCATION_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      PAYMENT_RECEIPT_SK BIGINT NOT NULL,
      TAX_ACCOUNT_PERIOD_SK BIGINT NOT NULL,
      ALLOCATED_AMOUNT DECIMAL(19,2) NOT NULL,
      ALLOCATION_METHOD_CODE VARCHAR(60) NOT NULL,
      MATCHING_CONFIDENCE_SCORE DECIMAL(5,2),
      TAX_ACCOUNT_ENTRY_SK BIGINT,
      ALLOCATION_STATUS_CODE VARCHAR(40) NOT NULL
    );

    CREATE TABLE CREDIT_BALANCE (
      CREDIT_BALANCE_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      LEGAL_TAXPAYER_SK BIGINT NOT NULL,
      SOURCE_TAX_ACCOUNT_PERIOD_SK BIGINT NOT NULL,
      SOURCE_ENTRY_SK BIGINT NOT NULL,
      CREDIT_AMOUNT DECIMAL(19,2) NOT NULL,
      AVAILABLE_AMOUNT DECIMAL(19,2) NOT NULL,
      CREDIT_ORIGIN_CODE VARCHAR(60) NOT NULL,
      AVAILABILITY_STATUS_CODE VARCHAR(40) NOT NULL
    );

    CREATE TABLE REFUND_CLAIM (
      REFUND_CLAIM_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      LEGAL_TAXPAYER_SK BIGINT NOT NULL,
      CREDIT_BALANCE_SK BIGINT NOT NULL,
      CLAIMED_AMOUNT DECIMAL(19,2) NOT NULL,
      REFUND_CHANNEL_CODE VARCHAR(60),
      BANK_ACCOUNT_TOKEN_SK BIGINT,
      CLAIM_STATUS_CODE VARCHAR(40) NOT NULL,
      SUBMITTED_AT TIMESTAMP NOT NULL
    );

    CREATE TABLE REFUND_DECISION (
      REFUND_DECISION_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      REFUND_CLAIM_SK BIGINT NOT NULL,
      DECISION_TYPE_CODE VARCHAR(60) NOT NULL,
      RISK_SCORE DECIMAL(8,4),
      RISK_REASON_JSON CLOB,
      APPROVED_AMOUNT DECIMAL(19,2),
      OFFSET_AMOUNT DECIMAL(19,2),
      DECISION_RATIONALE_JSON CLOB,
      DECIDED_BY VARCHAR(160),
      DECIDED_AT TIMESTAMP NOT NULL
    );

    CREATE TABLE GL_POSTING_INSTRUCTION (
      GL_POSTING_INSTRUCTION_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      TAX_ACCOUNT_ENTRY_SK BIGINT NOT NULL UNIQUE,
      GL_EVENT_TYPE_CODE VARCHAR(60) NOT NULL,
      DEBIT_ACCOUNT_CODE VARCHAR(80),
      CREDIT_ACCOUNT_CODE VARCHAR(80),
      AMOUNT DECIMAL(19,2) NOT NULL,
      CURRENCY_CODE VARCHAR(3) NOT NULL DEFAULT 'VND',
      POSTING_DATE DATE NOT NULL,
      EFFECTIVE_DATE DATE NOT NULL,
      DIMENSION_JSON CLOB,
      EXPORT_BATCH_ID VARCHAR(160),
      EXPORT_STATUS_CODE VARCHAR(40) NOT NULL,
      ERP_ACK_REF VARCHAR(160),
      CONSTRAINT FK_GL_ENTRY FOREIGN KEY (TAX_ACCOUNT_ENTRY_SK) REFERENCES TAX_ACCOUNT_ENTRY(TAX_ACCOUNT_ENTRY_SK)
    );


    -- Supplemental tables added by the 2026-05-12 recommendation remediation.

    CREATE TABLE ADMINISTRATIVE_UNIT_VERSION (
      ADMIN_UNIT_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      ADMIN_UNIT_CODE VARCHAR(60) NOT NULL,
      ADMIN_UNIT_LEVEL_CODE VARCHAR(40) NOT NULL,
      OFFICIAL_NAME_VI VARCHAR(240) NOT NULL,
      OFFICIAL_NAME_ASCII VARCHAR(240),
      PARENT_ADMIN_UNIT_SK BIGINT,
      VALID_FROM DATE NOT NULL,
      VALID_TO DATE,
      SOURCE_DECISION_REF VARCHAR(160),
      SUCCESSOR_ADMIN_UNIT_SK BIGINT
    );

    CREATE TABLE FX_RATE (
      FX_RATE_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      SOURCE_CODE VARCHAR(80) NOT NULL,
      FROM_CURRENCY_CODE VARCHAR(3) NOT NULL,
      TO_CURRENCY_CODE VARCHAR(3) NOT NULL DEFAULT 'VND',
      RATE_DATE DATE NOT NULL,
      RATE_TYPE_CODE VARCHAR(60) NOT NULL,
      RATE_VALUE DECIMAL(24,10) NOT NULL,
      PUBLISHED_AT TIMESTAMP,
      VALID_FROM DATE NOT NULL,
      VALID_TO DATE
    );

    CREATE TABLE NOTICE_DELIVERY_EVENT (
      NOTICE_DELIVERY_EVENT_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      NOTICE_SK BIGINT NOT NULL,
      DELIVERY_CHANNEL_CODE VARCHAR(40) NOT NULL,
      DELIVERY_STATUS_CODE VARCHAR(40) NOT NULL,
      SENT_AT TIMESTAMP,
      READ_AT TIMESTAMP,
      DEEMED_DELIVERED_AT TIMESTAMP,
      EVIDENCE_HASH VARCHAR(128),
      RULE_VERSION_ID VARCHAR(120),
      RECORDED_AT TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
    );

    CREATE TABLE DEADLINE_COMPUTATION (
      DEADLINE_COMPUTATION_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      SUBJECT_TYPE_CODE VARCHAR(60) NOT NULL,
      SUBJECT_SK BIGINT NOT NULL,
      SOURCE_EVENT_SK BIGINT NOT NULL,
      DEADLINE_TYPE_CODE VARCHAR(60) NOT NULL,
      HOLIDAY_CALENDAR_VERSION VARCHAR(80) NOT NULL,
      RULE_VERSION_ID VARCHAR(120) NOT NULL,
      COMPUTED_DEADLINE_DATE DATE NOT NULL,
      OVERRIDE_REASON_CODE VARCHAR(80),
      OVERRIDE_EVIDENCE_REF VARCHAR(256),
      RECORDED_AT TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
    );

    CREATE TABLE AI_INTERACTION_LOG (
      AI_INTERACTION_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      ACTOR_SK BIGINT NOT NULL,
      ACTOR_ROLE_CODE VARCHAR(60) NOT NULL,
      TAXPAYER_SCOPE_SK BIGINT,
      CASE_SK BIGINT,
      AI_TIER_CODE VARCHAR(20) NOT NULL,
      MODEL_ID VARCHAR(120) NOT NULL,
      MODEL_VERSION VARCHAR(120),
      PROMPT_TEMPLATE_ID VARCHAR(120),
      INPUT_CONTEXT_HASH VARCHAR(128) NOT NULL,
      OUTPUT_SCHEMA_ID VARCHAR(120),
      OUTPUT_HASH VARCHAR(128) NOT NULL,
      CONFIDENCE_SCORE DECIMAL(8,4),
      RULE_CHECK_STATUS_CODE VARCHAR(40),
      HUMAN_DECISION_REF VARCHAR(160),
      CREATED_AT TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
      RETENTION_CLASS_CODE VARCHAR(60) NOT NULL
    );

    CREATE TABLE AUTHORITY_DECISION_CHECK (
      AUTHORITY_DECISION_CHECK_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      DECISION_TYPE_CODE VARCHAR(80) NOT NULL,
      SUBJECT_TYPE_CODE VARCHAR(60) NOT NULL,
      SUBJECT_SK BIGINT NOT NULL,
      AMOUNT_VND DECIMAL(19,2),
      RISK_BAND_CODE VARCHAR(40),
      REQUESTED_BY_ACTOR_SK BIGINT NOT NULL,
      REQUIRED_APPROVAL_LEVEL_CODE VARCHAR(80) NOT NULL,
      CHECK_RESULT_CODE VARCHAR(40) NOT NULL,
      MATRIX_VERSION_ID VARCHAR(120) NOT NULL,
      EVIDENCE_REF VARCHAR(256),
      RECORDED_AT TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
    );

    CREATE TABLE EMPLOYEE_WITHHOLDING_CREDIT (
      EMPLOYEE_WITHHOLDING_CREDIT_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      EMPLOYEE_LEGAL_TAXPAYER_SK BIGINT NOT NULL,
      EMPLOYER_LEGAL_TAXPAYER_SK BIGINT NOT NULL,
      OBLIGATION_PERIOD_SK BIGINT NOT NULL,
      CREDIT_AMOUNT DECIMAL(19,2) NOT NULL,
      CURRENCY_CODE VARCHAR(3) NOT NULL DEFAULT 'VND',
      EVIDENCE_REF VARCHAR(256),
      CREDIT_STATUS_CODE VARCHAR(40) NOT NULL,
      VERIFIED_AT TIMESTAMP,
      RECORDED_AT TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
      CONSTRAINT FK_EWC_EMPLOYEE FOREIGN KEY (EMPLOYEE_LEGAL_TAXPAYER_SK) REFERENCES LEGAL_TAXPAYER(LEGAL_TAXPAYER_SK),
      CONSTRAINT FK_EWC_EMPLOYER FOREIGN KEY (EMPLOYER_LEGAL_TAXPAYER_SK) REFERENCES LEGAL_TAXPAYER(LEGAL_TAXPAYER_SK)
    );

    CREATE TABLE RECONCILIATION_EVIDENCE (
      RECONCILIATION_EVIDENCE_SK BIGINT NOT NULL GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
      RECONCILIATION_TYPE_CODE VARCHAR(80) NOT NULL,
      PERIOD_START_DATE DATE NOT NULL,
      PERIOD_END_DATE DATE NOT NULL,
      SOURCE_DATASET_VERSION_JSON CLOB NOT NULL,
      CONTROL_TOTAL_JSON CLOB NOT NULL,
      EXCEPTION_SUMMARY_JSON CLOB,
      REPORT_HASH VARCHAR(128) NOT NULL,
      SIGNED_BY_ACTOR_SK BIGINT,
      SIGNED_AT TIMESTAMP,
      WORM_STORAGE_REF VARCHAR(256) NOT NULL,
      LEGAL_HOLD_FLAG CHAR(1) NOT NULL DEFAULT 'N'
    );

    -- Recommended indexes (illustrative)
    CREATE INDEX IX_IDENTIFIER_HASH ON EXTERNAL_IDENTIFIER (IDENTIFIER_TYPE_CODE, IDENTIFIER_VALUE_HASH, VALID_TO);
    CREATE INDEX IX_LEGAL_TAXPAYER_STATUS ON LEGAL_TAXPAYER (TAXPAYER_TYPE_CODE, REGISTRATION_STATUS_CODE, LEGAL_STATUS_CODE);
    CREATE INDEX IX_OBLIGATION_PERIOD_DUE ON OBLIGATION_PERIOD (DECLARATION_DUE_DATE, PAYMENT_DUE_DATE, PERIOD_STATUS_CODE);
    CREATE INDEX IX_TAX_ACCOUNT_PERIOD_GRAIN ON TAX_ACCOUNT_PERIOD (LEGAL_TAXPAYER_SK, TAXPAYER_OBLIGATION_SK, OBLIGATION_PERIOD_SK);
    CREATE INDEX IX_TAX_ACCOUNT_ENTRY_PERIOD ON TAX_ACCOUNT_ENTRY (TAX_ACCOUNT_PERIOD_SK, EFFECTIVE_DATE, POSTING_DATE);
    CREATE INDEX IX_PAYMENT_REFERENCE ON PAYMENT_RECEIPT (STRUCTURED_PAYMENT_REFERENCE, MATCH_STATUS_CODE);
    CREATE INDEX IX_REFUND_STATUS ON REFUND_CLAIM (LEGAL_TAXPAYER_SK, CLAIM_STATUS_CODE, SUBMITTED_AT);

# Source Index, Traceability, and Open Questions

**Status:** Consolidated design baseline for Vietnam Department of Taxation modernization.\
**Date:** 2026-05-12.\
**Purpose:** Provide implementation-ready guidance for business design, technical design, code generation, testing, migration, and governance using agentic AI-assisted delivery.

**Consolidation note:** New consolidated source and traceability document. It records public sources checked, maps discussion recommendations to design artifacts, and isolates legal-policy decisions that must be validated before implementation.

------------------------------------------------------------------------

## Source approach

This package is a technology and business architecture design, not legal advice. Legal values, rates, thresholds, notices, enforcement prerequisites, retention periods, and taxpayer rights must be confirmed by Vietnam Department of Taxation, Ministry of Finance, and authorized legal-policy owners before implementation.

## Official and current public sources checked

| Source | What was confirmed for design context | URL |
|------------------------|------------------------|------------------------|
| Law on Tax Administration No. 108/2025/QH15 | Issued 10-12-2025 and effective 01-07-2026 according to the Government document portal. Use as current legislative modernization context. | https://vanban.chinhphu.vn/?classid=1&docid=216541&orggroupid=1&pageid=27160 |
| Law on Tax Administration No. 38/2019/QH14 | Existing tax-administration baseline source. Use for historical context and migration from older legal regime. | https://vanban.chinhphu.vn/?classid=1&docid=197312&pageid=27160&typegroupid=3 |
| Decree No. 123/2020/ND-CP | Official invoice/document regulation context. | https://vanban.chinhphu.vn/?docid=201365&pageid=27160 |
| Decree No. 70/2025/ND-CP | Amends Decree 123/2020 on invoices/documents; effective 01-06-2025 according to the Government document portal. | https://vanban.chinhphu.vn/?docid=213179&pageid=27160 |
| Circular No. 32/2025/TT-BTC | Guidance on Law on Tax Administration and invoice/document rules; issued 31-05-2025 and effective 01-06-2025 according to the Government document portal. | https://vanban.chinhphu.vn/?docid=213855&pageid=27160 |
| Law on Data No. 60/2024/QH15 | Issued 30-11-2024 and effective 01-07-2025 according to the Government document portal. Use for data governance and state data-platform context. | https://vanban.chinhphu.vn/?docid=212488&pageid=27160 |
| Law on Personal Data Protection No. 91/2025/QH15 | Issued 26-06-2025 and effective 01-01-2026 according to the Government document portal. Use for privacy and AI/data controls. | https://vanban.chinhphu.vn/?classid=1&docid=214590&orggroupid=1&pageid=27160 |
| Cục Thuế / Department of Taxation public portal | Current public site and taxpayer-service context, including digital tax administration news. | https://web.gdt.gov.vn/wps/portal |
| eTax Mobile page | Official taxpayer digital-service channel context. | https://gdt.gov.vn/wps/portal/Home/etax-mobile |
| PIT automatic refund article | Confirms existing direction toward automatic PIT refund through eTax Mobile / tax portal from 2025 and shorter processing goals. | https://www.gdt.gov.vn/wps/wcm/connect/gdt%2Bcontent/sa_gdt/sa_news/sa_news_tax/2026/thang%2B4/f9b62770-82b9-41e6-afa1-a802ff803676 |
| PIT automatic refund process article | Confirms Decision 108/QD-TCT 2025 and nationwide automatic PIT refund process context. | https://www.gdt.gov.vn/wps/portal/!ut/p/z1/tVPLbsIwEPwVLjlGXhzHNkcKCAJNCy1JiC-RIWlI2xgoFo-*r9OqlXqAUCF8Wa80O7MejZFAMySU3BW51MVKyXfTx4ImncmoE45CAB6Mu-D5PgsDrwswZSj6BvTbA8LuDYD0ATxy9_gw6Eya4DlIXDIPJ04b6uZDJJBYKL3WSxTnqW4sVkpnSluwlYnpv6rK9tvfS6LlwQIM2LVAL6XKG9gCljLCOJY2bbWITSCl9tzhLZsyzjPqzhlp4kppvShSFF-EjuqsE-cfHlV6fxjGPeOoP2GUsibmnvsDOGN-nUhslmQnlxwSFO2KbI8CtfooTRye*-nBoFaBXqlwlr4_gtvS4yvph3XxNv-veN1sRNuEvAr2QaPZjVO-LoOg5M7Rfnvi--nLMi8Tv-e4Vdl-ApMPoeg%21/dz/d5/L2dBISEvZ0FBIS9nQSEh/ |
| Electronic invoice system | Confirms active official e-invoice service context. | https://hoadondientu.gdt.gov.vn/ |

## Uploaded discussion inputs incorporated

| Discussion recommendation | Where incorporated |
|-----------------------|-------------------------------------------------|
| Distinguish legal entities from arrangements/relationships | `04_legal_entity_identifier_arrangement_model.md` |
| Use surrogate internal keys, not tax IDs or public IDs | `04_legal_entity_identifier_arrangement_model.md`, `13_security_privacy_governance_ai_controls.md` |
| Separate obligation, assessment, and compliance | `05_obligation_assessment_compliance_model.md` |
| Keep obligations/rules versioned and never delete old rules | `05_obligation_assessment_compliance_model.md`, `06_life_event_dispatcher_rules_and_replay.md` |
| Use life events and JSON fact schemas | `06_life_event_dispatcher_rules_and_replay.md`, `19_schema_and_contract_catalogue.md` |
| Prefill does not remove taxpayer accountability | `05_obligation_assessment_compliance_model.md`, `12_portal_api_integration_event_model.md` |
| Taxpayer accounting entries need post date and effective date | `08_tax_accounting_payment_refund_debt_gl_model.md` |
| Refund credit should post before cash release and risk checks | ``` 08_tax_ac``c``ounting_payment_refund_debt_gl_model.md ```, `09_compliance_risk_fraud_case_management.md` |
| Separate taxpayer accounting from GL and bank reconciliation | `08_tax_accounting_payment_refund_debt_gl_model.md` |
| Data lake/lakehouse is foundational for compliance/risk/fraud | `10_data_platform_architecture_and_models.md`, `09_compliance_risk_fraud_case_management.md` |
| Model fake invoices, VAT/CIT fraud, FIU/bank data where legal | `09_compliance_risk_fraud_case_management.md`, `20_source_index_traceability_open_questions.md` |
| Add local officer integrity and governance controls | `09_compliance_risk_fraud_case_management.md`, `13_security_privacy_governance_ai_controls.md` |
| Treat debt using risk/treatment orchestration and payment plans | `08_tax_accounting_payment_refund_debt_gl_model.md` |
| Payment priority for withholding needs Vietnam legal confirmation | `08_tax_accounting_payment_refund_debt_gl_model.md`, section 20.5 open questions |
| Prefer taxpayer/cohort migration over tax-type migration | `14_transition_migration_coexistence.md` |
| Use simulation/replay before broad migration | `14_transition_migration_coexistence.md`, `17_test_strategy_quality_gates.md` |
| Build data platform first and portal facade over it | `10_data_platform_architecture_and_models.md`, `12_portal_api_integration_event_model.md` |
| Consider Db2 Warehouse/lakehouse, ODS candidates, TigerGraph, KeyDB | `11_reference_architecture_and_technology.md` |

## Key consolidation decisions

1.  Version 2 is the spine because it reflects the legal-entity, obligation, assessment, accounting, data-platform, and migration conclusions from the discussions.
2.  Version 1 contributes the broader executive architecture, operating model, detailed module catalogue, integration catalogue, security/governance detail, and agentic AI playbook.
3.  Debt is elevated to a dedicated section within the accounting/payment/refund/GL document because debt cannot be implemented safely as only a case-management workflow.
4.  Testing is elevated to a standalone document because rules, migration, accounting, data lineage, and AI-assisted implementation require explicit quality gates.
5.  Legal/policy uncertainty is isolated in open questions rather than hidden in code or data models.

## Open legal-policy questions for Vietnam validation

| Area | Question | Why it matters for implementation |
|-------------------|------------------------------|-----------------------|
| Legal taxpayer standing | Which non-company/non-individual constructs have independent taxpayer standing for specific taxes or fees? | Determines whether construct is `LegalTaxpayer` or `TaxArrangement`. |
| Household business | Exact treatment of household businesses, thresholds, e-invoice duties, and transition rules. | Drives obligation rules, registration, portal UX, and risk models. |
| Branch/division | Which obligations may be filed/paid at branch/division level versus consolidated company level? | Drives obligation scope, accounting, payment references, and taxpayer view. |
| Group payment/group tax | Whether parent/group entities may pay or file for members, and accountability if unpaid. | Drives payment group model and legal responsibility resolver. |
| Withholding priority | Whether payroll/withholding liabilities receive payment allocation or enforcement priority. | Drives allocation rules and payment-plan behavior. |
| Offset scope | Whether credits may offset across tax types, periods, related parties, groups, or representatives. | Drives refund/offset engine. |
| Automated refunds | Thresholds, risk criteria, legal notices, and audit rules for automatic refunds. | Drives refund automation and evidence requirements. |
| FIU/bank data | What bank/FIU/CTR/STR/SAR-like data may be obtained automatically, by request, or not at all. | Drives data ingestion, legal basis, privacy, and risk models. |
| E-commerce/platform reporting | Exact reporting, withholding, and platform accountability duties. | Drives third-party reporting obligations and compliance products. |
| Enforcement actions | Prerequisites, warning periods, approval levels, and appeal rights for each enforcement type. | Drives debt/enforcement workflow and notices. |
| Personal data and secrecy | Interaction of tax secrecy, Law on Data, Personal Data Protection Law, and AI/data-sharing use cases. | Drives privacy, masking, consent, logging, and data minimization. |
| AI decisions | Which decisions may be fully automated and which require human approval. | Drives AI governance and workflow design. |
| Records retention | Retention periods for tax records, invoices, logs, AI prompts/outputs, and model features. | Drives archive, storage cost, and legal auditability. |
| Local-office governance | Required central approval for local case closure, enforcement, refund override, and write-off. | Drives anti-corruption controls and workflow roles. |

## Recommended next validation workshops

1.  Legal taxpayer and arrangement classification workshop.
2.  Obligation catalogue workshop by tax type and reporting obligation.
3.  Payment allocation, offset, refund, debt, and enforcement workshop.
4.  Data-sharing/privacy/legal-basis workshop.
5.  E-invoice, platform, payroll, and bank data workshop.
6.  Migration cohort and simulation workshop.
7.  AI governance and automated decision workshop.

# Story, Acceptance-Test, and Schema Traceability Matrix

**Status:** Added to make backlog-test-schema traceability explicit.

Story / epic area

Acceptance evidence

Test class in doc 17

Schema / contract artifact in doc 19

Additional normative file

Taxpayer identity and identifier migration

duplicate prevention, PIN/tax-code merge evidence, masked display

17.3, 17.10, 17.12

LEGAL_TAXPAYER, EXTERNAL_IDENTIFIER, ADMINISTRATIVE_UNIT_VERSION

04, 04b

Business household registration/regime

arrangement created, regime transition decision, obligation update

17.4, 17.5

TAX_ARRANGEMENT, ARRANGEMENT_PARTICIPANT

04a, 05

Obligation determination

correct obligation version, due date, acceptance mode

17.4, 17.5, 17.16

obligation_version.schema.json

05, 06

Filing and assessment

submission receipt, prefill accountability, assessment result

17.6, 17.11

submission_envelope.schema.json, assessment_request.schema.json, assessment_result.schema.json

07, 12

E-invoice ingestion

accepted/rejected receipts, DLQ, replay, prefill freshness

17.9, 17.11, 17.15

e-invoice event family, event envelope

07b, 12

Payroll withholding and employee credit

employee credit protected, employer debt pursued

17.7, 17.8

EMPLOYEE_WITHHOLDING_CREDIT, TAX_ACCOUNT_ENTRY

07, 08

Payment receipt and matching

idempotent receipt, suspense, reconciliation

17.7, 17.11

payment_receipt.schema.json, PAYMENT_RECEIPT, RECONCILIATION_EVIDENCE

08, 12

Refund/offset/release

credit before cash, authority check, risk hold

17.7, 17.8, 17.15

REFUND_CLAIM, REFUND_DECISION, AUTHORITY_DECISION_CHECK

08, 09, 13a

Notice and appeal

delivery evidence, computed deadlines, appeal path

17.11, 17.12

NOTICE_DELIVERY_EVENT, DEADLINE_COMPUTATION

07a, 12

Inspection and formal audit

correct case type, approval, statutory clock

17.8, 17.14

case schemas, AUTHORITY_DECISION_CHECK

09, 13a

FX/FCT

FX source/date/rounding evidence, dual-currency ledger

17.6, 17.7

FX_RATE, TAX_ACCOUNT_ENTRY

04a, 08

AI officer support

schema-conformant output, rule gate, human decision

17.13, 17.15

AI_INTERACTION_LOG

13, 15

Migration and dual run

signed recon, threshold pass, rollback path

17.10, 17.15

RECONCILIATION_EVIDENCE

10, 14

Rule: a pull request that changes a story, acceptance criterion, schema, event, or data product must update this matrix or explicitly state why the mapping is unchanged.

# Agent Task Packs

**Status:** Consolidated design baseline for Vietnam Department of Taxation modernization.\
**Date:** 2026-05-12.\
**Purpose:** Provide implementation-ready guidance for business design, technical design, code generation, testing, migration, and governance using agentic AI-assisted delivery.

**Consolidation note:** Converts the v2 task packs into one markdown file for coding agents and delivery managers.

------------------------------------------------------------------------

## Agent Task 01 - Data Platform Release 1

Build the first data platform release:

1.  raw landing for legacy registration, returns, ledger, e-invoice, payments;
2.  identifier resolution and surrogate taxpayer keys;
3.  ODS taxpayer 360, obligation calendar, account balance;
4.  portal read API contracts;
5.  data quality and reconciliation dashboard.

Acceptance checks:

- no raw identifiers in logs;
- ODS records include source/freshness/confidence;
- duplicate taxpayer candidates routed to stewardship;
- balances reconcile against source snapshots;
- read APIs return masked identifiers only.

## Agent Task 02 - Obligation Dispatcher

Implement stable life event dispatcher infrastructure.

Inputs:

> ``` schemas/life_event_fact``.schema.json ```
>
> ``` schemas/obligation_version``.schema.json ```

Acceptance checks:

- schema validation;
- event effective date selects historical obligation version;
- unresolved identities create exceptions, not high-impact actions;
- creates TaxpayerObligation, ObligationPeriod, ComplianceRequirement;
- emits AssessmentRequest only when required;
- stores DispatchDecision with explanation.

## Agent Task 03 - Tax Accounting, Payment, Refund

Implement event-ledger accounting, payment matching, refund offset, and GL instruction.

Acceptance checks:

- ledger grain is taxpayer + obligation + period;
- all entries have posting and effective dates;
- payment without valid reference goes to suspense;
- group payment allocation creates member entries;
- refund offset occurs before disbursement;
- each TaxAccountEntry has exactly one GLPostingInstruction;
- reversal never deletes original entry.

## Agent Task 04 - Portal Facade and Command Gateway

Implement portal read facade and command routing.

Acceptance checks:

- portal reads only from ODS facade;
- no direct legacy calls from portal UI;
- commands use SubmissionEnvelope;
- authority matrix routes to legacy or new SOR;
- taxpayer receives receipt and status;
- idempotency prevents duplicate submissions;
- writes publish events to refresh ODS.

# Worked Examples

**Status:** Added to give implementation agents full numeric examples. Amounts are synthetic and for design/testing only.

## PIT finalisation with prefill, withholding credit, refund, and notice

**Scenario:** Individual A has salary income, employer withholding, deductible dependents, and an overpayment.

| Item                                                      | Amount (VND) |
|-----------------------------------------------------------|-------------:|
| Salary income reported by employer                        |  360,000,000 |
| Employee social/insurance deductions                      |   28,800,000 |
| Personal/dependent deductions                             |  180,000,000 |
| Taxable income after deductions                           |  151,200,000 |
| PIT calculated by rule version `PIT-2026-SYNTHETIC-01`    |   15,120,000 |
| Withholding deducted by employer                          |   18,000,000 |
| Employer remitted and reconciled                          |   16,000,000 |
| Employee withholding credit protected by payslip evidence |   18,000,000 |
| Refund credit before offset                               |    2,880,000 |
| Existing debt offset                                      |    1,000,000 |
| Cash refund candidate                                     |    1,880,000 |

Flow:

1.  Payroll report creates prefill income and withholding evidence.
2.  Taxpayer reviews and signs the PIT finalisation.
3.  Assessment posts a debit for 15,120,000 VND and credit for 18,000,000 VND.
4.  The missing employer remittance remains an employer liability and does not create double collection against the employee if evidence is verified.
5.  Refund workflow offsets 1,000,000 VND debt first.
6.  Cash refund candidate of 1,880,000 VND enters risk and authority matrix checks.
7.  Notice shows calculation, offset, refund status, objection deadline, and evidence source summary.

Expected ledger entries:

| Entry | Debit | Credit | Effective date | Posting date |
|-----------------|----------:|----------:|-----------------|------------------|
| PIT assessment | 15,120,000 | 0 | 2026-12-31 | filing acceptance date |
| Withholding credit | 0 | 18,000,000 | 2026-12-31 | filing acceptance date |
| Debt offset | 1,000,000 | 1,000,000 | refund decision date | refund decision date |
| Cash refund payable | 0 | 1,880,000 | refund decision date | payment release date |

## Monthly VAT flow with branch division and group payment

**Scenario:** Company B has head office and two branches. Branch 01 has net VAT payable; Branch 02 has input credit. The legal taxpayer pays centrally through a payment group.

| Scope                       |  Output VAT |   Input VAT |                 Net |
|-------------------------|-----------:|-----------:|------------------:|
| Head office                 | 500,000,000 | 300,000,000 | 200,000,000 payable |
| Branch 01                   | 120,000,000 |  80,000,000 |  40,000,000 payable |
| Branch 02                   |  60,000,000 |  90,000,000 |   30,000,000 credit |
| Consolidated payment advice |             |             | 210,000,000 payable |

Flow:

1.  E-invoice Class A/B feeds populate VAT prefill by operating division.
2.  Company confirms branch allocations and submits one VAT declaration package.
3.  Assessment engine calculates division-level tax account entries and consolidated payment advice.
4.  Payment group pays 210,000,000 VND using structured reference.
5.  Bank receipt matches to payment advice; GL posting is generated after reconciliation.

Acceptance checks: branch division balances remain visible, group payment does not collapse legal taxpayer or division history, and reconciliation evidence is signed.

## Refund with offset and risk hold

**Scenario:** Company C claims a VAT refund of 2,400,000,000 VND and has 150,000,000 VND old debt.

Flow:

1.  Refund claim posts refund credit candidate.
2.  Offset engine applies 150,000,000 VND to old debt before any cash release.
3.  Remaining 2,250,000,000 VND is high-value and high-risk because invoice-network model flags connected supplier risk.
4.  Authority matrix requires senior approval, independent risk review, and payment hold.
5.  Inspection-verification case opens; if evidence supports claim, cash release proceeds with approval. If not, decision notice and appeal path are generated.

Expected controls: no cash release before offset, risk hold cannot be resolved by AI alone, and all AI recommendations are logged in `AI_INTERACTION_LOG`.

## Cohort migration mini-trace

**Scenario:** 50,000 taxpayers in one province/cohort migrate from legacy portal and ledger to new facade and taxpayer ledger.

Steps:

1.  Extract legacy taxpayer, identifiers, obligations, ledger balances, notices, cases, and payment history.
2.  Resolve identifiers to `LEGAL_TAXPAYER_SK` using HMAC hashes and match confidence.
3.  Load ODS read model and run taxpayer-360 comparison.
4.  Run dual ledger simulation for three representative periods.
5.  Reconcile opening balances. Threshold is \< 1,000 VND or \< 0.001% unless exception case is approved.
6.  Produce signed `RECONCILIATION_EVIDENCE` report in WORM storage.
7.  Route safe reads to new facade; route writes by readiness flag.
8.  Transfer authority after support desk, rollback, and taxpayer communication readiness pass.

Expected output: migration report, unresolved match queue, signed reconciliation, cutover decision, rollback plan, and decommission status for old channel functions.
