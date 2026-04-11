# Iterative Development

# Food Logging – Feature Evolution

## Version 1 – Basic Food Logging
Initially, the system allowed users to manually input food entries without any connection to a database. Users would enter details such as the food name and associated nutritional values themselves.

- Simple to implement  
- High user effort  
- Prone to input errors and inconsistencies  

---

## Version 2 – Ingredient-Based Logging (Database Integration)
The system was extended to include a database of ingredients. Users could now select foods from a predefined dataset rather than manually entering all values.

**Reason for change:**
- Reduce user effort  
- Improve data accuracy  
- Standardise nutritional information  

**Impact:**
- More reliable calorie tracking  
- Faster input process  

---

## Version 3 – Recipe-Based Logging
The feature was further enhanced to support pre-made recipes. Users could log entire meals rather than individual ingredients, allowing for a more realistic and efficient representation of eating habits.

**Reason for change:**
- Reflect real-world user behaviour (users eat meals, not just ingredients)  
- Improve usability and efficiency  

**Impact:**
- Reduced friction when logging meals  
- Better support for complex food entries  

---

## Version 4 – Real-Time Calorie Summary UI
A UI improvement was introduced where the total calories consumed are displayed on the left-hand side of the interface and update dynamically as food is logged.

**Reason for change:**
- Provide immediate feedback to users  
- Improve user awareness of dietary intake  

**Impact:**
- Enhances user engagement  
- Supports goal tracking and behaviour change  

---

## Personalisation Improvements

During Sprint 2, the team focused on improving user experience through personalisation. Initial system functionality did not account for individual user needs, which limited the usefulness of feedback, trends, and nutritional advice. Based on persona analysis, we introduced and refined an onboarding quiz feature.

---

### Iteration 1: Introduction of Onboarding Quiz

**Problem Identified**  
The system treated all users identically and lacked the ability to personalise feedback, nutritional trends, or recommendations.

**Solution**  
An onboarding quiz was introduced into the signup flow to collect basic user data (height, weight, and goals).

**Linked Personas**  
- Jordan (Competitive Athlete) – requires goal-based nutrition tracking  
- Undergraduate Student – needs clarity on calorie intake  
- Emma (Vegan Student) – requires tailored recommendations  

**Impact**  
- Enabled personalised nutritional feedback based on user goals  
- Allowed the system to contextualise trends (e.g. calorie intake relative to goal)  
- Provided a foundation for tailored recommendations (e.g. weight loss vs muscle gain guidance)  
- Transitioned the system from a generic tracker to a personalised nutrition tool  

---

### Iteration 2: Making the Quiz Optional

**Problem Identified**  
Requiring users to complete the quiz could introduce friction and discourage sign-up, particularly for users with limited time or low confidence in technology.

**Solution**  
A “Skip” option was added, allowing users to bypass the quiz and continue using the system.

**Linked Personas**  
- Alicia (Busy Parent) – limited time for onboarding  
- Margaret (Retiree) – may feel overwhelmed by complex processes  

**Impact**  
- Reduced onboarding friction and improved accessibility  
- Ensured users could still track food without providing personal data  
- Allowed the system to operate in both personalised and non-personalised modes  

---

### Iteration 3: Simplification of Input Fields

**Problem Identified**  
Collecting too much information during onboarding increases cognitive load and negatively impacts user experience.

**Solution**  
The quiz was simplified to include only essential inputs:
- Height  
- Weight  
- Goal  

**Linked Personas**  
- Alicia (Busy Parent) – needs quick interactions  
- Undergraduate Student – prefers simplicity and speed  

**Impact**  
- Reduced time required to complete onboarding  
- Increased likelihood of user completion  
- Still captured sufficient data to enable meaningful nutritional insights and trend analysis  

---

## Summary

These iterations demonstrate a clear evolution of the system based on user needs. The onboarding quiz feature was not only introduced but also refined through multiple stages to balance functionality, usability, and accessibility.

By incorporating user-specific data, the system is now able to:
- Provide more meaningful nutritional trends  
- Tailor advice based on user goals  
- Improve the overall relevance of feedback  

This reflects an iterative design approach where features are continuously improved based on identified problems and persona-driven insights.