# Architecture Catalog

**Owner:** Myriam Hamam · **Reviewer:** Zeyad Mohamed Samir · **Version:** v1.0 (frozen)

The single list of names and IDs used in **every** diagram, the Acme listing and the report.
Use the **Name** column exactly as written. If you need a new element or a rename, ask Myriam. She updates this file, bumps the version and tells the group.

## ID prefixes and naming

| Prefix | Meaning | Prefix | Meaning |
|---|---|---|---|
| ACT-## | Actor | ENT-## | Domain entity (class) |
| CMP-## | Component | NOD-## | Deployment node |
| CON-## | Connector | UC-## | Use case |
| INT-## | Interface / port | FR-n / NFR-n | Requirements (unpadded) |
| EVT-## | Domain event | | |

Components and connectors: PascalCase (`OrderService`). Ports and operations: camelCase (`placeOrder`). Events: past-tense PascalCase (`OrderPlaced`).

## How each element appears in each notation (D-04)

| Element | ArchiMate (Figs. 1–2) | Acme (Listing 1) | UML (Figs. 3–7) |
|---|---|---|---|
| Component | Application Component | Component | Component (Fig. 6), artifact on a node (Fig. 5), lifeline (Fig. 4) |
| EventBroker | Application Component | **Connector** (roles `publisher`, `subscriber`) | Component + node |
| Interface | Application Interface | Port | Provided / required interface |
| Domain event | Application Event | Property on the EventBroker connector | Asynchronous message in Fig. 4 |
| Entity | Data Object | – | Class (Fig. 3) |
| Actor | Business Actor | outside the system | Actor (Fig. 7) |

---

## Actors

| ID | Name | Responsibility | Used in |
|---|---|---|---|
| ACT-01 | Customer | Browses menus, customises, orders, pays, tracks the order | Figs. 1, 2, 7 |
| ACT-02 | RestaurantStaff | Manages incoming orders, menus and stock for one restaurant | Figs. 1, 2, 7 |
| ACT-03 | DeliveryDriver | Accepts deliveries, shares location, updates delivery status | Figs. 1, 2, 7 |
| ACT-04 | Administrator | Manages restaurants, users and platform settings | Figs. 1, 2, 7 |
| ACT-05 | PaymentGatewayProvider | External payment processor (see A2) | Figs. 1, 2, 5, 7 |
| ACT-06 | MapsRoutingProvider | External maps, geocoding and route service (see A3) | Figs. 1, 2, 5, 7 |
| ACT-07 | PushNotificationProvider | External push / SMS delivery to devices | Figs. 1, 2, 5 |

ACT-05 to ACT-07 are external systems. In ArchiMate they are drawn as Application Components inside the "External Services" group. In UML they are actors (Fig. 7) or external nodes (Fig. 5).

## Components

| ID | Name | Responsibility | Event role | Used in |
|---|---|---|---|---|
| CMP-01 | CustomerApp | Mobile/web client for customers (menus, cart, checkout, live map) | – | Figs. 1, 2, 5, 6 |
| CMP-02 | RestaurantDashboard | Web dashboard for restaurant staff (orders, menu, stock, forecast) | – | Figs. 1, 2, 5, 6 |
| CMP-03 | DriverApp | Mobile app for drivers (jobs, navigation, GPS updates, status) | – | Figs. 1, 2, 5, 6 |
| CMP-04 | AdminPortal | Web portal for administrators | – | Figs. 1, 2, 5, 6 |
| CMP-05 | APIGateway | Single entry point: authentication, routing of REST calls, WebSocket push to clients | – | All |
| CMP-06 | UserService | Registration, login, profiles, roles | Request-driven only | All |
| CMP-07 | MenuService | Restaurants, menus, items, customisation options, availability | Consumer | All |
| CMP-08 | OrderService | Cart checkout, order lifecycle (placed → delivered), cancellation | Producer + consumer | All |
| CMP-09 | PaymentService | Charges and refunds via PaymentGatewayProvider | Producer + consumer | All |
| CMP-10 | DeliveryService | Driver assignment, route optimisation, delivery status | Producer + consumer | All |
| CMP-11 | TrackingService | Live driver location, ETA, real-time status to customers | Producer + consumer | All |
| CMP-12 | NotificationService | Push / in-app notifications to all actors | Consumer | All |
| CMP-13 | InventoryService | Stock levels, low-stock alerts, demand forecasting | Producer + consumer | All |

## Connectors

| ID | Name | Type | Roles | Used in |
|---|---|---|---|---|
| CON-01 | EventBroker | Asynchronous publish-subscribe channel (topics = events EVT-01..12) | `publisher`, `subscriber` | Figs. 2, 4, 5, 6; Listing 1 |
| CON-02 | RestCall | Synchronous request-response (HTTPS/JSON) | `caller`, `callee` | Listing 1; Figs. 4, 6 |
| CON-03 | RealtimeChannel | Server-to-client push (WebSocket) through APIGateway | `pusher`, `listener` | Listing 1; Figs. 4, 6 |

## Interfaces / ports

