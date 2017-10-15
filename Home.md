# Spring
Notes from reading [docs](https://docs.spring.io/spring/docs/5.0.1.BUILD-SNAPSHOT/spring-framework-reference/index.html)

At its core, Spring is an IoC/DI container. It supports AOP as well.

## Beans
In Spring, the objects that form the backbone of your application and that are managed by the Spring IoC container are called `beans`.

## ApplicationContext
ApplicationContext Interface represents the Spring's IoC container and is responsible for instantiating, configuring, and assembling `Beans`.

Use the `ApplicationContect.getBean()` to get an instance of a Bean

```java
// retrieve configured instance
PetStoreService service = context.getBean("petStore", PetStoreService.class);
```

## Configuration MetaData
Spring used Configuration MetaData to create beans. This can be provided in XML or using Java annotations.
For details on Java Configuration, look for @Configuration, @Bean, @Import and @DependsOn annotations.
Java configuration typically uses @Bean annotated methods within a @Configuration class.

Ways of defining a bean
 - In a class annotated with @configuration, create methods that return an object and annotate that with @bean - that returned bean is now part of the registered components
 - Mark a class with @component

## Using `@Bean` annotation

By default, configuration classes use a @Bean method’s name as the name of the resulting bean. This functionality can be overridden, however, with the name attribute.
```java
@Configuration
public class AppConfig {
        @Bean(name = "myFoo")
        public Foo foo() {
                return new Foo();
        }
}
```

## Using the `@Configuration` annotation
`@Configuration` is a class-level annotation indicating that an object is a source of bean definitions. @Configuration classes declare `beans` via public @Bean annotated methods.

## Bean Scope
Bean scopes can be defined using the `@Scope` annotation. Predefined scopes are 
- Singleton: (Default) Scopes a single bean definition to a single object instance per Spring IoC container.
- Prototype: Scopes a single bean definition to any number of object instances. 
- Request: Scopes a single bean definition to the lifecycle of a single HTTP request; that is, each HTTP request has its own instance of a bean created off the back of a single bean definition. Only valid in the context of a web-aware Spring ApplicationContext.
- session: 
- application: 

## Types of ApplicationContext

`AnnotationConfigApplicationContext` Can be used with 
* Passing `@Configuration` or `@Component` annotated class to the constructor
* call the `register()` method and `refresh()`
* call the `scan()` and then `refresh()`

```java
AnnotationConfigApplicationContext ctx = new AnnotationConfigApplicationContext(ApplicationConfig.class, Component1.class, Component2.class);
```
OR

```java
AnnotationConfigApplicationContext ctx = new AnnotationConfigApplicationContext();
ctx.scan("com.chiramattel.study");
ctx.refresh();
```

## Bean life-cycle
Any class defined witht the `@Bean` annotatin can have methods annotated with `@PostConstruct` or `@PreDestroy` to participate in lifecycle.
The following is also possible:
```java
@Bean(initMethod = "init")
public Foo foo() {
        return new Foo();
}
```
```java
@Bean(destroyMethod = "cleanup")
public Bar bar() {
        return new Bar();
}
```

A bean can also implement any `org.springframework.beans.factory.Aware` derived interfaces to be notified by Spring container of a particular framework object through a callback-style method. 

## Environment abstraction
The `Environment` is an abstraction integrated in the container that models two key aspects of the application environment: `profiles` and `properties`.

## Profile
A `profile` is a named, logical group of bean definitions to be registered with the container only if the given profile is active. 

```java
@Configuration
public class AppConfig {

        @Bean("dataSource")
        @Profile("development")
        public DataSource standaloneDataSource() {
                return new EmbeddedDatabaseBuilder()
                        .setType(EmbeddedDatabaseType.HSQL)
                        .addScript("classpath:com/bank/config/sql/schema.sql")
                        .addScript("classpath:com/bank/config/sql/test-data.sql")
                        .build();
        }

        @Bean("dataSource")
        @Profile("production")
        public DataSource jndiDataSource() throws Exception {
                Context ctx = new InitialContext();
                return (DataSource) ctx.lookup("java:comp/env/jdbc/datasource");
        }
}
```

Activating a profile:
```java
AnnotationConfigApplicationContext ctx = new AnnotationConfigApplicationContext();
ctx.getEnvironment().setActiveProfiles("development");
```
Also through:
```
-Dspring.profiles.active="profile1,profile2"
```

### Properties
`Properties` play an important role in almost all applications, and may originate from a variety of sources: 
- properties files, 
- JVM system properties, 
- system environment variables, 
- JNDI, 

```java
ApplicationContext ctx = new GenericApplicationContext();
Environment env = ctx.getEnvironment();
boolean containsFoo = env.containsProperty("foo");
```
To answer this question about 'foo', the Environment object performs a search over a set of `PropertySource` objects. A PropertySource is a simple abstraction over any source of key-value pairs, and Spring’s StandardEnvironment is configured with two PropertySource objects:
- one representing the set of JVM system properties (a la System.getProperties()) 
- and one representing the set of system environment variables (a la System.getenv()).

To add a new `PropertySource`:
```java
ConfigurableApplicationContext ctx = new GenericApplicationContext();
MutablePropertySources sources = ctx.getEnvironment().getPropertySources();
sources.addFirst(new MyPropertySource());
```

### Place holder resolution using `${…​}`
Place holder resolution can happen for strings with this syntax; `${…​}`.

## Event notification. Pub-sub
Event handling in the ApplicationContext is provided through the `ApplicationEvent` class and `ApplicationListener` interface. If a bean that implements the `ApplicationListener` interface is deployed into the context, every time an `ApplicationEvent` gets published to the ApplicationContext, that bean is notified. Essentially, this is the standard Observer design pattern.

Example of custom event `BlackListEvent`:
```java
// Defining the Event object
public class BlackListEvent extends ApplicationEvent {

        private final String address;
        private final String test;

        public BlackListEvent(Object source, String address, String test) {
                super(source);
                this.address = address;
                this.test = test;
        }

        // accessor and other methods...
}
```
This is how the event is published - `ApplicationEventPublisherAware`.

```java
public class EmailService implements ApplicationEventPublisherAware {

        private List<String> blackList;
        private ApplicationEventPublisher publisher;

        public void setBlackList(List<String> blackList) {
                this.blackList = blackList;
        }

        public void setApplicationEventPublisher(ApplicationEventPublisher publisher) {
                this.publisher = publisher;
        }

        public void sendEmail(String address, String text) {
                if (blackList.contains(address)) {
                        BlackListEvent event = new BlackListEvent(this, address, text);
                        publisher.publishEvent(event);
                        return;
                }
                // send email...
        }
}
```

This is how to listen to the event:
```java
public class BlackListNotifier implements ApplicationListener<BlackListEvent> {

        private String notificationAddress;

        public void setNotificationAddress(String notificationAddress) {
                this.notificationAddress = notificationAddress;
        }

        public void onApplicationEvent(BlackListEvent event) {
                // notify appropriate parties via notificationAddress...
        }
}
```

### Annotation-based Event Listeners
Above listener can we written as follows using `@EventListener`:
```java
public class BlackListNotifier {

        private String notificationAddress;

        public void setNotificationAddress(String notificationAddress) {
                this.notificationAddress = notificationAddress;
        }

        @EventListener
        public void processBlackListEvent(BlackListEvent event) {
                // notify appropriate parties via notificationAddress...
        }
}
```

### Asynchronous Listeners
If you want a particular listener to process events asynchronously, simply reuse the regular `@Async` support:
```java
@EventListener
@Async
public void processBlackListEvent(BlackListEvent event) {
        // BlackListEvent is processed in a separate thread
}
```

## Resources
Spring’s Resource interface is meant to be a more capable interface for abstracting access to low-level resources.
```java
Resource template = ctx.getResource("file:///some/resource/path/myTemplate.txt");
```

## Validation, Data Binding, and Type Conversion
