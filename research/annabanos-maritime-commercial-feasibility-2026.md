# Commercial Feasibility of AnnabanOS Maritime Logistics: A Staged Path from Advisory Diagnostics to Recurring Software Revenue

**Project attribution:** Jacob Wayne Kinnaird  
**Research status:** Conceptual commercial feasibility study  
**Version:** 1.0  
**Date:** 7 December 2026  
**Evidence boundary:** Research draft based on supplied project descriptions and illustrative financial scenarios. No customer deployment, paid contract, operational integration, or realized savings is asserted.

## Abstract

This paper evaluates potential earning capabilities for AnnabanOS Maritime, a proposed advisory-oriented maritime logistics platform incorporating HarborSentinel™ risk intelligence and FlameKeeper human-authorization controls. The commercial hypothesis is that a bounded maritime disruption and exposure diagnostic could be sold before a full software platform is built, followed by a paid pilot and—if measurable customer value is demonstrated—recurring software, API, integration, or governance services. This staged approach reduces the initial burden of replacing entrenched terminal operating systems and avoids relying on unverified fleet-wide savings claims.

The paper organizes potential offerings by buyer, deliverable, payment model, evidence burden, and commercialization risk. It checks supplied financial scenarios and distinguishes customer avoided costs from vendor revenue, bookings, cash receipts, gross profit, and net contribution. A four-lane fleet simulation reports $461,750 in annual baseline disruption exposure, $361,800 in potential mitigation savings, a $58,000 annual license, and a $303,800 modeled net benefit. The arithmetic is internally consistent, but the underlying volumes, exposures, and mitigation rates remain unverified. An illustrative three-scenario revenue model produces net contribution of $4,500, $36,000, and $183,000, respectively, under stated assumptions; these figures are not forecasts or evidence of demand. The recommended first test is a fixed-scope Lane Exception & Exposure Diagnostic using authorized customer records, followed by a time-boxed paid pilot with pre-agreed metrics. The study concludes that credible monetization depends on validating buyer willingness to pay, reproducible delivery costs, data rights, and shipment-level outcomes before scaling to recurring SaaS.

**Keywords:** maritime logistics; AnnabanOS; HarborSentinel; supply-chain risk; demurrage; commercial feasibility; SaaS; human-in-the-loop governance; unit economics; pilot validation.

## 1. Introduction

Maritime logistics operators coordinate vessel arrivals, cargo movements, port calls, documentation, inland transport, and exception resolution across organizations with different systems and incentives. Disruptions can change voyage duration, capacity availability, freight costs, and port performance. UN Trade and Development's *Review of Maritime Transport 2026* describes continuing freight-rate volatility and disruption-driven transport-cost pressure, and recommends integrated monitoring of route-level freight rates, surcharges, service frequency, vessel capacity, waiting times, delays, fuel prices, voyage distances, shipment timing, and cargo demand [1]. This provides context for the problem category, not proof that any particular AnnabanOS product will reduce costs.

AnnabanOS Maritime is proposed as an advisory operations layer for ship operators, freight forwarders, importers/exporters, port agents, and logistics coordinators. The conceptual module set includes VesselOps, CargoFlow, PortSync, ComplianceHub, RiskWatch, a role-based dashboard, and training/simulation functions. HarborSentinel™ is the proposed risk and exception-analysis component; FlameKeeper represents the intended human authorization and governance layer. The design principle is to recommend, explain, and log—not autonomously commit external operational actions.

The commercial question is narrower than whether the full architecture is technically possible: **what could a buyer pay for first, what deliverable would they receive, and what evidence would justify renewal or expansion?**

This study uses a staged commercialization hypothesis: (1) paid diagnostic, (2) bounded pilot, (3) repeatable integration or recurring service, and only then (4) broader per-vessel, per-port, API, or enterprise licensing.

## 2. Method and evidence classification

This is a desk-based commercial analysis of supplied architecture descriptions, supplied scenario arithmetic, and selected public sources. It is not a market survey, customer interview study, independent technical audit, or validation of operational performance.

