# Chat Setup – Friend Game & Bot AI Chat

Chat works in two modes:
- **Friend game**: Real-time chat with your opponent (uses **Firebase**).
- **Bot game**: Chat with the bot using an AI model (uses **OpenRouter** – free model `openai/gpt-oss-120b:free`).

Both use **free** services. No credit card required for the tiers below.

---

## 1. Friend-game chat (Firebase)

### Step 1: Create a Google account (if you don't have one)
- Go to [accounts.google.com](https://accounts.google.com) and sign in or create an account.

### Step 2: Create a Firebase project
1. Open **[Firebase Console](https://console.firebase.google.com)**.
2. Click **"Create a project"** (or "Add project").
3. Enter a name (e.g. **Chess Master Chat**).
4. Disable Google Analytics if you don't need it (optional).
5. Click **"Create project"** and wait until it's ready.

### Step 3: Register a web app and get config
1. On the project overview, click the **web icon** `</>` to add a web app.
2. Enter an app nickname (e.g. **Chess Master**).
3. Do **not** enable Firebase Hosting for this setup.
4. Click **"Register app"**.
5. You'll see a config object. Copy the values; you'll put them in `.env`:
   - `apiKey`
   - `authDomain`
   - `databaseURL` (you get this in the next step)
   - `projectId`
   - `storageBucket`
   - `messagingSenderId`
   - `appId`
6. Click **"Continue to console"**.

### Step 4: Create Realtime Database
1. In the left sidebar, go to **Build → Realtime Database**.
2. Click **"Create Database"**.
3. Choose a location (e.g. **United States** or closest to you).
4. For **Security rules**, choose **"Start in test mode"** (for development; you can lock rules later).
5. Click **"Enable"**.
6. On the Database page, copy the **URL** at the top (e.g. `https://YOUR-PROJECT.firebaseio.com` or `https://YOUR-PROJECT-default-rtdb.REGION.firebasedatabase.app`). This is your **database URL**.

### Step 5: Put Firebase config in `.env`
1. In the project root, create a file named `.env` (copy from `.env.example` if you have it, or create a new file).
2. Open `.env` and set the Firebase variables (use the values from the web app config and the database URL):

   ```
   VITE_FIREBASE_API_KEY=your_api_key_here
   VITE_FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
   VITE_FIREBASE_DATABASE_URL=https://your_project_id-default-rtdb.REGION.firebasedatabase.app
   VITE_FIREBASE_PROJECT_ID=your_project_id
   VITE_FIREBASE_STORAGE_BUCKET=your_project_id.appspot.com
   VITE_FIREBASE_MESSAGING_SENDER_ID=123456789
   VITE_FIREBASE_APP_ID=1:123456789:web:abc123
   ```

3. Save the file and restart the dev server (`npm run dev`).

Friend-game chat will work when both players are in the same room (same room code).

### Step 6 (optional): Enable Firebase Auth (real login, password reset, account deletion)
1. In **Firebase Console** → **Build** → **Authentication** → **Sign-in method**.
2. Enable **Email/Password** (and optionally Email link if you prefer).
3. For **Realtime Database** → **Rules**, ensure authenticated users can read/write their profile. Example (add to your rules so `users/{uid}` is protected):
   ```json
   "users": {
     "$uid": {
       ".read": "auth != null && auth.uid == $uid",
       ".write": "auth != null && auth.uid == $uid"
     }
   }
   ```
   Merge this with any existing rules (e.g. for chat). Without it, profile sync may fail or be insecure.

With Auth enabled, the app uses real sign-in, "Forgot password?" on login, and **Settings → Account → Delete my account**.

---

## 2. Bot AI chat (OpenRouter)

### Step 1: Get an OpenRouter API key (free)
1. Go to **[OpenRouter](https://openrouter.ai)**.
2. Sign in (e.g. with Google or GitHub).
3. Open **[Keys](https://openrouter.ai/keys)** and create an API key.
4. Copy the key. The app uses the free model **openai/gpt-oss-120b:free**.

### Step 2: Allow free models in privacy settings
1. Go to **[OpenRouter → Settings → Privacy](https://openrouter.ai/settings/privacy)**.
2. Enable **"Allow free model publication"** (or the option that allows free models). Without this, you may see: *"No endpoints found matching your data policy (Free model publication)"*.

### Step 3: Add the key to the app
**Option A – Environment variable (recommended for dev)**  
1. Open `.env` in the project root.
2. Set:
   ```
   VITE_OPENROUTER_API_KEY=your_copied_api_key_here
   ```
3. Save and restart the dev server.

**Option B – Paste in the app**  
1. Go to **Settings** in the app.
2. Find **"Chat with Bot (OpenRouter API key)"** under Game.
3. Paste your API key.

Bot chat will then use OpenRouter's free gpt-oss-120b model for replies.

---

## Summary

| Feature        | Service   | What you need                                         |
|----------------|-----------|--------------------------------------------------------|
| Friend chat    | Firebase  | Firebase project + Realtime Database + `.env` config |
| Bot AI chat    | OpenRouter| API key from [openrouter.ai/keys](https://openrouter.ai/keys) in `.env` or Settings |

If Firebase config is missing, friend chat is hidden or shows "Firebase not configured".  
If the OpenRouter key is missing, bot chat falls back to simple canned replies.

For production, tighten Firebase security rules and avoid committing `.env` (it's in `.gitignore`).
