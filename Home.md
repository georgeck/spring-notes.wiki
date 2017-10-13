# Spring
Notes from reading [docs](https://docs.spring.io/spring/docs/5.0.1.BUILD-SNAPSHOT/spring-framework-reference/index.html)

Spring is an IoC/DI container

## Beans
In Spring, the objects that form the backbone of your application and that are managed by the Spring IoC container are called `beans`.

## ApplicationContext
ApplicationContext Interface represents the Spring's IoC container and is responsible for instantiating, configuring, and assembling Beans.

Use the `ApplicationContect.getBean()` to get an instance of a Bean

```java
// retrieve configured instance
PetStoreService service = context.getBean("petStore", PetStoreService.class);
```

## Configuration MetaData
Spring used Configuration MetaData to create beans. This can be provided in XML or using Java.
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
`@Configuration` is a class-level annotation indicating that an object is a source of bean definitions. @Configuration classes declare beans via public @Bean annotated methods.

## Bean Scope
Predefined scopes are 
- Singleton
- Prototype 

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
