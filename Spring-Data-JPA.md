Excerpts from Spring data jpa - Bharath Thippireddy

Spring Data for Cassandra: A Complete Example
https://medium.com/@aamine/spring-data-for-cassandra-a-complete-example-3c6f7f39fef9



downloaded postgres
https://www.enterprisedb.com/postgresql-tutorial-resources-training?cid=48

Spring data jpa reference
https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#reference

Many to many db table relationships

https://fmhelp.filemaker.com/help/18/fmp/en/index.html#page/FMP_Help/many-to-many-relationships.html


https://www.baeldung.com/the-persistence-layer-with-spring-data-jpa and https://www.javaguides.net/2018/11/spring-repository-annotation.html

As we discussed in an earlier article, the DAO layer usually consists of a lot of boilerplate code that can and should be simplified. The advantages of such a simplification are many: a decrease in the number of artifacts that we need to define and maintain, consistency of data access patterns and consistency of configuration.

1. As discussed, by implementing one of the Repository (JpaRepository<Foo, Long>) interfaces, the DAO will already have some basic CRUD methods (and queries) defined and implemented.

2. @EnableJpaRepositories(basePackages = "com.baeldung.spring.data.persistence.repository") 
public class PersistenceConfig { 
    ...
}

3. Spring boot dependencies

<dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-data-jpa</artifactId>
   <version>2.2.6.RELEASE</version>
</dependency>
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <version>1.4.200</version>
</dependency>

4. Define repository 

@Repository
interface UserRepository extends JpaRepository < User, Integer > {

}

5. Have domain object

@Entity
@Table
class User {

    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private int id;
    private String name


6. To save user in h2 db

 @Autowired
    private UserRepository userRepository;

    @Override
    public void saveUser(User user) {
        userRepository.save(user);
    }

7.  For license4j generator api below were the mappings used for domains

Customer ( 1 customer is mapped to many licenses)

@Id 
@GeneratedValue(generator= “UUID”) 
@GenericGenerator(name=“UUID”, strategy=“org.hibernate.id.UUIDGenerator”) 
@column(name=“CUSTOMER_ID”,updatable=false,nullable=false) 
Private UUID customerId;

@OneToMany(mappedBy = “customer”) 
Private List licenses;

———————————-

License

@manytoone(fetch= FetchType.LAZY,cascade= CascadeType.MERGE) 
@Joincolumn(name=“customer_id”) 
Private Customer customer;

@manyTomany(fetch= FetchType.LAZY,cascade= CascadeType.MERGE) 
@JoinTable(name=“LICENSE_FEATURE”’joinColumns=@JoinColumn(name=“LICENSE_ID”), inverseJoinColumns=@JoinColumn(name=“FEATURE_ID”)) 
Private Set mappedFeature = new HashSet();

———————————- feature

@manyTomany(mappedBy = “mappedfeatures”,cascade =CascadeType.MERGE) 
Private Set mappedLicense = new HashSet();

@manytoone(fetch= FetchType.LAZY,cascade= CascadeType.MERGE) 
@Joincolumn(name=“customer_id”) 
Private Product product;

—————————————-

Product

@OneToMany(mappedBy = “product”) 
Private Set Feature = new HashSet();

—————————- 

RESTful API Example with Spring Boot, Spring Data REST and MySQL
https://hellokoding.com/restful-api-example-with-spring-boot-spring-data-rest-and-mysql/ #https://spring.io/guides/gs/accessing-data-mysql/