## Overview

The project was developed iteratively across multiple sprints, with each sprint focusing on a carefully prioritised subset of user and job stories.

Initial user stories were intentionally broad and covered a wide range of functionality across multiple personas. Rather than attempting to implement everything at once, the team prioritised features based on:

- core system functionality  
- user value  
- implementation complexity  
- alignment with the project specification  

This resulted in a staged development process, where the system evolved from a basic food tracking tool into a more advanced platform supporting both individual users and professionals.

---

# Sprint 1 – Core System (Minimum Viable Product)

## Implemented Features
- User login and sign up  
- Basic food logging (add and view food)  
- Basic recipe viewing  

## User Stories Addressed
- Daily Food Logging (Weight Loss Persona)  
- Daily Calorie Total (Weight Loss Persona)  
- Fast Food Search (Busy Parent)  
- Quick Recipes (basic viewing only)  

## Job Stories Addressed
- When I eat throughout the day, I want to log my food so I can track my intake  
- When I am busy, I want to quickly add food so logging does not interrupt my routine  

## Prioritisation

These features were prioritised as **highest priority** as they represent the fundamental purpose of the system:
- enabling users to record food intake and view recorded food as well as an authentication system

Without these capabilities, the system would not satisfy even the most basic user needs.

## Justification

The decision to focus on core functionality ensured that a working system was available early, reducing risk and allowing future features to build on a stable foundation.

Recipe functionality was included only in a basic form, as it supported user engagement but was not essential to the primary goal of food tracking.

More advanced features such as personalisation, macro tracking, and professional interaction were deliberately deferred to avoid unnecessary complexity at this stage.

---

# Sprint 2 – Personalisation & Improved Tracking

## Implemented Features
- More detailed food logging and food diary  
- Ability to add existing recipes  
- Optional onboarding quiz for goal setting to calculate recommended food intake according to nutritional guidelines

## User Stories Addressed
- Daily Goal Setting (Weight Loss Persona)  
- Goal-Based Setup (Weight Loss Persona)  
- Personalised Setup (Vegan Student)  
- Daily Food Logging (refined)  

## Job Stories Addressed
- When I sign up, I want to set my goals so that the system can tailor feedback  
- When I log food, I want to view it in more detail so I can understand my habits  

## Changes from Previous Sprint
- Transition from simple logging → structured food diary  
- Introduction of goal-based personalisation  

## Prioritisation

These features were prioritised as **high priority (second phase)** because:
- basic logging alone provides limited value  
- users require context and goals to interpret their data  
- personalisation improves engagement across multiple personas  

## Justification

After Sprint 1, it became clear that while users could record food, the system did not yet provide meaningful insight.

The introduction of:
- a structured diary  
- goal-based onboarding  

allowed the system to evolve from **passive data collection → meaningful tracking**.

Personalisation was prioritised over more advanced features (e.g. micronutrient tracking) because it:
- benefits all users  
- is less complex to implement  
- directly improves usability and relevance  

---

# Sprint 3 – Advanced Tracking & Professional Integration

## Implemented Features
- Calendar view in client dashboard  
- Detailed food diary (view individual entries)  
- Macronutrient tracking  
- Clients can select professionals  
- Professional login and sign up  
- Professionals can view linked clients  

## User Stories Addressed
- Weekly Trends (Athlete Persona)  
- Simple Macro Breakdown (Busy Parent)  
- Client Dashboard Overview (Professional)  
- Filter Client Diaries (Dietician)  

## Job Stories Addressed
- When I review my nutrition, I want to see trends so I can adjust my behaviour  
- When I manage clients, I want to see their data in one place so I can prioritise support  

## Changes from Previous Sprint
- Introduction of macronutrient tracking  
- Expansion from single-user system → multi-user system  
- Increased data visibility (calendar + detailed entries)  

## Prioritisation

These features were prioritised as **medium to high priority** because:
- they significantly increase the value of existing data  
- they introduce support for professional users  
- they align directly with the system specification  

## Justification

This sprint represents a major shift in system scope.

The system evolved from:
→ a personal tracking tool  
→ a platform supporting interaction between clients and professionals  

Macronutrient tracking was prioritised because:
- it provides meaningful insight into nutrition  
- it supports multiple personas (athletes, weight loss users, professionals)  
- it is simpler and more impactful than micronutrient tracking  

The introduction of professional features was essential to meet the system’s intended purpose of supporting both general users and health professionals.

---

# Sprint 5 – Feedback, Communication & System Maturity

## Implemented Features
- Professionals can view detailed client progress  
- “On track” indicators  
- Shared calendar view  
- Messaging between professionals and clients  
- Nutritional comparison based on macro calculations  
- Meal creation  
- Profile page updates  
- Ability for clients to unlink from professionals  

## User Stories Addressed
- Missing Log Indicator (Professional)  
- Nutrient Trend Summaries (Dietician)  
- Personalised Recommendations (Dietician)  

## Job Stories Addressed
- When reviewing clients, I want clear indicators so I can quickly identify issues  
- When supporting clients, I want to communicate directly so I can provide guidance  

## Changes from Previous Sprint
- Introduction of feedback systems (on-track indicators, comparisons)  
- Addition of communication features  
- Increased user control over relationships and data  

## Prioritisation

These features were prioritised as **medium priority enhancements** because:
- core system functionality was already complete  
- focus shifted to improving usability and interaction  
- communication significantly increases the practical value of the system  

## Justification

This sprint focused on transforming the system into a **support and guidance tool**, rather than just a tracking application.

The addition of:
- messaging  
- progress indicators  
- comparisons  

enabled professionals to provide actionable feedback, making the system more aligned with real-world use.

These features were implemented later to avoid introducing complexity before the core system was stable.

---

# Final Sprint – Planned Improvements

## Planned Features
- First name and last name in onboarding  
- Logout functionality  
- Professionals setting client goals  
- Confirmation messages after actions  
- Recipe of the week  
- Notifications for missing food entries  

## User Stories Addressed
- Improved onboarding experience  
- Better communication and feedback  
- Enhanced usability  

## Prioritisation

These features were considered **lower priority refinements** because:
- they do not affect core functionality  
- they improve polish rather than system capability  

## Justification

These features were deferred as they focus on:
- improving user experience  
- increasing clarity and feedback  
- refining the system rather than extending its core functionality  

This reflects realistic prioritisation, where essential functionality is delivered before optimisation and polish.

---

# Key Development Insight

The system evolved through:

- prioritising core functionality first  
- gradually increasing complexity  
- expanding to support multiple user groups  
- refining usability and feedback mechanisms  

This iterative approach ensured that each sprint delivered meaningful improvements while maintaining a stable and functional system.