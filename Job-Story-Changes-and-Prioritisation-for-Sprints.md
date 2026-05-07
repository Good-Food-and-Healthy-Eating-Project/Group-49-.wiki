# Job Story Evolution & Prioritisation

This page summarises how job stories influenced feature prioritisation and evolved across sprints.

For detailed sprint-by-sprint reasoning:
→ [[Sprint Planning iterations]]

---

## Sprint 1 – Core System Foundations

### Implemented Features
- User login and sign up  
- Basic recipe viewing  
- Initial system navigation  

### Prioritised Job Stories
- Fast access to food-related features  
- Basic interaction with the system  

### Rationale
Sprint 1 focused on establishing the **core system structure** rather than delivering a complete MVP.  

Features were kept minimal to ensure:
- a working system  
- a stable base for future development  

More advanced functionality such as food tracking and personalisation was intentionally deferred.

---

## Sprint 2 – Food Tracking & Personalisation

### Changes / Additions
- Food logging system and food diary  
- Ability to add and view meals  
- Onboarding quiz for goal setting and personalisation  

### Updated Job Stories
- Daily Food Logging  
- Goal-Based Setup  
- Personalised Setup  

### Why These Changes Happened
After Sprint 1, it became clear that:
- basic system interaction did not provide meaningful value  
- users needed structured tracking and goals  

This sprint shifted the system from:
**basic interaction → meaningful tracking**

---

## Sprint 3 – Advanced Tracking & Professional Integration

### Changes / Additions
- Macronutrient tracking  
- Trend visualisation (graphs and calendar view)  
- Professional login and dashboard  
- Client selection and linking  

### Updated Job Stories
- Weekly Trends  
- Client Dashboard Overview  
- Client Data Access (refined from filtering)

### Why These Changes Happened
The system was expanded to support **professional users**, as required by the specification.

This required:
- better data visibility (macros and trends)  
- support for multiple users  

The system evolved from:
**individual tracking → multi-user platform**

---

## Sprint 4 – Usability & Feature Refinement

### Changes / Additions
- Improvements to dashboard usability  
- Saved meals functionality  
- Recipe feature refinements  
- Initial messaging system  

### Updated Job Stories
- Saved Meals  
- Personalised Recommendations (refined)  
- Recipe Search (refined)

### Why These Changes Happened
Development highlighted the need for:
- faster logging (saved meals)  
- clearer navigation  
- more practical recipe functionality  

This sprint focused on improving **efficiency and usability**.

---

## Sprint 5 – Feedback, Communication & System Maturity

### Changes / Additions
- Messaging system (completed)  
- Client progress summaries and trend indicators  
- Profile page and personalisation improvements  
- Goal calculation via onboarding quiz  

### Updated Job Stories
- Nutrient Trend Summaries (refined)  
- Personalised Recommendations (final implementation)  
- Goal-Based Setup (completed)

### Why These Changes Happened
This sprint focused on:
- improving communication between users and professionals  
- providing clearer feedback and insights  
- finalising system functionality  

The system evolved into a:
**support and guidance tool**, not just a tracker

---

## Final System Scope & Limitations

The system successfully implemented all core features derived from user stories and job stories, including:

- food logging and diary tracking  
- calorie and macronutrient analysis  
- personalised goal setting through onboarding  
- trend visualisation and progress tracking  
- professional dashboards and client management  
- messaging between professionals and clients  
- recipe search and meal support features  

These features fulfil both:
- the primary goal (diet tracking and nutritional insight)
- the secondary goal (supporting healthier eating habits)

---

## Features Not Implemented

A small number of lower-priority or higher-complexity features were not implemented:

### Micronutrient Tracking / Key Nutrient Highlighting
- Required more detailed and reliable nutritional data  
- Not consistently supported by the API  
- Would increase system complexity significantly  

---

### Branded Food Logging
- External API did not provide reliable branded or packaged food data  
- Focus was placed on logging individual foods and custom meals instead  

---

### Full Client Food Diary Access (Professionals)
- Viewing full diaries would require professionals to analyse large amounts of raw data  
- This was considered inefficient for managing multiple clients  
- The system instead prioritises summary-level data and trend visualisation  

---

## Rationale

These features were not implemented because:

- they provided less value compared to core functionality  
- they introduced additional complexity or relied on unavailable data  
- alternative solutions (e.g. summaries instead of full diaries) better supported usability  

This reflects realistic prioritisation, where:

- high-value, widely applicable features were implemented first  
- lower-priority or less feasible features were intentionally excluded  

---

## Outcome

The final system represents a complete and functional platform that:

- supports both individual users and professionals  
- provides meaningful nutritional insights  
- enables communication and guidance  
- balances functionality with usability and feasibility

## Job Story Prioritisation

| Job Story | Priority | Sprint | Reason |
|----------|--------|--------|--------|
| Daily Food Logging | High | Sprint 2 | Core tracking functionality |
| Calorie Tracking | High | Sprint 2 | Essential for user feedback |
| Goal-Based Setup | High | Sprint 2 | Enables personalisation |
| Food Diary Detail | High | Sprint 2 | Improves usability |
| Macro Tracking | Medium | Sprint 3 | Adds deeper insight |
| Professional Dashboard | Medium | Sprint 3 | Required by specification |
| Messaging System | Medium | Sprint 5 | Enables communication |
| Nutritional Comparison | Medium | Sprint 5 | Improves feedback |
| Recipe Features | Low | Sprint 1–2 | Not core to tracking |