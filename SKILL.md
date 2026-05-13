---
name: gtm-skills
description: Graystone GTM (go-to-market) methodology library covering outbound, paid media / ABM, and RevOps. 49 playbook files across email infrastructure, list building, Clay operations, copywriting, account targeting, Google Ads, Meta Ads, LinkedIn Ads, retargeting, measurement, data governance, lead management, and sales operations. Use when planning or executing GTM work for Graystone or a client engagement.
risk: medium
source: graystone-internal
date_added: "2026-05-12"
last_updated: "2026-05-12"
---

# Graystone GTM Skills

Graystone's internal GTM methodology library. 49 playbook files across three pillars: outbound, paid media (ABM), and revenue operations. Originally adapted from open-source GTM frameworks and being progressively rewritten and scoped to Graystone's multi-unit operator cascade (entertainment / LBE, hospitality, lifestyle publishing — $5M to $50M revenue per `brain/decisions/playing-to-win-cascade.md` v1.2).

## Scope

These playbooks serve two distinct GTM motions and are read with that lens:

| Motion | When the playbook applies |
|---|---|
| **Graystone's own outbound** | LinkedIn-first single-identity via LaGrowthMachine per `sales-gtm-path-evaluation.md` v1.2. Phase 1 Mkt Ops PT operates. ICP-locked to multi-unit operators. |
| **Client paid media + RevOps delivery** | Fractional CMO + B2B SaaS engagements. Google Ads, Meta Ads, LinkedIn Ads playbooks applied per engagement. |

Where the original frameworks lean enterprise-SaaS-ABM, treat them as starting points rather than canonical. Multi-unit operator nuance (catering programs, group sales channels, partnership-driven distribution) overrides where it conflicts. See cascade underwriting evidence in `brain/decisions/playing-to-win-cascade.md`.

## 01-outbound (14 files)

### email-infra/
| File | Coverage |
|---|---|
| `email-infra-guide.md` | Email infrastructure overview (sending domains, DKIM/SPF/DMARC, warmup, deliverability) |
| `email-infra-step-by-step.md` | Setup walkthrough for a new sending stack |
| `email-infra-troubleshooting.md` | Bounce, blocklist, and deliverability incident response |

### list-building/
| File | Coverage |
|---|---|
| `list-building-framework.md` | Core methodology — signal hierarchy, sourcing breadth, enrichment loops |
| `list-building-data-sources.md` | Provider comparison (Apollo, Clay, Cognism, Bouncer, etc.) |
| `list-building-directories.md` | Directory-based prospecting (industry lists, association rolls, event rosters) |
| `list-building-deep-dives.md` | Advanced tactics — intent signals, hiring signals, funding signals |

### clay-operations/
| File | Coverage |
|---|---|
| `clay-operations-guide.md` | Clay platform operations end to end |
| `clay-operations-templates.md` | Reusable Clay table templates |
| `clay-operations-credit-optimization.md` | Minimizing Clay credit burn |

### copywriting/
| File | Coverage |
|---|---|
| `copywriting-principles.md` | Core principles — value, specificity, brevity, call-to-action discipline |
| `copywriting-frameworks.md` | Messaging frameworks (AIDA, PAS, before-after-bridge, problem-agitation) |
| `copywriting-sequences.md` | Multi-touch sequence templates (3, 5, 7, 9-touch) |
| `copywriting-ecom-playbook.md` | E-commerce specific copy patterns |

## 02-abm (16 files)

| File | Coverage |
|---|---|
| `ads-overview.md` | B2B paid media overview — channel selection, budget allocation, cross-channel measurement |

### measurement/
| File | Coverage |
|---|---|
| `abm-measurement-framework.md` | Metrics, stages, benchmarks |
| `abm-measurement-dashboards.md` | Dashboard setup and config |
| `abm-measurement-troubleshooting.md` | Diagnosing ABM measurement issues |

### retargeting/
| File | Coverage |
|---|---|
| `abm-retargeting-framework.md` | Retargeting strategy |
| `abm-retargeting-playbooks.md` | Tactical playbooks |
| `abm-retargeting-landing-pages.md` | Landing page strategy for retargeted audiences |
| `ads-outbound-signaling-guide.md` | Ads + outbound coordination |

### account-targeting/
| File | Coverage |
|---|---|
| `account-selection-framework.md` | How to select target accounts |
| `persona-mapping-framework.md` | Persona definition and mapping |

### google-ads/
| File | Coverage |
|---|---|
| `google-ads-b2b-guide.md` | B2B Google Ads strategy — campaign types, keyword strategy, bidding, Quality Score |
| `google-ads-campaign-framework.md` | Campaign structure, naming conventions, RSA best practices, budget allocation |
| `google-ads-optimization-playbook.md` | Weekly optimization, search terms audit, bid management, Performance Max |
| `google-ads-audience-strategy.md` | RLSA, Customer Match, in-market audiences, audience layering |
| `google-ads-tracking-guide.md` | Conversion tracking, offline imports, gclid pipeline, GA4 integration |

