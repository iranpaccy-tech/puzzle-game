# 🇷🇼 Rwandan Museum - Educational Puzzle Game

An interactive 8-puzzle game built with Vue.js designed to educate children about Rwandan historical figures while having fun solving puzzles.

## 🎮 Game Features

### Puzzle Mechanics
- **8-Piece Puzzle**: Classic sliding puzzle with 8 numbered pieces and 1 empty slot
- **Random Arrangement**: Each game or retry shuffles pieces randomly
- **Smart Movement**: Players can only move pieces adjacent to the empty slot
- **Visual Numbering**: Each piece is numbered (1-8) showing its correct position
- **Equal-Sized Pieces**: All pieces are uniformly sized for fair gameplay

### Educational Content
- **10 Historical Figures**: Learn about Rwanda's important historical personalities
  - King Kigeli IV
  - Grégoire Kayibanda
  - Juvénal Habyarimana
  - Paul Kagame
  - And 6 more inspiring figures

### Rewards & Motivation
- **Score System**: Earn points based on efficiency (fewer moves = more points)
- **Fun Facts**: Each historical figure comes with an educational fact
- **Progress Tracking**: Monitor moves count during gameplay

### User Interface
- **Level Selection**: Browse and choose which historical figure to learn about
- **Responsive Design**: Works on desktop, tablet, and mobile devices
- **Smooth Animations**: Engaging visual feedback throughout gameplay
- **Intuitive Controls**: Click to move pieces adjacent to the empty slot

## 🚀 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- npm (comes with Node.js)

### Steps to Run

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Start Development Server**
   ```bash
   npm run dev
   ```
   The game will be available at `http://localhost:5173`

3. **Build for Production**
   ```bash
   npm run build
   ```
   Output will be in the `dist` folder

4. **Run Offline**
   - After building, open `dist/index.html` directly in your browser.
   - The game and all images are included locally, so it works without an internet connection.

## 📁 Project Structure

```
rwandan-game/
├── public/
│   └── figures/                # Historical figure images (fig1.jpeg - fig10.jpeg)
├── src/
│   ├── components/
│   │   └── PuzzleGame.vue     # Main game component
│   ├── App.vue                # Root component
│   └── main.js                # Entry point
├── index.html                 # HTML template
├── vite.config.js             # Vite configuration
├── package.json               # Project dependencies
└── README.md                  # This file
```

## 🎯 How to Play

1. **Select a Figure**: Click on any historical figure card to start
2. **Solve the Puzzle**: 
   - Click on any numbered piece adjacent to the empty slot to move it
   - Arrange pieces in numerical order (1-8) with the empty slot at position 9
3. **Win Condition**: Complete the puzzle when all pieces are in order
4. **Get Rewarded**: 
   - View your score and move count
   - Read an educational fact about the historical figure
5. **Continue**: Choose to play the next figure or select another

## 🎨 Game Elements

### Puzzle Board
- 3x3 grid of equal-sized puzzle slots
- Each piece shows a portion of the historical figure's image
- Pieces are numbered to guide the player
- Empty slot is highlighted

### Scoring System
- Base score: 1000 points
- Penalty: 10 points per move
- Minimum score: 100 points
- Example: Completing in 30 moves = 1000 - 300 = 700 points

### Visual Design
- Purple gradient background
- Clean, modern interface
- Responsive layout adapts to all screen sizes
- Smooth animations and transitions

## 🔧 Technologies Used

- **Vue.js 3**: Modern JavaScript framework
- **Vite**: Next-generation frontend tooling
- **CSS 3**: Styling with gradients and animations
- **JavaScript ES6+**: Game logic and state management

## 📝 Game Logic Details

### Piece Movement
- Only pieces adjacent (up, down, left, right) to the empty slot can move
- Diagonal movements are not allowed
- The game prevents invalid moves

### Winning Algorithm
- Checks if all pieces 0-7 are in positions 0-7
- Empty slot must be at position 8
- Triggers win screen with score and historical fact

### Shuffling
- Uses valid random moves to shuffle (100 moves)
- Ensures all shuffled boards are solvable
- Resets move counter after shuffling

## 🎓 Educational Content

Each historical figure has:
- **Name**: The historical figure's name
- **Title**: Their role or contribution
- **Fact**: An educational snippet about their impact on Rwanda

## 📱 Browser Compatibility

- Chrome/Chromium (Latest)
- Firefox (Latest)
- Safari (Latest)
- Edge (Latest)

## 🚀 Future Enhancement Ideas

1. Add difficulty levels (6-piece, 12-piece, 16-piece puzzles)
2. Add timer-based challenges
3. Leaderboard system
4. Achievement badges
5. More historical figures
6. Multilingual support (Kinyarwanda, French, English)
7. Sound effects and background music
8. Animations for piece movements
9. Tutorial/hint system
10. Save progress feature

## 📄 License

This project is created for the Rwandan Museum's educational initiative.

## 📞 Support

For questions or suggestions about this game, please contact the development team.

---

**Created for X Rwandan Museum** 🇷🇼  
*Educating children through interactive gaming*
