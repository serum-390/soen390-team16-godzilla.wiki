
This page contains guides and how-to's for working on the Spring WebFlux backend
of the Godzilla ERP system.


# Spring

This doc will not describe every detail of how the Spring framework functions,
but it will go over the basics and fundamental feature(s) of Java Spring.

## Inversion of Control (IoC), Dependency Injection (DI), and Beans

<https://docs.spring.io/spring-framework/docs/3.2.x/spring-framework-reference/html/beans.html>

These 3 concepts are fundamental to Spring, and used in all Spring stacks
(including Spring WebFlux and Spring MVC):

1. Inversion of Control (IoC)
2. Dependency Injection (DI)
3. Beans

The 3 concepts are related. Check out the above link, section 5.1 Introduction
(mainly the introduction gives a nice overview, we are not using most of the
other stuff mentioned in the rest of the sections).

***NOTE: The link above explains details about the inner workings of Spring, but
most of those features we are not configuring ourselves. Spring Boot gives us
default configuration for most of the features described in that Spring doc. It
is mainly the introduction section that is useful for understanding IoC, DI, and
Beans***

### Beans

<https://www.tutorialspoint.com/spring/spring_bean_definition.htm>

Beans are the core parts of your application. The Spring IoC container manages
the entire lifecycle of beans. The only thing we do is define beans for the
container to manage. Beans are regular Java objects. The thing that makes them
beans is that they are managed by Spring, rather than by us. Beans have
*dependencies* - other beans that they work with to deliver some functionality.

Many of the Spring annotations will result in a bean being created:

- `@Component` annotating a class.
- `@Configuration` annotating a class.
- `@Bean` annotating a method in an `@Configuration` annotated class
- `@Repository`
- `@Service`
- many more...

### Inversion of Control and Dependency Injection

In a normal program, our "bean" would define its dependencies (the classes it
works with) and it would control how those dependencies get connected to it, for
example our bean might instantiate its own dependency, or it might retrieve a
dependency from somewhere else in the code.

With Inversion of Control, the Bean simply declares the need for a dependency
and the actual instance that gets connected to the bean is controlled by Spring.
The Spring IoC container *injects* the bean instance as needed into classes that
depend on that bean.


# How to define a REST API in WebFlux

## Using functional endpoints

Functional endpoints are unique to WebFlux. The Spring MVC way of doing endpoints
(with Controller classes) is also doable in Spring WebFlux.

Steps:

1. Define a request handler(s)
2. Define a router

### Handlers

Every API needs a handler function that accepts a request object and returns a
response object in the form of a `Mono` or `Flux`.

For example:

```java
// godzilla/src/main/java/ca/serum390/godzilla/api/handlers/SalesHandler.java

@Component
public class SalesHandler {

    private SalesHandler() {}

    public Mono<ServerResponse> demoSales(ServerRequest request) {
        return ok().contentType(MediaType.APPLICATION_JSON)
                   .bodyValue(buildDemoSalesList());
    }

    private static Map<Object, Object> buildDemoSalesList() {
        return map().with("message", "Success. Here are your sales orders")
                    .with("sales", Stream
                        .iterate(1, i -> i <= 50, i -> i + 1)
                        .map(val -> map()
                            .with("id", val)
                            .with("vendorName", "Vendor-" + val)
                            .with("vendorAddress", "????")
                            .with("vendorPhone", "123-456-7890")
                            .with("salesOrders", List.of()))
                        .collect(Collectors.toList()));
    }
}
```

#### Mono

This is a "stream" (with a similar API to Flux or Java Streams), that only emits
a single object. If you have used Promises in JavaScript, this is quite similar;
you can consider it to represent a return value that has yet to be computed -
when the Mono emits its object, the client will receive their return value.

#### Flux

Flux is a stream that emits multiple objects.

### Routers

The methods defined in handlers are not connected to any URL (route). To attach
a route to a handler function, we use a router object.

For example:

```java
@Configuration
public class GoodsRouter {

    @Bean
    public RouterFunction<ServerResponse> goodsRoute(GoodsHandler goodsHandler) {
        final String ID = "/{id}";
        return RouterFunctions.route()
                              .path("/goods/", builder -> builder
                                  .GET("/", goodsHandler::all)
                                  .POST("/", goodsHandler::create)
                                  .GET(ID, goodsHandler::get)
                                  .PUT(ID, goodsHandler::update)
                                  .DELETE(ID, goodsHandler::delete))
                              .build();
    }
}
```


# Data Access

## Using Repository

The Repository pattern let's you create an object that accesses the database,
but that can be used like a collection. So basically, it is a Data Access Object
(DAO), that provides collection-like methods (e.g.: insert, remove, find, etc.)

You can define a repository interface by extending one of the Repository
interfaces provided by Spring.

For example:

```java
@Repository
public interface GoodsRepository extends ReactiveCrudRepository<Good, UUID> {

    /**
     * This is how you do a custom query on the repository.
     */
    @Modifying
    @Query("UPDATE goods SET name = $1, description = $2 WHERE id = $3")
    Mono<Integer> update(String name, String description, UUID id);
}
```

The interesting thing about interfaces like `ReactiveCrudRepository` is that you
do not need to provide definitions for many of the methods. The example above
inherits methods from the base interface. These methods will be defined by
Spring - we can use `GoodsRepository` without implementing its methods in a
concrete class.

For more complex queries, we will have to provide our own implementation, but
for basic CRUD, the automatically provided methods should work.
