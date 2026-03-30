# Acceptance Criteria

These acceptance criteria define the conditions that must be met for each feature to be considered complete.  
They are derived from the user stories and are used to guide development and testing.

---

## Authentication

- Given a user enters valid credentials, when they submit the signup form, then a new account must be created  

- Given a user enters an email that already exists, when they attempt to sign up, then the system must display an error message  

- Given a user enters valid login credentials, when they submit the login form, then they must be logged in successfully  

- Given a user enters incorrect login details, when they submit the form, then an error message must be displayed  

---

## Onboarding Quiz (Sprint 2)

- Given a user has successfully signed up, when the process completes, then the system must redirect them to the quiz page  

- Given the quiz page loads, when displayed, then it must allow input of height, weight, and goal  

- Given the user selects a goal, when interacting with the interface, then the selection must be visually clear  

- Given the user submits the quiz, when valid data is provided, then it must be stored in the database  

- Given the user submits incomplete or empty fields, when processed, then the system must handle the input without crashing  

- Given the user chooses to skip the quiz, when selected, then they must be redirected without being required to enter data  

---

## Food Logging

- Given the user searches for food, when results are displayed, then they must be selectable and loggable  

- Given the user logs a food item, when saved, then it must be stored in the database  

- Given food has been logged, when the user views their diary, then the entry must be displayed correctly  

- Given invalid input is entered, when submitted, then the system must display an appropriate error  

---

## Nutritional Tracking

- Given the user views their daily intake, when the page loads, then calorie totals must be displayed  

- Given the user logs food, when the data updates, then macro totals must be recalculated automatically  

- Given the user views micronutrient data, when displayed, then key nutrients must be clearly shown  

- Given insufficient intake of a nutrient, when displayed, then the system must indicate the deficiency  

---

## Trends and Insights

- Given the user has historical data, when they view trends, then the system must display changes over time  

- Given weekly data is available, when the user views summaries, then the system must display weekly totals  

- Given user goals are set, when trends are displayed, then they must be contextualised relative to those goals  

---

## Accessibility and Usability

- Given a user interacts with the system, when performing tasks, then the interface must be clear and easy to navigate  

- Given the user enters incorrect information, when submitted, then clear error messages must be displayed  

- Given an action is completed, when processed, then a confirmation message must be shown  

- Given the user views the interface, when displayed, then it must avoid unnecessary complexity  

---
