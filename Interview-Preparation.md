Idea of this page is have all interview related in one place.

1. MicroServices Patterns - https://github.com/vidyasekaran/Interview_latest/wiki/Microservices-pattern
2. 12 Factor Authentication
3. Spring Boot and Spring Cloud (https://spring.io/projects/spring-boot, https://spring.io/projects/spring-cloud-consul)
4. Java 8,9,10 etc
5. AWS
6. Docker, Kuberntetes

https://microservices.io/patterns/microservices.html


=============================
12 Factor Authentication

Backing service - no distinction between local sand remote service, should be able to attach and detract service at will.
Build, deploy,run - have separate stages.
Config - should externalize config spring cloud config helps.
Codebase - have single code base.
Dependencies - isolate dependencies.
Disposability- process to start and be killed gracefully.
Dev prod parity - maintain similar state of Dev prod env.
Process - Execute the app as one or more stateless processes.
Port binding - expose service via port binding.
Process model scale out via process model.
Log consider logs as event streams.
Admin process should be able to run adhocly.