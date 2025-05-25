This guide covers advanced modeling techniques in OpenAPI with practical implementation details for Spring Boot applications, including package structures, annotations, and code generation configurations.

* Generate Java classes using OpenAPI Generator.
* Model inheritance and composition in OpenAPI.
* Share models across Maven modules in a Monorepo.
* Resolve common pitfalls (e.g., Spring Boot fat JARs, dependency scopes).

## Modeling Composition in OpenAPI
Generated models will reside in whatever package is defined in the input specification configuration section. You may also :
```xml
<modelPackage>org.example.model</modelPackage>
```

### OpenAPI Definition
```yml
components:
  schemas:
    Order:
      type: object
      properties:
        id:
          type: string
        customer:
          $ref: '#/components/schemas/Customer'  # Composition
        items:
          type: array
          items:
            $ref: '#/components/schemas/OrderItem'
```
### Generated Java (Spring Boot)
```java
// com.xontext.ecommerce.model.Order
@Generated
public class Order {
    @JsonProperty("id")
    private String id;

    @Valid  // Enables validation cascade
    @JsonProperty("customer")
    private Customer customer;

    @JsonProperty("items")
    @Valid
    private List<OrderItem> items = new ArrayList<>();
}
```

**Key Annotations**
* `@Valid`: Enables validation of nested objects
* `@JsonProperty`: Jackson annotation for JSON mapping

## Modeling Inheritance in OpenAPI

### OpenAPI Definition (Polymorphism)
```yml
components:
  schemas:
    Vehicle:
      type: object
      discriminator:
        propertyName: vehicleType
      required:
        - vehicleType
      properties:
        vehicleType:
          type: string
        make:
          type: string
          
    Car:
      allOf:
        - $ref: '#/components/schemas/Vehicle'
        - type: object
          properties:
            trunkSize:
              type: number
```
### Generated Java Code

```java
// com.xontext.transport.model.Vehicle
@JsonTypeInfo(
  use = JsonTypeInfo.Id.NAME,
  include = JsonTypeInfo.As.PROPERTY,
  property = "vehicleType")
@JsonSubTypes({
  @JsonSubTypes.Type(value = Car.class, name = "Car")
})
public class Vehicle {
  @JsonProperty("vehicleType")
  private String vehicleType;
  
  @JsonProperty("make")
  private String make;
}

// com.xontext.transport.model.Car
public class Car extends Vehicle {
  @JsonProperty("trunkSize")
  private Double trunkSize;
}
```
**Key Annotations:**
* `@JsonTypeInfo`: Configures polymorphic type handling 
* `@JsonSubTypes`: Defines possible subtypes
