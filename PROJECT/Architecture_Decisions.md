# Architecture Decisions

**Owner:** Myriam Hamam · **Reviewer:** Zeyad Mohamed Samir

Only Myriam changes a status. A decision is used in the work only once it is **APPROVED**.
Status values: PROPOSED / APPROVED / CHANGED / REJECTED.

## Decisions

| ID | Decision | Outcome | Status |
|---|---|---|---|
| D-01 | Fundamental pattern (Fig. 1) | Client-server, multi-tier: client tier (4 apps) → APIGateway → application tier (domain services) → data tier + external services | APPROVED |
| D-02 | Specialized pattern (Fig. 2) | **Event-Driven Architecture** (publish-subscribe through EventBroker), compared against **request-driven Microservices** | APPROVED |
| D-03 | ADL (Listing 1) | **Acme** | APPROVED |
| D-04 | Event broker representation | Acme **component** `BrokerT`, reached through separate publish and delivery connectors (`EventPublishT`, `EventDeliveryT`); ArchiMate application component; UML component + node | CHANGED |
| D-05 | "Final Selected Architecture" for Section IV | Fig. 2 (EDA) is the basis for all UML views | APPROVED |
| D-06 | Number of UML views | All five (IV.A–E, Figs. 3–7) | APPROVED |
| D-07 | ID style | FR-1 / NFR-1; padded IDs for catalog elements (CMP-01) | APPROVED |
| D-08 | When Fig. 2 is produced | **Stage 1** (was Stage 4), so Fig. 1, Listing 1 and Figs. 3–7 are built on it | CHANGED |
| D-09 | Data ownership | Each service owns its own schema on one DatabaseServer; no service reads another's tables | APPROVED |

### Justifications

**D-01, client-server multi-tier.** The brief has four different user groups on different devices sharing one back end, which is the classic client-server split. Tiers keep presentation, business logic and data apart, so Fig. 1 can stay abstract. Fig. 2 then specialises the application tier.

**D-02, Event-Driven Architecture.** The core of the system is a chain of state changes (placed → paid → accepted → ready → picked up → delivered), and several parties must react to each one: restaurant, driver, customer, inventory, notifications. With publish-subscribe, the producer of a change does not need to know its consumers. That supports:
- real-time tracking: live updates are pushed, not polled
- peak-hour scalability: consumers scale independently, and the broker buffers bursts
- fault isolation: if NotificationService is down, orders still flow
- modifiability: inventory forecasting or analytics can subscribe later without changing OrderService

Accepted trade-offs: eventual consistency; harder end-to-end debugging, which needs correlation IDs; and the broker becomes critical infrastructure, so it is replicated (NOD-06). The comparison with Microservices is in report Section III.A.2, Table III.

**D-03, Acme.** Week 9 presents Acme as a general-purpose ADL with first-class **components, connectors, ports, roles, attachments and properties**, plus a type system. That fits a system whose key feature is how its parts interact: synchronous calls, asynchronous events and external calls each become their own connector type. Properties can attach quality concerns, for example connector protocol or delivery guarantees. Wright adds formal behaviour, but the course flags its high learning curve. Darwin has no explicit connectors. AADL targets embedded/real-time hardware. xADL depends heavily on tools.

**D-04, changed (17/12).** We first planned the broker as an Acme connector. Zeyad's ADL models it as a component with two kinds of connectors around it: one for publishing and one for delivery. This is equally valid in Acme, it gives the broker visible ports (`publishIn`, `deliverOut`), and it matches Fig. 2, where the broker is also a box. We kept his model rather than rewriting the ADL.

**D-05 / D-06.** The template says the views come from the final selected architecture and lists five views with five figures. We do all five to avoid losing marks.

**D-08, changed.** Drawing Fig. 2 first gives Zeyad and Ahmed fixed component and event names to build on. Fig. 1 is the abstract (tier-level) version of the same components.

**D-09.** Database-per-service at schema level keeps services decoupled (they only share events) without running eight database servers.

## Scope assumptions

| ID | Assumption | Status |
|---|---|---|
| A1 | Multi-restaurant marketplace (many restaurants, one platform) | APPROVED |
| A2 | Payments through a third-party payment gateway (no card data stored by us) | APPROVED |
| A3 | Routes and maps from a third-party maps/routing service | APPROVED |
| A4 | CustomerApp: mobile + web · DriverApp: mobile · RestaurantDashboard and AdminPortal: web | APPROVED |

## Open questions

| ID | Question | Answer |
|---|---|---|
| Q1 | "Three views" vs five listed | Do all five (D-06) |
| Q2 | "Part II" in Section IV | Fig. 2 (D-05) |
| Q3 | Where to compare the two patterns | Inside III.A.2 (Table III) |
| Q4 | ADL has no figure number | "Listing 1" |
| Q6 | ArchiMate vs UML relationship | Consistency through this catalog's notation mapping |
| Q11 | ArchiMate as main tool in the presentation | Figs. 1–2 + an ArchiMate Requirements Realization view (task 2.10) are the main slides; UML views as supporting |
| Q5 | Page limit, report format, tools | **Open: ask the instructor** |
| Q7 | Submission date | 23/12/2026, the discussion day (no separate submission date given) |
| Q8 | Discussion date, time, place, time limit | Wed 23/12/2026, Room 319, 12:00–12:20 (arrive by 11:50) |
| Q9 | Print the blank template or the completed report? | The completed report in the template format (email: "Print the project template") |
| Q10 | Evaluation paper form | Attached to the instructor's email of 13/12: **Myriam to add it to PRESENTATION/** |
| Q12 | Slide count and speaking roles | 20-minute slot → about 10–12 slides; each member presents their own part |
