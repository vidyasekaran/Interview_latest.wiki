https://spring.io/projects/spring-boot
https://docs.spring.io/spring-boot/docs/2.1.8.RELEASE/reference/html/index.html
https://dzone.com/articles/the-springbootapplication-annotation-example-in-ja

**1. Spring boot and its features**

Spring Boot makes it easy to create stand-alone, production-grade Spring based Applications that you can "just run".

Features

a. Create Standalone Spring applications.

b. Embedded Tomcat,Jetty. 

c. Provide Opinionated 'starter' dependencies to simplify your build configuration.

d. Automatically configure Spring and 3rd party libraries whenever possible.

e. Provide production-ready features such as metrics, auditing, health checks. You can choose to manage and monitor your application by using HTTP endpoints or with JMX. The recommended way to enable the features is to add a dependency on the spring-boot-starter-actuator ‘Starter’.

https://docs.spring.io/spring-boot/docs/current/reference/html/production-ready-features.html

**Spring Boot lets you externalize** your configuration so that you can work with the same application code in different environments. You can use properties files, YAML files, environment variables, and command-line arguments to externalize configuration. Property values can be injected directly into your beans by using the @Value annotation, accessed through Spring’s Environment abstraction, or be bound to structured objects through **@ConfigurationProperties**.

a. Command line arg : java -jar app.jar --name="Spring").

@Component
public class MyBean {

    @Value("${name}")
    private String name;


b. If you don’t like application.properties as the configuration file name you can switch to another by specifying a spring.config.name environment property. You can also refer to an explicit location using the spring.config.location environment property (comma-separated list of directory locations, or file paths).

java -jar myproject.jar --spring.config.location=classpath:/default.properties,classpath:/override.properties

c. ConfigurationProperties to load configuration details

my:
   servers:
       - dev.bar.com
       - foo.bar.com

-----------------

@ConfigurationProperties(prefix="my")
public class Config {

    private List<String> servers = new ArrayList<String>();

    public List<String> getServers() {
        return this.servers;
    }
}


f. Absolutely no code generation and no requirement for XML configuration.


**2. Using the @SpringBootApplication Annotation**

@SpringBootApplication // same as @Configuration @EnableAutoConfiguration @ComponentScan

@Configuration - This annotation marks a class as a Configuration class for Java-based configuration. This is particularly important if you favor Java-based configuration over XML configuration. Allow to register extra beans in the context or import additional configuration classes.

@ComponentScan  - This annotation enables component-scanning so that the web controller classes and other components you create will be automatically discovered and registered as beans in Spring's Application Context. All the @Controller classes you write are discovered by this annotation.

@EnableAutoConfiguration -  This annotation enables the magical auto-configuration feature of Spring Boot, which can automatically configure a lot of stuff for you.  For example, if HSQLDB is on your classpath, and you have not manually configured any database connection beans, then Spring Boot auto-configures an in-memory database.

**3. How to reload my changes on Spring Boot without having to restart server?**
https://www.javainuse.com/spring/SpringBootInterviewQuestions

This can be achieved using DEV Tools. With this dependency any changes you save, the embedded tomcat will restart. Spring Boot has a Developer tools (DevTools) module which helps to improve the productivity of developers. One of the key challenge for the Java developers is to auto deploy the file changes to server and auto restart the server.

<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-devtools</artifactId>
  <optional>true</optional>
</dependency> 

**4. What is Actuator in Spring Boot?**

Spring boot actuator is one of the important feature in spring boot framework. Spring boot actuator helps you to access the current state of the running application in production environment. There are several metrics that has to be checked and monitored in the production environment. Even some external applications may be using those services to trigger the alert message to concerned person. Actuator module exposes set of REST endpoints that can be directly accessed as a HTTP URL to check the status.

<dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

In the application.properties file, we need to disable the security for actuator endpoints.
management.security.enabled = false

If you want to use the separate port number for accessing the Spring boot actutator endpoints add the management port number in application.properties file.

management.port = 9000

ENDPOINTS	USAGE
/metrics	To view the application metrics such as memory used, memory free, threads, classes, system uptime etc.
/env	To view the list of Environment variables used in the application.
/beans	To view the Spring beans and its types, scopes and dependency.
/health	To view the application health
/info	To view the information about the Spring Boot application.
/trace	To view the list of Traces of your Rest endpoints.