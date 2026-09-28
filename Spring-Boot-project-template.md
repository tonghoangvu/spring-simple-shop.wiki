This document describes how our Spring Boot projects are designed in a standardized way. New projects are expected to follow this guideline as much as possible.

# Dependency baseline

- Java 17 or higher (LTS versions are recommended)
- Spring framework 7/Spring Boot 4 (latest stable version - 1 minor)
- Maven 3.9 or higher

> We do not use Maven Wrapper at this time. If you are generating a new Spring Boot project by Spring Initializr, please remove the Maven Wrapper files before submitting the PR.
