# Simple Checkers Game

A modern, responsive Checkers game built with HTML, CSS, and JavaScript. Play against a human opponent or challenge the AI robot!

## Features

- 🎮 **Two Game Modes**: Play vs Human or vs Robot (AI)
- 📱 **Fully Responsive**: Works on desktop and mobile devices
- 🎨 **Modern UI**: Clean, visually appealing interface with smooth animations
- 🤖 **Smart AI**: Robot opponent with multiple difficulty levels
- 📊 **Game Statistics**: Live score tracking and turn indicators
- 🔄 **Game Controls**: Undo, reset, and new game options
- 👑 **King Piece Logic**: Automatic promotion with visual indicators

## How to Play

1. **Human vs Human**: Two players take turns on the same device
2. **Human vs Robot**: Play against an AI opponent
3. **Rules**:
   - Dark pieces (YOU) start at the bottom and move upward
   - Light pieces (OPPONENT/ROBOT) start at the top and move downward
   - Regular pieces move diagonally forward one square
   - Kings can move diagonally in any direction
   - Capture is mandatory when available
   - Pieces become kings when reaching the opposite end of the board

## Controls

- **Select Piece**: Click on your piece
- **Move**: Click on highlighted valid square
- **New Game**: Start a fresh game
- **Undo**: Take back the last move
- **Reset**: Reset the current game

## Technologies Used

- HTML5
- CSS3 (Flexbox, Grid, Animations)
- Vanilla JavaScript (ES6+)
- No external dependencies

## Setup and Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/simple-checkers.git
   ```

2. Navigate to the project directory:
   ```bash
   cd simple-checkers
   ```

3. Open `index.html` in your web browser

No build process or installation required!

## File Structure

```
simple-checkers/
│
├── index.html          # Main HTML file with embedded CSS and JavaScript
├── README.md           # This documentation file
└── assets/             # (Optional) For future images/icons
    ├── screenshot.png
    └── favicon.ico
```

## Game Rules in Detail

- **Mandatory Capture**: If a capture is available, you must take it
- **Multiple Jumps**: If after a capture you can make another capture, you must continue jumping
- **King Movement**: Kings can move and capture both forward and backward
- **Win Conditions**: 
  - Capture all opponent pieces
  - Opponent has no valid moves

## Browser Compatibility

Works on all modern browsers:
- Chrome 60+
- Firefox 60+
- Safari 11+
- Edge 79+

## Future Enhancements

Potential features to add:
- [ ] Multiple AI difficulty levels
- [ ] Sound effects and background music
- [ ] Move history display
- [ ] Online multiplayer
- [ ] Tournament mode
- [ ] Save/load game functionality

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the [MIT License](LICENSE).

## Acknowledgments

- Checkers rules based on international draughts
- Design inspired by modern board game interfaces
- AI logic implemented with minimax algorithm principles

---

Enjoy the game! 🎮
```

### **`LICENSE`** (MIT License)
```text
MIT License

Copyright (c) 2024 @KingdomStack

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
