## Initial Phase

The project started by setting up the main database structure for the app. This included the core tables for users, roles, clients, professionals, foods, recipes, food logs, and the relationships between them. At this point, the database covered the basic features we needed, such as user accounts, assigning roles as well as some feature we planned to do in the next few sprints like: tracking food, storing recipes, and linking clients with professionals.

<img width="1341" height="636" alt="image" src="https://github.com/user-attachments/assets/7ece6b21-2b78-4ff9-9a85-de20a3a93fe7" />

## Phase 2

After the first version, we expanded the food and recipe tables so they could store more detailed information. The foods table was updated with USDA food IDs(this made it easier to seed the database), macronutrients, fibre, sugar, minerals, and vitamins. The recipes table was also changed so it could store external recipe details, like MealDB IDs, categories, areas, and thumbnail images.

<img width="1142" height="697" alt="image" src="https://github.com/user-attachments/assets/1079c720-b27d-4100-91a5-52d4b8ef326b" />

## Phase 3

The food log table was changed so diary entries linked directly to users, instead of only being linked to clients. This made the diary system fit better with the login system, because each food log could be connected back to the user account that created it.

<img width="1185" height="677" alt="image" src="https://github.com/user-attachments/assets/9348bf6a-bc21-4c8a-9253-54552ac6a43f" />

## Phase 4

The clients table was updated to work with the sign-up quiz and the client profile page. Some fields were made nullable so users did not have to answer every quiz question if they did not want to. We also added fields like age, gender, goal, daily calorie goal, first name, and last name, so the app could store more personalised client information.

<img width="980" height="620" alt="image" src="https://github.com/user-attachments/assets/6c7c468b-6a8f-46ee-a51e-4263707ce666" />

## Phase 5

We added a favourites table so users could save recipes to their account. This meant their saved recipes would still be there after refreshing the page or logging back in. The table links users and recipes with a composite primary key, which also stops the same user from saving the same recipe more than once.

<img width="1071" height="692" alt="image" src="https://github.com/user-attachments/assets/91fa746d-990f-4a1f-9167-76626ab34339" />

## Phase 6 

We added a recipe reviews table so users could rate recipes and leave comments. Each review stores the recipe, the user who wrote it, the rating, the comment, and the time it was created. This made the recipe detail page more useful because recipes could now show feedback from other users.

<img width="1047" height="682" alt="image" src="https://github.com/user-attachments/assets/b291ab86-b1b7-461a-a460-b6df6779b4e9" />

## Phase 7

We added saved meal tables so clients could save groups of foods as reusable meals. The saved_meals table stores the name of the meal and the client it belongs to. saved_meal_foods stores the foods and gram amounts inside that meal.

<img width="1122" height="732" alt="image" src="https://github.com/user-attachments/assets/4064afda-587e-4af2-ab75-bf7ef2539962" />

## Phase 8

Messaging was added so clients and professionals could talk to each other in the app. The chats table stores the chat between a client and a professional, and the messages table stores the actual messages. Each message includes the sender, the message body, when it was created, and an optional read time.

<img width="905" height="725" alt="image" src="https://github.com/user-attachments/assets/25584bed-8705-45d3-af83-d486a10e2111" />

## Phase 9

The client-professional link table was updated with a consent_given field. We added this so the system could record whether a client had agreed to share their data with a professional. This made the professional linking feature clearer and made sure there was a record of the client giving permission.

## Relationship Notes / Class Structure

- Each `User` is assigned a role through the `user_roles` table.
- A user can act as either a `Client` or a `Professional`.

- The `clients` table extends the base `users` table with additional health-related information including age, gender, weight, height, goals, and daily calorie targets.

- The `professionals` table extends the base `users` table with professional-specific information such as organisation, job title, and biography.

- The relationship between clients and professionals is managed through the `client_professional_link` table.  
  Initially, the system design supported a many-to-many relationship where clients could be linked to multiple professionals. During development, this was simplified to a one-to-many relationship to better match the intended user flow and reduce unnecessary complexity.

  In the final design:
  - one professional can manage multiple clients
  - each client is linked to only one professional

  The table also stores whether consent has been given by the client, which is the only condition in which a link can be formed.

- A client can create multiple `food_logs`. Each food log stores information about a meal entry including the meal type, notes, and log date.

- Each `food_log` can contain multiple `food_log_items`.

  Each `food_log_item` links:
  - one food log
  - one food item
  - and a quantity value

- The `foods` table stores nutritional information for foods, including macronutrient data such as calories, protein, carbohydrates, and fats per 100g.

  > The table was designed to support additional nutritional fields for future expansion.

- Recipes are stored in the `recipes` table. Recipes contain metadata such as category, area, thumbnail image, and instructions.

- The `recipe_ingredients` table creates a many-to-many relationship between `recipes` and `foods`, allowing recipes to contain multiple food ingredients and foods to appear in multiple recipes.

- Users can save favourite recipes through the `user_favourite_recipes` table.

- Users can leave ratings and comments on recipes through the `recipe_reviews` table.

- Clients can save meals using the `saved_meals` table by adding multiple ingredients and saving them under a custom name.

- Individual foods within saved meals are stored in the `saved_meal_foods` table, creating a relationship between saved meals and foods.

- Communication between clients and professionals is handled through the `chats` and `messages` tables.

  - A chat links one client and one professional
  - A chat can contain multiple messages
  - Messages store sender information, timestamps, and read status