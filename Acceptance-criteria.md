# Acceptance Criteria

Acceptance criteria define when system features and user stories are considered complete and functioning correctly. Acceptance criteria were updated alongside user stories to reflect changes in system design, implementation, and prioritisation.They were also reference in the testing comments to ensure we were implementing tests accordingly.

---

# 1. Acceptance Criteria – System Features

## 1.1 Database Implementation

### AC-DB-01
Given the application is running, when the database is initialised, then all required tables must be created successfully.

### AC-DB-02
Given a user signs up, when their details are submitted, then the system must store their data correctly.

### AC-DB-03
Given user preferences are provided, when saved, then they must be stored and retrievable.

### AC-DB-04
Given food is logged, when submitted, then entries must be stored with correct relationships.

### AC-DB-05
Given invalid data is provided, when insertion is attempted, then the system must prevent invalid entries.

---

## 1.2 External API Integration (Food Data)

### AC-API-01
Given the user searches for a food item, when the query is submitted, then matching results must be retrieved.

### AC-API-02
Given API data is returned, when displayed, then nutritional values must be correctly parsed.

### AC-API-03
Given the API is unavailable, when a request is made, then the system must handle the error gracefully.

### AC-API-04
Given a food item is selected, when added, then nutritional data must populate automatically.

---

# 2. Acceptance Criteria – Features Based on User Stories

---

# 2.1 Persona 1 – Competitive Athlete

## 2.1.1 Macro Comparison

### AC-ATH-01
Given the user has a daily macro target, when they view their dashboard, then consumed macros must be displayed alongside target values.

### AC-ATH-02
Given the user logs food, when the entry is saved, then macro totals must update.

---

## 2.1.2 Quick Logging

### AC-ATH-03
Given the user logs meals frequently, when they select a saved meal, then it must be re-added quickly.

### AC-ATH-04
Given a saved meal is selected, when reused, then nutritional data must populate automatically.

---

## 2.1.3 Micronutrient Tracking (Not Implemented)

### AC-ATH-05
Given the user views nutrient data, when the daily summary loads, then micronutrient data would be displayed.

### AC-ATH-06
Given intake is below recommended levels, when displayed, then deficiencies would be indicated.

> Note: Not implemented due to limited API support and prioritisation.

---

## 2.1.4 Weekly Trends

### AC-ATH-07
Given the user has logged data over multiple days, when they view weekly data, then trends must be displayed.

### AC-ATH-08
Given trend data is available, when displayed, then it must be clear and easy to interpret.

---

## 2.1.5 Onboarding Personalisation

### AC-ATH-09
Given the user signs up, when redirected to the quiz, then they must be able to select a goal.

### AC-ATH-10
Given a goal is selected, when submitted, then it must be stored.

### AC-ATH-11
Given a goal exists, when insights are displayed, then they must be contextualised.

---

# 2.2 Persona 2 – Professional Nutrition Coach

## 2.2.1 Weekly Client Summary

### AC-COACH-01
Given a client has logged meals, when the coach views their profile, then a weekly summary must be displayed.

### AC-COACH-02
Given multiple weeks exist, when viewed, then trends must be shown.

---

## 2.2.2 Client Dashboard Overview

### AC-COACH-03
Given multiple clients exist, when the dashboard loads, then all clients must be displayed.

### AC-COACH-04
Given client data exists, when displayed, then it must provide a high-level overview.

---

## 2.2.3 Missing Log Indicator

### AC-COACH-05
Given a client has not logged meals, when the dashboard loads, then the system must display a missing log indicator.

### AC-COACH-06
Given incomplete data exists, when viewed, then a warning must be shown.

---

# 2.3 Persona 3 – Vegan Student

## 2.3.1 Dietary Meal Suggestions (Updated)

### AC-VEG-01
Given the user searches for meals, when results are returned, then only vegan meals must be displayed.

### AC-VEG-02
Given results are displayed, when viewed, then they must be relevant and usable.

---

## 2.3.2 Simple Vegan Targets (Updated)

### AC-VEG-03
Given the user signs up, when completing the quiz, then they must input personal data.

### AC-VEG-04
Given data is submitted, when processed, then the system must calculate calorie and macro targets.

### AC-VEG-05
Given targets are generated, when displayed, then they must be visible in the dashboard.

---

## 2.3.3 Key Nutrient Highlighting (Not Implemented)

### AC-VEG-06
Given the user views intake data, when displayed, then key nutrients would be highlighted.

### AC-VEG-07
Given intake is low, when displayed, then deficiencies would be indicated.

> Note: Not implemented due to data limitations and prioritisation.

---

