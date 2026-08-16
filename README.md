# 🍔 FoodCourt — Android Food Ordering System

A native Android mobile application built in Java for cafeteria item discovery, shopping cart management, user ordering, and administrative food menu management.

---

## ✨ Features

* **User Authentication:** User login, account registration, and personalized profile management.
* **Food Item Catalog:** Browse food menus with categories, pricing, item descriptions, and visual cards.
* **Shopping Cart & Checkout:** Add items to cart, adjust quantities, review order totals, and submit checkout requests.
* **Order History & Tracking:** Detailed order confirmation summaries, past order listings, and order item breakdowns.
* **Admin Management Dashboard:** Administrative login portal to add, edit, and manage available food items and inspect registered users.

---

## 🛠️ Tech Stack

* **Platform:** Android Mobile (API Min SDK 24 / Target SDK 34)
* **Language:** Java
* **Build System:** Gradle (`build.gradle.kts`)
* **Backend Services:** Google Services / Firebase integration

---

## 📁 Key Activity Architecture

```
app/src/main/java/com/example/foodcourt/
├── IntroActivity.java                # Application onboarding splash/intro
├── LoginActivity.java                # Customer login authentication
├── RegistrationActivity.java         # New customer account registration
├── UserDashboardActivity.java        # Main catalog & menu browsing dashboard
├── FoodItemDetailsActivity.java      # Food description & detail viewer
├── CartActivity.java                 # Cart management & price calculation
├── OrderSummaryActivity.java         # Order checkout confirmation
├── OrderHistoryActivity.java         # Customer past orders archive
├── AdminLoginActivity.java           # Store administrator login
├── AdminDashboardActivity.java       # Admin control panel
├── AddFoodActivity.java              # Admin food item creator
└── EditFoodActivity.java             # Admin food item editor
```

---

## 🚀 Getting Started

### Prerequisites

* **Android Studio:** Hedgehog (2023.1.1) or newer
* **Java Development Kit (JDK):** JDK 17 or higher
* **Android SDK:** API Level 34

### Building & Running

1. **Clone the repository:**
   ```bash
   git clone https://github.com/thelokeshsain/FoodCourt.git
   ```

2. **Open in Android Studio:**
   * Launch Android Studio.
   * Select **Open** and choose the `FoodCourt` directory.

3. **Sync Gradle:**
   * Allow Android Studio to download dependencies and sync Gradle files.

4. **Run the App:**
   * Select an Android Virtual Device (AVD) running Android 7.0 (API 24) or higher.
   * Click **Run (Shift + F10)**.

---

## 📄 License

Created for educational and Android application development demonstrations.