Claims are classified as follows:

- **Supplied specification:** a module, workflow, or intended control described in the project material.
- **Calculated from supplied assumptions:** arithmetic that can be reproduced from the stated inputs.
- **Commercial hypothesis:** a proposed buyer, pricing model, or use case requiring market validation.
- **Simulation-only:** modeled exposure, savings, risk scores, integrations, or operating state not supported by live evidence.
- **Externally supported context:** a statement supported by an identified public source.
- **Unverified:** a claim for which the material provides no sufficient independent evidence.

The supplied roundtable names Jacob Wayne Kinnaird and Molly O'Shea as participants. This paper preserves project attribution to Jacob Wayne Kinnaird; it does not infer a formal partnership, co-authorship, endorsement, or contractual role for Molly O'Shea beyond that supplied description. Project attribution does not by itself establish legal ownership, exclusivity, registration, or freedom to operate.

## 3. Product hypothesis and buyer problem

The proposed commercial value is not “replace the terminal operating system.” It is to provide a bounded analytical or governance layer that can work alongside existing systems where the buyer authorizes access.

### 3.1 Candidate modules and deliverables

| Module or service | Potential buyer | Initial sellable deliverable | Main validation requirement |
|---|---|---|---|
| HarborSentinel™ risk intelligence | Importers/exporters, forwarders, logistics managers | Lane exception and exposure report | Historical event and invoice reconciliation |
| CargoFlow analysis | Freight forwarders, cargo coordinators | Milestone/exception review and data-quality map | Authorized shipment data and clear definitions |
| PortSync workflow assessment | Port agents, 3PL technology teams | Port-call process map and integration assessment | Access to process owners and existing interfaces |
| ComplianceHub support | Trade-compliance teams | Document exception checklist and audit-preparation workflow | Versioned rules, review process, legal boundary |
| API and data normalization | Logistics data/platform teams | Prototype endpoint or schema-mapping package | Documented API, uptime, latency, licensing, security |
| Digital-twin exercises | Operations and training teams | Scenario-based tabletop exercise and after-action report | Repeatable scenarios and measurable learning outcomes |
| FlameKeeper governance controls | Enterprise risk/security teams | Requirements assessment and tested approval-gate prototype | Independent control tests and threat model |
| Integration consulting | 3PLs, freight forwarders, terminal-adjacent vendors | Fixed-scope integration plan or implementation package | Reusable connectors, defined scope, access permissions |

These are potential offerings, not claims that each module currently exists as a working product. The first offer should minimize dependence on real-time feeds, proprietary integrations, and safety-critical decisions.

### 3.2 Why the diagnostic is the leading first test

A Lane Exception & Exposure Diagnostic can be scoped to one or two lanes and a bounded historical period. With the buyer's permission, the analysis can use shipment records, actual penalty invoices, ETA-versus-arrival data, dwell times, exception codes, and available carrier or port context. The deliverable should identify data gaps and separate observed charges from modeled opportunities.

The diagnostic is commercially preferable to a full platform pitch because it has a discrete completion condition, can be priced as a project, and does not require the buyer to replace its existing system. Its main risk is analyst labor: if every report requires bespoke cleaning and interpretation, revenue may be possible but difficult to scale profitably.

## 4. Ranked monetization pathways

| Rank | Offering | Payment model | Main commercial barrier | Evidence needed |
|---:|---|---|---|---|
| 1 | Maritime disruption/exposure diagnostic | Fixed fee | Buyer doubts the report will reveal actionable costs | Sample analysis, reconciled invoices, clear methodology |
| 2 | HarborSentinel™ paid pilot | Fixed fee or milestones | Data access, security review, operational adoption | Defined workflow, baseline, metrics, data terms |
| 3 | Integration assessment and consulting | Fixed fee or time-and-materials | Scope creep and legacy interface limits | Working schema map, estimates, delivery boundaries |
| 4 | Compliance workflow support | Project or retainer | Regulatory interpretation and liability | Versioned rules, source traceability, qualified review |
| 5 | Training and disruption simulation | Per session or annual package | Competing training priorities | Repeatable exercises and outcomes |
| 6 | Governance/audit middleware | Annual license or implementation fee | High trust and assurance requirements | Threat model, security tests, bypass and tamper tests |
| 7 | Usage-based API services | Per call, event, or volume tier | Reliable data, uptime, and support costs | Endpoints, service metrics, licensing rights |
| 8 | Per-vessel/per-port SaaS | Annual subscription | Long sales cycles and demonstrated ROI requirements | Multi-month pilot and sustainable support economics |

