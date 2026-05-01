## Testing Strategy

We used a combination of unit and integration tests.

Unit tests were used to validate individual components such as:
- database tables
- authentication logic
- calorie and macro calculations

Integration tests were implemented through:
- routing tests (e.g. FoodDiaryRoutingTest, ProfessionalRoutingTest)
- multi-table interaction tests (MultiTableIntegrationTest)

These tests validate full workflows such as:
- logging food and retrieving it in the diary
- linking clients to professionals and displaying them in dashboards
- calculating and displaying nutritional data

This ensured that different components of the system function correctly together.