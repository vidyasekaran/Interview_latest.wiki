Interview questions asked in Emphasis

. Table of Content in Software Architecture Diagram
   My answer

   1. Overall Architectural Diagram having different components, external systems, repository etc
   2. Deployment Diagrams

. Different Architecture explain - layered, mvc arch, pipes and filters (where will you use it spring integration)

. difference between class associate, aggregation and composition with examples.

. Microservices architecture patterns explain in detail with example as to why and need to use - service discovery, registration, circuit breaker, api gateway, cloud config.

. explain backing service.

. 12 factor explain - is it microservice practise or cloud practise its cloud

. what is distributed tracing?

. What is 4+1 view 

. Different UML diagrams used class diagram, sequence diagrams, deployment diagrams

. Technique used to develop extensible system (interface based design/abstract), 

. What is Single Responsibility principle and usage

. Difference between Kafka and other messaging system

. When will you go for mongodb over oracle rdbms.

. you have oracle and it has got ability to scale as you can add RAC's , how do mongo db support this for scalablity and fault tolerantance?

. DB Table level slow how do u troubleshoot and how u fix it? query optimization, indexing, partitioning, sharing, sql query plan, materilized views. 

. SQL Injection and how do u stop it

. Authentication using JWT token - 3 parts, sha256 for encoding

. how u exchange data securely - encrypt - then tell method to enrypt/decrypt method - public and private keys (encrypt using private key and use public key to decrypt).

. how do u ensure system scalability at process level - horizontal and vertical scaling - i explained auto scaling (kubernetes)

. how do u go about troubleshooting a figure out bottleneck in micro service arch.

. security penetration testing?

============================================================================

https://sourcemaking.com/design_patterns/strategy

Explain strategy pattern

Create object without new

Strangler pattern

How lambda works internally in jvm 

Springboot https setup

Thought process behind legacy to micro services

Cloudnative explain

Explain Kubernetes architecture

Java8 features 

12 factor authentication

Dependency injection and ioc explain

How relationship is injected in spring dependency injection

How do u invoke micro services from one pod to another - Zulu gateway, service 
discovery and registration explained.

Logging and monitoring in micro services


Infosys

1.Runtime polymorphism without interface or abstract class
2.AWS questions like what do u store in S3, NoSQL DB vs RDBMS, irctc which sql or nosql u will use?
3.Route53,
4. how do i host a static website in AWS?
5. I want my site in my laptop to be registered in go daddy and i want public to access my site? what you do and how the flow goes here?
6. Factory pattern, strategy pattern explained.

when do u suggest using monolithic vs microservice.


Standard Charted

Perkin Elmer's overall architecture. Rabbitmq - api gateway, hystrix, eureka.

How many microservices and how they communicate? Rest

Elk architecture and how logs are published in queue and how it is pulled and processed by log back.

Tell some annotations in spring
@springbootapplication,
@Autowired
@Bean
@service
@component

@Qualifier- 

In our application, we have two beans of Person type: Student and Manager. We use the @Qualifier annotation to distinguish between them.
http://zetcode.com/springboot/qualifier/

public interface Person {

    String info();
}

@Component
@Qualifier("student")
public class Student implements Person {

@Component
@Qualifier("manager")
public class Manager implements Person {

When 2 different types of bean are available @Qualifier help to load the specific bean. Here student is instantiated instead of manager.

@Autowired
@Qualifier("student")
private Person p1;
