# Microservice (MS) Architecture Notes

## Microservice Principles
- Decouple (Dependency free) each Microservice on a Business Boundary to create a Logical Architecture.
- Each MS can have different Persistent Layer - NOSQL or SQL
- Each MS has its own soverign data or different database schema, code base, release cycle.
- Each MS can have different implementation specification like persistent layer, domain language
- Each MS should code for failure, considering the distributed processing capability and deem to fail during long commuication interaction (as shown in e-commerce example).
- Each MS can contains multiple processes within it. Like a Reporting MS can have process like API enabled process, web-socket enabled process in reporting MS. Each process type can scale independently depending upon the requirement OR they can be also merged!

### Example of decoupling on eCommerce 
 - Order from a customer
 - Inventory of the Product
 - Payment for a user
 - Shipping of the Product
 - Notification MS - email/sms/phone/order state

### Communication for Distributed Transaction - SAGA Pattern - Orchestrator
 - Customer booking MS receives an Order and registers as INITIALIZED, a event published using messaging service either through an Orchestrator or the reactive microservice
 - Inventory for the product is reserved if enough stock and publish message for next action (payment)
    - use either optimistic or pessimistic locking strategy for handling Transaction concurrency problem
 - Payment MS receivs the event and complete the Transaction to post message for Shipping
 - Customer booking is updated to COMPLETE and require order detail message is posted for shipping MS 
 - Shipping MS makes entry for-to-be shipped orders and this can then initial manual tasks.
 
### Failure Management - Compensation Or Reconcilation Transaction
 - Failures in component or messaging service for every microservice.
 - Order does not receives update from Inventor MS, re-initiate compensatory transaction to re-trigger the order check.
 - Payment MS marks fails due to insuffient information. Put a compensatory transaction to rollback inventory.
 - Payment MS finds the messaging service is not active, then resend the message upon startup/scheduled task

### Challenges
 - Business functionality requires access from mulitple Microservices database - 
    - Define a materliazed view for each database and have available to the requester for any cross-MS operations (CQRS - command and query responsibilty segregation)
    - Deployment process in each MS for suppying requisite data

## Reference:
- https://docs.microsoft.com/en-us/dotnet/architecture/microservices/architect-microservice-container-applications/distributed-data-management
- https://solace.com/blog/microservices-choreography-vs-orchestration/
- 