## 2.3.4 Branded Food Logging (Updated)

### AC-VEG-08
Given the user creates a meal, when ingredients are added, then it must be saved.

### AC-VEG-09
Given a saved meal exists, when selected, then it must be logged quickly.

### AC-VEG-10
Given saved meals are reused, when added, then nutritional data must populate.

---

## 2.3.5 Personalised Setup

### AC-VEG-11
Given the user signs up, when completing the quiz, then they must enter personal data.

### AC-VEG-12
Given data is submitted, when saved, then it must be stored for later use.

---

# 2.4 Persona 4 – Busy Working Parent

## 2.4.1 Fast Food Search

### AC-PARENT-01
Given the user searches for food, when results appear, then items must be selectable quickly.

---

## 2.4.2 Weekly Calorie Summary

### AC-PARENT-02
Given the user views weekly data, when accessed, then calorie intake must be displayed clearly.

---

## 2.4.3 Saved Meals

### AC-PARENT-03
Given the user saves a meal, when selected again, then it must be logged quickly.

---

## 2.4.4 Simple Macro Breakdown

### AC-PARENT-04
Given the user views nutrition data, when displayed, then macros must be clearly labelled.

---

## 2.4.5 Quick Recipes (Updated)

### AC-PARENT-05
Given the user searches for recipes, when results appear, then they must be searchable by ingredients.

### AC-PARENT-06
Given recipes are displayed, when viewed, then they must match the user's input.

---

## 2.4.6 Optional Onboarding

### AC-PARENT-07
Given the user signs up, when presented with onboarding, then they must have the option to skip.

### AC-PARENT-08
Given onboarding is skipped, when proceeding, then access must still be granted.

---

# 2.5 Persona 5 – Undergraduate Student

## 2.5.1 Daily Food Logging

### AC-STUDENT-01
Given the user logs food, when saved, then it must be stored.

### AC-STUDENT-02
Given invalid or incomplete food data is entered, when submitted, then the system must prevent submission and display an error.

---

## 2.5.2 Daily Calorie Total

### AC-STUDENT-03
Given the user logs meals, when viewed, then total calories must be displayed.

### AC-STUDENT-04
Given a calorie target exists, when daily intake is displayed, then it must be compared against the target.

---

## 2.5.3 Daily Goal Setting (Updated)

### AC-STUDENT-05
Given the user signs up, when completing the quiz, then a calorie target must be calculated.

### AC-STUDENT-06
Given a target exists, when displayed, then it must be used for tracking.

---

## 2.5.4 Weight & Calorie History (Updated)

### AC-STUDENT-07
Given historical data exists, when viewed, then calorie and macro trends must be displayed.

### AC-STUDENT-08
Given trends are shown, when viewed, then they must support progress tracking.

---

## 2.5.5 Goal-Based Setup

### AC-STUDENT-09
Given the user signs up, when completing the quiz, then they must set a goal.

### AC-STUDENT-10
Given a goal exists, when data is displayed, then it must be contextualised.

---

# 2.6 Persona 6 – Dietician

## 2.6.1 Filter Client Diaries (Updated)

### AC-DIET-01
Given multiple clients exist, when the dashboard loads, then clients must be displayed.

### AC-DIET-02
Given a client is selected, when accessed, then summary data must be shown.

---

## 2.6.2 Nutrient Trend Summaries (Updated)

### AC-DIET-03
Given client data exists, when viewed, then trends must be displayed.

### AC-DIET-04
Given trends are shown, when viewed, then they must support quick assessment.

---

## 2.6.3 Personalised Recommendations (Updated)

### AC-DIET-05
Given a dietician sends a message, when submitted, then it must be delivered to the client.

### AC-DIET-06
Given messages exist, when accessed, then both users must be able to view conversation history.

### AC-DIET-07
Given messages exist, when viewed, then they must appear in a conversation.

---

# 2.7 Persona 7 – Elderly User

## 2.7.1 Accessible Interface

### AC-ELDER-01
Given the user interacts with the system, when using features, then the interface must be clear and readable.

---

## 2.7.2 Guided Logging

### AC-ELDER-02
Given the user logs meals, when input is incomplete, then errors must be shown.

### AC-ELDER-03
Given an action is completed, when processed, then confirmation must be displayed.

---

## 2.7.3 Simple Daily Summary

### AC-ELDER-04
Given the user views summaries, when displayed, then information must be easy to understand.

---

## 2.7.4 Simple Setup Process

### AC-ELDER-05
Given the user signs up, when presented with onboarding, then it must be simple and optional.

### AC-ELDER-06
Given onboarding is skipped, when continuing, then access must not be restricted.