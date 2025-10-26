 
# 🕺 DanceOff - Dance Competition Mobile App

A TikTok-style short-form video competition platform built with React Native, Expo, TypeScript, Supabase, and React Query.

## ✨ Features

- 📱 Vertical video scrolling feed (TikTok-style)
- 🔐 Secure authentication with Supabase
- 🏆 Real-time leaderboard with rankings
- ❤️ Video interactions (like, comment, share)
- 👤 User profiles with statistics
- 📊 Competition scoring system

## 🛠️ Tech Stack

- **Frontend**: React Native, Expo, TypeScript
- **Navigation**: Expo Router (file-based routing)
- **Backend**: Supabase (PostgreSQL, Auth, Storage)
- **State Management**: React Query, Zustand
- **Styling**: NativeWind (Tailwind CSS for React Native)
- **Video**: Expo AV

## 🚀 Setup Instructions

### Prerequisites
- Node.js 18+
- Expo CLI
- Supabase account

### Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/dance-competition-app.git
cd dance-competition-app
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file:
```env
EXPO_PUBLIC_SUPABASE_URL=your_supabase_url
EXPO_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

4. Run the SQL migration in your Supabase project (see `database_schema.sql`)

5. Start the development server:
```bash
npx expo start
```

## 📁 Project Structure
```
dance-competition-app/
├── app/                    # Expo Router screens
│   ├── (auth)/            # Authentication screens
│   └── (tabs)/            # Main app tabs
├── src/
│   ├── components/        # Reusable components
│   ├── hooks/             # Custom React hooks
│   ├── services/          # API services
│   ├── store/             # Zustand stores
│   ├── types/             # TypeScript types
│   └── utils/             # Utility functions
└── ...config files
```

## 🎯 Key Implementation Details

### External Video URLs
Videos are loaded from CDN URLs rather than bundled with the app, keeping the app size small and enabling dynamic content updates.

### React Query for Data Fetching
- Automatic caching and background refetching
- Infinite scroll with pagination
- Optimistic updates for instant UI feedback

### Supabase Integration
- Row Level Security (RLS) for data protection
- Real-time subscriptions for leaderboard updates
- Automatic profile creation on user signup

### State Management Strategy
- **Zustand**: Client state (auth, UI state)
- **React Query**: Server state (videos, leaderboard)

## 🤝 Team Collaboration

This project follows best practices for remote team collaboration:

- **TypeScript**: Full type safety throughout
- **Code Organization**: Clear separation of concerns
- **Documentation**: JSDoc comments for public APIs
- **Commit Convention**: Conventional commits format
- **Code Review**: Pull request template included

## 📱 Demo

[Add your demo video link or GIF here]

## 🧪 Testing
```bash
npm run test
npm run type-check
```

## 📄 License

MIT

## 👤 Author

Your Name - [GitHub Profile](https://github.com/YOUR_USERNAME)
