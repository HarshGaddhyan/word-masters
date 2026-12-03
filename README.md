🎮 Word Masters

A Wordle-inspired word guessing game built using HTML, CSS, and JavaScript.

Word Masters challenges players to guess a hidden five-letter word within six attempts. It uses an external API to fetch the Word of the Day and validate user guesses.

This project is part of my journey toward becoming a better JavaScript developer. While building it, I'm learning how JavaScript interacts with the DOM, handles asynchronous operations, communicates with APIs, and manages application logic.

## Preview

![Word Masters](screenshots/word-masters.png)

✨ Features

- Daily Word: Fetches the Word of the Day using an external API.
- Six Attempts: Players get six chances to guess the correct five-letter word.
- Keyboard Input: Enter letters directly using your keyboard.
- Backspace Support: Remove letters before submitting a guess.
- Word Validation: Checks whether the submitted word is valid using an API.
- Color-Coded Feedback:
  - 🟩 Green – Correct letter in the correct position.
  - 🟨 Yellow – Correct letter in the wrong position.
  - ⬜ Gray – Letter doesn't match the remaining answer letters.
- Loading Indicator: Displays a loading animation while API requests are being processed.
- Win/Loss Detection: Identifies when the player wins or runs out of attempts.

🛠️ Technologies Used

| Technology | Purpose |
| HTML5 | Game structure |
| CSS3 | Styling, Grid layout and animations |
| JavaScript (ES6+) | Game logic and interactivity |
| Fetch API | Communicating with external APIs |
| Async/Await | Handling asynchronous operations |

🧠 What I'm Learning

Building this project has helped me explore several important JavaScript concepts:

1. DOM Manipulation
- `querySelector() and `querySelectorAll()`
- `classList.add()`, `classList.remove()` and `classList.toggle()`
- Updating elements using `innerText`

2. Asynchronous JavaScript
- Understanding Promises
- Using `async` and `await`
- Making API requests using `fetch()`
- Handling JSON responses

3. Event Handling
- Listening for keyboard events using `addEventListener()`
- Handling Enter, Backspace and alphabetical inputs

4. JavaScript Fundamentals
- Arrays and objects
- Functions and closures
- String manipulation
- Loops and conditional statements
- Object-based letter frequency counting

5. Game Logic
- Managing guesses and game rounds
- Validating user input
- Comparing individual letters
- Handling repeated letters
- Managing loading and game completion states

🌐 APIs Used

The project uses the following APIs:

Get the Word of the Day
```
https://words.dev-apis.com/word-of-the-day
```

Validate a Word
```
https://words.dev-apis.com/validate-word
```

The validation endpoint accepts a POST request containing the guessed word as JSON.

🚀 Getting Started

You can run this project locally by following these steps.

1. Clone the repository

git clone YOUR_REPOSITORY_URL

2. Navigate to the project directory

cd YOUR_REPOSITORY_NAME

3. Open the project

Open the folder in Visual Studio Code.

4. Run the game

Use the Live Server extension in VS Code to launch `index.html` in your browser.

🎯 How to Play

1. A five-letter word is selected for the game.
2. Enter your guess using your keyboard.
3. Press Enter to submit your guess.
4. Observe the color-coded feedback.
5. Use the feedback to make your next guess.
6. Guess the word within six attempts to win!

📚 About This Project

I'm currently learning JavaScript and building projects to move beyond simply watching tutorials and copying code.

Word Masters is one of my hands-on projects where I'm practising how different JavaScript concepts work together in a real application.

My goal is to understand the underlying logic, improve my problem-solving skills, and gradually become more confident in building projects independently.

---

**Built with ❤️ while learning JavaScript.**
