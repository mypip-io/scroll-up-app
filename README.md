# Scroll Up - Anti-Doomscrolling Game

A gamified infinite scrolling experience where users scroll UP (counter-intuitive) to progress through an engaging story while earning XP, unlocking ranks, and competing with friends.

## Features

- **12-Level Ranking System**: From 🌱 Beginner to ♾️ Eternal
- **XP Progression**: Earn 10 XP per section scrolled
- **Daily Goals**: 500 XP target that resets at midnight
- **Friend System**: Share invite links to compare progress
- **Global Leaderboard**: Compete with players worldwide
- **Achievement System**: Unlock achievements at milestones
- **Streak Tracking**: Maintain daily visit streaks
- **Mobile Responsive**: Works seamlessly on all devices

## Game Mechanics

### Ranks & XP Requirements
- 🌱 Beginner (0 XP)
- 🌿 Seedling (100 XP)
- 🍀 Sprout (250 XP)
- 🌳 Sapling (500 XP)
- 🧭 Explorer (1,000 XP)
- 🚶 Wanderer (1,500 XP)
- ⛰️ Adventurer (2,500 XP)
- 🚀 Voyager (4,000 XP)
- 👑 Master (6,000 XP)
- ⭐ Legend (10,000 XP)
- 🔮 Mythic (15,000 XP)
- ♾️ Eternal (25,000 XP)

### How to Play
1. Scroll UP to reveal new story sections
2. Earn 10 XP for each section scrolled
3. Level up through ranks as you gain XP
4. Complete daily goals for 500 XP
5. Share your progress with friends
6. Compete on the global leaderboard

## Local Development

Simply open `index.html` in your browser. No build process required!

```bash
# Open directly
open index.html

# Or use a local server
python -m http.server 8000
# Then visit http://localhost:8000
```

## Deployment

### Deploy to Vercel

1. **Install Vercel CLI** (optional):
```bash
npm i -g vercel
```

2. **Deploy via Vercel CLI**:
```bash
cd scroll-up-app
vercel
```

3. **Or deploy via Vercel Dashboard**:
   - Go to [vercel.com](https://vercel.com)
   - Click "Add New Project"
   - Import your GitHub repository
   - Vercel will auto-detect settings
   - Click "Deploy"

### Deploy to GitHub Pages

1. **Create a GitHub repository**
2. **Push your code**:
```bash
git init
git add .
git commit -m "Initial commit: Scroll Up anti-doomscrolling game"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/scroll-up-app.git
git push -u origin main
```

3. **Enable GitHub Pages**:
   - Go to repository Settings > Pages
   - Source: Deploy from branch
   - Branch: main, folder: / (root)
   - Save

Your app will be live at: `https://YOUR_USERNAME.github.io/scroll-up-app/`

### Deploy to Netlify

1. **Via Netlify CLI**:
```bash
npm install -g netlify-cli
netlify deploy --prod
```

2. **Via Netlify Dashboard**:
   - Go to [netlify.com](https://netlify.com)
   - Drag and drop the `scroll-up-app` folder
   - Your site is live!

## Technology Stack

- **Pure HTML/CSS/JavaScript**: No frameworks or dependencies
- **localStorage**: All data stored locally in browser
- **Responsive Design**: Works on mobile, tablet, and desktop
- **Progressive Enhancement**: Works without JavaScript (displays story)

## Data Storage

All game data is stored in the browser's localStorage:
- Username
- Total XP and Daily XP
- Sections scrolled
- Current rank
- Friends list
- Achievements unlocked
- Daily streak

## Friend System

Share your progress with friends using invite links:
1. Click "👥 Friends" button
2. Click "📋 Copy Link"
3. Share the link with friends
4. They'll be auto-added when they visit your link

## Browser Support

- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- Mobile browsers: ✅ Full support

## License

MIT License - Feel free to use and modify!

## Credits

Created as an anti-doomscrolling experiment to promote mindful scrolling habits.