The ranking is an initial judgment about sequencing, not a statistically estimated probability of sale. Customer discovery may reorder it.

## 5. Illustrative pricing and unit economics

All prices below are hypotheses for testing. They are not market benchmarks or offers already accepted by buyers.

### 5.1 Basic formulas

- **One-time revenue:** completed and recognized project engagements × price per engagement.
- **Annual recurring revenue (ARR):** annualized value of active recurring contracts; it is not the same as cash collected or first-year recognized revenue.
- **Gross profit:** recognized revenue − direct delivery costs.
- **Net contribution:** gross profit − allocated operating expenses.
- **Contribution per unit:** unit price − variable cost per unit.
- **Break-even units:** fixed period costs ÷ contribution per unit, rounded up.

Customer avoided costs must remain separate from AnnabanOS revenue. Signed contract value (bookings), revenue recognized, cash received, gross profit, and net contribution are separate measures.

### 5.2 Illustrative scenarios

| Metric | Conservative: assessments | Base: pilots + plans | Upside: plans + API/pilot |
|---|---:|---:|---:|
| Assumed paying clients/units | 3 assessments | 3 pilots + 3 plans | 8 plans + 7 API/pilot clients |
| Illustrative pricing | $5,000 one-time each | $5,000 pilot; $24,000/year plan | $24,000–$48,000/year plan; $1,500/month API assumption |
| One-time revenue | $15,000 | $15,000 | $20,000 |
| Annualized recurring revenue | $0 | $72,000 | $348,000 |
| Total illustrative period revenue | $15,000 | $87,000 | $368,000 |
| Direct delivery costs | $4,500 | $27,000 | $110,000 |
| Gross profit | $10,500 | $60,000 | $258,000 |
| Illustrative operating expenses | $6,000 | $24,000 | $75,000 |
| Net contribution | $4,500 | $36,000 | $183,000 |

The table reproduces the supplied scenario totals. In the upside case, $348,000 ARR is a target mix rather than a fully specified customer-by-customer schedule; the exact annual-plan price mix and recurring status of the API clients must be documented. Period revenue also assumes service delivery and recognition timing consistent with the scenario. If contracts begin late in a period, recognized revenue may be lower than annualized ARR.

The gross margins implied by these inputs are 70.0% in the conservative case, 69.0% in the base case, and approximately 70.1% in the upside case. These are modeled outputs based on assumed costs—not demonstrated operating margins.

### 5.3 Break-even checks

- **Conservative:** At $5,000 per diagnostic and $1,500 direct cost, contribution is $3,500 per engagement. With $6,000 period operating expenses, two engagements cover the modeled fixed expenses ($7,000 contribution), assuming no other omitted costs.
- **Base:** At $24,000 per annual plan and $6,000 direct cost, contribution is $18,000 per plan. Two plans contribute $36,000 against $24,000 operating expenses, before considering pilot contribution and other omitted costs.
- **Upside:** At $24,000 per annual plan and $7,000 direct cost, contribution is $17,000 per plan. Five plans contribute $85,000 against $75,000 operating expenses. This break-even illustration excludes any contribution from API or pilot services.

The most sensitive assumptions are willingness to pay, customer acquisition time, analyst and engineering hours, data licensing, customer-specific integration effort, support burden, and the share of pilot clients that convert to recurring contracts.

## 6. Audit of the HarborSentinel™ savings proposition

