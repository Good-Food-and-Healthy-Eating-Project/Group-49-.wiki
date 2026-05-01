## Overview

Initial user stories were intentionally comprehensive and covered a wide range of user needs across all personas, including:

- general users tracking calories
- athletes monitoring performance
- professionals managing clients
- users with dietary restrictions
- accessibility-focused users

Rather than significantly rewriting user stories, the primary evolution occurred through **prioritisation, refinement, and selective implementation** during development.

This approach ensured that core system functionality was delivered first, while more advanced or lower-priority features were deferred.

---

## Sprint-Based Prioritisation

### Sprint 1 – Core Functionality (MVP)

**Prioritised Stories**
- Daily Food Logging  
- Daily Calorie Tracking  
- Fast Food Search  
- Basic Recipe Viewing  

**Implemented Features**
- Login and sign up  
- Basic food logging (add + view food)  
- Basic recipe viewing  

**Justification**
We focused on producing a minimum viable product in our first sprint, ensuring users could record and view basic food intake.
More advanced stories (e.g. professional features, micronutrients) were deprioritised.

---

### Sprint 2 – Personalisation & Usability

**Prioritised Stories**
- Goal-Based Setup  
- Personalised Setup  
- Improved Food Logging  

**Implemented Features**
- More detailed food logging and food diary  
- Ability to add pre-existing recipes  
- Optional onboarding quiz for goal setting
- Clear feedback messages for authentication when invalid entries are entered

**Justification**
Following UX testing after sprint 1, we implemented some improvements as well as reprioritised our user stories to match the current sprint goal.

---

### Sprint 3 – System Expansion (Professional Features)

**Prioritised Stories**
- Client Dashboard Overview  
- Weekly Trends  
- Macro Tracking  
- Client–Professional Linking  

**Implemented Features**
- Calendar view in client dashboard  
- Detailed food diary (view exact entries)  
- Macronutrient tracking  
- Client selection of professionals  
- Professional login and dashboard  
- Professionals viewing linked clients  

**Justification**
The system expanded to support **professional users**, as outlined in the specification.  
This introduced new requirements for:
- data visibility  
- relationships between users  
- more detailed analytics  

---

### Sprint 5 – Advanced Features & Feedback

**Prioritised Stories**
- Missing Log Indicator  
- Nutrient Trend Summaries  
- Personalised Recommendations  
- Messaging  

**Implemented Features**
- Professional view of client progress  
- “On track” indicators  
- Shared calendar view  
- Messaging system  
- Nutritional comparison based on macros  
- Meal creation  
- Profile updates  
- Ability to unlink professionals  

**Rationale**
Focus shifted to:
- **feedback systems**
- **communication between users**
- **data-driven insights**

This moved the system from a tracker to a **support and guidance tool**.

---

### Final Sprint – Planned Improvements

**Planned Stories**
- Improved onboarding (first/last name)  
- Logout functionality  
- Professional goal setting  
- Confirmation messages  
- Recipe of the week  
- Missing log notifications  

**Rationale**
These features focus on:
- improving user experience  
- completing system functionality  
- refining communication and usability  

---

## Examples of User Story Evolution

### Example 1 – Food Logging

**Initial Story**  
As a user, I want to log food so that I can track calories.

**Evolved Implementation**  
- Detailed food diary  
- Ability to view exact entries  
- Integration with macro tracking  

**Reason for Evolution**  
Basic logging was insufficient for meaningful insights.  
Users required more detailed feedback and visibility.

---

### Example 2 – Nutritional Tracking

**Initial Story**  
As a competitive athlete, I want to track micronutrients alongside macros.

**Outcome**  
- Macronutrient tracking implemented  
- Micronutrient tracking not implemented  

**Reason**  
Macronutrients were prioritised due to:
- higher relevance to most users  
- lower complexity  
- time constraints  

---

### Example 3 – Recipe Functionality

**Initial Story**  
As a busy parent, I want quick recipes with prep time.

**Outcome**  
- Basic recipe viewing implemented  
- Advanced features deferred  

**Reason**  
Recipe features were considered secondary to core tracking functionality.

---

## User Story Prioritisation Summary

| Category | Priority | Reason |
|----------|--------|--------|
| Food Logging | High | Core system functionality |
| Calorie Tracking | High | Essential feedback |
| Goal Setting | High | Enables personalisation |
| Food Diary Detail | High | Improves usability |
| Macro Tracking | Medium | Advanced analysis |
| Professional Features | Medium | Secondary user group |
| Messaging | Medium | Enhances interaction |
| Recipe Features | Low | Not core to system |
| Micronutrient Tracking | Low | High complexity |
| Accessibility Enhancements | Medium | Important but iterative |

---

## Key Insight

The evolution of user stories did not involve major rewrites, but rather:

- prioritising high-value features early  
- refining how features were implemented  
- deferring lower-priority or complex features  
- expanding the system to support additional user groups  
