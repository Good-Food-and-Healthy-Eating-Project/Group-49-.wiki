Job stories were used alongside user stories to understand user context and refine user stories throughout development. These were mostly combined into similar features.

---

### 1. Quick Logging (Competitive Athlete)

Version 1:
When I am logging my meals,
I want to enter food,
So I can track my nutrition.

Version 2:
When I am busy between training sessions,
I want to quickly log frequently eaten meals,
So that tracking does not interrupt my routine.

Why it changed:
- Added real-world context (time pressure during training)
- Highlighted need for speed and efficiency

Impact:
- Led to implementation of fast food search and saved meals functionality
- Influenced simplified food logging interface

Linked User Story:
→ Quick Logging (Competitive Athlete)

---

### 2. Personalised Recommendations (Dietician)

Version 1:
When reviewing a client’s food logs,
I want to generate recommendations based on their data,
So that I can provide tailored advice.

Version 2:
When communicating with a client,
I want to send personalised recommendations through messaging,
So that I can provide flexible and context-aware advice.

Why it changed:
- Professionals do not have direct access to detailed food logs
- Messaging was implemented instead of automated recommendations

Impact:
- Led to implementation of the messaging system between professionals and clients
- Enabled personalised advice without requiring direct data integration

Linked User Story:
→ Personalised Recommendations (Dietician)

---

### 3. Nutrient Trend Summaries (Dietician)

Version 1:
When reviewing client data,
I want detailed nutrient summaries,
So that I can detect deficiencies.

Version 2:
When reviewing client progress,
I want simple, easy-to-read summaries of eating patterns,
So that I can quickly assess whether they are on track.

Why it changed:
- Detailed nutrient analysis required more complex data
- System supports high-level summaries instead

Impact:
- Led to implementation of trend graphs and calendar-based tracking
- Influenced summary-focused professional dashboard design

Linked User Story:
→ Nutrient Trend Summaries (Dietician)

---

### 4. Filter Client Diaries → Client Access (Dietician)

Version 1:
When managing multiple clients,
I want to filter food diaries,
So that I can analyse their eating habits.

Version 2:
When managing multiple clients,
I want to quickly access client summaries,
So that I can efficiently review their progress.

Why it changed:
- Viewing full diaries was inefficient and time-consuming
- Summaries and quick access better support professional workflows

Impact:
- Led to implementation of the professional dashboard overview
- Enabled quick client selection and summary-based monitoring

Linked User Story:
→ Filter Client Diaries (Dietician)

---

### 5. Recipe Suggestions (Vegan Student)

Version 1:
When planning meals,
I want affordable vegan and gluten-free recipes,
So that I can stay within budget.

Version 2:
When searching for meals,
I want vegan recipe suggestions,
So that I can easily find suitable meals.

Why it changed:
- API did not support pricing or gluten-free filtering reliably
- Feature was simplified to match available data

Impact:
- Led to implementation of recipe search using available API filters
- Limited filtering to supported dietary categories (e.g. vegan)

Linked User Story:
→ Dietary Meal Suggestions (Vegan Student)

---

### 6. Nutrition Targets (Student / Vegan)

Version 1:
When setting up the app,
I want to manually input my nutrition targets,
So that I can track my intake.

Version 2:
When signing up,
I want the system to calculate my nutrition targets,
So that I can easily track my intake without manual setup.

Why it changed:
- Manual input increased complexity
- Quiz-based automatic calculation improved usability

Impact:
- Led to implementation of onboarding quiz for goal calculation
- Enabled automatic calorie and macro target generation

Linked User Story:
→ Daily Goal Setting / Simple Vegan Targets

---

### 7. Saved Meals (Busy Parent)

Version 1:
When logging food,
I want to enter branded or packaged meals,
So that I can track my intake easily.

Version 2:
When logging meals,
I want to save and reuse meals,
So that I can log food quickly in the future.

Why it changed:
- API did not support reliable branded food data
- Saving meals was a more practical solution

Impact:
- Led to implementation of saved meals and reusable entries
- Improved efficiency of repeated food logging

Linked User Story:
→ Saved Meals (Busy Parent)