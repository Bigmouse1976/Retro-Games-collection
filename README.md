# 🎮 Retro Tetris (Tetrimino)

A classic Tetris game implementation with a retro green terminal aesthetic, built using pure HTML5 Canvas and JavaScript.

![Retro Tetris](https://img.shields.io/badge/Game-Tetris-brightgreen) ![HTML5](https://img.shields.io/badge/HTML5-Canvas-orange) ![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-yellow) ![CSS3](https://img.shields.io/badge/CSS3-Styling-blue)

## 🎯 Features

- **Classic Tetris Gameplay**: All 7 traditional tetromino pieces (I, O, T, S, Z, J, L)
- **Retro Terminal Aesthetic**: Green-on-black color scheme with monospace fonts
- **Smooth Animations**: Fluid piece movement and rotation
- **Particle Effects**: Visual effects when lines are cleared
- **Next Piece Preview**: See what piece is coming next
- **Grid Lines**: Clear block boundaries for better visibility
- **Progressive Difficulty**: Game speed increases as you score more points
- **Responsive Design**: Works on different screen sizes

## 🎲 Game Mechanics

- **Line Clearing**: Complete horizontal lines to score points and remove blocks
- **Wall Kicks**: Smart rotation system that attempts to rotate pieces even near walls
- **Hard Drop**: Instantly drop pieces to the bottom
- **Soft Drop**: Accelerate piece falling speed
- **Score System**: Earn points for clearing lines, with increasing difficulty

## 🕹️ Controls

| Key | Action |
|-----|--------|
| `←` `→` | Move piece left/right |
| `↑` / `Z` | Rotate piece |
| `↓` | Soft drop (accelerate) |
| `Space` | Hard drop (instant) |

## 🚀 How to Play

1. Open `Tetrimino.html` in any modern web browser
2. Click "Iniciar / Reiniciar" to start the game
3. Use the keyboard controls to move and rotate falling pieces
4. Complete horizontal lines to clear them and score points
5. Game ends when pieces reach the top of the playing field

## 🌟 Installation & Setup

1. **Download**: Clone or download this repository
2. **Open**: Simply open `Tetrimino.html` in any modern web browser
3. **Play**: No installation required - it's a standalone HTML file!

```bash
# Clone the repository
git clone [your-repo-url]

# Navigate to the project directory
cd Tetrimino

# Open in browser (or just double-click Tetrimino.html)
open Tetrimino.html
```

## 🛠️ Technical Details

- **Pure Vanilla JavaScript**: No external dependencies
- **HTML5 Canvas**: For rendering graphics and animations
- **CSS3**: For styling and retro visual effects
- **Responsive Design**: Adapts to different screen sizes
- **Object-Oriented Architecture**: Clean, maintainable code structure

### Key Components

- **Game Board**: 10×20 grid following classic Tetris dimensions
- **Piece System**: Matrix-based tetromino representation
- **Collision Detection**: Precise boundary and piece collision handling
- **Rotation Algorithm**: Matrix rotation with wall kick support
- **Particle System**: Visual effects for line clearing

## 🎨 Visual Features

- **Retro Terminal Theme**: Classic green-on-black computer terminal aesthetic
- **Glowing Effects**: CSS box-shadow effects for that authentic retro look
- **Pixelated Rendering**: Sharp, pixel-perfect graphics
- **Grid Overlay**: Background grid for better piece placement visualization
- **Block Borders**: Individual block outlines for improved clarity

## 📁 Project Structure

```
Tetrimino.html        # Main game file
style.css              # Stylesheet for retro visual effects
script.js              # JavaScript file with game logic
README.md              # This README file
```

## 🤝 Contributing

Contributions are welcome! Please submit a pull request or open an issue for any enhancements or bug fixes.

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgements

- Inspired by the classic Tetris game
- Built using HTML5 Canvas, JavaScript, and CSS3
- Thanks to the open-source community for their valuable resources and tutorials

## 📝 Instructions for Publishing on GitHub:

1. **Create the README.md file**: Copy the content above and save it as `README.md` in the same folder as your `Tetrimino.html` file

2. **Create a GitHub repository**:
   - Go to GitHub and create a new repository
   - Name it something like "retro-tetris" or "tetrimino-game"
   - Don't initialize with README (since you'll upload your own)

3. **Upload your files**:
   - Upload both `Tetrimino.html` and `README.md` to the repository
   - GitHub will automatically display the README.md as the project description

4. **Enable GitHub Pages** (optional):
   - In repository settings, enable GitHub Pages
   - Your game will be playable online at `https://yourusername.github.io/repository-name/Tetrimino.html`

5. **Update the clone URL**: Replace `[your-repo-url]` in the README with your actual repository URL

This README provides a comprehensive overview of your Tetris game with professional formatting, clear instructions, and attractive badges that will make your project stand out on GitHub!