### meta-ads/
| File | Coverage |
|---|---|
| `meta-ads-b2b-guide.md` | Algorithm, Advantage+, applying B2B logic to Meta |
| `meta-ads-campaign-framework.md` | Campaign structure, audience strategy, offer strategy, scaling roadmap |
| `meta-ads-creative-strategy.md` | Creative as targeting, production cadence, fatigue detection, message validation |
| `meta-ads-optimization-playbook.md` | Operating system, decision trees, lead forms, benchmarks |
| `meta-ads-tracking-guide.md` | Pixel, CAPI, events, deduplication, third-party tracking — pairs with `brain/operations/stape-fb-capi-template.md` for Stape execution |

### linkedin-ads/
| File | Coverage |
|---|---|
| `linkedin-ads-abm-guide.md` | LinkedIn ABM campaign guide |
| `linkedin-ads-creative-strategy.md` | Creative strategy for LinkedIn |
| `linkedin-ads-campaign-framework.md` | Campaign structure, bidding, ad formats, copy, launch checklist, scaling, benchmarks |
| `linkedin-ads-optimization-guide.md` | Optimization, bidding, demographic audits, benchmarks |
| `linkedin-ads-audience-guide.md` | Audience sizing, targeting, exclusions, retargeting |

## 03-revops (10 files)

### data-governance/
| File | Coverage |
|---|---|
| `data-governance-framework.md` | Data governance rules |
| `data-governance-validation.md` | Data validation processes |
| `data-governance-enrichment.md` | Enrichment workflows |

### pipeline-reporting/
| File | Coverage |
|---|---|
| `pipeline-reporting-framework.md` | Pipeline reporting methodology |

### lead-management/
| File | Coverage |
|---|---|
| `lifecycle-model-framework.md` | Lead lifecycle stages |
| `lead-routing-framework.md` | Lead routing rules |
| `inbound-orchestration-framework.md` | Inbound lead orchestration |

### sales-operations/
| File | Coverage |
|---|---|
| `capacity-planning-guide.md` | Sales capacity planning |
| `sla-management-framework.md` | SLA definitions and tracking |
| `territory-planning-framework.md` | Territory assignment |

## How to use

- Default: read the relevant framework before applying it to a Graystone outbound sequence or client engagement, then translate to the specific motion (multi-unit operator wedge, paternity-safe LGM cadence, multi-location catering channel, etc.).
- When the framework conflicts with cascade doctrine, cascade wins. Note the conflict and rewrite the framework file when you have a clean test case.
- When applying a framework to a client engagement, cite the relevant `gtm-skills/<path>` reference in the client engagement doc so the source is traceable.

## Adaptation status

These playbooks were imported as a structured GTM library and remain mostly in their imported form. Files marked "Graystone-adapted" at the top have been scoped to Graystone's cascade. Files without that marker are still in their imported form and should be read with the cascade as the override layer.

Progressive rewrite candidates (priority order):
1. `02-abm/account-targeting/account-selection-framework.md` — needs multi-unit operator scoping (the original lens is B2B SaaS ABM)
2. `02-abm/meta-ads/meta-ads-b2b-guide.md` — needs reshape for hospitality / restaurant catering audiences
3. `02-abm/linkedin-ads/*.md` — Will's LGM motion is LinkedIn outbound, not LinkedIn paid; some content may be partially relevant
4. `01-outbound/copywriting/*.md` — needs hospitality / operator-voice copy examples
5. `03-revops/lifecycle-model-framework.md` — needs to map to client + Graystone-internal motions

## Cross-references

- `brain/decisions/playing-to-win-cascade.md` — primary ICP, where-to-play, how-to-win
- `brain/decisions/sales-gtm-path-evaluation.md` — Graystone outbound motion (LGM v1.2)
- `brain/operations/stape-fb-capi-template.md` — pairs with `02-abm/meta-ads/meta-ads-tracking-guide.md` for Meta CAPI execution
- `brain/playbooks/gos.md` — Graystone Growth Operating System methodology (companion to these GTM playbooks)
- `brain/playbooks/positioning.md`, `brain/playbooks/audit.md`, `brain/playbooks/fractional-cmo.md` — Graystone delivery playbooks

## Conventions

- No em dashes; use "to" for ranges
- No emojis
- Multi-unit operator ICP overrides B2B SaaS framing where they conflict
- Bi-temporal claim notation `(as of YYYY-MM-DD, source)` on benchmark numbers
