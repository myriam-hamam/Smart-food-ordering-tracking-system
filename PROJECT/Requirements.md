# Requirements

**Owner:** Zeyad Mohamed Samir · **Reviewer:** Ahmed Emam Mohamed Gad

Final version of Section II, identical to `REPORT/Final_Report.docx` (II.A, II.B / Table I). Change both together.
Every FR is traced to the responsible service (catalog components) and to its use cases in Fig. 7.

## II.A Functional Requirements (13)

| ID | Requirement | Service(s) | Use case(s) |
|---|---|---|---|
| FR-1 | The system shall allow customers, restaurant staff, delivery drivers and administrators to register, log in securely and manage their profiles. | UserService | UC-01 |
| FR-2 | The system shall let customers browse restaurants and menus and search or filter them by name, cuisine and price. | MenuService | UC-02 |
| FR-3 | The system shall let a customer customize menu items (size, extras and special instructions), build a cart, enter a delivery address and place an order. | MenuService, OrderService | UC-03 |
| FR-4 | The system shall let a customer pay online through an external payment gateway and shall report a failed payment so that the customer can retry. | PaymentService | UC-04 |
| FR-5 | The system shall notify the restaurant of each new paid order and let restaurant staff accept or reject it and mark it ready for pickup. | OrderService | UC-09, UC-10 |
| FR-6 | The system shall let restaurant staff manage menu items, prices and availability. | MenuService | UC-11 |
| FR-7 | The system shall reserve stock when an order is accepted, release it when the order is cancelled, and detect low stock so that the restaurant is alerted and the affected items are marked unavailable; it shall also forecast the demand for each item from past orders so that restaurant staff can plan their stock. | InventoryService | UC-12 |
| FR-8 | The system shall assign an available driver to each accepted order, compute an optimized delivery route through the external maps and routing service, and let the driver accept the delivery and update its status (picked up, delivered). | DeliveryService | UC-13, UC-14 |
| FR-9 | The system shall show the customer the status of the order and the live location of the driver on a map, with an estimated arrival time. | TrackingService | UC-05, UC-15 |
| FR-10 | The system shall send push notifications to the affected users on every important order status change. | NotificationService | UC-16 |
| FR-11 | The system shall let a customer cancel an order before it is ready and shall automatically refund a payment that was already made. | OrderService, PaymentService | UC-06, UC-07 |
| FR-12 | The system shall let a customer view the history of past orders. | OrderService | UC-08 |
| FR-13 | The system shall let administrators manage user, restaurant and driver accounts and monitor the orders of the whole platform. | UserService, OrderService | UC-17, UC-18 |

The three features named in the project brief are covered as follows: order customization by FR-3, inventory forecasting by FR-7, and delivery route optimization by FR-8.

## II.B Non-Functional Requirements (Table I)

| ID | Non-Functional Requirement | Quality Attribute |
|---|---|---|
| NFR-1 | Placing an order (checkout until the order confirmation is shown) shall take less than 2 seconds for 95% of requests with 2,000 concurrent users. | Performance (Response Time) |
| NFR-2 | A driver's location update shall appear on the customer's tracking map within 3 seconds for 95% of the updates. | Performance (Real-Time Latency) |
| NFR-3 | The system shall sustain meal-time peaks of up to 5 times the average load (10,000 concurrent users) by adding service instances, without downtime and without redesign. | Scalability |
| NFR-4 | The ordering flow (order, payment, delivery) shall be available 99.9% of each month, and the failure of a non-critical service such as NotificationService shall not block it. | Availability |
| NFR-5 | No domain event shall be lost: events are delivered at least once, consumers are idempotent, and a recovered service shall process the events it missed within 1 minute of its restart. | Reliability |
| NFR-6 | All communication shall use TLS 1.2 or higher, passwords shall be stored hashed, card data shall never be stored by the system, and access shall be restricted by user role. | Security |
| NFR-7 | A new capability that reacts to existing events (for example analytics) shall be added without changing any existing producer service. | Modifiability |
| NFR-8 | A first-time customer shall be able to place an order in at most 5 steps and without training. | Usability |

NFR-2, NFR-3 and NFR-4 are the most critical; they drive the choice of the Event-Driven Architecture (D-02).
