[See how these were implemented and used to drive development](User-Stories‐feature-mapping)
# Persona 1 – Competitive Athlete

## Macro Comparison  (Implemented)
As a competitive athlete,  
I want to instantly compare my consumed macros against my daily targets,  
So that I can quickly see whether I am under or over my planned intake.

## Quick Logging (Implemented)
As a competitive athlete,  
I want to log frequently eaten meals quickly,  
So that tracking my nutrition does not interrupt my training routine.

## Micronutrient Tracking (not implemented - lower priority feature)
As a competitive athlete,  
I want to track key micronutrients like iron and vitamin D alongside my macros,  
So that I can support performance and recovery without needing complex analysis.

## Weekly Trends (Implemented)
As a competitive athlete,  
I want to view weekly nutrition trends,  
So that I can adjust my intake based on training intensity and performance goals.

## Onboarding Personalisation (Added - Sprint2) (Implemented)
As a competitive athlete,  
I want to set my goal during signup,  
So that the system can tailor nutritional feedback to my performance needs.

---

# Persona 2 – Professional Nutrition Coach

## Weekly Client Summary (Implemented)
As a professional nutrition coach,  
I want to see a weekly summary of each client’s calorie and macronutrient profile,  
So that I can quickly see if they are following their plan without analysing every individual meal.

## Client Dashboard Overview (Implemented)
As a professional nutrition coach,  
I want a dashboard that shows the overall status of all my clients in one place,  
So that I can manage my time efficiently and prioritise clients who need attention.

## Missing Log Indicator (Implemented)
As a professional nutrition coach,  
I want a clear message or icon showing when a client has incomplete or missing food logs,  
So that I can follow up quickly and maintain accountability.

---

# Persona 3 – Vegan, Gluten-Free Student

## Dietary Meal Suggestions
**Version 1**

As a vegan, gluten-free student,  
I want to find affordable meal suggestions that match my dietary restrictions,  
So that I can eat healthily without exceeding my budget.

**Version 2** (Implemented)

As a vegan,  i want to find meal suggestions  that match my dietary restrictions,
So that I can easily find meals to make and make sure I am getting my nutrients.

**Why it changed: **

- Recipe API planned for project had insufficient data regarding affordability or pricing
- So this feature couldn't be implemented into the system because meal costs couldn't be checked.
- The story was updated to focus on vegan meal suggestions which the API could supoort reliably
- Gluten-free functionality was removed because the API also did not provide sufficient information on that category.
- 

## Simple Vegan Targets

**Version 1**
As a physically active student,  
I want to set simple daily nutrition targets suitable for a vegan diet,  
So that I can maintain my energy levels for running and sports.

**Version 2** (Implemented - this introduced the addition of the quiz feature)
As a physically active student, I want to input my personal information so that the app can calculate suitable daily calorie and macronutrient targets and I can compare my daily food intake against targets.

**Why it changed: **
- The original story was changed because manually inputting individual nutrition targets would make the system more complex
- Due to time constraints, we instead focused on introducing a quiz that automatically calculates suitable nutrition targets based on some personal data
- This provides a simpler and quicker experience while supporting vegan users in adhering to nutritional guidelines.

## Key Nutrient Highlighting (not implemented - lower priority feature)
As a vegan user,  
I want the system to highlight key nutrients like protein, iron, and B12 in my daily intake,  
So that I can ensure I am meeting essential nutritional needs without complex calculations.

** Why it was not implemented **
- This feature was included in the initial database design, but it wasn't implemented due to time constraints and prioritisation of core functionality
- Implementing nutrient highlighting would have increased system complexity, particularly in displaying and tracking micronutrient data such as protein, iron, and B12.
- It also required ensuring that all foods in the database contained accurate micronutrient information, which was not consistently available for all entries.

## Branded Food Logging
** Version 1 **
As a student who often buys ready-made packaged meals,  
I want to quickly enter branded or pre-packaged foods into my diary,  
So that I can accurately track my intake without manually estimating values.

**Version 2**
As a student who regularly eats the same meals,
I want to save groups of ingredients as a custom meal,
So that I can quickly log the meal again in the future.

