## User Stories → Feature Mapping

This page shows how user stories informed the features implemented in the system.

The system was designed for:
- subscribers (general users)
- health professionals (dieticians / nutrition coaches)

Features were prioritised based on:
- core functionality required by the specification
- frequency across personas
- usability and simplicity

---

## Core Features (MVP)

### 1. Authentication & Role-Based Access
Supports login and signup for both users and professionals.

**User Stories Covered:**
- Optional Onboarding (Busy Parent)
- Personalised Setup (Vegan Student)
- Onboarding Personalisation (Athlete)

**Features:**
- User login / signup
- Professional login / signup
- Role-based access

---

### 2. Food Logging System
Allows users to search, add, and track meals.

**User Stories Covered:**
- Daily Food Logging (Student)
- Quick Logging (Athlete)
- Fast Food Search (Busy Parent)
- Guided Logging (Elderly User)

**Features:**
- Search meals / ingredients
- Add custom ingredients
- Save meals
- Add meals to diary

---

### 3. Calorie Tracking & Daily Summary
Displays daily calorie intake and progress.

**User Stories Covered:**
- Daily Calorie Total (Student)
- Simple Daily Summary (Elderly User)

**Features:**
- Daily calorie goal
- Progress tracking
- Daily summary feedback

---

### 4. Macro Breakdown (Basic Nutrition Feedback)
Provides macronutrient information.

**User Stories Covered:**
- Simple Macro Breakdown (Busy Parent)
- Macro Comparison (Athlete)

**Features:**
- Protein / carbs / fat tracking
- Daily macro values

**Note:**
- Macros are displayed but not fully compared to target ranges

---

### 5. Trends & Progress Tracking
Allows users to view progress over time.

**User Stories Covered:**
- Weekly Trends (Athlete)
- Weight & Calorie History (Student – refined)

**Features:**
- Calendar tracking
- 7-day trend graph
- Daily status (on track / off track / missing log)

---

### 6. Goal Setting & Personalisation
Customises targets based on user input.

**User Stories Covered:**
- Daily Goal Setting (Student – updated)
- Goal-Based Setup (Student)
- Simple Vegan Targets (refined)

**Features:**
- User input (age, weight, etc.)
- Automatic calorie target calculation
- Personalised goals

---

## Professional Features (Core System Requirement)

### 7. Professional Dashboard & Client Management
Allows professionals to manage and monitor clients.

**User Stories Covered:**
- Client Dashboard Overview (Nutrition Coach)
- Weekly Client Summary (Nutrition Coach)
- Filter Client Diaries (Dietician – refined)

**Features:**
- View all clients
- Access summary-level data
- Quick client navigation

---

### 8. Client Detail View
Provides insight into individual client progress.

**User Stories Covered:**
- Nutrient Trend Summaries (Dietician – refined)

**Features:**
- Calendar tracking
- Trend graph
- Daily performance indicators

---

### 9. Missing Log Indicator
Highlights when clients have not logged meals.

**User Stories Covered:**
- Missing Log Indicator (Nutrition Coach)

**Features:**
- “Missing log” labels
- Visual alerts on dashboard

---

### 10. Messaging System
Supports communication between professionals and clients.

**User Stories Covered:**
- Personalised Recommendations (Dietician – refined)

**Features:**
- View conversations
- Send advice to clients

**Why:**
- Enables personalised recommendations without requiring direct access to detailed food logs

---

## Secondary Features (Should Have)

### 11. Food Diary (Weekly View)
Displays historical food and nutrition data.

**User Stories Covered:**
- Weekly Calorie Summary (Busy Parent)
- Nutrient Trend Summaries (Dietician)

**Features:**
- Weekly breakdown
- Daily summaries

---

### 12. Saved Meals
Allows users to reuse meals.

**User Stories Covered:**
- Saved Meals (Busy Parent)
- Branded Food Logging (refined)

**Features:**
- Save custom meals
- Reuse meals quickly

---

## Extended Features (Could Have)

### 13. Recipe & Meal Suggestions
Provides recipe search and meal ideas.

**User Stories Covered:**
- Dietary Meal Suggestions (Vegan Student – refined)
- Quick Recipes (Busy Parent – refined)

**Features:**
- Recipe search
- Ingredient-based search
- Favourites

**Note:**
- Limited by API (no pricing / full dietary filtering)

---

### 14. Micronutrient Tracking
(Not implemented – lower priority)

**User Stories Covered:**
- Micronutrient Tracking (Athlete)
- Key Nutrient Highlighting (Vegan User)

**Reason:**
- Required more detailed nutritional data
- Not supported consistently by API