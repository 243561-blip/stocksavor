
# StockSavor – Restaurant Inventory & Expiry Tracker

**A smarter way to manage kitchen inventory, monitor food freshness, and reduce unnecessary waste.**

StockSavor is a mobile-based inventory management application developed using Flutter and Firebase as a 5th-semester Mobile Computing project (BSCS). It helps restaurants and commercial kitchens organize their stock, keep track of expiry dates, monitor item usage, and maintain better control over inventory.

## Project Overview

Managing inventory in a busy kitchen can be challenging. Food products are often purchased in large quantities, making it difficult to track available stock and expiry dates. This can lead to forgotten items, unnecessary purchases, food spoilage, and financial losses.

StockSavor addresses these challenges through a centralized mobile application that makes inventory tracking and expiry monitoring easier and more organized.

## Key Features

- **Expiry Monitoring:** Organize products into colour-coded categories based on their remaining shelf life: 3, 7, 15, and 30 days, along with expired items.
- **Expiry Notifications:** Receive local reminders 30, 15, 7, 3, and 1 day before an item's expiry, as well as on the expiry date. Notifications work offline.
- **FIFO-Based Stock Management:** Identify items that should be used first to minimize food spoilage.
- **Duplicate Stock Detection:** Get warnings when similar stock entries already exist.
- **Low Stock Alerts:** Identify products that need to be restocked.
- **Usage Tracking:** Record stock consumption and maintain inventory activity history.
- **Reports & Analytics:** Review inventory reports, wastage records, and financial summaries.
- **Role-Based Access:** Provide different permissions to Owners, Admins, and Staff members.
- **Theme Customization:** Switch between Light, Dark, and System themes.

## User Roles & Permissions

StockSavor uses three user roles to control access to application features.

| Role | Permissions |
|---|---|
| **Owner** | Manages Admin and Staff accounts, accesses financial and waste reports, and views the complete activity history. |
| **Admin** | Manages Staff accounts, adds and updates stock, handles deletion and disposal, manages suppliers, and views reports. |
| **Staff** | Adds inventory items, records stock usage, monitors expiry dates, and receives alerts. Cannot access prices or delete stock. |

**Account Management:** Public registration is disabled. The first Owner account is initialized through a one-time setup process. After setup, the Owner can create Admin and Staff accounts, while Admins can create Staff accounts.

## Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform mobile application development |
| Dart | Application programming language |
| Firebase Authentication | Secure user authentication |
| Cloud Firestore | Cloud-based inventory and user data storage |
| Firestore Security Rules | Server-side access control |
| Provider | State management |
| flutter_local_notifications | Local expiry reminders |
| shared_preferences | Local application preferences |

## Project Directory Structure

```text
lib/
├── core/
│   ├── constants
│   ├── theme
│   ├── expiry rules
│   └── formatters
│
├── models/
│   ├── user
│   ├── stock item
│   ├── supplier
│   └── log models
│
├── services/
│   ├── authentication
│   ├── stock management
│   ├── user management
│   ├── suppliers
│   ├── activity logs
│   ├── notifications
│   └── setup
│
├── providers/
│   ├── session
│   ├── stock
│   └── theme
│
├── widgets/
│   └── shared UI components
│
└── screens/
    ├── authentication
    ├── home
    ├── stock
    ├── expiry
    ├── alerts
    ├── admin
    ├── owner
    └── common
```

## Application Screenshots

### 1. Authentication

The login screen provides access to registered users.

![Login Screen](screenshots/login.jpg)

### 2. Dashboard

The dashboard provides an overview of inventory information and important stock activities.

![Dashboard](screenshots/dashboard1.jpg)

![Dashboard Overview](screenshots/dashboard2.jpg)

### 3. Stock Management

View and manage available kitchen inventory.

![Stock Management](screenshots/stock.jpg)

### 4. Expiry Tracking

Monitor products according to their remaining shelf life and identify expired inventory.

![Expiry Tracking](screenshots/expiry1.jpg)

![Expiry Categories](screenshots/expiry2.jpg)

### 5. Alerts & Notifications

Stay informed about upcoming expirations and inventory-related alerts.

![Alerts](screenshots/alerts.jpg)

### 6. Additional Features

![More Features](screenshots/more1.jpg)

![Additional Options](screenshots/more2.jpg)

### 7. Reports

Access inventory reports and review waste and financial information.

![Reports](screenshots/reports.jpg)

### 8. User Profile

View personal account information and profile details.

![Profile](screenshots/profile.jpg)

### 9. Dark Mode

The application also supports a dark interface for improved viewing comfort.

![Dark Theme](screenshots/darkmode.jpg)

### 10. Account Management

Authorized users can create accounts according to their assigned permissions.

![Create Account](screenshots/createaccount.jpg)

## Installation & Setup

Follow these steps to run StockSavor locally.

**Prerequisites**
- Flutter SDK
- Dart SDK
- Android Studio
- Firebase account

**Step 1: Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/stocksavor.git
cd stocksavor
```

**Step 2: Install dependencies**

```bash
flutter pub get
```

**Step 3: Configure Firebase**

1. Create a new Firebase project.
2. Enable Email/Password authentication.
3. Create a Cloud Firestore database.
4. Configure Firebase for Android using FlutterFire CLI.

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

5. Generate the Firebase configuration file at `lib/firebase_options.dart`.

**Step 4: Configure Firestore Security Rules**

Publish the provided `firestore.rules` file in your Firebase Console.

**Step 5: Run the application**

```bash
flutter run
```

**Step 6: Initial Setup**

Follow `SETUP.md` to configure Android notification settings and initialize the first Owner account.

## Important Project Files

- `firestore.rules` – Firestore database security and access permissions.
- `SETUP.md` – Initial account setup and notification configuration.
- `lib/firebase_options.dart` – Firebase configuration generated for your project.

## Project Team

**Instructor:** Muhammad Rashaf Jamil Khan

**Group Members:**

| Name | Registration Number |
|---|---|
| Aqsa Qayyum | 243547 |
| Ayesha Shabbir | 243561 |
| Amna Farooq | 243565 |

**Department:** Computer Science  
**Program:** BS Computer Science (BSCS)  
**Semester:** 5th Semester  
**Project Course:** Mobile Computing

---

*StockSavor – Better Inventory Management, Less Food Waste.*
