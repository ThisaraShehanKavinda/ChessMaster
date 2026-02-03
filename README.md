# Chess Master - Comprehensive Chess Game Application

A full-featured chess game application built with React, featuring multiplayer gameplay, bot opponents, tutorials, achievements, and leaderboards.

## Features

### 🎮 Game Modes
- **Play with Bot**: Challenge AI opponents with three difficulty levels (Easy, Medium, Hard)
- **Play with Friends**: Create or join game rooms using referral codes/links
- **Tutorial Mode**: Interactive step-by-step chess tutorial for beginners

### 🏆 Competitive Features
- **Advanced Leaderboard**: View rankings, ratings, and statistics
- **Achievements System**: Unlock achievements as you progress
- **Game History**: Track your past games and performance

### 🎨 Customization
- **Board Styles**: Choose from Classic, Wood, Marble, or Dark themes
- **Piece Styles**: Multiple piece set options (Classic, Alpha, California, Chessnut, Chess7, Staunty)

### 🤖 AI Analysis (no API keys)
- **Stockfish** runs locally in the browser (files in `public/`). No accounts or tokens needed.
- **Evaluation bar**: Who is better at each move (+0.5 for White, -1.2 for Black).
- **Blunder / mistake / brilliancy**: Moves are marked in the move list (?? blunder, ? mistake, ○ good, ✓ best, !! brilliant).
- **"What was the best move?"**: Click a blunder or mistake in the move list to see the engine’s best move.
- **Threat detection**: "Threatening to take your queen on d1" when the opponent’s best move is a capture.
- **"Why this move?"**: One-line explanation after each move (e.g. "Develops a piece and fights for the center").
- Toggle in **Settings → Game**: "AI analysis (eval bar, blunder/mistake, threat, why this move)".

### 💬 Chat (Friend & Bot)
- **Friend game**: Real-time chat with your opponent (uses **Firebase Realtime Database** — free tier).
- **Bot game**: Chat with the bot using **OpenRouter** (free API key from [openrouter.ai](https://openrouter.ai) – model `openai/gpt-oss-120b:free`).
- **Setup**: See **[CHAT_SETUP.md](CHAT_SETUP.md)** for step-by-step: create Firebase project, get OpenRouter API key, add `.env` (or paste key in Settings → Game).

### 🔐 Authentication (Firebase Auth)
- **Real auth**: Sign in and register with email/password via Firebase Auth. Profile and progress sync across devices (stored in Realtime Database under `users/{uid}`).
- **Password reset**: "Forgot password?" on the login page sends a reset link to the user's email.
- **Account deletion**: Settings → Account → "Delete my account" (with password confirmation) removes the Firebase user and profile data.
- If Firebase Auth is not configured, the app falls back to a demo login (any email/password works locally).

## Tech Stack

- **React 18** - UI framework
- **React Router** - Navigation and routing
- **Vite** - Build tool and dev server
- **Chess.js** - Chess game logic and validation
- **react-chessboard** - Interactive chess board component
- **Framer Motion** - Smooth animations and transitions
- **Zustand** - State management with persistence
- **Tailwind CSS** - Styling and responsive design
- **Lucide React** - Icon library
- **stockfish.js** - Local chess engine (UCI) for analysis; no API keys
- **Firebase** - Auth (email/password) and Realtime Database (friend-game chat + user profiles; free tier)
- **OpenRouter** - Bot chat via `openai/gpt-oss-120b:free` (free; no extra SDK)

## Installation

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start development server:**
   ```bash
   npm run dev
   ```

3. **Build for production:**
   ```bash
   npm run build
   ```

4. **Preview production build:**
   ```bash
   npm run preview
   ```

## Project Structure

```
src/
├── components/          # Reusable components
│   ├── ChessBoard.jsx   # Main chess board component
│   ├── Layout.jsx       # App layout with sidebar
│   └── PrivateRoute.jsx # Protected route wrapper
├── pages/               # Page components
│   ├── Login.jsx        # Login page
│   ├── Register.jsx     # Registration page
│   ├── Dashboard.jsx    # Main dashboard
│   ├── Game.jsx         # Game page (bot/friend)
│   ├── Tutorial.jsx     # Tutorial mode
│   ├── Leaderboard.jsx  # Leaderboard page
│   ├── Achievements.jsx # Achievements page
│   └── Settings.jsx     # Settings page
├── store/               # State management
│   └── useStore.js      # Zustand store
├── App.jsx              # Main app component
├── main.jsx             # Entry point
└── index.css            # Global styles
```

## Usage

### Getting Started

1. **Login/Register**: Use the sample authentication (any email/password works for now)
2. **Choose Game Mode**: 
   - Play with Bot: Select difficulty and start playing
   - Play with Friend: Create a room or join with a code
   - Tutorial: Learn chess basics step by step

### Game Features

- **Move Pieces**: Click and drag pieces to make moves
- **Game Status**: See check, checkmate, and draw notifications
- **Move History**: View all moves made in the current game
- **New Game**: Reset and start a fresh game anytime

### Customization

- Go to **Settings** to change board and piece styles
- Preferences are saved automatically in localStorage

### Achievements

- Complete the tutorial to unlock "Student" achievement
- Win games to unlock victory achievements
- Check the Achievements page to track your progress

## Future Enhancements

The following features are ready for backend integration:

- Real user authentication and registration
- Online multiplayer with WebSocket connections
- Persistent game rooms and matchmaking
- Server-side leaderboard and rating system
- User profiles and statistics tracking
- Real-time notifications
- Chat functionality during games

## Notes

- **Sample Authentication**: Current login/registration is for UI demonstration only. No actual accounts are created.
- **Local Storage**: Game preferences and achievements are stored in browser localStorage.
- **Bot AI**: The bot uses simple heuristics. For production, consider integrating a chess engine like Stockfish.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is open source and available for educational purposes.

## Contributing

Feel free to submit issues, fork the repository, and create pull requests for any improvements.