The supplied four-lane fleet simulation reports:

| Item | Supplied amount |
|---|---:|
| Baseline modeled disruption exposure | $461,750/year |
| Claimed mitigation savings | $361,800/year |
| Proposed annual enterprise license | $58,000/year |
| Modeled residual exposure after savings | $99,950/year |
| Modeled net benefit after license | $303,800/year |
| Modeled exposure reduction | 78.35% |
| ROI on license cost | 523.8%, approximately 524% |

Arithmetic: $461,750 − $361,800 = $99,950 residual exposure. Claimed savings less license cost is $361,800 − $58,000 = $303,800. Net benefit divided by license cost is $303,800 ÷ $58,000 ≈ 5.238, or 523.8%. These calculations are internally consistent under the stated assumptions.

They do not establish actual savings. The $361,800 figure is a modeled estimate that needs to be decomposed into demurrage/detention, customs/documentation, rollover, and other cost categories without double-counting. The four-lane volumes and per-FEU exposures also need customer-specific support. The claimed 74% reduction in terminal dwell penalties and any other mitigation percentages must be treated as hypotheses until tested.

A second supplied example states $126,800 baseline exposure and $24,000 license cost, producing $102,800 net modeled benefit and approximately 428.3% ROI if the entire exposure is avoidable. That arithmetic is likewise conditional; it is not evidence of performance.

### 6.1 Evidence protocol

A credible pilot should gather, subject to contract and lawful access:

1. Shipment-level records for a defined historical period, ideally 6–12 months where available.
2. Actual demurrage, detention, storage, exam, expedite, and rollover invoices linked to shipments.
3. ETA, actual arrival, dwell time, exception reason, alert time, and operator-response records.
4. A written classification of controllable, partly controllable, and uncontrollable causes.
5. A pre-agreed comparison method, such as matched lanes/time periods or a holdout group where feasible.
6. A complete record of alerts, human decisions, action taken, and outcome.
7. Delivery hours and data/hosting expenses to calculate actual service economics.

Results should report the sample size, missingness, comparison method, confidence limits where statistically appropriate, and any major confounders. A small pilot can demonstrate feasibility but may not establish generalizable effect across ports, carriers, or cargo types.

## 7. Market context and compliance boundaries

UNCTAD's 2026 review recommends integrated monitoring of maritime cost drivers and describes disruption-related volatility, supporting the relevance of route-level monitoring as a problem area [1]. This does not validate the particular AnnabanOS savings model or establish a paying market for the proposed product.

In the United States, the Federal Maritime Commission's demurrage and detention billing rule sets invoice-content and billing-practice requirements for covered parties [2]. This supports the value of careful invoice data and dispute workflows as a potential analytical use case; it does not mean AnnabanOS is compliant or that it can determine the legal validity of an invoice.

Any compliance-support module should present its rule source, version, effective date, evidence, and uncertainty. Sanctions flags, customs classifications, and emissions-related calculations should be framed as review support unless appropriately qualified legal or compliance professionals have validated the workflow. The product should not guarantee avoidance of penalties or represent an AI-generated alert as a legal determination.

## 8. Governance, data rights, and delivery risk

The proposed human-in-the-loop principle is commercially relevant, but it must be demonstrated through implementation and testing. A product description alone does not prove that a control is non-bypassable.

For early pilots, the operating boundary should be:

- Advisory output only; no autonomous rerouting, booking, berth changes, cargo release, or financial commitments.
- Customer-approved data scope, purpose limitation, access controls, retention rules, and deletion process.
- Explicit labeling of simulated, externally sourced, and customer-supplied data.
- Versioned risk calculations and reproducible report outputs.
- Human review and approval recorded separately from recommendations and outcomes.
- Incident, correction, and dispute-handling procedures.
- Clear contractual language on limitations, responsibilities, and prohibited reliance.

Hash-chained logs can make some forms of tampering detectable, but a hash chain alone does not prove source truth, signer identity, legal compliance, or impossibility of rewriting the full ledger. Those properties require additional controls and independent verification.

