# Architecture

Inspect and document architecture first. A01 is mandatory; select remaining standards based on existing topology and complexity.

| ID | Standard | Applicability trigger |
|---|---|---|
| A01 | [System topology and architecture selection](DRS-A01-system-topology-and-architecture-selection.md) | All projects must document a topology; topology complexity is conditional. |
| A02 | [Modularity and layered design](DRS-A02-modularity-and-layered-design.md) | Any project with multiple components or modules. |
| A03 | [Domain and business logic](DRS-A03-domain-and-business-logic.md) | Applications with domain rules or state transitions. |
| A04 | [System interfaces and dependency contracts](DRS-A04-system-interfaces-and-dependency-contracts.md) | Systems with internal or external module boundaries. |
| A05 | [Architecture decision records](DRS-A05-architecture-decision-records.md) | Any nontrivial architectural decision or changed boundary. |
| A06 | [Distributed and service architecture](DRS-A06-distributed-and-service-architecture.md) | Multiple independently deployed services or a justified plan for them. |
| A07 | [Event-driven architecture](DRS-A07-event-driven-architecture.md) | When domain events or asynchronous messaging improve decoupling. |
| A08 | [Multi-tenant architecture](DRS-A08-multi-tenant-architecture.md) | Systems serving distinct customer organizations or isolation domains. |
| A09 | [Data flow and system modeling](DRS-A09-data-flow-and-system-modeling.md) | Systems handling persistent, transferred or sensitive data. |
