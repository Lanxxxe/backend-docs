# Backend Engineering Introduction

## I. Foundational Concepts (The "Why" & "What")
Before diving into specific areas, it's crucial to define the core principles that guide all backend decisions.

- [CAP Theorem (Brewer's Theorem)](https://www.geeksforgeeks.org/system-design/brewers-cap-theorem/): Consistency, Availability, Partition Tolerance. You can only pick two in a distributed system.
- [ACID](https://www.geeksforgeeks.org/dbms/acid-properties-in-dbms/): Atomicity, Consistency, Isolation, Durability (Properties of database transactions).
- [BASE](https://aws.amazon.com/compare/the-difference-between-acid-and-base-database/): Basically Available, Soft state, Eventual consistency (The alternative to ACID for distributed systems).
- [Idempotency](https://dev.to/leapcell/understanding-idempotency-a-guide-to-reliable-system-design-18e3): The ability of an operation to be applied multiple times without changing the result beyond the first application (critical for APIs).
- [Statelessnes](https://medium.com/@cdxlabs.abhiram/securing-the-stateless-backend-identity-and-isolation-in-java-microservices-9006d3e0bb3f): Each request from a client contains all the information needed for the server to understand it, without relying on server-side session data.
- [Concurrency](https://medium.com/@hanxuyang0826/roadmap-to-backend-programming-master-concurrency-c05429cc056b): Handling multiple requests or tasks at the same time.
- [Parallelism](https://medium.com/@ebenjs/backend-important-concept-2-concurrency-threading-and-parallelism-explained-33b22da8c78f): Performing multiple tasks simultaneously.
- [Latency](https://dev.to/samjnr/understanding-latency-in-applications-a-guide-for-backend-developers-1d2a): The time it takes for a request to travel from source to destination.
- [Throughput](https://www.techtarget.com/searchnetworking/definition/throughput): The amount of data or number of operations a system can process in a given time.
- [SLA (Service Level Agreement)](https://www.ibm.com/think/topics/service-level-agreement): A formal agreement between a provider and a client about the expected uptime and performance.
- [SLI (Service Level Indicator)](https://www.atlassian.com/incident-management/kpis/sla-vs-slo-vs-sli): A specific metric used to measure performance (e.g., request latency, error rate).
- [SLO (Service Level Objective)](https://www.ibm.com/think/topics/service-level-objective): A target value or range for an SLI (e.g., 99.9% of requests will complete in under 200ms).

## II. API Design & Best Practices (The "Public Face")
This section covers how to build interfaces that are intuitive, consistent, and robust.

- REST (Representational State Transfer): An architectural style using HTTP methods and resource-based URLs.
- HTTP Methods (Verbs): GET, POST, PUT, PATCH, DELETE, OPTIONS, HEAD.
- HTTP Status Codes: 1xx (Informational), 2xx (Success), 3xx (Redirection), 4xx (Client Error), 5xx (Server Error).
- Resource Naming: Using nouns, not verbs, in URLs (e.g., /users/123 instead of /getUser?id=123).
- Request/Response Payloads: Structure of data sent and received (often JSON or XML).
- HATEOAS (Hypermedia as the Engine of Application State): A principle of REST where responses contain links to other related actions, making the API self-discoverable.
- API Versioning: Strategies for managing changes (e.g., URL path /v1/users, custom header, query parameter).
- OpenAPI / Swagger: A specification and toolset for describing, producing, consuming, and visualizing RESTful APIs.
- GraphQL: A query language for your API that allows clients to request exactly the data they need.
- gRPC (gRPC Remote Procedure Calls): A high-performance RPC framework using Protocol Buffers and HTTP/2.
- Webhooks: User-defined HTTP callbacks that are triggered by specific events.
- Pagination: Techniques for splitting large result sets into multiple responses (cursor-based, offset-based).
- Filtering, Sorting, and Searching: Standard query parameter patterns (e.g., ?status=active&sort=created_at:desc).
- API Gateway: A single entry point for all clients, handling routing, authentication, rate limiting, etc.
- Idempotency Keys: A unique token sent by a client to ensure that a request is processed only once.

## III. Security (The "Guard")
Protecting data and ensuring only the right people and systems have access.

- Authentication: Verifying who a user is (e.g., "Are you Alice?").
- Authorization: Verifying what a user is allowed to do (e.g., "Is Alice allowed to delete this record?").
- OAuth 2.0: An industry-standard protocol for authorization, allowing third-party applications limited access to user accounts.
- OpenID Connect (OIDC): An identity layer on top of OAuth 2.0 for authentication.
- JWT (JSON Web Token): A compact, URL-safe token for securely transmitting information between parties as a JSON object.
- API Keys: A simple, single token for identifying a calling project or application.
- RBAC (Role-Based Access Control): Granting permissions based on a user's role within an organization.
- ABAC (Attribute-Based Access Control): Granting permissions based on a combination of user, resource, and environmental attributes (more dynamic than RBAC).
- TLS/SSL (Transport Layer Security / Secure Sockets Layer): Protocols for encrypting communication between client and server (HTTPS).
- CORS (Cross-Origin Resource Sharing): A mechanism that allows restricted resources on a web page to be requested from another domain.
- Encryption at Rest & in Transit: Protecting data when it's stored on disk and when it's moving across a network.
- Hashing vs. Encryption: One-way functions (for passwords) vs. two-way functions (for reversible data).
- SQL Injection: A code injection technique used to attack data-driven applications.
- XSS (Cross-Site Scripting): A vulnerability that allows attackers to inject malicious scripts into web pages viewed by other users.
- CSRF (Cross-Site Request Forgery): An attack that forces an end user to execute unwanted actions on a web application in which they're currently authenticated.
- Rate Limiting / Throttling: Controlling the rate of requests sent to a service to prevent abuse and ensure fair usage.
- Secret Management: Securely storing and accessing API keys, database passwords, and other sensitive configuration.

## IV. Architecture & System Design (The "Blueprint")
How to structure your code and services to build a cohesive, maintainable system.

- Monolithic Architecture: A single, unified codebase for all application components.
- Microservices Architecture: An architectural style that structures an application as a collection of small, independent, and loosely coupled services.
- Service-Oriented Architecture (SOA): An architectural pattern in which application components provide services to other components via a communications protocol, typically over a network.
- Event-Driven Architecture (EDA): Using events to trigger and communicate between decoupled services.
- Message Queues: A form of asynchronous service-to-service communication (e.g., RabbitMQ, Apache Kafka, Amazon SQS).
- Publisher/Subscriber (Pub/Sub): A messaging pattern where senders (publishers) don't send messages directly to specific receivers (subscribers), but instead categorize messages into classes.
- Caching: Storing frequently accessed data in a fast, temporary storage layer to reduce latency and load on primary databases (e.g., Redis, Memcached, CDN).
- Database Sharding: A horizontal partitioning technique that splits a large database into smaller, faster, more easily managed parts called shards.
- Database Replication: Copying data from one database server to another to improve availability, fault-tolerance, or read performance.
- Load Balancing: Distributing network traffic across multiple servers to ensure no single server becomes overloaded.
- Reverse Proxy: A server that sits in front of web servers and forwards client requests to those web servers (e.g., Nginx, HAProxy).
- Content Delivery Network (CDN): A geographically distributed network of proxy servers and their data centers to serve content to users with high availability and high performance.
- Three-Tier Architecture: Presentation tier (UI), Logic tier (backend), and Data tier (database).
- Hexagonal Architecture (Ports & Adapters): An architectural pattern that aims to create loosely coupled application components that can be easily connected to their software environment by means of ports and adapters.
- Clean Architecture: A philosophy that separates software into concentric circles, with the innermost circle being the most abstract and representing the business rules.
- CQRS (Command Query Responsibility Segregation): Separating the operations that read data (queries) from the operations that write/update data (commands).

## V. Scalability & Performance (The "Power")
Techniques and patterns for handling growth and maintaining speed.

- Horizontal Scaling (Scaling Out): Adding more machines or nodes to your resource pool.
- Vertical Scaling (Scaling Up): Adding more power (CPU, RAM) to an existing machine.
- Auto-scaling: Automatically adjusting the number of computational resources based on real-time demand.
- Database Indexing: A data structure technique to quickly locate and access the data in a database.
- N+1 Query Problem: An inefficient data access pattern where an application makes one query to get a list of items, and then an additional query for each item in the list.
- Connection Pooling: A technique of creating and managing a pool of database connections that can be reused by multiple clients.
- Read Replicas: A copy of a primary database that is used for read-only operations to offload traffic.
- Database Denormalization: Intentionally adding redundant data to a database to improve read performance (opposite of normalization).
- Asynchronous Processing: Offloading long-running tasks to a background process or queue so that the main application can respond quickly.
- Batch Processing: Processing high-volume data in batches over a period (e.g., end-of-day payroll).
- Stream Processing: Processing data continuously as it is generated (e.g., real-time fraud detection).
- CDN (already listed, but key for performance): Caching static assets closer to users.
- Circuit Breaker Pattern: A design pattern used to detect failures and prevent the application from repeatedly trying an operation that's likely to fail.
- Bulkhead Pattern: Isolating elements of an application into pools so that if one fails, the others will continue to function.

VI. Data Management & Storage (The "Memory")
How we store, retrieve, and manage the lifeblood of the application.

- SQL Databases (Relational): Organize data into tables with rows and columns, linked by relationships (e.g., PostgreSQL, MySQL, SQL Server).
- NoSQL Databases: A broad category of non-relational databases (e.g., MongoDB, Cassandra, Redis, Elasticsearch).
- Document Databases: Store data in flexible, JSON-like documents (e.g., MongoDB, Couchbase).
- Key-Value Stores: Simple, high-performance stores for associative arrays (e.g., Redis, DynamoDB).
- Wide-Column Stores: Use tables, rows, and columns, but the names and format of columns can vary from row to row (e.g., Cassandra, HBase).
- Graph Databases: Use graph structures with nodes, edges, and properties to represent and store data (e.g., Neo4j).
- Data Warehousing: A system used for reporting and data analysis, considered a core component of business intelligence. (e.g., Snowflake, BigQuery, Redshift).
- Data Lake: A centralized repository that allows you to store all your structured and unstructured data at any scale.
- ETL (Extract, Transform, Load): The process of moving data from a source, transforming it, and loading it into a target database or data warehouse.
- ORM (Object-Relational Mapper): A technique that lets you query and manipulate data from a database using an object-oriented paradigm in your programming language (e.g., Hibernate for Java, SQLAlchemy for Python, Entity Framework for .NET).
- Database Migration (Schema Migration): A controlled, versioned way to manage and apply changes to your database schema.

VII. DevOps & Infrastructure (The "Foundation")
The practices that bridge development and operations for reliable software delivery.

- CI/CD (Continuous Integration / Continuous Delivery): Automating the building, testing, and deployment of applications.
- Continuous Integration: Regularly merging code changes into a central repository, followed by automated builds and tests.
- Continuous Delivery: An extension of CI where software can be released to production at any time.
- Continuous Deployment: An extension of CD where every change that passes all stages of the pipeline is released automatically to production.
- Infrastructure as Code (IaC): Managing and provisioning infrastructure through machine-readable definition files, rather than physical hardware configuration or interactive configuration tools (e.g., Terraform, AWS CloudFormation).
- Containerization: Packaging software into standardized units (containers) that include everything needed to run (e.g., Docker).
- Container Orchestration: Automating the deployment, management, scaling, and networking of containers (e.g., Kubernetes, Docker Swarm, Amazon ECS).
- Virtualization: Creating a virtual version of something, including virtual computer hardware platforms, storage devices, and computer network resources.
- Monitoring: Collecting and visualizing metrics to understand the health and performance of your system (e.g., Prometheus, Grafana, Datadog).
- Logging: Recording events and errors from your applications and infrastructure (e.g., ELK Stack - Elasticsearch, Logstash, Kibana; Splunk).
- Distributed Tracing: Tracking a single request as it travels through multiple services in a distributed system (e.g., Jaeger, Zipkin).
- Observability: A broader concept than monitoring, referring to the ability to understand the internal state of a system by examining its outputs (logs, metrics, traces).
- Blue/Green Deployment: A technique that reduces downtime and risk by running two identical production environments.
- Canary Deployment: A technique of rolling out a new version to a small subset of users before a full rollout.