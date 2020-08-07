# Engineering Best Practices
The importance of robust engineering practices in software projects can not be overemphasized. Engineering best practice enforcement and automation are tasks that need to be completed upfront and not later as a technical compulsion. The rewards are invariably rich.

# Build Automation
Athena uses a modern build tool named Gradle. A variety of plugins automatically build code, test code, generate code coverage reports, package Docker containers etc., as is demonstrated in this repository.

# Unit Testing automation
We use JUnit and the Spring's test framework help write highly compact unit tests that can be reasoned with easily. Achieving a high level of coverage is a norm in modern software development and such tools facilitate that. This repo currently has a **coverage > 80%**. These tests **also exercise the SQL queries** backing the API calls.

# Integration Tests using a near identical DB environment as PROD
Data intensive activities, especially where complex SQL queries are involved pose unique challenges. testing SQL queries using DBUnit is an option. However, using modern tools like Spring's test framework it is possible to stand up an in-memory, fully functional DB well populated with test data. Assertions in the test check the correctness of the queries and help with regression testing. We take this approach here. Athena's test automation stands up a full working PostgreSQL database using "TestContainers".

# Deployment to AWS automation
From the CI/CD pipeline (Travis CI) we can directly deploy to AWS Elastic Beanstalk. (This is WIP)

# Logging 
Athena uses the standard logging facade for Java (Slf4j) over Logback for logging. 