# ☕ Brewly

A native Android coffee ordering app built with Java, XML layouts and Firebase. Customers customise a drink, pay through a sandbox wallet checkout and follow their order status, while staff manage orders from an admin screen.

![Platform](https://img.shields.io/badge/platform-Android-3DDC84)
![Language](https://img.shields.io/badge/language-Java-orange)
![Backend](https://img.shields.io/badge/backend-Firebase-FFCA28)
![Min SDK](https://img.shields.io/badge/minSdk-24-blue)

## Features

**Customers**
- Coffee menu with unavailable options clearly marked
- Customisation by size, bean, strength and temperature
- Cart with quantity controls and totals, saved locally in SQLite
- JazzCash and Easypaisa checkout in test mode
- Order history with live Preparing / Ready status
- Local notification when an order is ready
- Profile settings for name, default size, alerts and sound

**Staff**
- Email and password login
- Real-time order list
- Mark orders as Preparing or Ready

## Tech Stack

| Area | Tools |
|---|---|
| Language and UI | Java, XML, View Binding, Material Components |
| Cloud | Cloud Firestore, Firebase Authentication |
| Local storage | SQLite (cart), SharedPreferences (profile) |
| Payments | WebView with JazzCash / Easypaisa sandbox support |
| Build | Gradle 8.7, Android Gradle Plugin 8.5.2 |

## Getting Started

**Requirements:** Android Studio Koala or newer, JDK 17, a Firebase project and a device or emulator running Android 7.0 (API 24) or later.

1. Clone the repository.
   ```bash
   git clone https://github.com/Areebijiaz/brewly-android.git
   ```
2. Open the folder in Android Studio.
3. In the Firebase console, create a project and add an Android app with the package name `com.brewly.app`.
4. Download `google-services.json` and place it in `app/`.
5. Enable **Cloud Firestore** and **Authentication > Email/Password**, then add a staff user.
6. Publish the rules in `firestore.rules`.
7. Sync Gradle and run the app.

## Test Payments

Without merchant credentials, the app opens a built-in test page. Enter any `03xxxxxxxxx` number and a 4-digit MPIN. No real money is transferred.

To use the gateway sandboxes, add your credentials to `PaymentConfig.java`. Do not commit them.

## Project Structure

```
app/src/main/
├── java/com/brewly/app/   Activities, fragments, adapters and data classes
├── res/                   Layouts, drawables, menus and themes
└── assets/                Sandbox payment page
```

## Limitations

This is a prototype, not production ready.

- Firestore rules allow public reads of orders and public writes to the order counter.
- Customers have no login and are identified by an anonymous ID stored on the device.
- Payment requests are signed inside the app. A real app must sign and verify them on a server.
- "Ready" notifications arrive only while the app process is alive (no FCM).

## Author

**Areeb Ejaz**
[Portfolio](https://areebejaz.vercel.app) · [GitHub](https://github.com/Areebijiaz) · [LinkedIn](https://linkedin.com/in/areeb-ejaz)