## 9. Commercialization plan

### Stage 1 — Customer discovery

Interview prospective buyers to learn which costs they track, who controls the budget, what data can be shared, how exceptions are handled, and what proof would justify a purchase. Record objections and willingness-to-pay evidence without treating informal interest as a sale.

### Stage 2 — Paid diagnostic

Offer a fixed scope for one or two trade lanes. Define inputs, deliverables, turnaround, price, data permissions, and acceptance criteria. Track actual delivery time and direct cost. Do not perform extensive custom analysis without a clear paid scope.

### Stage 3 — Paid pilot

Choose one workflow and a limited period. Agree on baseline, metrics, human approval checkpoints, data access, security requirements, and stop conditions before starting. Suitable metrics include alert lead time, false-alert rate, data completeness, response time, invoice-reconciled exception cost, and user adoption.

### Stage 4 — Repeatable service

Compare multiple engagements. Standardize data schemas, report templates, calculations, onboarding, and QA. Determine whether gross margin remains acceptable after support, data licensing, and integration labor.

### Stage 5 — Recurring product

Offer a recurring subscription, API, or governance middleware only after a buyer has a continuing need and pilot evidence supports ongoing value. Set service levels and support obligations that can realistically be met. Broader per-vessel/per-port licensing should follow—not precede—repeatable results.

## 10. Limitations

This analysis is based on supplied conceptual architecture and illustrative figures plus selected public context. It does not include primary interviews, verified customer records, live feed tests, independent security assessments, signed contracts, paid pilots, or observed revenue. The pricing scenarios are planning examples, not a valuation, forecast, or promise of earnings. No conclusion is made about legal ownership, intellectual-property exclusivity, regulatory certification, or the likelihood that a particular buyer will purchase the product.

## 11. Conclusion

The most credible initial earning hypothesis for AnnabanOS Maritime is a paid Lane Exception & Exposure Diagnostic, followed by a bounded HarborSentinel™ pilot if the diagnostic uncovers a material, measurable problem. This path permits testing customer demand and delivery economics without requiring a full terminal operating system or immediate live integration.

The supplied financial models are arithmetically coherent but evidentially provisional. The $303,800 modeled net fleet benefit and approximately 524% ROI are conditional on unverified mitigation assumptions and must not be represented as realized savings. Similarly, illustrative net contributions of $4,500, $36,000, and $183,000 depend on customers paying the assumed prices and on costs staying within the model.

The decisive milestone is a first paid engagement that delivers a clearly defined result, followed by independent measurement of usefulness and actual delivery cost. Recurring revenue becomes a defensible next step only when buyers renew or expand based on demonstrated value.

## References

[1] United Nations Trade and Development (UNCTAD). *Review of Maritime Transport 2026: Shipping at a Crossroads—Navigating Risks, Sustainability and Resilience*. Published 26 November 2026. https://unctad.org/publication/review-maritime-transport-2026

[2] Federal Maritime Commission. “Demurrage and Detention Billing Requirements,” final rule, *Federal Register*, 26 February 2024, 46 CFR Part 541. https://www.govinfo.gov/content/pkg/FR-2024-02-26/pdf/2024-02926.pdf

[3] Perplexity-supplied background references in the project material: LMITAC, “What Is a Terminal Operating System?” https://lmitac.com/articles/what-is-a-terminal-operating-system ; Windward, “What Is Maritime Logistics?” https://windward.ai/glossary/what-is-maritime-logistics/ ; Veson, “IMOS Maritime Logistics Solutions.” https://veson.com/learn-maritime-logistics-engage/ These are background definitions and vendor descriptions, not independent validation of AnnabanOS.

---

**Provenance note:** This is a research draft prepared from project material supplied by Jacob Wayne Kinnaird and selected public references. It is not a peer-reviewed publication, independent product audit, customer validation report, or claim of commercial execution. All financial scenarios remain illustrative until supported by primary evidence.
