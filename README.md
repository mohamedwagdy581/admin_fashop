<div align="center">

# 🛠️ Fashop Admin

**The admin companion for the Fashop fashion store: manage categories, brands and products from a Flutter app backed by Firebase.**

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![BLoC](https://img.shields.io/badge/State-Cubit-8A2BE2?style=flat-square)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS-success?style=flat-square)

</div>

<!-- SCREENSHOTS: add 3-4 images in /screenshots and paste the gallery here -->

> This is the **admin app**. The customer-facing store lives here: [fashion](https://github.com/mohamedwagdy581/fashion).

## ✨ Features

- **Admin login** with Firebase Auth: email & password or **Sign in with Google**; the session is cached with `shared_preferences`
- **Dashboard / Manage** switcher in the app bar
- **Dashboard** overview cards: Revenue, Users, Categories, Products, Sold, Orders and Return (sample figures for now)
- **Add category** and **Add brand** dialogs that write to Cloud Firestore
- **Add product** form:
  - Pick **three product images** from the gallery and upload them to **Firebase Storage**
  - Category and brand **dropdowns loaded from Firestore**
  - Size checkboxes for clothing (S to 6XL) and numeric sizes (30 to 48)
  - Name, quantity and price fields with form validation

## 🧱 Tech stack

| Layer | Tools |
|---|---|
| State management | `flutter_bloc` / `bloc` (Cubit) |
| Backend | `firebase_core`, `firebase_auth`, `cloud_firestore`, `firebase_storage`, `google_sign_in` |
| Local storage | `shared_preferences` |
| Media & IDs | `image_picker`, `uuid` |
| UI | `fluttertoast`, `font_awesome_flutter`, `hexcolor` |

## 📂 Project structure

```
lib/
├── main.dart              # Firebase init and cached session
├── components/            # Reusable widgets and constants
├── controller/            # Local cache helper
├── model/                 # Firestore services: ProductService, CategoryService, BrandService
└── view/
    ├── spalsh_screen.dart
    ├── login/             # Login screen + LoginCubit
    ├── admin_screen.dart  # Dashboard & Manage
    └── add_product.dart   # Add product form with image upload
```

## 🚀 Getting started

1. Clone the repo
   ```bash
   git clone https://github.com/mohamedwagdy581/admin_fashop.git
   cd admin_fashop
   ```
2. **Add your own Firebase project** (use the same project as the [fashion](https://github.com/mohamedwagdy581/fashion) app so both apps share data). Enable **Email/Password** and **Google** sign-in, Cloud Firestore and Firebase Storage, then add your own config files:
   - `android/app/google-services.json`
   - `ios/Runner/GoogleService-Info.plist`
3. Install packages and run
   ```bash
   flutter pub get
   flutter run
   ```

## 🚧 Status

A work in progress. The dashboard numbers are placeholders, and the Products / Category / Brand list screens are not built yet. The product upload currently saves the name, category and brand only; saving images, sizes, price and quantity to Firestore is the next step.

## 👤 Author

**Mohamed Wagdy**, Flutter & iOS Developer · [GitHub](https://github.com/mohamedwagdy581) · [Email](mailto:mohamedwagdy2030@outlook.com)
