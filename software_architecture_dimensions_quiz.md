# Classification Exercise

Consider a Java project with the following characteristics:

-   A single Spring Boot application.
-   Packages named `domain`, `application`, `infrastructure`, and
    `presentation`.
-   Repository interfaces defined in the domain and implementations in
    infrastructure.
-   REST controllers.
-   Hibernate and PostgreSQL.
-   Commands and Queries separated.
-   The application runs in a single Docker container.

Classify each characteristic under the appropriate dimension.

## 5.1 Questions

1.  What is the system topology?
2.  What is the most likely internal organization?
3.  What is the interface interaction style?
4.  Which processing pattern is present?
5.  What is the deployment model?

## 5.2 Commented answers

  -----------------------------------------------------------------------
  Question                Answer                  Rationale
  ----------------------- ----------------------- -----------------------
  Topology                Monolithic              There is one main
                                                  application. Docker
                                                  does not turn a
                                                  monolith into
                                                  microservices.

  Internal organization   Clean                   The packages and,
                          Architecture-inspired   especially, the
                                                  dependency direction
                                                  suggest this style,
                                                  provided they are
                                                  confirmed in the code.

  Interface interaction   REST                    REST controllers expose
                                                  an interface based on
                                                  HTTP requests.

  Processing              CQRS                    The explicit separation
                                                  between Commands and
                                                  Queries characterizes
                                                  CQRS.

  Deployment              Containerized           The application is
                                                  packaged and run in a
                                                  Docker container. This
                                                  does not imply
                                                  Kubernetes or
                                                  Serverless.
  -----------------------------------------------------------------------

**Caution:** package names suggest an organization, but the conclusion
about Clean Architecture depends on verifying actual dependencies.

------------------------------------------------------------------------
