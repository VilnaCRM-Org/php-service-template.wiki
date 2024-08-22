This glossary page aims to explain the naming conventions used for classes within the Domain layer of the `php-service-template` project. Understanding these conventions will help contributors and developers navigate and contribute to the project more effectively.

## General Naming Conventions

- **Aggregate**: Suffix is used to denote classes aggregated in the domain-driven design context. Aggregates are clusters of domain objects that can be treated as a single unit. Example: `AggregateRoot`.

- **Event**: Used for classes that represent something that happened in the domain. These classes are named after the domain event they represent. Example: `HealthCheckEvent`.

- **Exception**: Prefix or suffix indicating classes that define specific domain exceptions. These exceptions are named based on the domain rule violation they represent. Example: `CommandNotRegisteredException`.

- **Factory**: Denotes classes responsible for creating instances of entities or aggregates. Factories abstract the instantiation logic. Example: `HealthEventFactory`.

- **Interface**: Prefix or suffix used to name interfaces, indicating a contract that classes must adhere to. Interfaces are named based on the role they play in the domain. Example: `EventFactoryInterface`.

- **ValueObject**: Indicates classes that represent descriptive aspects of the domain with no conceptual identity. Value Objects are named based on what they describe. Example: `HealthCheck`.

- **Processor**: Suffix for classes that handle incoming HTTP requests, process them and return appropriate responses. Controllers act as an entry point to the application's business logic. Example: `HealthCheckController`.

- **Transformer**: Suffix for classes that transform one type of object into another, often used for converting domain objects into DTOs or vice versa. Example: `UuidTransformer`.

## Ubiquitous Language

In software development, a shared vocabulary known as the "ubiquitous language" ensures clear communication between technical and non-technical stakeholders. It streamlines collaboration, minimizes misunderstandings, and aligns software solutions with business needs.

Here is a breakdown of the meaning of our classes from the Domain layer:

### Aggregate 

- **AggregateRoot:** provides functionality for recording and retrieving domain events.

### Event

- **HealthCheckEvent**: Published after the controller receives a request about health.

### Exception

- **CommandNotRegisteredException:**: Thrown, when a command doesn't have an associated command handler.

### ValueObject

- **HealthCheck:** Encapsulates the data of a health check operation.

This glossary will be updated as the project evolves. If you encounter a term or class naming convention you believe should be included here, please [open an issue](https://github.com/vilnacrm-org/php-service-template/issues/new) to suggest it.

Learn more about [[Versioning and Change Management|Versioning-and-Change-Management]].