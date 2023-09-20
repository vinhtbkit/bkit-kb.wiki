# 1 - Intro
### Key concepts
- Independent deployability
- Modeled around a business domain
- Owning their own states
- Size
```
A microservice should be as big as your head
```
- Flexibility: allow solving any problems we might face: org, tech, scale, robustness...
- Architecture and organization alignment


### Advantages
- Technology heterogeneity: using different techs inside each microservice -> pick the right tools for the job
- Robustness: 
  - Isolate the problematic service
- Scaling
- Ease of deployment:
  - Minor changes should not require redeployment of whole system
- Organizational alignment
- Compose-ability


### Pain points
- Dev experience
  - Local developer resources
- Technology overhead
  - Different technologies in each service
  - New terms introduced
- Cost
  - Resources: CPU /mem, licences,...
  - Learning curves
  - Not suitable for cost-reducing organizations
- Reporting
  - Difficult to gather information
  - Has to adopt new techniques
- Monitoring and troubleshooting
  - Tracking the problematic service
- Security
  - Information flows over network -> target of MitM attacks
- Testing
- Latency
- Data consistency

### Not for
- Brand new products or startups
  - Things are going to change quickly -> changes to service boundaries
- Organizations creating software that will be deployed and managed by their customers (don't have IT backgrounds)

### Good for
- Big teams
- SaaS applications: 247 operations, rolling changes are required
- Orgs looking to provide services to customers over a variety of new channels

# 2 - Modeling Microservices
### Good service boundaries 
- Information hiding
  - By keeping the number of assumptions small, it is easier to ensure that we can change one module without impacting others
```
The connections between modules are the assumptions which the modules make about each other.
```

- Cohesion
```
The code that changes together, stays together
```
- Coupling: services should be loosely coupled
  - Loosely coupled service: it should know as little as it needs to about the services with which it collaborates
```
A structure is stable if cohesion is strong and coupling is low
```
- There are no absolute best way to organize our code. We have to make the right balance between the ideas of `coupling` and `cohesion`

## Types of coupling
### Domain coupling
- When one service needs functionality of another service
```mermaid
flowchart LR
  Order -->|reserve| Warehouse
  Order -->|take payment| Payment
```
- This should be kept at minimum
- Information hiding: Share only what you absolutely have to, and send only the absolute minimum amount of data you need
### Temporal coupling
- One microservice needs another microservice at the same time for the operation to be completed
- Difficult to scale -> use some form of async communications like message broker
```mermaid
flowchart LR
  OrderProcessor -->|Sync blocking network call| Warehouse
```
### Pass-through coupling
Passing data to another service purely because this data is needed by some other downstream microservices
```mermaid
flowchart LR
  OrderProcessor -->|Shipping manifest| Warehouse
  Warehouse -->|Shipping manifest| Shipping
```
- A change to data downstream can cause a significant upstream change
- Potential solutions
  - Bypass the intermediary -> Talking directly to the downstream service
    - Increase domain coupling (`Order` needs to know `Shipping`)
    - Increase logic complexity for `Order` which previously hidden by `Warehouse` (stocks have to be reserved in `Warehouse` before shipping - `Order` service now manages this)
  - Hide downstream details: Order service takes shipping details as its contract, but the `Warehouse` takes care of building the shipping Manifest
```mermaid
---
title: Bypassing intermediary
---
flowchart LR
  Order -->|1 - reserve stock| Warehouse
  Order -->|2 - shipping Manifest| Shipping
  Order -->|3 - remove stock| Warehouse
```

```mermaid
---
title: Hiding details
---
flowchart LR
  Order -->|order request| Warehouse
  Warehouse -->|dispatch shipping Manifest| Shipping
```

### Common coupling
- Making use of the same shared resources: database or filesystem
```mermaid
flowchart LR
  Order -->|Set PLACED, PAID, COMPLETED status| OrderTable
  Warehouse -->|Set PICKING, SHIPPED status| OrderTable
```
- Common coupling is *sometimes* OK, but often not
- Potential solutions:
 - Must ensure that a single microservice manages the order state
 - Or create **little more** than a thin wrapper microservice for CRUD operations on database
   - *A thin wrapper sign of weak cohesion and tighter coupling since the logic to manage data is spread elsewhere in the system instead of this service*

### Content coupling
- Upstream service reaches into the internals of a downstream service and changes its internal state. E.g: changing downstream service's DB
- Different with common coupling: `Content Coupling` are **NOT** aware of sharing the common resources, while `Common Coupling` do

## DDD 
- Ubiquitous Language: 
- Aggregate
- Bounded Contexts

# 3 - Migrating from Monoliths
## Decomposition Patterns
### Strangler Fig Patterns
- Wrapping an old system with the new system over time
```mermaid
flowchart TD
  ExtService -->|request| Interceptor
  Interceptor -->|calls not yet migrated| OldMonolith
  Interceptor -->|calls migrated functions| NewMicroservices
```

### Parallel run
- Running the same request against the old and new system for comparions
### Feature toggle (feature flags)

## Data Decomposition Concerns
### Performance
- Can not join from tables, but need to get from services
- Increase overall latency
### Data integrity
### Transactions
### Reporting database

# 4 - Communication Styles
## Synchronous blocking
### Advantages
- Readable code
### Disadvantages
- Temporal Coupling
- Response get lost if the upstream service instance died
- Easily affect performance with downstream or network latency
### Usage
- Simple architectures: length of the call chain is short

## Asynchronous non-blocking
### Advantages
- No Temporal Coupling
- Good for long processing
### Disadvantages
- Complexity
- Range of choice

## Common Data communication
- A microservice puts data into a defined location, and another microservice make use of the data
### Advantages
- Simple
### Disadvantages
- Downstream services have to work in polling or periodically triggered jobs
- Can not be used for low-latency situations
- Introduce Common Coupling
### Usage
- When working with an old system where technology supports are limited, or changes are expensive
- Sharing large volumes of data

## Request - response
### Synchronous implementation
- Upstream service opens network connection with downstream service
- Connection is kept until downstream service response
- Downstream needs *NOT* to know about the caller, just send the response back
### Asynchronous implementation
- Downstream service needs to know where to route the response
- The upstream service has to store the request states, so it knows how to handle the response

### Notes
- All forms of request - response should implement `timeout` mechanism
### Usage
- When result of a request is needed before further actions take place
- When some sorts of compensating system should be carried out (retry) if the request didn't work

## Event-Driven Communication
- A microservice emits an event that may or may be not received by other microservices
- Reduce coupling
```mermaid
flowchart LR
  Warehouse -.-> Order_Status_Topic
  Order_Status_Topic -.-> Notifications & Inventory
```
### Implementation
- Message brokers
- Use HTTP. E.g: Atom

## Event details
### Just an ID events
- Contains only the ID of the entity
- E.g: notification service only needs to know the ID of new customer to send registration emails
- Cons:
  - Add Domain Coupling: notification service needs more customer details ( email) -> will need to call Customer service
  - Emitting service may get lots of *callback* requests from downstream services
### Fully detailed events
- Pros:
  - Receiver doesn't need to know about other microservices
  - Good for auditing or reconstitute an entity
- Cons:
  - Size limitation for message brokers

## Consideration
- Complexity: handle request-response async
- Ensure good monitoring and use correlation IDs

