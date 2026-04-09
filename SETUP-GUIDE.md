# Habitat HMD Project Hub v2 — Firebase Setup Guide

## Overview

This version uses **Firebase Realtime Database** for shared data and **Firebase Authentication** for user sign-up/sign-in. All team members see the same projects, tasks, and messages in real time.

**What you need to do:** Create a free Firebase project and paste your config into one file. That's it.

---

## Step 1: Create a Firebase Project (5 minutes)

1. Go to **https://console.firebase.google.com**
2. Sign in with any Google account
3. Click **"Create a project"** (or "Add project")
4. Name it: `habitat-hmd-hub`
5. You can disable Google Analytics (not needed) → Click **Create Project**
6. Wait for it to finish → Click **Continue**

---

## Step 2: Enable Authentication (2 minutes)

1. In the Firebase console sidebar, click **Build** → **Authentication**
2. Click **Get started**
3. Under "Sign-in method", click **Email/Password**
4. Toggle **Enable** to ON
5. Click **Save**

---

## Step 3: Create the Realtime Database (2 minutes)

1. In the sidebar, click **Build** → **Realtime Database**
2. Click **Create Database**
3. Choose a location (pick the closest to Ontario, e.g., **us-central1**)
4. Select **Start in test mode** (we'll secure it later)
5. Click **Enable**

---

## Step 4: Get Your Firebase Config (2 minutes)

1. Click the **gear icon** (⚙️) next to "Project Overview" in the sidebar
2. Click **Project settings**
3. Scroll down to "Your apps" section
4. Click the **Web** icon (`</>`)
5. Register app name: `habitat-hub`
6. Click **Register app**
7. You'll see a code block with `firebaseConfig`. Copy these values:

```
apiKey: "AIzaSy...",
authDomain: "habitat-hmd-hub.firebaseapp.com",
databaseURL: "https://habitat-hmd-hub-default-rtdb.firebaseio.com",
projectId: "habitat-hmd-hub",
storageBucket: "habitat-hmd-hub.appspot.com",
messagingSenderId: "123456789",
appId: "1:123456789:web:abc123"
```

---

## Step 5: Paste Config Into Your Code

1. Open the file **`src/firebase.js`** in the project
2. Replace each `"YOUR_..."` placeholder with the real values from Step 4
3. Save the file

Example of what it should look like after editing:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyBxxxxxxxxxxxxxxxxxxx",
  authDomain: "habitat-hmd-hub.firebaseapp.com",
  databaseURL: "https://habitat-hmd-hub-default-rtdb.firebaseio.com",
  projectId: "habitat-hmd-hub",
  storageBucket: "habitat-hmd-hub.appspot.com",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abc123def456"
};
```

---

## Step 6: Secure the Database (Important!)

Go back to Firebase Console → Realtime Database → **Rules** tab.

Replace the existing rules with:

```json
{
  "rules": {
    "users": {
      ".read": "auth != null",
      "$uid": {
        ".write": "auth != null && auth.uid === $uid"
      }
    },
    "teams": {
      ".read": "auth != null",
      ".write": "auth != null"
    },
    "projects": {
      ".read": "auth != null",
      ".write": "auth != null"
    },
    "tasks": {
      ".read": "auth != null",
      ".write": "auth != null"
    },
    "resources": {
      ".read": "auth != null",
      ".write": "auth != null"
    },
    "feedback": {
      ".read": "auth != null",
      ".write": "auth != null"
    },
    "changelog": {
      ".read": "auth != null",
      ".write": "auth != null"
    },
    "messages": {
      ".read": "auth != null",
      ".write": "auth != null"
    },
    "notifications": {
      "$uid": {
        ".read": "auth != null && auth.uid === $uid",
        ".write": "auth != null"
      }
    }
  }
}
```

Click **Publish**.

This ensures only signed-in users can read/write data, and users can only edit their own profile.

---

## Step 7: Deploy to Netlify

Same process as before:

1. Upload all files to your GitHub repository (replace the old files)
2. Netlify auto-rebuilds
3. Share the URL with your team

---

## Step 8: Email Notifications (Optional)

To enable email notifications when tasks are assigned or chat messages are sent:

1. Go to **https://www.emailjs.com** and create a free account
2. Add an email service (Gmail, Outlook, etc.)
3. Create an email template with these variables:
   - `{{to_email}}` — recipient email
   - `{{to_name}}` — recipient name
   - `{{subject}}` — notification subject
   - `{{message}}` — notification body
4. Copy your **Service ID**, **Template ID**, and **Public Key**
5. Paste them into `src/firebase.js` in the `EMAILJS_CONFIG` section

Free tier: **200 emails/month** — more than enough for a team of 50.

---

## How It Works

- **Sign Up**: Each team member creates their own account on the login page
- **Real-Time Sync**: When anyone creates/edits/moves a task, everyone sees it instantly
- **Notifications**: In-app bell icon shows when you're assigned a task, when task status changes, or when someone messages your project
- **Email Alerts**: Optional — sends email when you're assigned a task
- **Calendar**: Auto-updates yearly, shows all task due dates
- **50+ Users**: Firebase free tier supports 100 simultaneous connections
- **Text-Only Storage**: No files stored in Firebase — just project data, tasks, and messages

---

## Firebase Free Tier Limits

| Resource | Free Limit | Your Usage |
|----------|-----------|------------|
| Storage | 1 GB | ~1-5 MB for 50 users |
| Downloads | 10 GB/month | ~100 MB/month |
| Connections | 100 simultaneous | 50 users max |
| Auth users | Unlimited | 50 users |

You'll never come close to these limits with text-only project management data.
