# SaleMart

SaleMart is a React Native e-commerce mobile app built with Expo and Firebase (Authentication, Firestore and Storage) for browsing products, managing a wishlist and cart, and placing orders on iOS and Android.

## Overview

SaleMart is an Expo-managed React Native shopping app. Users sign up or log in with email and password, browse and search a product catalog stored in Firestore, view product details, keep a wishlist, manage delivery addresses, check out and review their orders. All persistence goes through three service classes that wrap the Firebase JS SDK.

## Features

- Email/password registration, login, logout and password reset with Firebase Authentication, with sessions persisted via AsyncStorage
- User profile stored in Firestore and editable from the profile screen
- Product catalog loaded from Firestore, with category browsing and product search
- Product detail screen
- Wishlist stored per user in Firestore
- Shopping cart screen (cart state is held on the client, not persisted to Firebase)
- Checkout that creates an order document, plus an order history screen
- Saved delivery addresses (list, add, update, delete)
- Notifications and Help & Support screens
- Image upload helpers for product and profile images using Firebase Storage
- Real-time Firestore subscriptions for products and user orders
- A seed script that loads sample products into Firestore

## Screenshots

![SaleMart screenshot 1](assets/image1.png)
![SaleMart screenshot 2](assets/image2.png)
![SaleMart screenshot 3](assets/image3.png)
![SaleMart screenshot 4](assets/image4.png)
![SaleMart screenshot 5](assets/image5.png)

## Tech stack

- React Native 0.72 and React 18
- Expo SDK 49
- React Navigation (stack and bottom tabs)
- Firebase JS SDK 9 (Auth, Firestore, Storage, Analytics)
- AsyncStorage, expo-image-picker, expo-linear-gradient, react-native-reanimated, react-native-gesture-handler

## Project structure

```
App.js                 App root: auth-aware stack and bottom-tab navigation
app.json               Expo configuration
assets/                Icons, splash screen and screenshots
scripts/               seedProducts.js, loads sample products into Firestore
src/
  components/          Reusable UI (ProductCard, CategoryCard, CustomButton, CustomInput, LoadingScreen)
  config/              firebase.js, Firebase app, auth, Firestore, storage and analytics setup
  context/             AuthContext, current user and profile state
  data/                Static product data
  screens/             Welcome, Login, Signup, Home, Categories, Cart, Profile, ProductDetail,
                       Checkout, Orders, Wishlist, Addresses, AddAddress, Notifications, HelpSupport
  services/            authService, databaseService (Firestore) and storageService (Storage)
```

## Prerequisites

- Node.js and npm
- Expo Go on a device, or an iOS simulator / Android emulator
- A Firebase project with Email/Password authentication, Firestore and Storage enabled

## Setup and installation

```bash
git clone https://github.com/mudassirabbas444/SaleMart.git
cd SaleMart
npm install
```

Firebase is configured directly in `src/config/firebase.js` rather than through environment variables. Replace the `firebaseConfig` object with the values of your own Firebase web app.

| Field in `firebaseConfig` | Purpose |
| --- | --- |
| `apiKey` | Firebase web API key |
| `authDomain` | Auth domain of the Firebase project |
| `projectId` | Firebase project ID |
| `storageBucket` | Cloud Storage bucket |
| `messagingSenderId` | Cloud Messaging sender ID |
| `appId` | Firebase web app ID |
| `measurementId` | Analytics measurement ID |

`scripts/seedProducts.js` contains its own copy of the same config object; update it as well before seeding.

The app reads and writes these Firestore collections: `products`, `orders`, `addresses` and `wishlist`, plus a user profile document per user.

Optionally seed sample products (the script uses ES module `import` syntax, so run it in a Node setup that supports ES modules):

```bash
node scripts/seedProducts.js
```

## Running locally

```bash
npm start
npm run android
npm run ios
npm run web
```

`npm start` opens the Expo dev server; scan the QR code with Expo Go. The other scripts start Expo targeting a specific platform.

## Build and deploy

No EAS or other build configuration is included. `app.json` holds the Expo app configuration (icon, splash screen, adaptive icon).
