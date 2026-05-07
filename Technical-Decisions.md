## Technical Decisions

### Kotlin (JVM)
- Chosen for strong type safety and modern language features
- Improved code reliability and readability
- Familiarity within the team

### Ktor
- Lightweight web framework
- Allowed flexible routing and easy testing with testApplication

### Exposed (ORM)
- Simplified database interaction
- Reduced need for raw SQL
- Improved maintainability of database logic

### H2 Database (Testing)
- Used for in-memory testing
- Allowed fast, repeatable, isolated tests

### PostgreSQL / NeonDB
- Used for production database
- Reliable and scalable relational database

### Gradle
- Used for dependency management and build automation
- Simplified project setup and consistency across environments

### Pebble Templates (.peb)
- Used for server-side rendering
- Allowed dynamic content generation with clean separation of UI and logic

### Project Structure
- Separation into routes, services, and database layers
- Supported modular development and easier debugging

### Git Workflow
- Branch-based development
- Pull requests used before merging into main development branch
- Helped maintain code quality and reduce integration issues

### Version Control & Collaboration

Git was used for version control, with features developed on separate branches and merged into a shared development branch.

Pull requests were used for all changes, and each pull request was reviewed by least one other team member before being merged.

This ensured:
- early identification of issues  
- improved code quality  
- shared understanding of the codebase  

Code quality was further supported by automated checks (ktlint, detekt and running Tests which were developed) using GitHub Actions, helping maintain consistency across contributions.

### CI/CD and Code Quality (GitHub Actions)

GitHub Actions were introduced to automate code quality checks using ktlint, detekt and Tests that have been developed.

Initially, code formatting was applied inconsistently across the project. To address this, a CI pipeline was added to automatically check formatting on each pull request.

This ensured:
- consistent code style across the codebase
- avoiding unnecessary errors on the dev branch  
- early detection of formatting issues  
- improved maintainability and readability  

Although introduced later in development, this significantly improved code quality and helped standardise contributions across the team.

Code quality practices were improved during development through the introduction of automated linting using CI/CD.