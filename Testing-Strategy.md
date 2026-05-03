#Testing Report

## Testing Environment

- Testing Framework: JUnit 5
- Programming Language: Kotlin (JVM)
- Java Version: 21.0.10
- Web Framework: Ktor
- Database (Test): H2 Database 2.2.224
- ORM: Exposed

## Testing Strategy
The testing strategy focused on checking the main functions of the Diet Tracker application through automated tests. The tests covered database operations, service logic, routing behaviour, authentication, and important user flows.

The application was tested using JUnit 5 and Ktor `testApplication`. Test data was inserted into an H2 in-memory database before each test, which made the tests repeatable and independent from the production database. For routes that required login, `HttpCookies` was used to preserve user sessions between requests.

The tests included both positive cases and negative cases. Positive tests checked that valid user actions worked correctly, such as logging in, viewing pages, adding food and adding recipes. Negative and boundary tests checked invalid input, missing parameters and  unauthenticated access.

## Database Testing
Database tests covered the main tables and relationships in the system.

Tested areas:
- CRUD operations for main tables
- Primary key and foreign key constraints
- Input validation for `Users` and `Foods`
- Multi-table integration tests
- Linking users with clients and professionals
Result: All tests passed.

## Routing Testing

Routing tests were used to check whether pages and form submissions returned the expected status codes and content.

Tested areas:
Routing tests covered public pages, login and registration flows, protected pages, food diary routes, food log routes, profile routes, professional routes, and authentication redirects. The tests checked both successful requests and failure cases, including missing form fields, invalid query parameters, unauthenticated access, missing profile data, and large input values.

## Service Testing

Service tests were used to check the business logic of the application without testing the web pages directly. These tests focused on whether the application calculated and returned the correct data from the database.

Tested areas:

Service testing covered the main business logic of the application, including weekly diary calculation, daily diary calculation, nutrition total aggregation, meal count calculation, date filtering, week filtering, and diet trend calorie comparison. The tests checked both normal cases and empty data cases, such as days or weeks with no food logs.

