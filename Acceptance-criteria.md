## Acceptance Criteria

Acceptance criteria define when system features and user stories are considered complete and functioning correctly.

Acceptance criteria were updated alongside user stories to reflect changes in system design, implementation, and prioritisation.

---

## Acceptance Criteria - System Features

### Database Implementation

Given the application is running, when the database is initialised, then all required tables must be created successfully  

Given a user signs up, when their details are submitted, then the system must store their data correctly  

Given user preferences are provided, when saved, then they must be stored and retrievable  

Given food is logged, when submitted, then entries must be stored with correct relationships  

Given invalid data is provided, when insertion is attempted, then the system must prevent invalid entries  

---

### External API Integration (Food Data)

Given the user searches for a food item, when the query is submitted, then matching results must be retrieved  

Given API data is returned, when displayed, then nutritional values must be correctly parsed  

Given the API is unavailable, when a request is made, then the system must handle the error gracefully  

Given a food item is selected, when added, then nutritional data must populate automatically  

---

## Acceptance Criteria - Features based on User Stories

---

## Persona 1 – Competitive Athlete

### Macro Comparison
Given the user has a daily macro target, when they view their dashboard, then consumed macros must be displayed alongside target values  

Given the user logs food, when the entry is saved, then macro totals must update  

---

### Quick Logging
Given the user logs meals frequently, when they select a saved meal, then it must be re-added quickly  

Given a saved meal is selected, when reused, then nutritional data must populate automatically  

---

### Micronutrient Tracking (Not Implemented)
Given the user views nutrient data, when the daily summary loads, then micronutrient data would be displayed  

Given intake is below recommended levels, when displayed, then deficiencies would be indicated  

(Note: Not implemented due to limited API support and prioritisation of core features)

---

### Weekly Trends
Given the user has logged data over multiple days, when they view weekly data, then trends must be displayed  

Given trend data is available, when displayed, then it must be clear and easy to interpret  

---

### Onboarding Personalisation
Given the user signs up, when redirected to the quiz, then they must be able to select a goal  

Given a goal is selected, when submitted, then it must be stored  

Given a goal exists, when insights are displayed, then they must be contextualised  

---

## Persona 2 – Professional Nutrition Coach

### Weekly Client Summary
Given a client has logged meals, when the coach views their profile, then a weekly summary must be displayed  

Given multiple weeks exist, when viewed, then trends must be shown  

---

### Client Dashboard Overview
Given multiple clients exist, when the dashboard loads, then all clients must be displayed  

Given client data exists, when displayed, then it must provide a high-level overview  

---

### Missing Log Indicator
Given a client has not logged meals, when the dashboard loads, then the system must display a missing log indicator  

Given incomplete data exists, when viewed, then a warning must be shown  

---

## Persona 3 – Vegan Student

### Dietary Meal Suggestions (Updated)
Given the user searches for meals, when results are returned, then only vegan meals must be displayed  

Given results are displayed, when viewed, then they must be relevant and usable  

---

### Simple Vegan Targets (Updated)
Given the user signs up, when completing the quiz, then they must input personal data  

Given data is submitted, when processed, then the system must calculate calorie and macro targets  

Given targets are generated, when displayed, then they must be visible in the dashboard  

---

### Key Nutrient Highlighting (Not Implemented)
Given the user views intake data, when displayed, then key nutrients would be highlighted  

Given intake is low, when displayed, then deficiencies would be indicated  

(Note: Not implemented due to data limitations and prioritisation)

---

### Branded Food Logging (Updated)
Given the user creates a meal, when ingredients are added, then it must be saved  

Given a saved meal exists, when selected, then it must be logged quickly  

Given saved meals are reused, when added, then nutritional data must populate  

---

### Personalised Setup
Given the user signs up, when completing the quiz, then they must enter personal data  

Given data is submitted, when saved, then it must be stored for later use  

---

## Persona 4 – Busy Working Parent

### Fast Food Search
Given the user searches for food, when results appear, then items must be selectable quickly  

---

### Weekly Calorie Summary
Given the user views weekly data, when accessed, then calorie intake must be displayed clearly  

---

### Saved Meals
Given the user saves a meal, when selected again, then it must be logged quickly  

---

### Simple Macro Breakdown
Given the user views nutrition data, when displayed, then macros must be clearly labelled  

---

### Quick Recipes (Updated)
Given the user searches for recipes, when results appear, then they must be searchable by ingredients  

Given recipes are displayed, when viewed, then they must match the user's input  

---

### Optional Onboarding
Given the user signs up, when presented with onboarding, then they must have the option to skip  

Given onboarding is skipped, when proceeding, then access must still be granted  

---

## Persona 5 – Undergraduate Student

### Daily Food Logging
Given the user logs food, when saved, then it must be stored  

Given invalid or incomplete food data is entered, when submitted, then the system must prevent submission and display an error

---

### Daily Calorie Total
Given the user logs meals, when viewed, then total calories must be displayed  

Given a calorie target exists, when daily intake is displayed, then it must be compared against the target

---

### Daily Goal Setting (Updated)
Given the user signs up, when completing the quiz, then a calorie target must be calculated  

Given a target exists, when displayed, then it must be used for tracking  

---

### Weight & Calorie History (Updated)
Given historical data exists, when viewed, then calorie and macro trends must be displayed  

Given trends are shown, when viewed, then they must support progress tracking  

---

### Goal-Based Setup
Given the user signs up, when completing the quiz, then they must set a goal  

Given a goal exists, when data is displayed, then it must be contextualised  

---

## Persona 6 – Dietician

### Filter Client Diaries (Updated)
Given multiple clients exist, when the dashboard loads, then clients must be displayed  

Given a client is selected, when accessed, then summary data must be shown  

---

### Nutrient Trend Summaries (Updated)
Given client data exists, when viewed, then trends must be displayed  

Given trends are shown, when viewed, then they must support quick assessment  

---

### Personalised Recommendations (Updated)
Given a dietician sends a message, when submitted, then it must be delivered to the client  

Given messages exist, when accessed, then both users must be able to view conversation history

Given messages exist, when viewed, then they must appear in a conversation  

---

## Persona 7 – Elderly User

### Accessible Interface
Given the user interacts with the system, when using features, then the interface must be clear and readable  

---

### Guided Logging
Given the user logs meals, when input is incomplete, then errors must be shown  

Given an action is completed, when processed, then confirmation must be displayed  

---

### Simple Daily Summary
Given the user views summaries, when displayed, then information must be easy to understand  

---

### Simple Setup Process
Given the user signs up, when presented with onboarding, then it must be simple and optional  

Given onboarding is skipped, when continuing, then access must not be restricted  