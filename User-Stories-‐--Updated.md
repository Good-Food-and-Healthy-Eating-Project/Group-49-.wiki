# User Stories Changed During the Project

This section explains which user stories were changed or updated throughout the project and why those changes were made.

---


## 1. Micronutrient Tracking Changed to Macro Tracking

### Original User Story

> As a competitive athlete, I want to track key micronutrients like iron and vitamin D alongside my macros so that I can support performance and recovery without needing complex analysis.

> As a vegan user, I want the system to highlight key nutrients like protein, iron, and B12 in my daily intake so that I can ensure I am meeting essential nutritional needs without complex calculations.

### Updated User Story

> As a competitive athlete, I want to track my macros like fats, carbohydrates, protein, and calories so that I can support daily targets and specific goals based on my sport.

### Justification

Towards the end of the project, after the food log page had already been created to display calories, protein, fats, and carbohydrates, we decided that adding detailed micronutrient tracking, such as iron and vitamin D, would make the feature more complex than necessary. The main purpose of the application is to help users track their daily food intake in a simple and understandable way. For the average user, macro tracking is more useful because it directly supports common goals such as weight loss, muscle gain, maintenance, and general sports performance. Adding micronutrients would require more detailed food data and could make the page harder to read and use. Because of this, we changed the user story to focus on macros, as this better matched the features already implemented and kept the application practical, clear, and relevant to most users.

---

## 2. Personalised Recommendations Changed to Messaging System

### Original User Story

> As a dietician, I want to send personalised recommendations linked to a client’s logged meals and nutrient data so that my advice is relevant, doable, and based on their actual dietary behaviour.

### Updated User Story

> As a dietician, I want to be able to communicate by sending messages to my clients so that I can offer relevant advice based on their dietary behaviour.

### Justification

This feature was developed towards the end of the project, so we decided to reduce the scope to something more realistic within the remaining timeframe. The original idea included broader functionality, such as allowing trainers to add notes to client food logs or pin advice directly onto a client’s dashboard. While this would have been useful, it would have required more time to design, implement, test, and integrate properly. Instead, we changed the feature to a messaging system, which still allows communication between the trainer and client but in a simpler and more achievable way. This kept the feature useful while making sure it could be completed to a good standard within the time available.

--- 

## 3. Weekly overview to Monthly

### Original User Story

>As someone trying to lose weight,
I want to see a simple weekly calorie summary,
So that I can understand whether I am staying within my calorie target.

### Updated User Story

>I want to see a simple weekly and monthly calorie summary,
So that I can understand whether I am staying within my calorie target.

### Justification
This user story was updated to include weekly and monthly summaries. The original story only focused on a weekly summary, which is useful for short-term tracking, but calorie and weight-related goals are usually long-term. Because of this, adding a monthly summary gives users a wider view of their progress over time. The monthly summary would help users identify longer term patterns, such as whether they are consistently staying within their calorie target across several weeks. This makes the feature more useful because users can track both their short-term weekly progress and their longer-term monthly progress in one system.

---



## 4. Affordability

### Original User Story

> As a vegan, gluten-free student,
I want to find affordable meal suggestions that match my dietary restrictions,
So that I can eat healthily without exceeding my budget.

> As a vegan, gluten-free student,
I want to find affordable meal suggestions that match my dietary restrictions,
So that I can eat healthily without exceeding my budget.

### Updated User Story

> As a vegan,  i want to find meal suggestions  that match my dietary restrictions,
So that I can eat healthily without exceeding my budget.

### Justification
This user story was updated because the recipe API planned for the project did not include affordability or pricing data. Because this data was not available, the system would not be able to check whether a meal was affordable or within a student’s budget. For this reason, the user story was changed to focus on vegan and gluten-free meal suggestions instead. This would still support the user’s dietary restrictions and would be more realistic to implement within the recipe page using the data available from the API. We also removed gluten free since our API didn't have a section for meals that were gluten free an decided to stick with just a vegan search option and tag on meals.

---

## 5. Dietician seeing client summaries

### Original User Story

> As a dietician,
I want summaries of clients’ nutrient intake and eating patterns over time,
So that I can detect nutritional deficiencies and unhealthy trends based on evidence

### Updated User Story

> As a dietician, I want to see monthly summary of my clients and eating patterns over time,
So that I can detect how progress is going based if they are hitting there goals.

### Justification
This user story was updated because the original version was too broad and focused on detecting nutritional deficiencies, which would require more detailed nutrient tracking than the application was planned to include. Since the system mainly focuses on calories and macros, it would be more realistic to base progress tracking on whether clients are meeting their goals. A monthly summary would be more suitable because diet and progress changes are usually tracked over a longer period of time, rather than from a single day or week. This would allow the dietician to see clearer patterns in the client’s eating behaviour and understand whether they are consistently hitting their targets. This updated story also better matches the features developed in the application so far, as it focuses on goal progress and eating patterns instead of detailed clinical nutrient analysis.

---



## 6. Pre packaged foods

### Original User Story

> As a student who often buys ready-made packaged meals,
I want to quickly enter branded or pre-packaged foods into my diary,
So that I can accurately track my intake without manually estimating values.

### Updated User Story

> As a student who tracks their meals,
I want to manually add freshly made meals and individual food items into my diary,
So that I can record my intake using clear nutritional values.

### Justification
This user story was updated because branded packaged meals and restaurant meals were not one of the highest-priority features for the project. The original API also did not support the required data for logging pre-made meals or popular restaurant meals, so implementing this feature would not have been realistic within the project scope. The focus was aimed towards logging freshly made meals and individual food items. This was more suitable for the application because these foods are more likely to need tracking support, while packaged meals often already display nutritional information on their labels. The updated user story therefore better matched the available API data and the main food logging features planned for the system.


---


## 7. Prep time

### Original User Story

> As a busy parent cooking for a family,
I want simple, quick recipes with prep time shown,
So that I can cook healthy meals without spending too much time.

### Updated User Story

> As a busy parent cooking for a family,
I want to find recipes based on ingredients i have,
so that I can find recipe where I know I have the right ingredients to cook the recipe.

### Justification
This user story was updated because the original version focused on recipe preparation time, but this was less aligned with the main recipe functionality planned for the application. The updated version focuses on searching for recipes based on ingredients the user already has, which would make the feature more practical and useful for everyday meal planning. For a busy parent, knowing what they can cook with ingredients already available at home would save time and reduce the need to search through unsuitable recipes. This would also help users avoid choosing recipes that require ingredients they do not have. The updated user story therefore better matches the recipe search feature and supports a clearer, more achievable user need.

---