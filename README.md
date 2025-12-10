# Design Document: Grocery Multi-Shop Application

## Table of Contents
1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Features](#features)
4. [Technology Stack](#technology-stack)
5. [Project Structure](#project-structure)
6. [Setup and Installation](#setup-and-installation)
7. [Configuration](#configuration)
8. [Building the Application](#building-the-application)
9. [Usage Instructions](#usage-instructions)
10. [Data Models](#data-models)
11. [Firebase Integration](#firebase-integration)
12. [Troubleshooting](#troubleshooting)
13. [Future Enhancements](#future-enhancements)

---

## Overview

The **Grocery Multi-Shop Application** is a React Native mobile application built with Expo that enables customers to browse multiple grocery shops, add items to their cart, and place orders. Shop owners can manage their inventory and view incoming orders in real-time. The application uses Firebase Firestore as the backend database for real-time synchronization across devices.

### Key Capabilities
- **Multi-shop browsing**: Customers can view items from 5 different grocery shops
- **Shopping cart**: Add items from a single shop per order
- **Order placement**: Real-time order processing with distance and ETA calculation
- **Inventory management**: Shop owners can add, edit, and remove items
- **Real-time updates**: Orders and inventory changes sync instantly via Firebase

---

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    React Native App (Expo)                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Customer   │  │ Shop Owner   │  │   Shared     │      │
│  │   Interface  │  │  Dashboard   │  │  Components  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Firebase Firestore                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                  │
│  │  Shops   │  │  Items   │  │  Orders  │                  │
│  │ Collection│ │Collection│ │Collection│                  │
│  └──────────┘  └──────────┘  └──────────┘                  │
└─────────────────────────────────────────────────────────────┘
```

### Component Structure

- **App.tsx**: Main application component with role-based routing
- **src/firebase.ts**: Firebase configuration and initialization
- **src/types.ts**: TypeScript type definitions
- **src/data/shops.ts**: Initial shop data and seed data generator

---

## Features

### Customer Features
1. **Role Selection**: Choose between Customer and Shop Owner modes
2. **Location Input**: Enter latitude, longitude, and address for delivery
3. **Shop Browsing**: View all shops with their items and distances
4. **Item Browsing**: Browse all items across all shops
5. **Shopping Cart**: 
   - Add items to cart (locked to one shop per order)
   - Adjust quantities
   - View cart total
   - Clear cart
6. **Order Placement**: 
   - Place orders with automatic stock validation
   - View order confirmation with ETA and distance
   - View last placed order details

### Shop Owner Features
1. **Authentication**: Login with username and password
2. **Inventory Management**:
   - View all items in shop
   - Edit item price and stock
   - Remove items
   - Add new items with image, description, price, and stock
3. **Order Management**:
   - View all orders in real-time
   - See customer details, address, distance, ETA, and order total

---

## Technology Stack

### Core Technologies
- **React Native**: 0.81.5 - Cross-platform mobile framework
- **Expo**: ~54.0.27 - Development platform and toolchain
- **TypeScript**: ~5.9.2 - Type-safe JavaScript
- **Firebase**: ^12.6.0 - Backend-as-a-Service
  - Firestore: Real-time database
- **React**: 19.1.0 - UI library

### Development Tools
- **@types/react**: ~19.1.0 - TypeScript definitions
- **react-native-web**: ^0.21.0 - Web support

---

## Project Structure

```
NewProjLang/
├── App.tsx                 # Main application component
├── index.ts                # Application entry point
├── package.json            # Dependencies and scripts
├── tsconfig.json           # TypeScript configuration
├── app.json                # Expo configuration
├── assets/                 # Images and icons
│   ├── icon.png
│   ├── adaptive-icon.png
│   ├── favicon.png
│   └── splash-icon.png
└── src/
    ├── firebase.ts         # Firebase configuration
    ├── types.ts            # TypeScript type definitions
    └── data/
        └── shops.ts        # Initial shop data and seed data
```

---

## Setup and Installation

### Prerequisites

Before you begin, ensure you have the following installed:

1. **Node.js** (v16 or higher)
   - Download from [nodejs.org](https://nodejs.org/)
   - Verify installation: `node --version`

2. **npm** (comes with Node.js)
   - Verify installation: `npm --version`

3. **Expo CLI** (optional, but recommended)
   ```bash
   npm install -g expo-cli
   ```

4. **Expo Go App** (for mobile testing)
   - iOS: Download from [App Store](https://apps.apple.com/app/expo-go/id982107779)
   - Android: Download from [Google Play](https://play.google.com/store/apps/details?id=host.exp.exponent)

5. **Firebase Account**
   - Create a free account at [firebase.google.com](https://firebase.google.com/)
   - Create a new Firebase project

### Installation Steps

1. **Clone or navigate to the project directory**
   ```bash
   cd NewProjLang
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```
   This will install all required packages listed in `package.json`.

3. **Verify installation**
   ```bash
   npm list --depth=0
   ```
   You should see all dependencies listed without errors.

---

## Configuration

### Firebase Configuration

1. **Create a Firebase Project**
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Click "Add project" and follow the setup wizard
   - Enable Firestore Database (start in test mode for development)

2. **Get Firebase Configuration**
   - In Firebase Console, go to Project Settings (gear icon)
   - Scroll to "Your apps" section
   - Click on the web app icon (`</>`) or add a web app if none exists
   - Copy the Firebase configuration object

3. **Update Firebase Configuration**
   - Open `src/firebase.ts`
   - Replace the `firebaseConfig` object with your Firebase project's configuration:
   ```typescript
   const firebaseConfig = {
     apiKey: "YOUR_API_KEY",
     authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
     projectId: "YOUR_PROJECT_ID",
     storageBucket: "YOUR_PROJECT_ID.appspot.com",
     messagingSenderId: "YOUR_SENDER_ID",
     appId: "YOUR_APP_ID",
     measurementId: "YOUR_MEASUREMENT_ID" // Optional
   };
   ```

4. **Set Up Firestore Security Rules** (for production)
   - In Firebase Console, go to Firestore Database → Rules
   - For development, you can use:
   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /{document=**} {
         allow read, write: if request.time < timestamp.date(2025, 12, 31);
       }
     }
   }
   ```
   **Note**: This is permissive and should be replaced with proper security rules for production.

### Shop Owner Accounts

The application comes with 5 pre-configured shop owner accounts:

| Username | Password | Shop Name |
|----------|----------|-----------|
| alice    | owner123 | Green Grocer |
| bob      | owner123 | Fresh Fields |
| carla    | owner123 | Harvest Home |
| dan      | owner123 | Urban Basket |
| emma     | owner123 | Daily Goods |

These are defined in `src/data/shops.ts` and can be modified as needed.

---

## Building the Application

### Development Mode

1. **Start the Expo development server**
   ```bash
   npm start
   ```
   or
   ```bash
   expo start
   ```

2. **Run on different platforms**
   - **Web**: Press `w` in the terminal or run `npm run web`
   - **iOS Simulator**: Press `i` in the terminal or run `npm run ios` (requires Xcode on macOS)
   - **Android Emulator**: Press `a` in the terminal or run `npm run android` (requires Android Studio)
   - **Physical Device**: Scan the QR code with Expo Go app

3. **Development server options**
   - Press `r` to reload the app
   - Press `m` to toggle menu
   - Press `j` to open debugger
   - Press `c` to clear cache

### Production Build

#### For Web
```bash
npm run web
```
Then build the web bundle using Expo's web build tools.

#### For iOS
1. Install EAS CLI:
   ```bash
   npm install -g eas-cli
   ```

2. Configure EAS:
   ```bash
   eas build:configure
   ```

3. Build for iOS:
   ```bash
   eas build --platform ios
   ```

#### For Android
1. Install EAS CLI (if not already installed):
   ```bash
   npm install -g eas-cli
   ```

2. Build for Android:
   ```bash
   eas build --platform android
   ```

### Build Scripts Reference

| Script | Command | Description |
|--------|---------|-------------|
| Start | `npm start` | Start Expo development server |
| Android | `npm run android` | Start on Android emulator/device |
| iOS | `npm run ios` | Start on iOS simulator/device |
| Web | `npm run web` | Start web version |

---

## Usage Instructions

### For Customers

1. **Launch the Application**
   - Open the app on your device or in a browser
   - You'll see the role selection screen

2. **Select Customer Role**
   - Tap "Customer" button
   - Enter your name in the text field
   - Tap "Continue"

3. **Set Your Location**
   - In the "Location (manual)" section, enter:
     - **Latitude**: Your latitude coordinate (e.g., 40.7128)
     - **Longitude**: Your longitude coordinate (e.g., -74.0060)
     - **Address**: Your delivery address (e.g., "123 Main St, New York")

4. **Browse Shops**
   - View all available shops in the "Browse Shops" section
   - Each shop shows:
     - Shop name
     - Number of items
     - Location address
     - Distance from your location (if location is set)
     - Sample items

5. **Browse Items**
   - Scroll through the "All Items" section to see items from all shops
   - Each item card shows:
     - Item image
     - Item name
     - Price
     - Stock availability
     - Description

6. **Add Items to Cart**
   - Tap "Add to cart" on any item
   - **Note**: You can only add items from one shop per order
   - If you try to add from a different shop, you'll be prompted to clear your cart first

7. **Manage Cart**
   - View your cart in the "Cart" section
   - Adjust quantities using `-` and `+` buttons
   - Tap "Clear Cart" to remove all items
   - View the selected shop name

8. **Place an Order**
   - Ensure your location is set
   - Ensure your cart has items
   - Tap "Checkout"
   - The app will:
     - Validate stock availability
     - Calculate delivery distance
     - Calculate estimated delivery time (ETA)
     - Process the order
   - You'll see a confirmation with ETA and distance
   - Your last order details will be displayed

9. **View Last Order**
   - After placing an order, view details in the "Last order" section:
     - ETA in minutes
     - Distance in kilometers
     - Total amount
     - Delivery address
     - Order items with quantities and prices

### For Shop Owners

1. **Launch the Application**
   - Open the app on your device or in a browser

2. **Select Shop Owner Role**
   - Tap "Shop Owner" button

3. **Login**
   - Enter your username (e.g., "alice", "bob", "carla", "dan", or "emma")
   - Enter password: "owner123"
   - Tap "Login"
   - You'll be taken to your shop's dashboard

4. **View Dashboard**
   - See your shop name
   - View total number of items
   - View total number of orders

5. **Manage Inventory**

   **View Items**:
   - All items are listed in the "Inventory" section
   - Each item shows:
     - Item image
     - Item name
     - Description
     - Current price (editable)
     - Current stock (editable)

   **Edit Item**:
   - Modify the price in the "Price" field
   - Modify the stock in the "Stock" field
   - Tap "Save" to update the item
   - Changes are saved to Firebase immediately

   **Remove Item**:
   - Tap "Remove" button on any item
   - The item will be deleted from your inventory

   **Add New Item**:
   - Tap "Add Item" button
   - Fill in the form:
     - **Name**: Item name (required)
     - **Description**: Item description (optional)
     - **Image URL**: URL to item image (optional, defaults to placeholder)
     - **Price**: Item price (required)
     - **Stock**: Available stock quantity (required)
   - Tap "Save Item" to add
   - Tap "Cancel" to discard

6. **View Orders**
   - All orders for your shop appear in the "Orders" section
   - Orders update in real-time as customers place them
   - Each order shows:
     - Customer name
     - Delivery address
     - Distance in kilometers
     - Estimated delivery time (ETA) in minutes
     - Total order amount
     - List of items with quantities and prices

7. **Logout**
   - Tap "Logout" to return to the role selection screen

---

## Data Models

### Item
```typescript
{
  id: string;              // Unique item identifier
  name: string;            // Item name
  description?: string;    // Optional description
  price: number;           // Price in dollars
  stock: number;           // Available quantity
  image: string;           // Image URL
}
```

### Shop
```typescript
{
  id: string;                              // Unique shop identifier
  name: string;                            // Shop name
  owner: string;                           // Owner username
  password: string;                        // Owner password
  location: {
    lat: number;                           // Latitude
    lon: number;                           // Longitude
    address: string;                       // Address string
  };
  items: Item[];                          // Array of items
}
```

### CartLine
```typescript
{
  item: Item;                              // Item object
  quantity: number;                        // Quantity in cart
  shopId: string;                          // Shop ID (cart locked to one shop)
}
```

### Order
```typescript
{
  id: string;                              // Unique order identifier
  shopId: string;                          // Shop that fulfills the order
  customerName: string;                    // Customer name
  address: string;                         // Delivery address
  distanceKm: number;                     // Distance in kilometers
  etaMinutes: number;                     // Estimated delivery time
  total: number;                          // Total order amount
  lines: Array<{                           // Order line items
    name: string;
    quantity: number;
    price: number;
  }>;
}
```

---

## Firebase Integration

### Firestore Collections

The application uses three main Firestore collections:

1. **`shops`** Collection
   - Document ID: Shop ID (e.g., "green-grocer")
   - Fields: `id`, `name`, `owner`, `password`, `location`
   - Subcollection: `items` (contains shop's items)

2. **`shops/{shopId}/items`** Subcollection
   - Document ID: Item ID
   - Fields: `id`, `name`, `description`, `price`, `stock`, `image`

3. **`orders`** Collection
   - Document ID: Order ID (e.g., "order-1234567890")
   - Fields: All Order type fields

### Real-time Features

- **Shop Inventory**: Loaded on app start and refreshed after mutations
- **Orders**: Real-time updates using `onSnapshot` for shop owners
- **Stock Validation**: Uses Firestore transactions to prevent race conditions

### Data Seeding

On first launch, if the `shops` collection is empty, the app automatically seeds:
- 5 shops with different locations
- 30 items per shop (150 total items)
- All data is written to Firestore for persistence

---

## Troubleshooting

### Common Issues

#### 1. **Firebase Connection Errors**
**Problem**: App cannot connect to Firebase
- **Solution**: 
  - Verify Firebase configuration in `src/firebase.ts`
  - Check internet connection
  - Verify Firestore is enabled in Firebase Console
  - Check Firestore security rules

#### 2. **Expo Start Fails**
**Problem**: `npm start` fails with errors
- **Solution**:
  - Clear cache: `expo start -c` or `npm start -- --clear`
  - Delete `node_modules` and reinstall: `rm -rf node_modules && npm install`
  - Check Node.js version: Should be v16 or higher

#### 3. **Items Not Loading**
**Problem**: Shops or items don't appear
- **Solution**:
  - Check Firebase connection
  - Verify Firestore has data (check Firebase Console)
  - Check browser/device console for errors
  - Try refreshing the app

#### 4. **Orders Not Updating in Real-time**
**Problem**: Shop owner doesn't see new orders
- **Solution**:
  - Verify Firebase connection
  - Check Firestore security rules allow reads
  - Ensure `onSnapshot` listener is active (check console logs)

#### 5. **Stock Validation Errors**
**Problem**: "Not enough stock" error when stock is available
- **Solution**:
  - This is expected behavior if multiple users try to buy the last item simultaneously
  - Firestore transactions prevent overselling
  - Try again or select a different quantity

#### 6. **Build Errors**
**Problem**: Production build fails
- **Solution**:
  - Ensure all dependencies are installed: `npm install`
  - Check TypeScript errors: `npx tsc --noEmit`
  - Verify `app.json` configuration
  - Check Expo SDK version compatibility

#### 7. **Location/Distance Calculation Issues**
**Problem**: Distance or ETA seems incorrect
- **Solution**:
  - Verify latitude and longitude are valid numbers
  - Check that coordinates are in decimal degrees format
  - Distance uses Haversine formula (great-circle distance)
  - ETA is estimated: `max(15, distanceKm * 4 + 10)` minutes

### Debugging Tips

1. **Enable Debugging**:
   - Press `j` in Expo terminal to open debugger
   - Use React Native Debugger or Chrome DevTools

2. **Check Firebase Console**:
   - Monitor Firestore data in real-time
   - Check for permission errors in console

3. **Check Application Logs**:
   - View console logs in Expo terminal
   - Check browser console for web version
   - Use React Native debugger for mobile

4. **Clear Cache**:
   ```bash
   npm start -- --clear
   ```

---

## Future Enhancements

### Potential Improvements

1. **Authentication**
   - Replace simple username/password with Firebase Authentication
   - Add email/password, Google, or social login
   - Implement proper user sessions

2. **Payment Integration**
   - Integrate payment gateways (Stripe, PayPal)
   - Add payment processing to checkout flow

3. **Push Notifications**
   - Notify shop owners of new orders
   - Notify customers of order status updates

4. **Location Services**
   - Integrate device GPS for automatic location
   - Use geocoding API to convert addresses to coordinates

5. **Search and Filtering**
   - Add search functionality for items
   - Filter items by category, price range, shop

6. **Order Tracking**
   - Real-time order status (pending, preparing, out for delivery, delivered)
   - Delivery tracking map

7. **User Profiles**
   - Save customer addresses
   - Order history
   - Favorite shops

8. **Reviews and Ratings**
   - Allow customers to rate shops and items
   - Display ratings in shop/item listings

9. **Image Upload**
   - Allow shop owners to upload item images
   - Use Firebase Storage for image hosting

10. **Analytics**
    - Track popular items
    - Sales analytics for shop owners
    - Customer behavior insights

---

## Support and Contact

For issues, questions, or contributions:
- Check the troubleshooting section above
- Review Firebase documentation: [firebase.google.com/docs](https://firebase.google.com/docs)
- Review Expo documentation: [docs.expo.dev](https://docs.expo.dev)
- Review React Native documentation: [reactnative.dev](https://reactnative.dev)

---

## License

This project is private and proprietary.

---

**Document Version**: 1.0  
**Last Updated**: 2024  
**Application Version**: 1.0.0
