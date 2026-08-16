# FoodCourt — Android Food Ordering Application

A native Android mobile application built in Java for cafeteria menu browsing, cart checkout, order history viewing, and admin food management.

---

## Features

* **User Authentication:** User login, registration, and profile viewing.
* **Menu Browsing:** Food item catalog with categories, prices, and item descriptions.
* **Cart & Orders:** Add items to cart, compute totals, place orders, and review past order history.
* **Admin Dashboard:** Admin login with tools to add, edit, and manage food items and view registered users.

---

## Tech Stack

* **Platform:** Android Mobile (Min SDK 24 / Target SDK 34, Compile SDK 34)
* **Language:** Java
* **Build System:** Gradle (`build.gradle.kts`)
* **Backend Services:** Google Services / Firebase

---

## Key Activities

```
app/src/main/java/com/example/foodcourt/
├── IntroActivity.java                # Welcome screen
├── LoginActivity.java                # User login
├── RegistrationActivity.java         # Account registration
├── UserDashboardActivity.java        # Menu and food catalog
├── FoodItemDetailsActivity.java      # Food item view
├── CartActivity.java                 # Cart and total calculation
├── OrderSummaryActivity.java         # Order confirmation
├── OrderHistoryActivity.java         # Customer past orders
├── AdminLoginActivity.java           # Admin login
├── AdminDashboardActivity.java       # Admin dashboard
├── AddFoodActivity.java              # Add food item
└── EditFoodActivity.java             # Edit food item
```

---

## Getting Started

### Prerequisites

* Android Studio (2023.1+ or newer)
* JDK 17
* Android SDK 34

### Running the App

1. Clone the repository:
   ```bash
   git clone https://github.com/thelokeshsain/FoodCourt.git
   ```
2. Open the project in Android Studio.
3. Allow Gradle to sync dependencies.
4. Run on an Android emulator or device running Android 7.0 (API 24) or higher.
