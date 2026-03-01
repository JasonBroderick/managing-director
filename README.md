# Managing Director

Full-service Big 4-style consultancy agency powered by Claude Code — 10 AI agents across 9 practice areas with 55 specialized skills covering Strategy, M&A, Risk, Technology, People, Operations, Tax, Assurance, and Franchise Advisory.

## Overview

An AI-powered consultancy system that replicates the breadth and depth of Big 4 firms (Deloitte, PwC, EY, KPMG) using Claude Code's agents and skills framework. A Managing Director orchestrator routes engagements to 9 practice-area partners, each equipped with domain-specific skills delivering board-room-quality deliverables.

## Architecture

```
.claude/
  agents/                    # 10 practice-area agents
    managing-director.md     # Chief orchestrator — routes, coordinates, synthesizes
    strategy-partner.md      # Strategy & Management Consulting
    deals-partner.md         # Financial Advisory & Deals
    risk-partner.md          # Risk & Compliance
    technology-partner.md    # Technology & Digital
    people-partner.md        # Human Capital & Organization
    operations-partner.md    # Operations & Supply Chain
    tax-partner.md           # Tax Advisory
    assurance-partner.md     # Audit & Assurance Advisory
    franchise-partner.md     # Franchise Advisory
  skills/                    # 55 domain expertise modules
    market-sizing/
    valuation/
    cyber-risk-assessment/
    ...
CLAUDE.md                    # Project memory — loaded every session
```

## Practice Areas & Skills (55 Total)

### Strategy & Management Consulting (8 Skills)

| Skill | Scope |
|---|---|
| `market-sizing` | TAM/SAM/SOM — top-down and bottom-up with reconciliation |
| `competitive-analysis` | Porter's Five Forces, positioning maps, moat analysis |
| `gtm-strategy` | Channel strategy, launch sequencing, sales motion design |
| `pricing-strategy` | Value-based, cost-plus, competitive pricing with sensitivity |
| `scenario-planning` | Base/bull/bear scenarios with probability-weighted values |
| `blue-ocean-strategy` | Strategy canvas, ERRC grid, value innovation |
| `pestle-analysis` | Political, Economic, Social, Tech, Legal, Environmental |
| `executive-synthesis` | Board-ready decks, pyramid principle, SCR narrative |

### Financial Advisory & Deals (6 Skills)

| Skill | Scope |
|---|---|
| `financial-modeling` | DCF, LBO, comps, three-statement models |
| `ma-due-diligence` | 6-workstream DD with QoE, red flags, data room, management Q&A |
| `valuation` | Multi-method valuation (DCF, comps, precedents, asset-based) |
| `deal-structuring` | Consideration types, purchase mechanics, term sheets |
| `post-merger-integration` | Day 1 readiness, 100-day plan, synergy tracking |
| `restructuring` | 13-week cash flow, turnaround options, creditor negotiation |

### Risk & Compliance (6 Skills)

| Skill | Scope |
|---|---|
| `enterprise-risk-assessment` | 5-category risk universe, 5x5 heat map, KRIs, ERM maturity |
| `regulatory-compliance-mapping` | Compliance checklist from regulatory domain and territory scope |
| `internal-audit-planning` | Risk-based audit universe, annual plan, control testing, QAIP |
| `crisis-management` | Crisis classification, decision trees, golden hour playbook, tabletop exercises |
| `cyber-risk-assessment` | NIST CSF 2.0, FAIR quantification, crown jewel analysis, regulatory mapping |
| `fraud-risk-assessment` | ACFE taxonomy, fraud triangle, COSO fraud guide, data analytics |

### Technology & Digital (6 Skills)

| Skill | Scope |
|---|---|
| `digital-transformation` | 5-level maturity model, 6 dimensions, phased roadmap, digital KPIs |
| `tech-due-diligence` | 7 DD workstreams, tech debt quantification, integration complexity |
| `data-strategy` | 5-pillar maturity, architecture patterns, data quality, monetization |
| `ai-strategy` | AI readiness, use case prioritization, MLOps maturity, responsible AI |
| `system-selection` | Build/buy/configure, RFP scoring, 5-year TCO, vendor evaluation |
| `tech-architecture-review` | "-ilities" assessment, STRIDE threat modeling, modernization pathways |

### Human Capital & Organization (6 Skills)

| Skill | Scope |
|---|---|
| `org-design` | Spans & layers, 4 archetypes, RAPID decision rights, transition planning |
| `change-management` | ADKAR framework, stakeholder analysis, resistance management, adoption metrics |
| `workforce-planning` | Build/Buy/Borrow/Bot, skills taxonomy, capacity modeling, automation impact |
| `compensation-benchmarking` | Pay bands, compa-ratio, pay equity regression, total rewards framework |
| `culture-assessment` | CVF model, espoused vs enacted values, culture-strategy alignment |
| `leadership-assessment` | 9-box calibration, succession planning, HiPo identification, flight risk |

### Operations & Supply Chain (6 Skills)