** Why it changed **
- The original feature was not prioritised because the API did not support reliable branded or restaurant meal data.
- The project instead focused on logging homemade meals and individual food items, which better matched the available API data.
- The user story was updated to allow users to save custom meals, making repeated food logging quicker and more practical for the system.

## Personalised Setup (Added - Sprint2) (Merged User story with identical vegan one above) (Implemented)
As a vegan student,  
I want to provide basic personal information when I sign up,  
So that the system can better tailor recommendations to my dietary needs.

** Why it was merged **
- This user story was introduced as part of the earlier nutrition target setup feature, where users input personal information during onboarding.
- Because it overlapped with that existing functionality, it was integrated into the same setup process rather than implemented as a separate feature.
- This avoided duplication and provided a simpler user experience while still allowing the system to tailor recommendations to vegan users.

---

# Persona 4 – Busy Working Parent

## Fast Food Search (Implemented)
As a busy working parent,  
I want to quickly search and add food from a database,  
So that logging meals takes less than a minute.

## Weekly Calorie Summary 

**Version 1**
As someone trying to lose weight,  
I want to see a simple weekly calorie summary,  
So that I can understand whether I am staying within my calorie target.

**Version 2**
As someone trying to lose weight,  
I want to see a simple weekly calorie summary,  
So that I can understand whether I am staying within my calorie target consistently and receive feedback on daily progress.

**Why it changed**
-The user story was updated to better reflect the functionality implemented in the system.
-The application provides feedback based on meals entered in the day alongside weekly summaries, rather than only showing whether the user stayed within a target overall.
-Adding “receive feedback on daily progress” made the story more accurate to the final design and clarified how users interact with the calorie tracking feature.

## Saved Meals (Implemented)
As someone who cooks similar meals during the week,  
I want to save meals and log them again quickly,  
So that I don’t waste time re-entering food.

## Simple Macro Breakdown 
**Version 1** (Implemented)
As someone new to nutrition,  
I want a clear breakdown of protein, carbs and fats,  
So that I can understand whether my meals are balanced.
**Version 2** (Implemented)
As someone new to nutrition,  
I want a clear breakdown of protein, carbs and fats compared to recommended guidelines,  
So that I can better understand whether my eating habits and improve on them if needed.

** Why it changed **
- The story was expanded to include a comparison against the recommended nutritional guidelines rather than just calorie targets.
- This improvement provided users with more meaningful feedback about their overall diet and eating habits.

## Quick Recipes 
** Version 1**
As a busy parent cooking for a family,  
I want simple, quick recipes with prep time shown,  
So that I can cook healthy meals without spending too much time.

**Version 2**
As a busy parent cooking for a family,
I want to search for recipes using ingredients I already have,
So that I can easily find meals I am able to cook at home.

** Why it changed: **
- The original focus on recipe preparation time was less relevant to the main recipe search functionality implemented in the application.
- The updated story focused on searching for recipes using ingredients the user already has, which was more practical to implement and better supported meal planning.
- This feature helped users find suitable meals more easily, reduced the need for extra ingredients, and aligned better with the available API functionality.

## Optional Onboarding (Added - sprint2) (Implemented)
As a busy working parent,  
I want the option to skip personal setup,  
So that I can start using the app quickly without unnecessary steps.

---

# Persona 5 – Undergraduate Student (Weight Loss)

## Daily Food Logging (Implemented)
As a person trying to lose weight,  
I want to log the food I eat each day,  
So that I can understand how many calories I consume.

## Daily Calorie Total (Implemented)
As a person trying to lose weight,  
I want to see my total calorie intake for the day,  
So that I know whether I am within my target range.

## Daily Goal Setting

**Version 1**
As a person trying to lose weight,  
I want to set a daily calorie goal,  
So that I can control my energy intake consistently.

**Version 2**
As a person trying to lose weight,
I want a system that calculates a recommended daily calorie goal for me,
So that I can better manage my energy intake consistently.

