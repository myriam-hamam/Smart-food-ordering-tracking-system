# Architecture Catalog

**Owner:** Myriam Hamam · **Reviewer:** Zeyad Mohamed Samir · **Version:** v0.0 (empty, not frozen)

The single list of names and IDs used in **every** diagram, the Acme listing and the report.
If you need a new element, ask Myriam. Do not invent names inside a diagram.
After v1.0 is frozen, any change bumps the version (v1.1, …) and Myriam tells the group.

## ID prefixes

| Prefix | Meaning |
|---|---|
| ACT-## | Actor |
| CMP-## | Component |
| CON-## | Connector |
| INT-## | Interface / port |
| EVT-## | Domain event |
| ENT-## | Domain entity |
| NOD-## | Deployment node |
| UC-## | Use case |
| FR-n / NFR-n | Requirements (unpadded, template style) |

**Naming:** components and connectors in PascalCase (`OrderService`), ports and operations in camelCase (`placeOrder`), events in past-tense PascalCase (`OrderPlaced`).

## How each element appears in each notation (proposal, confirm with D-04)

| Element | ArchiMate (Figs. 1–2) | Acme (Listing 1) | UML (Figs. 3–7) |
|---|---|---|---|
| Component | Application Component | Component | Component |
| Interface | Application Interface | Port | Provided / required interface |
| Event broker | Application Component | Connector | Component + node/artifact |
| Domain event | Application Event | Property / message note | Signal / message |
| Entity | Data Object | – | Class |
| Actor | Business Actor / Role | outside the system | Actor |

## Elements

| ID | Name | Type | Responsibility | Source FR/NFR or decision | Used in |
|---|---|---|---|---|---|
| | | | | | |

## Version history

| Version | Date | Change |
|---|---|---|
| v0.0 | – | Empty catalog |
