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

7.

