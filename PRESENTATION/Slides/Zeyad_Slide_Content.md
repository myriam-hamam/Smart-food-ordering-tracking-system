# Slide content – Zeyad (SWE411, Smart Food Ordering & Tracking System)

Names match Architecture_Catalog.md / Fig. 2. Figures: `Fig1_Fundamental_Architecture.png`, `Fig7_Scenario_View.png`.

---

## Slide A – Project Objective
- Apply UML, ArchiMate, an ADL (Acme) and architecture patterns to a real system
- System: **Smart Food Ordering & Tracking System** – order, pay and track a meal live
- Users: Customer, RestaurantStaff, DeliveryDriver, Administrator
- Output: requirements, 2 candidate patterns, ADL model, 4+1 views

## Slide B – Functional Requirements (13 FRs)
- **Customer:** register/login (FR-1), browse menu (FR-2), customize + place order (FR-3), pay online (FR-4), track live (FR-9), cancel + refund (FR-11), history (FR-12)
- **Restaurant:** accept/reject, mark ready (FR-5), manage menu (FR-6), stock reservation, low-stock alerts + demand forecast (FR-7)
- **Driver:** assignment with optimized route, accept, update status (FR-8)
- **Platform:** push notifications (FR-10), admin account management + monitoring (FR-13)

## Slide C – Non-Functional Requirements
| NFR | Target | Quality attribute |
|---|---|---|
| NFR-1 | Checkout < 2 s for 95% at 2,000 users | Performance |
| NFR-2 | Driver location on map ≤ 3 s (95%) | Performance (real-time) |
| NFR-3 | 5× peak load (10,000 users), no downtime | Scalability |
| NFR-4 | 99.9% availability; NotificationService failure never blocks orders | Availability |
| NFR-5 | No event lost; recovery < 1 min | Reliability |
| NFR-6 | TLS 1.2+, hashed passwords, no card storage, roles | Security |
| NFR-7 | New event consumers without changing producers | Modifiability |
| NFR-8 | Order in ≤ 5 steps | Usability |

Speaker note: NFR-2, NFR-3, NFR-4 are the most critical and drive the choice of Event-Driven Architecture.

## Slide D – Fundamental Architecture: Client-Server (Fig. 1)
- Figure: `Fig1_Fundamental_Architecture.png` (ArchiMate)
- 4 client apps → **APIGateway** → 8 domain services → 3 external providers
- Serving relationships only; coordination between services is not defined at this level
- Why: separation of concerns, thin clients, one place for security
- Limit → refined by Event-Driven Architecture (Fig. 2)

## Slide E – ADL: Acme
- Concepts: components, connectors, ports, roles, systems, attachments, properties, families, design rules
- Our model: family `EventDrivenFam` + system `SmartFoodOrderingSystem`
- Connector types: RequestResponseT, EventPublishT, EventDeliveryT, ExternalCallT
- Properties `publishes` / `subscribesTo` match Table II event by event

## Slide F – Why Acme
- Components + connectors map directly to services + EventBroker
- First-class connectors separate sync calls from async events
- Design rules checkable in AcmeStudio
- Plain text → easy to keep in Git
- Limit: structure only; performance/availability stay in NFRs

## Slide G – Scenario View: Use Case Diagram (Fig. 7)
- Figure: `Fig7_Scenario_View.png`
- 4 primary actors, 3 external-system actors, 18 use cases
- «include»: Place Order → Pay for Order; Cancel Order → Refund Payment
- «extend»: Share Live Location → Update Delivery Status
- Main scenario: order → pay → accept → ready → pick up → track → deliver
