# Getting Started with Your React Typing Speed App

## Installation Steps

1. **Install dependencies:**
   ```powershell
   npm install
   ```

2. **Copy your images:**
   - Copy `Company_Logo.png` from your original project to the `public` folder
   - Copy any other images to `public` folder

3. **Start the development server:**
   ```powershell
   npm run dev
   ```

4. **Open your browser:**
   - Navigate to `http://localhost:3000`

## Project Structure

```
typingspeedreact/
├── public/              # Static assets (images, etc.)
├── src/
│   ├── components/      # Reusable components
│   │   ├── Header.jsx
│   │   ├── Footer.jsx
│   │   └── AchievementPopup.jsx
│   ├── contexts/        # React Context providers
│   │   ├── DarkModeContext.jsx
│   │   ├── AuthContext.jsx
│   │   └── AchievementContext.jsx
│   ├── pages/           # Page components
│   │   ├── Home.jsx
│   │   ├── Typing.jsx
│   │   ├── Achievements.jsx
│   │   ├── Leaderboard.jsx
│   │   ├── Instructions.jsx
│   │   ├── Contact.jsx
│   │   ├── About.jsx
│   │   └── Login.jsx
│   ├── styles/          # CSS files
│   │   ├── index.css
│   │   ├── Header.css
│   │   ├── Footer.css
│   │   └── ... (one for each page)
│   ├── utils/           # Utility functions
│   │   └── paragraphs.js
│   ├── App.jsx          # Main app component with routing
│   └── main.jsx         # App entry point
├── index.html
├── package.json
└── vite.config.js
```

## Features Converted to React

✅ **React Router** - Navigation between pages
✅ **Context API** - State management for:
  - Dark Mode
  - User Authentication
  - Achievements & Progress
✅ **LocalStorage** - Persistent data storage
✅ **Component-based** - Modular and reusable code
✅ **Modern CSS** - CSS variables for theming
✅ **Hooks** - useState, useEffect, useContext, useRef

## Key Changes from Original

1. **No more separate HTML files** - Everything is now React components
2. **Context API instead of global variables** - Better state management
3. **React Router** - Client-side routing instead of page navigation
4. **Component lifecycle** - useEffect replaces DOM ready events
5. **Props and state** - Data flows down through component hierarchy

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

## Next Steps

1. Test the login/register functionality
2. Try the typing test and check achievements
3. View the leaderboard
4. Toggle dark mode
5. Customize colors and styles in CSS files

## Troubleshooting

**Port already in use?**
Edit `vite.config.js` and change the port number.

**Images not showing?**
Make sure images are in the `public` folder.

**Build errors?**
Run `npm install` again to ensure all dependencies are installed.

Enjoy your new React typing speed application! 🚀
