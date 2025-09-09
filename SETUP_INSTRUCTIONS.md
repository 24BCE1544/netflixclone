# Netflix Clone - Setup Instructions

## Prerequisites
- Node.js (version 14 or higher)
- npm or yarn package manager

## Installation & Setup

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Firebase Configuration**
   - The project is already configured with a Firebase project
   - Firebase Authentication and Firestore are enabled
   - No additional setup required for Firebase

3. **TMDB API Configuration**
   - The project uses The Movie Database (TMDB) API
   - API key is already configured in `src/config.js`
   - No additional setup required

## Running the Application

1. **Start Development Server**
   ```bash
   npm run dev
   ```

2. **Open Browser**
   - Navigate to `http://localhost:5173` (or the port shown in terminal)

## Features

### Authentication
- **Sign Up**: Create a new account with email and password
- **Sign In**: Login with existing credentials
- **Sign Out**: Logout from the application
- **Protected Routes**: Users must be authenticated to access content

### Home Page
- **Hero Section**: Featured movie with play and info buttons
- **Movie Categories**: 
  - Popular on Netflix
  - Blockbuster Movies
  - Only on Netflix
  - Upcoming
  - Top Picks for You
- **Responsive Design**: Works on desktop and mobile devices

### Movie Player
- **Video Playback**: YouTube trailer integration
- **Movie Details**: Title, overview, and metadata
- **Navigation**: Back button to return to home

### Navigation
- **Netflix-style Navbar**: Logo, menu items, search, notifications
- **Scroll Effects**: Navbar changes appearance on scroll
- **Profile Dropdown**: User profile with logout option

## Project Structure

```
src/
├── components/
│   ├── Footer/          # Footer component
│   ├── Navbar/          # Navigation bar
│   └── TitileCards/     # Movie cards component
├── contexts/
│   └── AuthContext.jsx  # Authentication context
├── pages/
│   ├── Home/            # Home page
│   ├── Login/           # Login/Signup page
│   └── Player/          # Video player page
├── assets/              # Images and static files
├── config.js            # API keys and configuration
├── firebase.js          # Firebase configuration
└── App.jsx              # Main application component
```

## Technologies Used

- **React 19** - Frontend framework
- **React Router v6** - Client-side routing
- **Firebase** - Authentication and database
- **TMDB API** - Movie data
- **Vite** - Build tool and dev server
- **CSS3** - Styling

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Notes

- The application uses real movie data from TMDB API
- Firebase handles user authentication and data storage
- All routes are protected and require authentication
- The design is responsive and Netflix-inspired
