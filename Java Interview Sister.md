2. What is JVM, JRE, and JDK?  JVM (Java Virtual Machine) executes Java bytecode on any platform. JRE (Java Runtime Environment) includes the JVM and standard libraries necessary to run Java programs. JDK (Java Development Kit) contains JRE and development tools like compilers and debuggers to develop Java applications. 
3. What is the difference between ' == ' and '.equals()' in Java? == is used to compare primitive data types or reference memory locations for objects. '.equals()' is a method used to compare the actual content of two objects, typically overridden in classes like String to perform value-based comparisons.
4. What is the difference between Overloading and Overriding? Method Overloading occurs when multiple methods have the same name but different parameters in the same class. Method Overriding happens when a subclass provides a specific implementation of a method declared in its parent class with the same signature
5. What is the use of the 'final' keyword? The 'final' keyword in Java is used to define constants, prevent method overriding, and prevent inheritance. A final variable cannot be changed, a final method cannot be overridden, and a final class cannot be extended.

6. What is multithreading in Java? Multithreading allows concurrent execution of two or more threads. Threads share the same memory but run independently. Java provides the Thread class and Runnable interface to create and manage threads.
7. what are the http versb most commnly used in rest and what does each one used for 
8. design a rest endpoint to retreive all users and a user by id, what's the ressource here
9. is rest stateful or stateless
10. what is a foreign key
11. design a schema where we have users , orders , and products , get all users who bought at least one product
12. What is the difference between **`HAVING`** and **`WHERE`**?**`WHERE`** filters records **before** they are grouped. **`HAVING`** filters records **after** they have been grouped (i.e., it filters the result of the `GROUP BY` clause).
13. what is a gitignore 
14. What does the **Single Responsibility Principle (SRP)** mean?It states that a class or module should have **only one reason to change**. This means it should have a single, well-defined job or responsibility.
15. Why should you avoid using **magic numbers** in your code? and what are magic strings
16. What's a **code smell**?A **code smell** is a surface indicator that suggests a deeper problem in the system of the code's design. It's not a bug, but it makes the code harder to maintain and evolve (e.g., long function, duplicated code).
17. What are **Unit Tests**?**Unit Tests** verify a single, isolated, and smallest piece of code (a "unit," usually a function or method) works as expected, independent of external systems.
18. Difference between a **Unit Test** and an **Integration Test**?**Unit Tests** test a component **in isolation** (mocking external dependencies). **Integration Tests** verify that **multiple components** or services (e.g., a service and a database) work correctly when connected together.
19. What is the **Triple A** pattern in testing?**AAA** stands for **Arrange, Act, Assert**. It's a standard structure for writing tests: **Arrange** (set up preconditions/inputs), **Act** (execute the code being tested), and **Assert** (verify the result is correct).
20. What is **Mocking** and what do we mock?**Mocking** is creating a fake version of an external object or dependency. We typically mock things that are **slow, unreliable, or outside the unit's control**, such as databases, external APIs, file systems, or time.
21. Why do we **mock**?We mock to ensure our unit test is **fast, deterministic, and isolated**. It guarantees the test result is solely based on the code unit under test, not on the behavior or state of an external dependency.
22. What's **code coverage**?**Code coverage** is a metric that measures the percentage of your production code that is executed when you run your test suite. A higher percentage suggests more code has been validated by tests.
23. What is a **Lambda Expression** and how does it relate to a **Functional Interface**?A **Lambda Expression** is a concise way to represent an **anonymous function** (a function without a name). It can only be used to provide the implementation for the single abstract method of a **Functional Interface** (an interface with exactly one abstract method, often marked with `@FunctionalInterface`).
24. Explain the difference between **`git merge`** and **`git rebase`**. Which one keeps a cleaner history?**`git merge`** combines the histories of two branches, creating a new **merge commit**. It preserves the original branch structure. **`git rebase`** moves or re-applies commits from one branch onto the latest commit of another, resulting in a **linear history**. **`git rebase`** is generally considered to keep a **cleaner, linear history**.
25. Have you used **Maven** or **Gradle**? Briefly explain their purpose.They are both **build automation tools** for Java projects. Their main purposes are: **Dependency Management** (downloading and managing required libraries) and **Project Building** (compiling source code, running tests, and packaging the application into a JAR or WAR
26. What is the difference between an **`ArrayList`** and a **`LinkedList`**?**`ArrayList`** uses a dynamic array and is better for **random access** (getting by index). **`LinkedList`** uses a doubly linked list and is better for **frequent insertions and deletions** (especially in the middle). 
27. When would you use a **`Set`** over a **`List`**?Use a **`Set`** when you need to store a collection of items where every element must be **unique**, and the order of elements is not critical (e.g., storing a list of unique user IDs). Use a **`List`** when duplicates are allowed and **insertion order** matters.
28. What is the difference between a **`HashMap`** and a **`Hashtable`**?**`HashMap`** is **not synchronized** (faster) and allows one `null` key and multiple `null` values. **`Hashtable`** is **synchronized** (thread-safe but slower) and **does not** allow any `null` keys or values.
29. How does a **`Map`** store data?A `Map` stores data as **key-value pairs**. Each **key** must be **unique**, and you use the key to retrieve the associated value.
30. What is a **`Stack`** and how does it work (what principle)?A **`Stack`** is a collection used for temporary storage and retrieval. It operates on the **LIFO (Last-In, First-Out)** principle, meaning the last element added is the first one to be removed.



- `final` on:

	- variables (constant reference)
	    
	- methods (cannot override)
	    
	- classes (cannot extend)
- OOP pillars
	- **Encapsulation** (private fields + getters/setters)
	    
	- **Inheritance** (`extends`)
	    
	- **Polymorphism** (overriding, dynamic dispatch)
	    
	- **Abstraction** (abstract classes, interfaces)
- **Composition vs inheritance** (prefer composition)
- `this` and `super`
- - `String`, `StringBuilder`, `StringBuffer` (difference)
    
- `Object` methods:
    
    - `toString()`
        
    - `equals()`
        
    - `hashCode()`
        
- `enum`
    
- `Wrapper` classes: `Integer`, `Long`, etc., **autoboxing / unboxing**
- - `List<String>`
    
- method generic: `public <T> T doSomething(T value)`
    
- wildcards: `List<? extends Number>` (just conceptually)
- - Checked vs unchecked exceptions
	- `try / catch / finally`
	    
	- `throw` vs `throws`
- - What is a lambda: `(x) -> x * 2`
    
- Common functional interfaces:
    
    - `Function`, `Consumer`, `Supplier`, `Predicate`
- ### Streams – ✅ MUST at high level

	- `stream()`, `filter`, `map`, `collect`
	    
	- `forEach`, `distinct`, `sorted`, `limit`, `skip`
	    
	- Difference between **intermediate** and **terminal** operations
### Basics – ✅ SHOULD

- What is a **thread**, `Runnable`
    
- Creating threads: `new Thread`, `ExecutorService`
    
- Concept of **race condition**, **synchronization**
    
- `synchronized` keyword (method / block)
    
- `volatile` (visibility, not atomicity)
    
- Very basic idea of `Future` / `CompletableFuture`

Build Tools – ✅ MUST
At least one:

- **Maven**:
    
    - `pom.xml`, dependencies, plugins
        
    - lifecycle basics: `clean`, `compile`, `test`, `package`
- ### Unit Testing – ✅ MUST

- **JUnit 5**:
    
    - `@Test`, `@BeforeEach`, `@AfterEach`
        
    - Assertions: `assertEquals`, `assertTrue`, etc.
        
- **Mockito** basics:
    
    - `@Mock`, `@InjectMocks`
        
    - `when(...).thenReturn(...)`
        
- Why unit tests are important

### HTTP & REST – ✅ MUST

- HTTP methods: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`
    
- Status codes:
    
    - 2xx (OK, CREATED, NO_CONTENT)
        
    - 4xx (BAD_REQUEST, UNAUTHORIZED, FORBIDDEN, NOT_FOUND)
        
    - 5xx (SERVER_ERROR)
- ### Web Concepts – SHOULD

	- MVC idea: Controller – Service – Repository/DAO
- Archectrue
- ### Spring Core – ✅ MUST

	- **Dependency Injection / IoC** (you already know this 😉)
	    
	- `@Component`, `@Service`, `@Repository`, `@Controller` / `@RestController`
	    
	- `@Autowired` (field, constructor injection, why constructor is better)
	    
	- `@Configuration`, `@Bean`
	    
	- Application properties (`application.properties` / `.yml`)
	    
	- Profiles (`@Profile`)
    

### Spring Boot – ✅ MUST
	
	- Starters (`spring-boot-starter-web`, `spring-boot-starter-data-jpa`, etc.)
	    
	- Auto-configuration concept
	    
	- How to start app (`main` with `SpringApplication.run`)
	    
	- Using `application.properties` to configure DB, port, etc.
    

### Spring Web (REST) – ✅ MUST
	
	- `@RestController`, `@RequestMapping`, `@GetMapping`, `@PostMapping`, etc.
	    
	- `@PathVariable`, `@RequestParam`, `@RequestBody`
	    
	- DTOs: why we often don’t expose entities directly
	    
	- Validation:
	    
	    - `@NotNull`, `@Size`, `@Email`, etc.
	        
	    - `@Valid` and `BindingResult` (or exception handling)
	        

### Spring Data JPA – ✅ MUST

	- `@Entity`, `@Id`, `@GeneratedValue`
	    
	- Repositories: `extends JpaRepository<YourEntity, Long>`
	    
	- Common methods: `findById`, `findAll`, `save`, `deleteById`
	    
	- Method naming: `findByEmail`, `findByStatusAndType`
	    
	- Simple relationships:
	    
	    - `@OneToMany`, `@ManyToOne`, `@OneToOne`, `@ManyToMany` (just basics)
	        
		- Fetch type: `EAGER` vs `LAZY` (conceptually)
	    
	- Transactions basics: `@Transactional`
    

### Spring Security – NICE TO HAVE

- Very high-level:
    
    - authentication vs authorization
        
    - filters, basic configuration

### SQL – ✅ MUST

- Basic queries:
    
    - `SELECT`, `INSERT`, `UPDATE`, `DELETE`
        
- `WHERE`, `ORDER BY`, `LIMIT`
    
- `INNER JOIN` (at least), concept of LEFT/RIGHT JOIN
    
- Simple aggregates: `COUNT`, `SUM`, `MAX`, `GROUP BY`
    
- Primary key, foreign key, unique key
    
- Index: what it is & why used
    
- ACID concept (just short explanation)

### Design Patterns – ✅ SHOULD

Know at least these with simple examples:

- Singleton
    
- Factory / Factory Method
    
- Builder
    
- Strategy
    
- Template Method
    
- Repository (in Spring Data you are using it already)

### Clean code & SOLID – SHOULD

- Meaning of each letter in **SOLID**
    
- DRY, KISS, YAGNI (high-level)

### Logging – SHOULD

- Using SLF4J + Logback or Log4j2
    
- Log levels: `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`

-types of tests : unit , uintegration ,e2e
- how GC works in short
 async await in java 


You should have answers (short & clear) ready for:

- Explain **OOP pillars** with examples.
    
- Difference between:
    
    - abstract class vs interface
        
    - `ArrayList` vs `LinkedList`
        
    - `HashMap` vs `TreeMap`
        
    - `==` vs `.equals`
        
- What is a **Singleton** and one problem with it?
    
- What is **dependency injection** and why is it useful?
    
- Explain `@Autowired`, `@Component`, `@Service`, `@Repository`.
    
- What is **REST**? What is an **idempotent** method?
    
- How do you design a simple CRUD in Spring Boot?
    
- Difference between **checked** and **unchecked** exceptions.
    
- What is `synchronized` and what problem does it solve?
    
- What is `Optional` in Java 8?
    
- What is the `equals` and `hashCode` contract?