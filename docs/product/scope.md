# Capability scope and boundaries

## Scope statement

IndustrialDemandBeacon explores pre-order demand sensing from customer inquiries, calls, negotiations, and technical requirements, with the goal of informing production and raw-material procurement before orders are confirmed.

This document defines product themes and boundaries to validate. It is not a model specification, architecture, or implementation plan.

## Included capability themes to validate

### Early demand evidence

- Identify candidate demand signals from authorized customer inquiries, calls, negotiations, and technical requirements.
- Distinguish a new demand signal from repeated discussion of an existing opportunity.
- Preserve the commercial stage and relevant conditions attached to a signal.
- Make weak, incomplete, contradictory, or stale evidence visible.

### Signal provenance and confidence

- Retain the source interaction or technical requirement supporting each signal.
- Preserve the relevant customer/account context, timestamp, and product context where authorized.
- Distinguish customer-stated facts from human interpretation and inferred signal content.
- Communicate confidence and uncertainty without presenting an estimate as fact.
- Support human correction, qualification, deferral, and rejection.

### Potential next-order dimensions

- Explore whether evidence supports an indication of a potential next-order event.
- Explore expected timing or a time window for that event.
- Organize conditional quantity and product-mix context.
- Preserve the conditions under which a quantity or product mix may apply.
- Avoid presenting a conditional estimate as a firm order quantity.

### Production and raw-material context

- Explore how reviewed early demand evidence may inform production planning questions.
- Explore optional raw-material context where product and technical requirements support it.
- Preserve assumptions and traceability when signals are rolled up for planning.
- Avoid converting uncertain interest directly into production commitments or purchase orders.

## Explicit exclusions and unresolved boundaries

- **Confirmed orders:** a candidate signal is not a purchase order or confirmed customer commitment.
- **General demand forecasting:** the concept is not defined as a broad demand-forecasting engine for all historical sales and market data.
- **Complete APS/IBP suite:** it is not a complete advanced planning, integrated business planning, or production scheduling system.
- **Order management:** it does not replace order capture, order confirmation, or commercial approval.
- **Autonomous procurement:** no automatic raw-material purchase or supplier commitment is implied.
- **Autonomous production commitment:** no automatic production schedule or capacity commitment is implied.
- **Guaranteed outcomes:** no forecast accuracy, savings, inventory reduction, service-level improvement, or revenue uplift is claimed.
- **Industrial vertical:** textile manufacturing is a possible discovery focus, not a confirmed exclusive market.

## Data rights, privacy, and commercial confidentiality

- Confirm customer authorization and contractual rights to process inquiries, calls, negotiations, and technical requirements.
- Validate recording, transcription, and communication-notice requirements before using call content.
- Minimize personal and commercially sensitive information to what the workflow needs.
- Preserve customer, account, and tenant boundaries.
- Define access, retention, deletion, correction, and audit expectations.
- Protect pricing, technical specifications, negotiation terms, and other confidential business information.
- Make source permissions and processing limitations visible to users.

These are requirements to investigate, not claims that a particular compliance posture or control has been implemented.

## Human planning authority

Sales and account owners remain responsible for interpreting customer intent and commercial stage. Production and procurement planners remain responsible for deciding whether a candidate signal should influence planning. The product should expose evidence, assumptions, uncertainty, and corrections rather than silently convert a signal into a commitment.

## Open product boundary questions

The first industrial vertical, customer segment, buyer, signal types, supported communication sources, signal confidence requirements, and downstream planning relationship remain unresolved. Validate these with manufacturers before recording product decisions.