| Skill | Scope |
|---|---|
| `process-improvement` | Lean, Six Sigma, value stream mapping, DMAIC |
| `supply-chain-optimization` | Network design, inventory, S&OP, logistics |
| `procurement-strategy` | Kraljic matrix, category management, supplier scoring |
| `cost-reduction` | Zero-based budgeting, cost driver trees, quick wins vs. structural |
| `operational-due-diligence` | Operational maturity across 8-10 dimensions for M&A |
| `quality-management` | ISO 9001, cost of quality, SPC, root cause analysis |

### Tax Advisory (4 Skills)

| Skill | Scope |
|---|---|
| `tax-structure-advisory` | Entity structures, 8 jurisdictions, ETR modeling, anti-avoidance |
| `transfer-pricing` | OECD methods, FAR analysis, benchmarking, APA evaluation |
| `tax-incentive-analysis` | R&D credits, IP box, economic zones, stacking analysis, NPV |
| `ip-strategy` | DEMPE substance, IP migration, licensing, cost sharing arrangements |

### Audit & Assurance Advisory (4 Skills)

| Skill | Scope |
|---|---|
| `audit-readiness` | 5-level maturity, IPO timeline T-24 to T-0, mock audit methodology |
| `internal-controls-design` | COSO 2013 (5 components, 17 principles), SOX scoping, RCM design |
| `financial-reporting-advisory` | GAAP vs IFRS across 13 areas, technical memos, non-GAAP measures |
| `esg-reporting` | 6 frameworks, double materiality, GHG Scope 1/2/3, scenario analysis |

### Franchise Advisory (9 Skills)

| Skill | Scope |
|---|---|
| `franchise-feasibility` | Model comparison — franchise vs. license vs. dealer vs. white-label |
| `unit-economics` | Parameterized P&L — subscription, transaction, retail, service |
| `territory-planning` | Demand signal analysis — any product type's demand proxy |
| `franchise-operations-playbook` | SOPs generated from business model and product type |
| `franchisee-scoring` | Weighted scorecard from target franchisee profile and product type |
| `franchise-legal-framework` | All 23 FDD Items, franchise agreement, state/international regulation |
| `franchise-growth-strategy` | Multi-unit, area development, master franchise, international expansion |
| `franchisee-performance` | Performance tiers, early warning, intervention protocols, FAC governance |

## Cross-Practice Engagement Orchestration

The Managing Director coordinates multi-practice engagements:

- **M&A Transaction**: Deals → Risk → Technology → Operations → People → Tax → Strategy
- **Digital Transformation**: Technology → Operations → People → Risk → Strategy
- **IPO Readiness**: Assurance → Deals → Tax → Risk → Strategy
- **Franchise Rollout**: Strategy → Franchise + Deals → Technology → Tax → Risk → Operations + People → Assurance
- **Restructuring**: Deals → Operations → People → Tax → Risk → Strategy

## Franchise Variable System

Every franchise engagement is parameterized — the same agents and skills serve any business model:

| Variable | Purpose | Examples |
|---|---|---|
| `{business_model}` | Cost structures, control mechanisms | SaaS, physical_retail, service, hybrid |
| `{product_type}` | Sector regulations, demand signals | software, food, education, healthcare, fitness |
| `{revenue_model}` | Unit economics formulas, key metrics | subscription, transaction, licensing, retail |
| `{territory_scope}` | Regulatory complexity, expansion | local, national, international |
| `{regulatory_domain}` | Compliance framework | data_privacy, food_safety, health_code, financial |
| `{franchise_model}` | Deal structure, territory rights | single-unit, multi-unit, area_development, master_franchise |
| `{target_franchisee}` | Recruitment criteria, training depth | operator, investor, corporate, hybrid |

### Instantiation Examples

```yaml
# School Management SaaS
business_model: SaaS
product_type: school_management_software
revenue_model: subscription
franchise_model: master_franchise

# Fast Food Chain
business_model: physical_retail
product_type: quick_service_restaurant
revenue_model: transaction
franchise_model: single_unit

# Home Healthcare Service
business_model: service
product_type: home_healthcare
revenue_model: transaction
franchise_model: multi_unit
```

## Shared Standards

Applied across all practice areas:

- **MECE**: Every framework, breakdown, and categorization
- **Quantify**: Numbers over adjectives — always
- **Assumptions**: Explicit, with confidence levels (High/Med/Low)
- **Risk-first**: Every recommendation includes downside analysis
- **One recommendation**: Present options, then pick one
- **Source reasoning**: Facts vs. estimates clearly distinguished

## Skill Quality Standard

Every skill follows a consistent structure:

```
---
name: skill-name-kebab-case
description: >
  Trigger-rich description (50-100 words)
---

# Skill Title

## Required Inputs
[What the skill needs to execute]

## Execution Steps
[Detailed methodology with tables, formulas, frameworks]

## Output Template
[Full deliverable template with placeholders]

## Quality Checks
- [ ] Verification checklist
```

## Usage

This system is designed for [Claude Code](https://claude.ai/claude-code). To use:

1. Clone this repository
2. Open a terminal in the project directory
3. Run Claude Code — the Managing Director agent orchestrates all engagements
4. Describe your business problem — it routes to the right practice area automatically

## License

All rights reserved.
