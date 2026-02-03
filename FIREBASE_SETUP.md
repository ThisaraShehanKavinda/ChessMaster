# Firebase setup – correct API key and .env format

If you see **"auth/api-key-not-valid"**, the API key in your app is wrong or not loaded correctly. Follow these steps to fix it.

---

## 1. Get the correct Web API Key from Firebase

1. Open **[Firebase Console](https://console.firebase.google.com)** and sign in.
2. Select your project (or create one).
3. Click the **gear icon** next to “Project Overview” → **Project settings**.
4. In **General**, scroll to **“Your apps”**.
5. If you don’t have a web app:
   - Click **“</>” (Add app)** → choose **Web**.
   - Register the app (e.g. name: “Chess Master”) and click **Register app**.
6. In the config snippet you’ll see something like:
   ```js
   const firebaseConfig = {
     apiKey: "AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
     authDomain: "your-project-id.firebaseapp.com",
     ...
   };
   ```
7. **Copy only the value** of `apiKey` (starts with `AIzaSy`). Do not copy the quotes.

---

## 2. Get Database URL (for Realtime Database)

1. In Firebase Console go to **Build** → **Realtime Database**.
2. If you haven’t created a database, click **Create Database** and finish the steps.
3. At the top you’ll see the **URL**, e.g.  
   `https://your-project-id-default-rtdb.firebaseio.com`  
   or  
   `https://your-project-id-default-rtdb.region.firebasedatabase.app`
4. Copy that URL **without** a trailing slash and **without** any path after it.

---

## 3. Create or fix your `.env` file

1. In your project root (same folder as `package.json`), open or create a file named **`.env`**.
2. Add these lines. **Important:**
   - **No space** after `=`
   - **No quotes** around values
   - **No comma** at the end of any line
   - **One variable per line**
   - Use the **exact** values from Firebase (Project settings + Realtime Database URL).

Example (replace with your own values):

```env
VITE_FIREBASE_API_KEY=AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
VITE_FIREBASE_AUTH_DOMAIN=your-project-id.firebaseapp.com
VITE_FIREBASE_DATABASE_URL=https://your-project-id-default-rtdb.firebaseio.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_STORAGE_BUCKET=your-project-id.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=123456789012
VITE_FIREBASE_APP_ID=1:123456789012:web:abcdef123456
```
(Replace the X's and placeholders with the values from your Firebase project.)

**Correct:**
- `VITE_FIREBASE_API_KEY=AIzaSy...`
- `VITE_FIREBASE_DATABASE_URL=https://xxx.firebaseio.com`

**Wrong:**
- `VITE_FIREBASE_API_KEY= "AIzaSy...",`  (space after `=`, quotes, comma)
- `VITE_FIREBASE_DATABASE_URL=https://xxx.firebaseio.com/`  (trailing slash – the app will strip it, but better to remove it)

---

## 4. Restart the dev server

Vite only reads `.env` when the server starts.

1. Stop the dev server (Ctrl+C).
2. Run again: `npm run dev`.

---

## 5. If you still get "api-key-not-valid"

- **Double-check the key:** In Project settings → Your apps, copy the **Web API Key** again and paste it in `.env` (no spaces/quotes).
- **Same project:** The API key must be from the **same** Firebase project as the Realtime Database and Auth.
- **API key restrictions (optional):** In [Google Cloud Console](https://console.cloud.google.com) → APIs & Services → Credentials, open your **API key**. If “Application restrictions” is set, add your app (e.g. `http://localhost:5173` for dev). If in doubt, you can leave restrictions off for testing.

---

## Summary

| Step | Action |
|------|--------|
| 1 | Firebase Console → Project settings → Your apps → copy **apiKey** (starts with `AIzaSy`) |
| 2 | Realtime Database → copy **URL** (no trailing `/`) |
| 3 | In `.env`: `VITE_FIREBASE_API_KEY=...` and `VITE_FIREBASE_DATABASE_URL=...` with **no space after `=`**, **no quotes** |
| 4 | Restart dev server: `npm run dev` |
