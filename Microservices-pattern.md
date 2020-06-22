Few Patterns used in our project
https://microservices.io/patterns/microservices.html

We used Spring Cloud which helps develop app which is cloud ready.

What is Microservices? ( https://microservices.io/)

Microservices - also known as the microservice architecture - is an architectural style that structures an application as a collection of services that are

a) Loosely coupled
b) Highly maintainable and testable
c) Independently deployable
d) Organized around business capabilities
e) Owned by a small team

The microservice architecture enables the rapid, frequent and reliable delivery of large, complex applications. 
It also enables an organization to evolve its technology stack.


Pattern: Microservice Architecture (Application architecture patterns)

Problem: What’s the application’s deployment architecture?

Solution: Define an architecture that structures the application as a set of loosely coupled, collaborating services.  

Each service is:

a. Highly maintainable and testable - enables rapid and frequent development and deployment.

b. Loosely coupled with other services - enables a team to work independently the majority of time on their service(s) without being impacted by changes to other services and without affecting other services

c. Independently deployable - enables a team to deploy their service without having to coordinate with other teams
Capable of being developed by a small team - essential for high productivity by avoiding the high communication head of large teams.

d. Services communicate using either synchronous protocols such as HTTP/REST or asynchronous protocols such as AMQP. 

Services can be developed and deployed independently of one another. Each service has its own database in order to be decoupled from other services. Data consistency between services is maintained using the Saga pattern.

For this Microservice application to function we need many components which are descried as patterns which are:

1.Service Discovery (consul,eureka). (discovery)
2.API Gateway (Zuul) ( Communication)
3.Access Token (JWT Token handled in Zuul gateway)
4.Circuit Breaker (Hystrix)
5.Externalized configuration 
6.Exception tracking @Controller Advice AOP)
7.Log aggregation (@Controller Advice AOP used,logback, spring cloud slueth (provide traceid,spanid)
8.Health Check API (Spring Boot Actuator)
9.Decompose by business capability
10.Database per service
11.Multiple service instances per host

1. Service Discovery (consul). (discovery)
https://www.nginx.com/blog/service-discovery-in-a-microservices-architecture/

problem :  How does the client of a service-the API gateway or another service-discover the location of a service instance?

Solution : When making a request to a service, the client makes a request via a router (a.k.a load balancer) that runs at a well known location. The router queries a service registry, which might be built into the router, and forwards the request to an available service instance.


2. Access Token (JWT Token handled in Zuul gateway)

Problem: How to communicate the identity of the requestor to the services that handle the request?

Solution : The API Gateway authenticates the request and passes an access token (e.g. JSON Web Token) that securely identifies the requestor in each request to the services. A service can include the access token in requests it makes to other services.

3. Pattern: API Gateway (Zuul) ( Communication)
https://dzone.com/articles/how-to-build-an-api-gateway-with-netflix-zuul-spri

Problem: How do the clients of a Microservices-based application access the individual services?

Solution: Implement an API gateway that is the single entry point for all clients. The API gateway handles requests in one of two ways. Some requests are simply proxied/routed to the appropriate service. It handles other requests by fanning out to multiple services.

4. Pattern: Circuit Breaker (Hystrix) 
https://dzone.com/articles/circuit-breaker-design-pattern-using-netflix-hystr

Netflix Hystrix allows us to introduce fault tolerance and latency tolerance by isolating failure and by preventing them from cascading into the other part of the system building a more robust distributed application. Netflix also provides a feature to monitor all of the services within the distributed application boundary.


Problem : How to prevent a network or service failure from cascading to other services?

Solution:  A service client should invoke a remote service via a proxy that functions in a similar fashion to an electrical circuit breaker. When the number of consecutive failures crosses a threshold, the circuit breaker trips, and for the duration of a timeout period all attempts to invoke the remote service will fail immediately. After the timeout expires the circuit breaker allows a limited number of test requests to pass through. If those requests succeed the circuit breaker resumes normal operation. Otherwise, if there is a failure the timeout period begins again.

5. Pattern: Decompose by business capability

Problem : How to decompose an application into services?

Solution : Define services corresponding to business capabilities. A business capability is a concept from business architecture modeling. It is something that a business does in order to generate value. A business capability often corresponds to a business object.

e.g.

6. Pattern: Log aggregation (@Controller Advice AOP used, logback, spring cloud slueth (provide traceid,spanid).

Problem: How to understand the behavior of an application and troubleshoot problems?

Solution: Use a centralized logging service that aggregates logs from each service instance. The users can search and analyze the logs. They can configure alerts that are triggered when certain messages appear in the logs.

Order Management is responsible for orders
Customer Management is responsible for customers

7. Pattern: Exception tracking @Controller Advice AOP )

Problem : How to understand the behavior of an application and troubleshoot problems?
Solution : Report all exceptions to a centralized exception tracking service that aggregates and tracks exceptions and notifies developers.

8. Pattern: Health Check API (Spring Boot Actuator)

Problem :  How to detect that a running service instance is unable to handle requests?
Solution : A service has an health check API endpoint (e.g. HTTP /health) that returns the health of the service. The API endpoint handler performs various checks, such as the status of the connections to the infrastructure services used by the service instance the status of the host, e.g. disk space,application specific logic.

9. Pattern: Externalized configuration 

Problem: How to enable a service to run in multiple environments without modification?
Solution: Externalize all application configuration including the database credentials and network location. On startup, a service reads the configuration from an external source, e.g. OS environment variables, etc.

10. Pattern: Microservice chassis

Problem: When creating a microservice you must handle cross-cutting concerns such as externalized configuration, logging, health checks, metrics, service registration and discovery, circuit breakers. There are also cross-cutting concerns that are specific to the technologies that the microservices uses.

Solution :  Build your microservices using a microservice chassis framework, which handles cross-cutting concerns

Examples of microservice chassis frameworks:
Java: Spring Boot and Spring Cloud

11. Pattern: Multiple service instances per host

Problem: How are services packaged and deployed?
Solution : Run multiple instances of different services on a host (Physical or Virtual machine).

There are various ways of deploying a service instance on a shared host including:
Deploy each service instance as a JVM process. For example, a Tomcat or Jetty instances per service instance.
Deploy multiple service instances in the same JVM. For example, as web applications or OSGI bundles.

12. Pattern: Database per service

Problem: What’s the database architecture in a microservices application?
Solution : Keep each microservice’s persistent data private to that service and accessible only via its API. A service’s transactions only involve its database.
