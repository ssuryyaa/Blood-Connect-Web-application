# Firebase Setup Guide for BloodConnect

## 🔥 Firebase Configuration Steps

To enable the login functionality, you need to configure Firebase:

### 1. Create a Firebase Project
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Add project" or select an existing project
3. Follow the setup wizard

### 2. Enable Authentication
1. In Firebase Console, go to **Authentication**
2. Click on **Get Started**
3. Go to **Sign-in method** tab
4. Enable **Email/Password** authentication

### 3. Get Your Firebase Config
1. In Firebase Console, go to **Project Settings** (gear icon)
2. Scroll down to "Your apps" section
3. Click on the **Web** icon (`</>`) to add a web app
4. Register your app with a nickname (e.g., "BloodConnect Web")
5. Copy the `firebaseConfig` object

### 4. Update firebase.js
Open `/Users/guruadhithya/BloodConnectWeb/firebase.js` and replace the placeholder values:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_ACTUAL_API_KEY",
  authDomain: "YOUR_ACTUAL_AUTH_DOMAIN",
  projectId: "YOUR_ACTUAL_PROJECT_ID",
  storageBucket: "YOUR_ACTUAL_STORAGE_BUCKET",
  messagingSenderId: "YOUR_ACTUAL_MESSAGING_SENDER_ID",
  appId: "YOUR_ACTUAL_APP_ID"
};
```

### 5. (Optional) Enable Firestore Database
1. In Firebase Console, go to **Firestore Database**
2. Click **Create database**
3. Choose **Start in test mode** for development
4. Select a location

## 🎯 Features Implemented

✅ **Login Screen** with email/password authentication
✅ **Sign Up** functionality for new users
✅ **Auto-login** - remembers logged-in users
✅ **Logout** functionality
✅ **User profile** displays logged-in user's email
✅ **Protected routes** - login required to access the app

## 🚀 How to Use

1. **First Time Users**: Click "Don't have an account? Sign Up" and create an account
2. **Returning Users**: Enter your email and password to login
3. **Logout**: Go to Profile tab and click the Logout button

## 📝 Testing Without Firebase (Demo Mode)

If you want to test the UI without setting up Firebase:
- The app will show errors when you try to login
- You can comment out the Firebase calls and hardcode a user for demo purposes

## 🔒 Security Notes

- Never commit your actual Firebase config to public repositories
- Consider using environment variables for production
- Set up proper Firestore security rules before deploying to production
