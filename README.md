# SpiceKart Rider

**SpiceKart Delivery Partner App**

SpiceKart Rider is a Flutter-based delivery partner application designed for managing deliveries, orders, rider status, earnings, profile settings, and other delivery partner activities.

---

## Features

### Conditional Navigation Based on Status

The app provides different dashboard experiences based on the delivery partner's current status.

### When Status is Active

- **Feed Tab**: Shows Available Orders and My Orders with a tabbed interface
- **Gigs Tab**: Shows gigs and additional delivery opportunities
- **Pockets Tab**: Wallet and financial management
- **More Tab**: Settings, profile management, app settings, support, and account actions

### When Status is Inactive

- **Feed Tab**: Shows statistics, earnings, performance metrics, and quick actions
- **Gigs Tab**: Shows gigs and additional delivery opportunities
- **Pockets Tab**: Wallet and financial management
- **More Tab**: Settings, profile management, app settings, support, and account actions

---

## Status Management

- Toggle between Active and Inactive status using the switch in the top-left header of the Feed page
- Status is available in both Orders and Statistics views
- Status is persisted locally
- Status is synchronized with the backend
- Real-time status updates with visual feedback

---

## Key Components

- `Dashboard`: Main component responsible for conditional navigation
- `HomePageWithStatus`: Displays Available Orders/My Orders when active and Statistics when inactive
- `MorePage`: Settings and account management
- `ProfilePage`: Dedicated delivery partner profile management
- Status management using the BLoC pattern

---

# Tech Stack

- Flutter
- Dart
- BLoC / flutter_bloc
- Firebase
- Firebase Cloud Messaging
- Google Maps
- REST APIs
- Android

---

# Installation & Setup

## Prerequisites

Before setting up the SpiceKart Rider app, make sure the following are installed:

- Flutter SDK
- Dart SDK
- Android Studio
- Android SDK
- Git
- Java JDK

Check Flutter installation:

```bash
flutter doctor