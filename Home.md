## What Is PHP Service Template?

The VilnaCRM PHP Service Template is a comprehensive starting point for building modern PHP microservices. It provides a robust foundation with a state-of-the-art tech stack, including API Platform 3, PHP 8, and Symfony 7. This template is designed to streamline the creation of new PHP projects, incorporating best practices in software architecture and development.

## What Is PHP Service Template For?

The PHP Service Template is a fully functional microservice scaffold designed to accelerate the development of PHP applications. It's particularly beneficial for developers and organizations looking to:

- **Quickly bootstrap new projects**: Providing a ready-to-use structure that adheres to modern PHP standards and practices.
- **Implement complex architectures**: Supporting Hexagonal Architecture, Domain-Driven Design (DDD), and Command Query Responsibility Segregation (CQRS) out of the box.
- **Ensure high code quality**: Incorporating various tools for static analysis, testing, and code style enforcement.
- **Streamline development workflows**: Offering a Docker-based environment and convenient CLI commands for common tasks.

By leveraging this template, developers can significantly reduce the time and effort required to set up a new PHP project, allowing them to focus on implementing business logic and unique features.

## What Design Principles Underlie PHP Service Template?

The PHP Service Template is built on several key design principles:

- **Hexagonal Architecture**: Ensures the separation of concerns by isolating the application's core logic from external influences.
- **Domain-Driven Design (DDD)**: Focuses on the core domain logic, making the system more understandable and flexible.
- **CQRS (Command Query Responsibility Segregation)**: Separates the read and write operations to improve performance, scalability, and security.
- **Modern PHP Stack**: Utilizes the latest PHP features and best practices to ensure a high-quality, maintainable codebase.
- **Containerization**: Docker is employed to provide a consistent and reproducible environment across different stages of development and deployment.

## What Problem Does PHP Service Template Solve?

- **Boilerplate Reduction**: Eliminates the need to repeatedly set up common project structures and configurations, saving valuable development time.
- **Standardization**: Provides a consistent foundation for multiple projects, making it easier for teams to work across different services.
- **Quality Assurance**: Integrates various tools for code quality, testing, and security checks, ensuring a high standard of code from the start.
- **Environment Consistency**: Solves the "it works on my machine" problem by providing a Docker-based setup that ensures consistency across development, testing, and production environments.
- **Workflow Simplification**: Offers a set of make commands that simplify common development tasks, reducing the learning curve for new team members.


## Key Features

- **Health Check Endpoint**: A dedicated endpoint for monitoring the service's status and dependencies.
- **Convenient CLI Commands**: Easy-to-use `make` commands for common development tasks.
- **API Documentation as Code**: OpenAPI/Swagger documentation integrated directly into the codebase.
- **Comprehensive CI Checks**: Robust Continuous Integration (CI) checks to ensure code quality and adherence to best practices throughout the development lifecycle.
- **Local Git Hooks**: Pre-commit hooks to maintain code standards before committing changes.

## Code Quality

To maintain a high standard of code quality, the PHP Service Template includes:

- Static analysis tools, such as PHPInsights and Psalm to help developers ensure code quality, identify potential issues, and enforce best practices in a project.
- Testing tools like PHPUnit and Behat for comprehensive test coverage and robustness of a PHP application.
- Mutation testing tools represented by Infection, to ensure the quality of tests.
- Load testing tools represented by K6, to ensure optimal performance.
- Continuous Integration (CI) checks.

## Architecture Diagram

![structurizr-1-Components_All](https://github.com/user-attachments/assets/df885cc5-8e33-42f6-9b3b-827abf7686fc)

Learn more about [[Getting Started|Getting-Started]].