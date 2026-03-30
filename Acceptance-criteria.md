# Acceptance Criteria - System features

These criteria relate to core system functionality that supports multiple user stories and ensures correct operation of the application.
---

## Database Implementation

- Given the application is running, when the database is initialised, then all required tables (e.g. Users, Clients, FoodLogs) must be created successfully  

- Given a user signs up, when their details are submitted, then the system must store their data in the Users table  

- Given user preferences are provided, when saved, then they must be stored in the Clients table  

- Given food is logged, when submitted, then entries must be stored in the FoodLogs table with correct relationships  

- Given invalid data is provided, when insertion is attempted, then the system must prevent invalid entries and not crash  

---

## External API Integration (Food Data)

- Given the user searches for a food item, when the query is submitted, then the system must retrieve matching results from the API  

- Given API data is returned, when displayed, then nutritional values must be correctly parsed and shown  

- Given the API is unavailable, when a request is made, then the system must handle the error gracefully  

- Given a food item is selected, when added, then the system must use the API data to populate nutritional fields  

---

# Acceptance Criteria - Features based on User Stories

These acceptance criteria define when each user story is considered complete and directly correspond to the user stories defined for each persona.

---

## Persona 1 – Competitive Athlete

### Macro Comparison
- Given the user has a daily macro target, when they view their dashboard, then consumed macros must be displayed alongside target values  
- Given the user logs food, when the entry is saved, then macro totals must update immediately  

### Quick Logging
- Given the user logs meals frequently, when they select a previously logged meal, then it must be re-added quickly without manual re-entry  
- Given a meal is saved, when reused, then all associated nutritional data must populate automatically  

### Micronutrient Tracking
- Given the user views nutrient data, when the daily summary loads, then key micronutrients (e.g. iron, vitamin D) must be displayed clearly  
- Given intake is below recommended levels, when displayed, then the system must indicate the deficiency  

### Weekly Trends
- Given the user has logged data over multiple days, when they select a weekly view, then the system must display trends in calorie and macro intake  
- Given trend data is available, when displayed, then it must be visually clear and easy to interpret  

### Onboarding Personalisation (Added – Sprint 2)
- Given the user signs up successfully, when redirected to the quiz, then they must be able to select a goal  
- Given a goal is selected, when the quiz is submitted, then it must be stored in the database  
- Given a goal is stored, when the system displays insights, then they must be contextualised based on that goal  

---

## Persona 2 – Professional Nutrition Coach

### Weekly Client Summary
- Given a client has logged meals, when the coach opens their profile, then a weekly summary must be displayed including total calories and macro distribution  
- Given multiple weeks of data exist, when trends are viewed, then changes over time must be displayed  

### Client Dashboard Overview
- Given multiple clients exist, when the coach opens the dashboard, then all clients must be displayed with a status indicator  
- Given client data is available, when displayed, then the dashboard must provide a high-level overview  

### Missing Log Indicator
- Given a client has not logged meals for more than 24 hours, when the dashboard loads, then the system must clearly flag missing logs  
- Given incomplete data exists, when viewed, then the system must display a warning or indicator  

---

## Persona 3 – Vegan, Gluten-Free Student

### Dietary Meal Suggestions
- Given dietary filters are applied, when the user searches for meals, then only meals matching vegan and gluten-free criteria must be displayed  

### Simple Vegan Targets
- Given the user sets nutrition targets, when saved, then the system must store and apply them  
- Given the user views their targets, when accessed, then they must be clearly displayed  

### Key Nutrient Highlighting
- Given the user views daily intake, when the page loads, then key nutrients (protein, iron, B12) must be highlighted  
- Given intake is below recommended levels, when displayed, then deficiencies must be clearly indicated  

### Branded Food Logging
- Given the user searches for branded food, when selecting a product, then nutritional information must autofill  
- Given branded data exists, when displayed, then it must be accurate and complete  

### Personalised Setup (Added – Sprint 2)
- Given the user signs up, when completing the quiz, then they must be able to enter personal data  
- Given personal data is entered, when submitted, then it must be stored for later use  
- Given personal data exists, when recommendations are generated, then they must be tailored accordingly  

---

## Persona 4 – Busy Working Parent

### Fast Food Search
- Given the user searches for food, when results appear, then items must be selectable and loggable quickly  

### Weekly Calorie Summary
- Given the user views weekly data, when accessed, then total calorie intake must be displayed clearly  

### Saved Meals
- Given the user saves a meal, when selected again, then it must be logged quickly without re-entry  

### Simple Macro Breakdown
- Given the user views nutrition data, when displayed, then protein, carbs, and fats must be clearly labelled  

### Quick Recipes
- Given the user searches for recipes, when results appear, then prep time must be clearly shown  

### Optional Onboarding (Added – Sprint 2)
- Given the user signs up, when presented with the quiz, then they must have the option to skip  
- Given the user skips the quiz, when proceeding, then the system must allow access without requiring input  

---

## Persona 5 – Undergraduate Student (Weight Loss)

### Daily Food Logging
- Given the user logs food, when saved, then it must be stored in the database  

### Daily Calorie Total
- Given the user logs meals, when viewed, then total daily calories must be displayed  

### Daily Goal Setting
- Given the user sets a calorie goal, when saved, then it must persist across sessions  

### Weight & Calorie History
- Given historical data exists, when viewed, then trends must be displayed over time  

### Goal-Based Setup (Added – Sprint 2)
- Given the user signs up, when completing the quiz, then they must be able to set a goal  
- Given a goal is set, when data is displayed, then calorie tracking must be contextualised based on that goal  

---

## Persona 6 – Dietician

### Filter Client Diaries
- Given multiple clients exist, when the dashboard loads, then clients must be displayed in a searchable list  

### Nutrient Trend Summaries
- Given client data exists, when viewed, then nutrient trends must be displayed over time  

### Personalised Recommendations
- Given a dietician reviews client data, when creating recommendations, then they must be linked to relevant meals and data  

---

## Persona 7 – Elderly User

### Accessible Interface
- Given the user interacts with the system, when performing tasks, then the interface must be clear, readable, and simple  

### Guided Logging
- Given the user logs meals, when input is incomplete, then clear error messages must be displayed  
- Given the user completes an action, when processed, then a confirmation message must be shown  

### Simple Daily Summary
- Given the user views summaries, when displayed, then information must be easy to understand and non-technical  

### Simple Setup Process
- Given the user signs up, when presented with onboarding, then it must be simple and optional  
- Given the user skips onboarding, when continuing, then the system must not restrict access  

---