| ID | Name | Provided by | Used by |
|---|---|---|---|
| INT-01 | clientApi | APIGateway | CustomerApp, RestaurantDashboard, DriverApp, AdminPortal |
| INT-02 | realtimeUpdates | APIGateway | CustomerApp, RestaurantDashboard, DriverApp |
| INT-03 | serviceApi | Every domain service (CMP-06..13) | APIGateway |
| INT-04 | publish | Event-producing services | EventBroker |
| INT-05 | subscribe | Event-consuming services | EventBroker |
| INT-06 | paymentApi | PaymentGatewayProvider | PaymentService |
| INT-07 | routingApi | MapsRoutingProvider | DeliveryService, TrackingService |
| INT-08 | pushApi | PushNotificationProvider | NotificationService |

## Domain events (Table II in the report)

| ID | Name | Producer | Consumers |
|---|---|---|---|
| EVT-01 | OrderPlaced | OrderService | PaymentService |
| EVT-02 | PaymentConfirmed | PaymentService | OrderService |
| EVT-03 | PaymentFailed | PaymentService | OrderService, NotificationService |
| EVT-04 | OrderAccepted | OrderService | DeliveryService, InventoryService, NotificationService |
| EVT-05 | OrderRejected | OrderService | NotificationService |
| EVT-06 | OrderReady | OrderService | DeliveryService, NotificationService |
| EVT-07 | DriverAssigned | DeliveryService | OrderService, TrackingService, NotificationService |
| EVT-08 | OrderPickedUp | DeliveryService | OrderService, TrackingService, NotificationService |
| EVT-09 | DriverLocationUpdated | TrackingService | DeliveryService |
| EVT-10 | OrderDelivered | DeliveryService | OrderService, TrackingService, NotificationService |
| EVT-11 | OrderCancelled | OrderService | PaymentService, DeliveryService, InventoryService |
| EVT-12 | LowStockDetected | InventoryService | MenuService, NotificationService |

**Main order flow (use it for Fig. 4):** Customer places order → `OrderPlaced` → PaymentService charges → `PaymentConfirmed` → OrderService notifies restaurant; staff accepts → `OrderAccepted` (stock reserved, driver search starts) → staff marks ready → `OrderReady` → `DriverAssigned` → `OrderPickedUp` → `DriverLocationUpdated` (repeated, live map) → `OrderDelivered`.

## Domain entities (Fig. 3)

| ID | Name | Owned by | Key relations |
|---|---|---|---|
| ENT-01 | User | UserService | Has a role: Customer, RestaurantStaff, DeliveryDriver, Administrator |
| ENT-02 | Restaurant | MenuService | Has one Menu; has many InventoryItem |
| ENT-03 | Menu | MenuService | Has many MenuItem |
| ENT-04 | MenuItem | MenuService | Has many CustomizationOption |
| ENT-05 | CustomizationOption | MenuService | Belongs to MenuItem |
| ENT-06 | Order | OrderService | Placed by one Customer at one Restaurant; has many OrderItem; has one Payment, one Delivery |
| ENT-07 | OrderItem | OrderService | Refers to one MenuItem with chosen options and quantity |
| ENT-08 | Payment | PaymentService | Belongs to one Order |
| ENT-09 | Delivery | DeliveryService | Belongs to one Order; assigned to one DeliveryDriver; has many LocationUpdate |
| ENT-10 | LocationUpdate | TrackingService | GPS point + timestamp of a Delivery |
| ENT-11 | InventoryItem | InventoryService | Stock of an ingredient/item at a Restaurant |
| ENT-12 | Notification | NotificationService | Sent to one User |

## Deployment nodes (Fig. 5)

| ID | Name | Hosts |
|---|---|---|
| NOD-01 | CustomerDevice | CustomerApp (smartphone or browser) |
| NOD-02 | RestaurantTerminal | RestaurantDashboard (browser on tablet/PC) |
| NOD-03 | DriverSmartphone | DriverApp |
| NOD-04 | AdminWorkstation | AdminPortal (browser) |
| NOD-05 | CloudAppCluster | APIGateway and the eight domain services as containers |
| NOD-06 | BrokerCluster | EventBroker (replicated, see D-02 trade-offs) |
| NOD-07 | DatabaseServer | One schema per service (D-09) |
| NOD-08 | ExternalProviders | PaymentGatewayProvider, MapsRoutingProvider, PushNotificationProvider |

## Use cases (Fig. 7)

| ID | Name | Actor(s) |
|---|---|---|
| UC-01 | Register and Log In | Customer, RestaurantStaff, DeliveryDriver, Administrator |
| UC-02 | Browse Restaurants and Menus | Customer |
| UC-03 | Customize Order | Customer |
| UC-04 | Place Order | Customer |
| UC-05 | Pay for Order | Customer, PaymentGatewayProvider |
| UC-06 | Track Order in Real Time | Customer, MapsRoutingProvider |
| UC-07 | Manage Incoming Orders | RestaurantStaff |
| UC-08 | Manage Menu and Inventory | RestaurantStaff |
| UC-09 | View Inventory Forecast | RestaurantStaff |
| UC-10 | Accept Delivery Job | DeliveryDriver |
| UC-11 | Update Delivery Status and Location | DeliveryDriver, MapsRoutingProvider |
| UC-12 | Manage Platform (restaurants, users) | Administrator |

Zeyad maps each FR to at least one UC when writing the requirements.

## Version history

| Version | Date | Change |
|---|---|---|
| v0.0 | – | Empty catalog |
| v1.0 | 2026-12-14 | Full catalog from the approved decisions and the project brief; frozen |
