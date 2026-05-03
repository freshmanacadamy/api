# NEON CORE — Tap to Earn

## Stack
- **Frontend**: HTML/CSS/JS (Cyberpunk UI)
- **Backend**: Vercel Serverless Functions (`/api`)
- **Database**: Firebase Firestore
- **Auth**: Firebase Anonymous + Telegram User ID

## Project Structure
```
neoncore/
├── api/
│   ├── tap.js          # Handle tap → earn coins
│   ├── upgrade.js      # Purchase upgrades
│   ├── user.js         # Get/create user profile
│   └── leaderboard.js  # Top players
├── public/
│   ├── index.html      # Main game (tap screen)
│   ├── boost.html      # Upgrades page
│   ├── squad.html      # Referrals page
│   ├── stats.html      # Leaderboard
│   ├── css/
│   │   └── main.css    # Shared styles
│   └── js/
│       ├── firebase.js # Firebase config + helpers
│       ├── game.js     # Core game logic
│       └── ui.js       # UI helpers
├── lib/
│   └── firebaseAdmin.js # Server-side Firebase Admin
├── .env.example
├── vercel.json
└── package.json
```

## Setup Instructions

### 1. Clone & Install
```bash
npm install
```

### 2. Firebase Setup
- Go to Firebase Console → Project Settings → Service Accounts
- Generate new private key → save as `serviceAccount.json` (never commit!)
- Go to Project Settings → General → Your apps → Web app
- Copy your Firebase config

### 3. Environment Variables
Copy `.env.example` to `.env.local` and fill in your values.

In Vercel dashboard → Settings → Environment Variables, add all vars.

### 4. Firestore Rules
In Firebase Console → Firestore → Rules, paste:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read: if true;
      allow write: if false; // only server can write
    }
    match /leaderboard/{entry} {
      allow read: if true;
      allow write: if false;
    }
  }
}
```

### 5. Deploy to Vercel
```bash
npx vercel --prod
```

## Telegram Bot Setup
1. Create bot with @BotFather
2. Set Web App URL to your Vercel deployment URL
3. Use `initData` from Telegram.WebApp for user auth
