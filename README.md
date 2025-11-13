# Harry Potter Trivia Game 🧙⚡

An enchanting trivia game that tests your knowledge of the Wizarding World! Answer questions about Harry Potter within the time limit and see if you have what it takes to be a Hogwarts champion.

## 🚀 Live Demo

Play the game here: [Harry Potter Trivia Game](https://zaidfadel89.github.io/Trivia_Game2.index/)

## 📖 About

Step into the magical world of Harry Potter with this interactive trivia game! Test your knowledge of spells, characters, magical creatures, and key moments from the beloved series. With timed questions and comprehensive scoring, this game offers an engaging experience for both casual fans and Potterheads alike.

## ✨ Features

- **⏰ Timed Challenges**: 30-second limit for each question with visual countdown
- **🎯 Comprehensive Feedback**: See results for correct, incorrect, and unanswered questions
- **📚 Harry Potter Theme**: Questions covering all aspects of the Wizarding World
- **📊 Detailed Scoring**: Final results showing correct, incorrect, and unanswered counts
- **🎨 Themed Design**: Magical UI with Harry Potter styling
- **📱 Responsive Layout**: Bootstrap-powered design for all devices
- **⚡ Smooth Transitions**: jQuery-powered animations between questions

## 🛠️ Technologies Used

- **HTML5** - Semantic structure and game layout
- **CSS3** - Custom styling with magical themes
- **Bootstrap** - Responsive framework and components
- **JavaScript** - Game logic and timing functions
- **jQuery** - DOM manipulation and interactive elements
- **GitHub Pages** - Free hosting platform

## 🎮 How to Play

1. **Start the Magic**: Click "Start" to begin your journey through the Wizarding World
2. **Answer Questions**: Read each magical question and select your answer
3. **Beat the Timer**: You have 30 seconds per question - watch the countdown!
4. **Automatic Advancement**: Game moves to next question if time runs out
5. **View Final Results**: See your complete score breakdown at the end
6. **Play Again**: Restart to improve your wizarding knowledge!

## 📊 Scoring System

- **✅ Correct Answers**: Questions answered correctly within time limit
- **❌ Incorrect Answers**: Questions answered incorrectly
- **⏰ Unanswered**: Questions where time ran out before selection
- **🏆 Final Score**: Comprehensive breakdown of your performance

## 🏗️ Project Structure

```
Trivia_Game2.index/
├── index.html          # Main game interface
├── assets/
│   ├── css/
│   │   └── style.css   # Magical styling and animations
│   ├── js/
│   │   └── game.js     # Game logic and jQuery functions
│   └── images/
│       ├── backgrounds # Magical background images
│       └── icons/      # Game icons and assets
├── README.md           # Project documentation
└── .gitignore          # Git configuration
```

## 🔮 Game Categories

The trivia covers various aspects of the Harry Potter universe:
- **Characters**: Main characters and supporting cast
- **Spells & Potions**: Magical incantations and brews
- **Hogwarts**: The school of witchcraft and wizardry
- **Magical Creatures**: Fantastic beasts and where to find them
- **Plot Points**: Key events from the series
- **Wizarding World**: Magical locations and objects

## 📥 Installation & Setup

To run this magical game locally:

1. **Clone the repository**
   ```bash
   git clone https://github.com/zaidfadel89/Trivia_Game2.index.git
   cd Trivia_Game2.index
   ```

2. **Open the game**
   ```bash
   # Direct access
   open index.html
   
   # Or use a local server for best experience
   python -m http.server 8000
   # Visit: http://localhost:8000
   ```

3. **Begin your magical journey!**

## ⚡ Technical Features

### Game Engine
- **30-Second Timer**: Countdown for each question
- **Automatic Progression**: Moves to next question when time expires
- **Score Tracking**: Comprehensive results tracking
- **Question Management**: Dynamic question loading and validation

### User Experience
- **Responsive Timer**: Visual countdown display
- **Instant Feedback**: Immediate results after each question
- **Smooth Animations**: jQuery-powered transitions
- **Mobile Optimization**: Touch-friendly interface

## 🔧 Customization

### Adding Magical Questions
Expand the question bank with new Wizarding World knowledge:

```javascript
const harryPotterQuestions = [
  {
    question: "What is the core of Harry's wand?",
    options: ["Phoenix Feather", "Dragon Heartstring", "Unicorn Hair", "Veela Hair"],
    correctAnswer: 0,
    category: "Magical Objects"
  }
];
```

### Modifying Game Settings
Adjust the magical parameters:

```javascript
const gameConfig = {
  timePerQuestion: 30,      // Seconds for each question
  totalQuestions: 15,       // Number of questions per game
  showIntermediateResults: false, // Show results after each question
  shuffleQuestions: true    // Randomize question order
};
```

### Themed Styling
Customize the magical appearance:

```css
:root {
  --hogwarts-red: #740001;
  --hogwarts-gold: #d3a625;
  --gryffindor-red: #7f0909;
  --slytherin-green: #1a472a;
  --ravenclaw-blue: #0e1a40;
  --hufflepuff-yellow: #ecb939;
}
```

## 🚀 Deployment

The game is automatically deployed via GitHub Pages:

1. **Commit your magical updates**
   ```bash
   git add .
   git commit -m "Add new magical questions"
   git push origin main
   ```

2. **Automatic deployment** to the Wizarding World
3. **Live game available** at: `https://zaidfadel89.github.io/Trivia_Game2.index/`

## 🎓 Learning Objectives

This project demonstrates advanced web development skills:
- **JavaScript Timing Functions**: Complex timer management
- **jQuery DOM Manipulation**: Dynamic content updates
- **Game State Management**: Tracking multiple game states
- **Event Handling**: User interactions and timed events
- **Responsive Design**: Bootstrap integration

## 🤝 Contributing

Muggles and wizards alike are welcome to contribute! Here's how:

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/magical-enhancement`)
3. **Commit your changes** (`git commit -m 'Add magical feature'`)
4. **Push to the branch** (`git push origin feature/magical-enhancement`)
5. **Open a Pull Request**

### Magical Enhancements Needed
- Add house-specific themes (Gryffindor, Slytherin, etc.)
- Implement sound effects and magical audio
- Create difficulty levels (First Year to Master)
- Add image-based questions with magical artwork
- Include quotes and dialogue recognition
- Add multiplayer dueling mode
- Create house point scoring system

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🐛 Bug Reports

Found a magical mishap? Please [open an issue](https://github.com/zaidfadel89/Trivia_Game2.index/issues) with:
- Description of the magical malfunction
- Steps to reproduce the issue
- Your browser and device information
- Any relevant screenshots

## 📞 Contact & Support

- **Developer**: Zaid Fadel
- **GitHub**: [zaidfadel89](https://github.com/zaidfadel89)
- **Project Repository**: [https://github.com/zaidfadel89/Trivia_Game2.index](https://github.com/zaidfadel89/Trivia_Game2.index)
- **Live Demo**: [https://zaidfadel89.github.io/Trivia_Game2.index/](https://zaidfadel89.github.io/Trivia_Game2.index/)

## 🙏 Acknowledgments

- J.K. Rowling for creating the magical Wizarding World
- Bootstrap team for the responsive framework
- jQuery community for the powerful library
- All magical contributors and testers
- The Harry Potter fan community for inspiration

---

⭐ **Love the Harry Potter Trivia Game? Give it a star on GitHub to support magical development!** ⭐

**Mischief Managed!** 🗝️✨

*"It does not do to dwell on dreams and forget to live." - Albus Dumbledore*
