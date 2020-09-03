https://spring.io/projects/spring-boot
https://docs.spring.io/spring-boot/docs/2.1.8.RELEASE/reference/html/index.html
https://dzone.com/articles/the-springbootapplication-annotation-example-in-ja

1. Spring boot and its features

Spring Boot makes it easy to create stand-alone, production-grade Spring based Applications that you can "just run".

Features

a. Create Standalone Spring applications.

b. Embedded Tomcat,Jetty. 

c. Provide Opinionated 'starter' dependencies to simplify your build configuration.

d. Automatically configure Spring and 3rd party libraries whenever possible.

e. Provide production-ready features such as metrics, auditing, health checks. You can choose to manage and monitor your application by using HTTP endpoints or with JMX. The recommended way to enable the features is to add a dependency on the spring-boot-starter-actuator ‘Starter’.

https://docs.spring.io/spring-boot/docs/current/reference/html/production-ready-features.html

Spring Boot lets you externalize your configuration so that you can work with the same application code in different environments. You can use properties files, YAML files, environment variables, and command-line arguments to externalize configuration. Property values can be injected directly into your beans by using the @Value annotation, accessed through Spring’s Environment abstraction, or be bound to structured objects through @ConfigurationProperties.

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


2. Using the @SpringBootApplication Annotation

@SpringBootApplication // same as @Configuration @EnableAutoConfiguration @ComponentScan

@Configuration - This annotation marks a class as a Configuration class for Java-based configuration. This is particularly important if you favor Java-based configuration over XML configuration. Allow to register extra beans in the context or import additional configuration classes.

@ComponentScan  - This annotation enables component-scanning so that the web controller classes and other components you create will be automatically discovered and registered as beans in Spring's Application Context. All the @Controller classes you write are discovered by this annotation.

@EnableAutoConfiguration -  This annotation enables the magical auto-configuration feature of Spring Boot, which can automatically configure a lot of stuff for you.  For example, if HSQLDB is on your classpath, and you have not manually configured any database connection beans, then Spring Boot auto-configures an in-memory database.

