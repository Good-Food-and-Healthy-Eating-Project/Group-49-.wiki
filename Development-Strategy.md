## Development Strategy

The system was developed using an iterative and incremental approach, with features implemented across multiple sprints based on prioritised user and job stories.

---

### Iterative Development

Development was structured into a series of sprints, with each sprint introducing a set of prioritised features.

Core functionality was implemented first (e.g. authentication, basic navigation), followed by food tracking features, and later extended to include professional functionality and communication features.

This approach allowed the system to evolve from a basic structure into a fully functional platform while maintaining stability.

---

### Feature Prioritisation

Features were prioritised based on:
- user value  
- alignment with the project specification  
- implementation complexity  

Core features such as food logging, calorie tracking, and personalisation were implemented before lower-priority features such as recipe enhancements.

This ensured that the system met its primary goals before extending functionality.

---

### Version Control & Collaboration

Git was used for version control, with features developed on separate branches and merged into a shared development branch.

Our branching strategy followed a structured workflow to support organised and reliable development. Separate branches were used for different types of work, including feature, bug, and chore branches, allowing tasks to be developed independently without affecting the main codebase. Each feature was developed and manually tested within its own branch to ensure functionality before integration. Changes were then submitted via pull requests to the dev branch, where integration testing was carried out to ensure compatibility with other components and to identify any conflicts or issues. The main branch was reserved for stable, fully tested code, and was only updated once all features were completed, integrated, and verified to be working correctly within the dev environment. This approach helped maintain code quality, reduce errors, and support collaborative development.

Pull requests were used for all changes, and each pull request was reviewed by at least one other team member before being merged.

This ensured:
- early identification of issues  
- improved code quality  
- shared understanding of the codebase  

---

### Testing Integration

Testing was integrated throughout development rather than being performed at the end.

As features were implemented, corresponding tests were created to validate their behaviour. Existing tests were re-run after changes to ensure stability and prevent regressions.

This ensured that the system remained reliable as new functionality was added.

---

### Code Quality Improvements

Code quality practices were improved during development through the introduction of automated linting using CI/CD (GitHub Actions with ktlint).

This ensured consistent code formatting across the project and helped identify issues early in the development process.

---

### Code Organisation

The system was structured to separate concerns, with clear distinctions between:
- routing (handling requests)
- service logic (business logic)
- database interaction  

This modular structure improved maintainability, readability, and ease of debugging.

---

### UX & Iterative Design

UI design was developed alongside implementation using wireframes and UX testing.

Feedback from users was used to refine layouts, navigation, and feature placement across multiple iterations.

This ensured the interface remained usable, clear, and aligned with user needs.

---

## Summary

The development strategy combined:
- iterative development  
- continuous testing  
- structured collaboration  
- incremental improvement  

This approach ensured that the system remained stable, maintainable, and aligned with both user requirements and project goals throughout development.