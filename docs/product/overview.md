# Product overview

## Summary

IndustrialDemandBeacon is an exploratory industrial pre-order demand-sensing concept that extracts early signals from customer inquiries, calls, negotiations, and technical requirements to inform production and raw-material procurement before orders are confirmed.

The concept aims to make early commercial evidence more structured and usable for sales, production, and procurement teams without treating uncertain interest as confirmed demand.

## Problem context

Industrial manufacturers may learn about possible future demand before a formal purchase order exists. A customer inquiry, a negotiation, a technical clarification, or a conversation about a future requirement can contain useful evidence about:
- Whether another order may occur.
- When the next order may be expected.
- Which product types or variants may be involved.
- What quantity may be relevant under stated conditions.
- Which raw materials or production considerations may need attention.

This information can be fragmented across customer interactions. It may be difficult for planning teams to find, interpret, and connect it to future production or procurement needs.

Early evidence is inherently uncertain. Interest can change, opportunities can be lost, specifications can be revised, and multiple conversations may refer to the same potential order.

## Product concept

The concept is to identify and organize candidate demand signals from customer inquiries, calls, negotiations, and technical requirements. Each signal should retain its supporting evidence, source context, timing, conditions, and uncertainty so that commercial and planning teams can review it.

Potential output dimensions to validate include:
- Next-order event likelihood.
- Expected timing or time window.
- Conditional quantity and product mix.
- Optional material-planning context derived from an explicitly reviewed signal.

These are conceptual outputs, not a selected model, calculation method, or data contract.

## Potential users

The following roles are hypotheses, not validated buyer or user commitments:

- Industrial sales and account managers.
- Sales operations and commercial planning teams.
- Production planners.
- Procurement and raw-material planners.
- Manufacturing operations leaders.

Textile manufacturing is one possible initial vertical to investigate. The first industry, primary buyer, daily user, company size, product mix, order cycle, and geography remain open questions.

## Capability areas to explore

- **Early signal extraction:** identify candidate demand evidence in customer inquiries, calls, negotiations, and technical requirements.
- **Evidence and provenance:** preserve the source, timestamp, account context, and supporting information for each signal.
- **Opportunity context:** relate signals to the relevant customer, product family, technical requirement, and commercial stage where authorized.
- **Next-order likelihood and timing:** explore whether available evidence supports a useful indication of a potential next-order event and its timing.
- **Conditional quantity and product mix:** organize quantity and product-mix context with explicit assumptions and uncertainty.
- **Material-planning context:** explore optional translation of reviewed demand evidence into questions about raw-material needs.
- **Human review:** allow commercial and planning users to correct, qualify, defer, or reject a signal.

These are product discovery areas. They do not specify an AI model, algorithm, event schema, provider, integration, or implementation.

## Expected value hypotheses

Potential value to validate includes earlier visibility into possible demand, better coordination between commercial and planning teams, and more informed production and raw-material preparation. No forecast accuracy, procurement savings, reduced inventory, increased service level, revenue uplift, or production improvement has been measured or established.

## Product boundaries

IndustrialDemandBeacon focuses on unconfirmed demand evidence before an order exists. It is not a general-purpose demand forecasting engine, a complete APS/IBP suite, or an order-management system.

A candidate signal is not a confirmed order, committed revenue, or guaranteed production requirement. Human commercial and planning owners remain responsible for deciding whether and how to use it.

See [Capability scope and boundaries](scope.md).
