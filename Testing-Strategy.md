## Testing Environment

- Testing Framework: JUnit 5
- Programming Language: Kotlin (JVM)
- Java Version: 21.0.10
- Web Framework: Ktor
- Database (Test): H2 Database 2.2.224
- ORM: Exposed

### Types of Testing

The testing approach combined:

- Unit testing (service-level logic)
- Integration testing (routing and full application flows)
- System testing (end-to-end user scenarios)

This ensured both individual components and overall system behaviour were validated.

## Testing Strategy
The testing strategy focused on checking the main functions of the Diet Tracker application through automated tests. The tests covered database operations, service logic, routing behaviour, authentication, and important user flows.

The application was tested using JUnit 5 and Ktor `testApplication`. Test data was inserted into an H2 in-memory database before each test, which made the tests repeatable and independent from the production database. For routes that required login, `HttpCookies` was used to preserve user sessions between requests.

The tests included both positive cases and negative cases. Positive tests checked that valid user actions worked correctly, such as logging in, viewing pages, adding food and adding recipes. Negative and boundary tests checked invalid input, missing parameters and  unauthenticated access.

Testing was guided by acceptance criteria, with test cases designed to verify that each feature met its defined requirements. In some cases, acceptance criteria were referenced directly in test cases, to allow for the team to easily identify which features have been tested.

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

## Security Testing
A comprehensive testing strategy was implemented to validate the authentication system, session management, and role-based access control within the application. The tests were designed to cover both typical user behaviour and edge cases, ensuring the system behaves correctly under a variety of conditions.

Authentication functionality was tested through both successful and unsuccessful login scenarios. Valid credentials were confirmed to create a session and redirect the user to the appropriate dashboard, while invalid credentials, including incorrect passwords, were handled gracefully by preventing access and re-rendering the login page. This ensured that only authorised users could access protected features.

Session management was validated by confirming that authenticated users could access protected routes, and that logging out successfully cleared the session and prevented further access. This demonstrated that user state was maintained correctly across requests and securely terminated when required.

Access control was further strengthened through role-based testing. Tests were implemented to verify that users with a professional role could not access client-specific routes, and that client users were similarly restricted from accessing professional features. Additionally, tests confirmed that users with the correct role could successfully access their respective dashboards. This ensured that role-based access control was enforced consistently and prevented users from bypassing restrictions by manually entering URLs.

Protected routes across the application were also tested to ensure that unauthenticated users were redirected to the login page. This confirmed that all restricted features were properly secured and not accessible without authentication.

Finally, validation scenarios were included to test edge cases such as duplicate account registration and invalid input during sign-up. These tests ensured that the system handled user errors robustly and maintained data integrity.

Overall, the testing approach combined integration testing of real application routes with validation of key edge cases, providing confidence in the correctness, security, and reliability of the system.

## User Flow Testing (UX testing)

Key user flows were tested to ensure the system worked correctly from an end-user perspective, including:

- user registration and login
- logging food and viewing diary entries
- navigating dashboards
- professional-client interaction and messaging

## Test Coverage

Automated test coverage reports were generated throughout development to monitor testing effectiveness and identify untested areas of the system.

Current coverage results:
- Class coverage: 81%
- Method coverage: 85%
- Line coverage: 77%

Coverage was highest within the routing, services, and models layers, which contained the majority of the application's core functionality. Some lower coverage percentages were primarily related to configuration code, simple data structures, and non-critical branches that did not require extensive testing.

<img width="1162" height="305" alt="image" src="https://github.com/user-attachments/assets/100f8e5b-bd3a-485d-932a-fa0736297985" />


