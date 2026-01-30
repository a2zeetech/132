# Firebase Setup Guide

## Step 1: Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com)
2. Click "Create project"
3. Enter project name: `billing-dashboard`
4. Click "Continue"
5. Disable Google Analytics (optional) and click "Create project"
6. Wait for project to be created

## Step 2: Register Web App

1. In the Firebase console, click the **Web icon** (</>) to register a web app
2. App nickname: `billing-dashboard`
3. Check "Also set up Firebase Hosting" (optional)
4. Click "Register app"

## Step 3: Copy Firebase Config

You'll see a config object like this:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project-id",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc..."
};
```

## Step 4: Create .env.local File

In your project root, create a `.env.local` file and add:

```
NEXT_PUBLIC_FIREBASE_API_KEY=AIzaSy...
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your-project-id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=123456789
NEXT_PUBLIC_FIREBASE_APP_ID=1:123456789:web:abc...
```

## Step 5: Setup Firestore Database

1. In Firebase console, go to **Firestore Database**
2. Click "Create database"
3. Select "Start in test mode" (for development)
4. Choose region closest to you
5. Click "Create"

## Step 6: Setup Authentication

1. In Firebase console, go to **Authentication**
2. Click "Get started"
3. Enable **Email/Password** provider
4. Click "Save"

## Step 7: Restart Dev Server

```bash
# Stop the server (Ctrl + C)
# Then restart it
npm run dev
```

The app should now work with Firebase!

## Test Login

- Use the "Demo Login" button on the login page to test without creating an account
- Or create a real account using Email/Password

## Security Rules (Production)

When deploying to production, update Firestore rules in Firebase Console > Firestore Database > Rules:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth.uid == userId;
    }
    match /customers/{customerId} {
      allow read, write: if request.auth != null;
    }
    match /bills/{billId} {
      allow read, write: if request.auth != null;
    }
    match /transactions/{transactionId} {
      allow read, write: if request.auth != null;
    }
    match /recovery/{recoveryId} {
      allow read, write: if request.auth != null;
    }
  }
}
```
