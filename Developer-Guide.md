Welcome to the developer guide for the PHP Service Template. This guide aims to provide you with all the necessary information to get started with development, including an overview of the code structure.

## Code Structure

The PHP Service Template repository is structured to support a modern PHP microservice architecture, utilizing Hexagonal Architecture and DDD principles. 

There are 3 bounded contexts in PHP Service Template:

### Shared

The Shared context provides foundational support across the PHP Service Template application. It includes utilities and infrastructure components common to other contexts, ensuring consistency and reducing duplication.

* **Application:** It has an OpenApi folder, which is responsible for building OpenAPI docs for the PHP Service Template, facilitating API discoverability and usability by generating detailed documentation for various API endpoints, request bodies, and response structures.
```bash
Shared/Application
Application
└── OpenApi

```
* **Domain:** This layer mainly consists of interfaces for classes in the Infrastructure layer, and abstract classes to be inherited in other bounded contexts. Also, it has entities, that can not be encapsulated in a specific bounded context.
```bash
Shared/Domain
├── Aggregate
├── Factory
├── Bus
│   ├── Command
│   └── Event
└── ValueObject
```
* **Infrastructure:** This layer mainly consists of services used to support the whole application infrastructure, such as Message Buses and utils for them. Also, some additional tools can be used for configuration, such as custom Retry Strategies for Message busses, or to override existing solutions, like custom database types.
```bash
Shared/Infrastructure
├── Bus
│   ├── Command
│   └── Event
├── Controller
├── Transformer
├── DoctrineType
└── Factory
```

### Internal

The Internal context encapsulates all functionality related to user management within the service. It is comprehensive, covering aspects from user creation to authentication.

* **Application:** This layer consists of classes, responsible for handling requests, such as HTTP Request Controllers, and classes, that encapsulate behavior, such as Event Subscribers.
```bash
Internal/HealthCheck/Application
├── Controller
└── EventSub
```
* **Domain:** This layer consists of Value Objects, Aggregates, and Events, which represent everything related to business logic in the Internal bounded context.
```bash
Internal/HealthCheck/Domain
├── Event
├── Factory
└── ValueObject
```
* **Infrastructure:** This layer consists of various Factory for Entities from the Domain layer.
```bash
Internal/HealthCheck/Infrastructure
└── Factory
```
### CompanySubdomain
Provides an example of bounded context.

### Deptrac

Deptrac is an architecture static analysis tool designed for PHP projects. It helps maintain the clean architecture of applications by ensuring that layers in the application adhere to predefined rules, preventing unwanted dependencies between them. 

In the context of the PHP Service Template, Deptrac is configured to enforce architectural constraints across different parts of the application, ensuring a clean separation of concerns and adherence to the project's architectural design.

[Here](https://github.com/VilnaCRM-Org/php-service-template/blob/main/deptrac.yaml) you can find our Deptrac config, which will help you to see out code structure comprehensively.

Locally, you can run `make deptrac` command to see the result of the Deptrac execution, and [here](https://github.com/VilnaCRM-Org/php-service-template/actions/workflows/deptrac.yml) you can find results of last execution in GitHub CI.

Learn more about [Deptrac](https://qossmic.github.io/deptrac/), and how to [configure it](https://qossmic.github.io/deptrac/#configuration).

Learn more about [[Operational Documentation|Operational-Documentation]].