# Inquiry System — Setup Guide

## Files
- `index.html`  → Client form (share this link with clients)
- `admin.html`  → Admin panel (only you open this)

---

## Step 1 — Firebase Setup (5 minutes, FREE)

1. Go to https://console.firebase.google.com
2. Click "Add project" → enter a name → Continue → Create project
3. In left menu → click "Firestore Database" → Create database
   → Choose "Start in TEST mode" → Next → Enable
4. In left menu → click gear icon → "Project settings"
5. Scroll down → click "</>" (Web app) button → Register app
6. Copy the firebaseConfig values — you'll see something like:

   const firebaseConfig = {
     apiKey: "AIzaSyXXXXXXXXXXX",
     authDomain: "myapp.firebaseapp.com",
     projectId: "myapp-12345",
     storageBucket: "myapp.appspot.com",
     messagingSenderId: "123456789",
     appId: "1:123456:web:abcdef"
   };

7. Open BOTH index.html and admin.html in a text editor
8. Find "FIREBASE CONFIG" section and replace YOUR_API_KEY etc. with your values

---

## Step 2 — WhatsApp Alerts (FREE via CallMeBot)

1. Save +34 644 59 21 97 in your phone contacts as "CallMeBot"
2. Send this WhatsApp message to that number:
   I allow callmebot to send me messages
3. You'll receive an API key like: 1234567
4. In index.html, find these two lines and fill in:
   var WA_NUMBER = "+91XXXXXXXXXX";   ← your number
   var WA_APIKEY = "YOUR_CALLMEBOT_APIKEY";  ← your key

---

## Step 3 — Deploy on Netlify (FREE public link)

1. Go to https://netlify.com → Sign up free
2. Click "Add new site" → "Deploy manually"
3. Drag and drop the FOLDER containing both HTML files
4. Your link: https://yourname.netlify.app

Client link:  https://yourname.netlify.app/index.html
Admin link:   https://yourname.netlify.app/admin.html

---

## How it works

CLIENT (index.html):
- Fills form
- "Save as Draft" → saves to Firebase with status = Draft
- "Submit Inquiry" → saves to Firebase with status = Submitted
                   → sends WhatsApp notification to you

ADMIN (admin.html):
- Real-time updates — new rows flash green instantly
- Tabs: All / Drafts / Submitted / Contacted / Closed
- Search and filter
- Click any row → see full details
- Change status from dropdown
- Export Drafts.xlsx (yellow header)
- Export Submitted.xlsx (green header)
- Export All.xlsx (both sheets)

---

## Firestore Security (after testing)

Change rules in Firebase Console → Firestore → Rules:

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /inquiries/{doc} {
      allow create: if true;        // anyone can submit
      allow read, update, delete: if request.auth != null; // only logged-in admin
    }
  }
}
