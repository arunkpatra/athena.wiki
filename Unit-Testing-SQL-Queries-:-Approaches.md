# Unit Testing SQL Queries
SQL Queries utilized by Athena can be tested either using DBUnit or via JUnit integration tests.

## How do we test SQL Queries in Athena
In Athena, we standup a PostgreSQL database as part of the test automation framework. TestContainers are used that provision the PostgreSQL DB for tests. Spring Data test framework will apply the schema creation and data load scripts automatically and stands up a fully functional DB against which tests are run. We assert values obtained from business methods that exercise the enter data flow path including the actual SQL queries that would normally run in the Data warehouse. 