**Why it changed**
- The original user story required users to manually set their own calorie goals, which could be confusing or inaccurate for some users.
- The updated version allows the system to automatically calculate a recommended calorie goal using the user’s personal information.
- This created a simpler and more user-friendly experience while providing more suitable calorie targets for users.

## Weight & Calorie History 
**Version 1**
As a person trying to lose weight,  
I want to view my weight and calorie history over time,  
So that I can see whether my efforts are working.

**Version 2**

As a user trying to manage my diet,
I want to view my calorie and macronutrient history over time,
So that I can track my eating habits and daily progress.

**Why it changed**
- The original user story included weight tracking, but this functionality was not implemented in the system.
- The updated version focuses on features that were implemented, including the food diary, weekly graphs, daily progress bars, and calendar-based progress tracking.
- This better reflected the final system functionality by allowing users to review calorie and macronutrient trends over time and monitor whether they were staying on track with their goals.

## Goal-Based Setup (Added Sprint2) (Impplemented)
As a person trying to lose weight,  
I want to set my goal during signup,  
so that I can receive more relevant calorie guidance and track progress effectively.

---

# Persona 6 – Dietician

## Filter Client Diaries
**Version 1**

As a dietician,  
I want to view and filter my clients’ food diaries in one place,  
So that I can quickly understand their current eating habits and identify areas for improvement without manual tracking.

**Version 2**
As a dietician,
I want to quickly select and access a client’s data,
So that I can efficiently review their dietary progress.

** Why it changed **

- Viewing full food diaries was not implemented as it would require professionals to go through extensive logs
- This would be time-consuming and inefficient when managing multiple clients
- Professionals benefit more from quick, high-level summaries rather than detailed raw data
- The system was refined to prioritise fast access to key client information via a dashboard

## Nutrient Trend Summaries
**Version 1**
As a dietician,
I want summaries of clients’ nutrient intake and eating patterns over time,  
So that I can detect nutritional deficiencies and unhealthy trends based on evidence.

**Version 2** (Implemented)
As a dietician, I want summaries. I want to see an easy and quick-to-read summary of my client's eating patterns over time, whenever my client is staying on track or not, so that I can give appropriate feedback when necessary and easily unhealthy trends.

** Why it changed **
- The original story focused on detecting specific nutritional deficiencies, which requires detailed nutrient data and more complex analysis
- In the implemented system, only high-level summaries (e.g. calorie trends and general patterns) are available
- A simplified summary better supports quick decision-making and aligns with the dashboard-style interface
- Refined the story to focus on clarity and usability rather than deep nutritional analysis
- Ensures dieticians can quickly assess whether clients are on track without needing detailed breakdowns

## Personalised Recommendations
** Version 1 **

As a dietician,  
I want to send personalised recommendations linked to a client’s logged meals and nutrient data,  
So that my advice is relevant, doable, and based on their actual dietary behaviour.

**Version 2**
As a dietician,  
I want to send personalised recommendations to clients through a messaging system,  
So that I can provide tailored advice based on their dietary data.

**Why it Changed: **
- Removed direct link to client meal and nutrient data
- In the current system design, professionals do not have direct access to clients’ detailed food logs
- This meant recommendations could not be automatically or directly linked to logged meal data
- The original story assumed access that was not implemented in the system
- Refined the story to focus on communication via messaging
- This allows professionals to provide personalised advice without requiring direct data integration

---

# Persona 7 – Elderly User

## Accessible Interface (Implemented)
As an elderly user with limited technical confidence,  
I want a clear interface with large text and clearly labelled buttons,  
So that I can confidently use the system without confusion or frustration.

## Guided Logging (Implemented)
As an elderly user,  
I want to log my meals in a simple, guided process with visible confirmation when saved,  
So that I feel reassured my information has been recorded correctly.

## Simple Daily Summary (Implemented)
As an elderly user,  
I want to see a straightforward daily summary of my eating habits with clear explanations instead of technical terms,  
So that I can easily understand whether I am eating healthily.

## Simple Setup Process (Implemented)
As an elderly user,  
I want a simple and optional onboarding process,  
So that I do not feel overwhelmed when first using the system.