EX-6 Design of a Standard Calculator

AIM:

To design a web application for a standard calculator with minimum five operations using JavaScript.

AIM:
To design a web application for a standard calculator with minimum of five operations using JavaScript.

DESIGN STEPS:

Step 1:
Clone the github repository.

Step 2:
Change settings.py file to allow request from all hosts.

Step 3:
Use CSS to create attractive colors.

Step 4:
Write a JavaScript program to implement five different operations.

Step 5:
Validate the HTML and CSS code.

Step 6:
Publish the website in Localhost.

PROGRAM :

image(20261217-140244).webp
Hey ChatGPT, give me code for this
Here is the complete HTML, CSS, and JavaScript code to recreate your screenshot. It contains both activities:

Simple Calculator – Addition, subtraction, multiplication, division, percentage, decimal, clear, backspace and history.

Number Guessing Game – Random number between 1 and 100, with 7 attempts.

You can copy everything into a single file named index.html and run it in your browser.

Complete code

<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Activity 1</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            padding: 20px;
            font-family: Arial, sans-serif;
            background: linear-gradient(120deg, #111329, #211938);
            color: white;
        }

        .container {
            max-width: 575px;
            margin: auto;
        }

        h2 {
            font-size: 20px;
            margin-bottom: 8px;
        }

        .subtitle {
            color: #a5a9bd;
            font-size: 14px;
            margin-bottom: 20px;
        }

        /* Calculator Section */

        .calculator-section {
            background: #152237;
            border: 1px solid #34435b;
            border-radius: 17px;
            padding: 20px 18px 35px;
            margin-bottom: 18px;
        }

        .calculator-section h3 {
            color: #20cce5;
            font-size: 15px;
        }

        .calculator {
            width: 266px;
            margin: auto;
        }

        .display {
            width: 100%;
            height: 80px;
            background: #101a2c;
            border: 1px solid #34435b;
            border-radius: 11px;
            color: white;
            font-size: 28px;
            font-weight: bold;
            text-align: right;
            padding: 15px;
            margin-bottom: 10px;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 7px;
        }

        .buttons button {
            height: 52px;
            background: #101a2c;
            border: 1px solid #34435b;
            border-radius: 11px;
            color: #e5e9f5;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
        }

        .buttons button:hover {
            background: #263650;
        }

        .buttons .operator {
            background: #20c5df;
            color: #101a2c;
            border: none;
        }

        .buttons .operator:hover {
            background: #13aabe;
        }

        .history {
            color: #a5a9bd;
            font-size: 12px;
            margin-top: 10px;
        }

        .history button {
            background: transparent;
            color: #20cce5;
            border: 1px solid #20cce5;
            border-radius: 8px;
            padding: 6px 10px;
            margin-left: 8px;
            cursor: pointer;
        }

        #historyList {
            margin-top: 8px;
        }

        /* Number Guessing Game */

        .game-section {
            background: #301b32;
            border: 1px solid #56304f;
            border-radius: 17px;
            padding: 20px 18px;
        }

        .game-section h3 {
            color: #f36bb7;
            font-size: 15px;
        }

        .game-section p {
            color: #a5a9bd;
            font-size: 14px;
            line-height: 1.5;
        }

        .game-input {
            display: flex;
            gap: 8px;
        }

        .game-input input {
            flex: 1;
            min-width: 0;
            padding: 12px 10px;
            background: #111a2c;
            border: 1px solid #56304f;
            border-radius: 8px;
            color: white;
            font-size: 14px;
        }

        .game-input button {
            padding: 10px 13px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
        }

        .guess-btn {
            background: #f36bb7;
            color: #25142b;
            border: none;
        }

        .new-btn {
            background: transparent;
            color: #f36bb7;
            border: 1px solid #f36bb7;
        }

        #message {
            color: white;
            font-size: 14px;
            font-weight: bold;
            margin-top: 12px;
        }

        #attempts {
            color: #a5a9bd;
            font-size: 12px;
        }

        button:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        @media(max-width: 400px) {
            body {
                padding: 12px;
            }

            .game-input {
                flex-wrap: wrap;
            }
        }
    </style>
</head>

<body>

<div class="container">

    <h2>JavaScript Activity 1</h2>

    <p class="subtitle">
        Variables, functions, loops and conditional statements in action.
    </p>

    <!-- Calculator Section -->

    <div class="calculator-section">

        <h3>1. Simple Calculator</h3>

        <div class="calculator">

            <div class="display" id="display">0</div>

            <div class="buttons">

                <button onclick="clearDisplay()">AC</button>
                <button onclick="backspace()">⌫</button>
                <button onclick="percentage()">%</button>
                <button class="operator" onclick="chooseOperator('/')">÷</button>

                <button onclick="appendNumber('7')">7</button>
                <button onclick="appendNumber('8')">8</button>
                <button onclick="appendNumber('9')">9</button>
                <button class="operator" onclick="chooseOperator('*')">×</button>

                <button onclick="appendNumber('4')">4</button>
                <button onclick="appendNumber('5')">5</button>
                <button onclick="appendNumber('6')">6</button>
                <button class="operator" onclick="chooseOperator('-')">−</button>

                <button onclick="appendNumber('1')">1</button>
                <button onclick="appendNumber('2')">2</button>
                <button onclick="appendNumber('3')">3</button>
                <button class="operator" onclick="chooseOperator('+')">+</button>

                <button onclick="toggleSign()">±</button>
                <button onclick="appendNumber('0')">0</button>
                <button onclick="appendNumber('.')">.</button>
                <button class="operator" onclick="calculate()">=</button>

            </div>

        </div>

        <div class="history">
            History
            <button onclick="clearHistory()">Clear</button>
            <div id="historyList"></div>
        </div>

    </div>


    <!-- Number Guessing Game -->

    <div class="game-section">

        <h3>2. Number Guessing Game</h3>

        <p>
            I'm thinking of a number between 1 and 100.
            You have 7 attempts.
        </p>

        <div class="game-input">

            <input
                type="number"
                id="guessInput"
                placeholder="Your guess"
                min="1"
                max="100"
            >

            <button class="guess-btn" onclick="checkGuess()">
                Guess
            </button>

            <button class="new-btn" onclick="newGame()">
                New game
            </button>

        </div>

        <div id="message">
            Make your first guess!
        </div>

        <div id="attempts">
            Attempts left: 7
        </div>

    </div>

</div>


<script>

// ==================================
// SIMPLE CALCULATOR
// ==================================

let currentInput = "0";
let firstNumber = null;
let operator = null;
let shouldReset = false;
let history = [];

const display = document.getElementById("display");

function updateDisplay() {
    display.innerText = currentInput;
}


// Enter numbers

function appendNumber(number) {

    if (shouldReset) {
        currentInput = "0";
        shouldReset = false;
    }

    if (number === "." && currentInput.includes(".")) {
        return;
    }

    if (currentInput === "0" && number !== ".") {
        currentInput = number;
    } else {
        currentInput += number;
    }

    updateDisplay();
}


// Clear calculator

function clearDisplay() {

    currentInput = "0";
    firstNumber = null;
    operator = null;
    shouldReset = false;

    updateDisplay();
}


// Delete last digit

function backspace() {

    if (shouldReset) {
        return;
    }

    currentInput = currentInput.slice(0, -1);

    if (currentInput === "" || currentInput === "-") {
        currentInput = "0";
    }

    updateDisplay();
}


// Choose mathematical operator

function chooseOperator(op) {

    if (operator !== null && !shouldReset) {
        calculate();
    }

    firstNumber = parseFloat(currentInput);
    operator = op;
    shouldReset = true;
}


// Calculate result

function calculate() {

    if (operator === null || shouldReset) {
        return;
    }

    let secondNumber = parseFloat(currentInput);
    let result;

    if (operator === "+") {
        result = firstNumber + secondNumber;
    }

    else if (operator === "-") {
        result = firstNumber - secondNumber;
    }

    else if (operator === "*") {
        result = firstNumber * secondNumber;
    }

    else if (operator === "/") {

        if (secondNumber === 0) {
            currentInput = "Error";
            firstNumber = null;
            operator = null;
            shouldReset = true;
            updateDisplay();
            return;
        }

        result = firstNumber / secondNumber;
    }

    let expression =
        firstNumber + " " + operator + " " + secondNumber;

    result = parseFloat(result.toPrecision(12));

    history.push(expression + " = " + result);

    document.getElementById("historyList").innerHTML =
        history.map(item => "<div>" + item + "</div>").join("");

    currentInput = String(result);

    firstNumber = null;
    operator = null;
    shouldReset = true;

    updateDisplay();
}


// Percentage

function percentage() {

    currentInput = String(parseFloat(currentInput) / 100);

    updateDisplay();
}


// Positive and negative sign

function toggleSign() {

    if (currentInput !== "0") {

        if (currentInput.startsWith("-")) {
            currentInput = currentInput.slice(1);
        }

        else {
            currentInput = "-" + currentInput;
        }
    }

    updateDisplay();
}


// Clear history

function clearHistory() {

    history = [];

    document.getElementById("historyList").innerHTML = "";
}


// ==================================
// NUMBER GUESSING GAME
// ==================================

let randomNumber;
let attemptsLeft;
let gameOver;


// Start a new game

function newGame() {

    randomNumber = Math.floor(Math.random() * 100) + 1;

    attemptsLeft = 7;

    gameOver = false;

    document.getElementById("guessInput").value = "";

    document.getElementById("guessInput").disabled = false;

    document.querySelector(".guess-btn").disabled = false;

    document.getElementById("message").innerText =
        "Make your first guess!";

    document.getElementById("attempts").innerText =
        "Attempts left: " + attemptsLeft;
}


// Check user's guess

function checkGuess() {

    if (gameOver) {
        return;
    }

    let guess = Number(
        document.getElementById("guessInput").value
    );

    // Validate input

    if (
        document.getElementById("guessInput").value === "" ||
        !Number.isInteger(guess) ||
        guess < 1 ||
        guess > 100
    ) {

        document.getElementById("message").innerText =
            "Please enter a number between 1 and 100.";

        return;
    }

    attemptsLeft--;

    // Check the guess

    if (guess === randomNumber) {

        document.getElementById("message").innerText =
            "Congratulations! You guessed correctly!";

        gameOver = true;

    }

    else if (guess < randomNumber) {

        document.getElementById("message").innerText =
            "Too low! Try a higher number.";

    }

    else {

        document.getElementById("message").innerText =
            "Too high! Try a lower number.";

    }


    // Check remaining attempts

    if (attemptsLeft === 0 && !gameOver) {

        document.getElementById("message").innerText =
            "Game over! The number was " + randomNumber;

        gameOver = true;

    }

    document.getElementById("attempts").innerText =
        "Attempts left: " + attemptsLeft;


    // Disable input when game ends

    if (gameOver) {

        document.getElementById("guessInput").disabled = true;

        document.querySelector(".guess-btn").disabled = true;

    }

}


// Start game when page loads

newGame();

</script>

</body>
</html>

How to run the code
Open VS Code.

Create a new file called index.html.

Copy and paste the complete code.

Save the file.

Open it in Chrome using Live Server or your browser.

Important: This is a single-file project. HTML creates the structure, CSS creates the design, and JavaScript handles all calculator and guessing-game functionality.

You can use this as your JavaScript Activity 1 submission.

Hey please remove the comments on it and give me just the codes in them. Just don't give any comments on this like this is that does this. Just don't give me this like that

<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Activity 1</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            padding: 20px;
            font-family: Arial, sans-serif;
            background: linear-gradient(120deg, #111329, #211938);
            color: white;
        }

        .container {
            max-width: 575px;
            margin: auto;
        }

        h2 {
            font-size: 20px;
            margin-bottom: 8px;
        }

        .subtitle {
            color: #a5a9bd;
            font-size: 14px;
            margin-bottom: 20px;
        }

        .calculator-section {
            background: #152237;
            border: 1px solid #34435b;
            border-radius: 17px;
            padding: 20px 18px 35px;
            margin-bottom: 18px;
        }

        .calculator-section h3 {
            color: #20cce5;
            font-size: 15px;
        }

        .calculator {
            width: 266px;
            margin: auto;
        }

        .display {
            width: 100%;
            height: 80px;
            background: #101a2c;
            border: 1px solid #34435b;
            border-radius: 11px;
            color: white;
            font-size: 28px;
            font-weight: bold;
            text-align: right;
            padding: 15px;
            margin-bottom: 10px;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 7px;
        }

        .buttons button {
            height: 52px;
            background: #101a2c;
            border: 1px solid #34435b;
            border-radius: 11px;
            color: #e5e9f5;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
        }

        .buttons button:hover {
            background: #263650;
        }

        .buttons .operator {
            background: #20c5df;
            color: #101a2c;
            border: none;
        }

        .buttons .operator:hover {
            background: #13aabe;
        }

        .history {
            color: #a5a9bd;
            font-size: 12px;
            margin-top: 10px;
        }

        .history button {
            background: transparent;
            color: #20cce5;
            border: 1px solid #20cce5;
            border-radius: 8px;
            padding: 6px 10px;
            margin-left: 8px;
            cursor: pointer;
        }

        #historyList {
            margin-top: 8px;
        }

        .game-section {
            background: #301b32;
            border: 1px solid #56304f;
            border-radius: 17px;
            padding: 20px 18px;
        }

        .game-section h3 {
            color: #f36bb7;
            font-size: 15px;
        }

        .game-section p {
            color: #a5a9bd;
            font-size: 14px;
            line-height: 1.5;
        }

        .game-input {
            display: flex;
            gap: 8px;
        }

        .game-input input {
            flex: 1;
            min-width: 0;
            padding: 12px 10px;
            background: #111a2c;
            border: 1px solid #56304f;
            border-radius: 8px;
            color: white;
            font-size: 14px;
        }

        .game-input button {
            padding: 10px 13px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
        }

        .guess-btn {
            background: #f36bb7;
            color: #25142b;
            border: none;
        }

        .new-btn {
            background: transparent;
            color: #f36bb7;
            border: 1px solid #f36bb7;
        }

        #message {
            color: white;
            font-size: 14px;
            font-weight: bold;
            margin-top: 12px;
        }

        #attempts {
            color: #a5a9bd;
            font-size: 12px;
        }

        button:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        @media(max-width: 400px) {
            body {
                padding: 12px;
            }

            .game-input {
                flex-wrap: wrap;
            }
        }
    </style>
</head>

<body>

<div class="container">

    <h2>JavaScript Activity 1</h2>

    <p class="subtitle">
        Variables, functions, loops and conditional statements in action.
    </p>

    <div class="calculator-section">

        <h3>1. Simple Calculator</h3>

        <div class="calculator">

            <div class="display" id="display">0</div>

            <div class="buttons">

                <button onclick="clearDisplay()">AC</button>
                <button onclick="backspace()">⌫</button>
                <button onclick="percentage()">%</button>
                <button class="operator" onclick="chooseOperator('/')">÷</button>

                <button onclick="appendNumber('7')">7</button>
                <button onclick="appendNumber('8')">8</button>
                <button onclick="appendNumber('9')">9</button>
                <button class="operator" onclick="chooseOperator('*')">×</button>

                <button onclick="appendNumber('4')">4</button>
                <button onclick="appendNumber('5')">5</button>
                <button onclick="appendNumber('6')">6</button>
                <button class="operator" onclick="chooseOperator('-')">−</button>

                <button onclick="appendNumber('1')">1</button>
                <button onclick="appendNumber('2')">2</button>
                <button onclick="appendNumber('3')">3</button>
                <button class="operator" onclick="chooseOperator('+')">+</button>

                <button onclick="toggleSign()">±</button>
                <button onclick="appendNumber('0')">0</button>
                <button onclick="appendNumber('.')">.</button>
                <button class="operator" onclick="calculate()">=</button>

            </div>

        </div>

        <div class="history">
            History
            <button onclick="clearHistory()">Clear</button>
            <div id="historyList"></div>
        </div>

    </div>

    <div class="game-section">

        <h3>2. Number Guessing Game</h3>

        <p>
            I'm thinking of a number between 1 and 100.
            You have 7 attempts.
        </p>

        <div class="game-input">

            <input
                type="number"
                id="guessInput"
                placeholder="Your guess"
                min="1"
                max="100"
            >

            <button class="guess-btn" onclick="checkGuess()">
                Guess
            </button>

            <button class="new-btn" onclick="newGame()">
                New game
            </button>

        </div>

        <div id="message">
            Make your first guess!
        </div>

        <div id="attempts">
            Attempts left: 7
        </div>

    </div>

</div>

<script>

let currentInput = "0";
let firstNumber = null;
let operator = null;
let shouldReset = false;
let history = [];

const display = document.getElementById("display");

function updateDisplay() {
    display.innerText = currentInput;
}

function appendNumber(number) {

    if (shouldReset) {
        currentInput = "0";
        shouldReset = false;
    }

    if (number === "." && currentInput.includes(".")) {
        return;
    }

    if (currentInput === "0" && number !== ".") {
        currentInput = number;
    } else {
        currentInput += number;
    }

    updateDisplay();
}

function clearDisplay() {
    currentInput = "0";
    firstNumber = null;
    operator = null;
    shouldReset = false;
    updateDisplay();
}

function backspace() {

    if (shouldReset) {
        return;
    }

    currentInput = currentInput.slice(0, -1);

    if (currentInput === "" || currentInput === "-") {
        currentInput = "0";
    }

    updateDisplay();
}

function chooseOperator(op) {

    if (operator !== null && !shouldReset) {
        calculate();
    }

    firstNumber = parseFloat(currentInput);
    operator = op;
    shouldReset = true;
}

function calculate() {

    if (operator === null || shouldReset) {
        return;
    }

    let secondNumber = parseFloat(currentInput);
    let result;

    if (operator === "+") {
        result = firstNumber + secondNumber;
    }

    else if (operator === "-") {
        result = firstNumber - secondNumber;
    }

    else if (operator === "*") {
        result = firstNumber * secondNumber;
    }

    else if (operator === "/") {

        if (secondNumber === 0) {
            currentInput = "Error";
            firstNumber = null;
            operator = null;
            shouldReset = true;
            updateDisplay();
            return;
        }

        result = firstNumber / secondNumber;
    }

    let expression =
        firstNumber + " " + operator + " " + secondNumber;

    result = parseFloat(result.toPrecision(12));

    history.push(expression + " = " + result);

    document.getElementById("historyList").innerHTML =
        history.map(item => "<div>" + item + "</div>").join("");

    currentInput = String(result);

    firstNumber = null;
    operator = null;
    shouldReset = true;

    updateDisplay();
}

function percentage() {
    currentInput = String(parseFloat(currentInput) / 100);
    updateDisplay();
}

function toggleSign() {

    if (currentInput !== "0") {

        if (currentInput.startsWith("-")) {
            currentInput = currentInput.slice(1);
        }

        else {
            currentInput = "-" + currentInput;
        }
    }

    updateDisplay();
}

function clearHistory() {
    history = [];
    document.getElementById("historyList").innerHTML = "";
}

let randomNumber;
let attemptsLeft;
let gameOver;

function newGame() {

    randomNumber = Math.floor(Math.random() * 100) + 1;

    attemptsLeft = 7;
    gameOver = false;

    document.getElementById("guessInput").value = "";
    document.getElementById("guessInput").disabled = false;
    document.querySelector(".guess-btn").disabled = false;

    document.getElementById("message").innerText =
        "Make your first guess!";

    document.getElementById("attempts").innerText =
        "Attempts left: " + attemptsLeft;
}

function checkGuess() {

    if (gameOver) {
        return;
    }

    let guess = Number(
        document.getElementById("guessInput").value
    );

    if (
        document.getElementById("guessInput").value === "" ||
        !Number.isInteger(guess) ||
        guess < 1 ||
        guess > 100
    ) {

        document.getElementById("message").innerText =
            "Please enter a number between 1 and 100.";

        return;
    }

    attemptsLeft--;

    if (guess === randomNumber) {

        document.getElementById("message").innerText =
            "Congratulations! You guessed correctly!";

        gameOver = true;

    }

    else if (guess < randomNumber) {

        document.getElementById("message").innerText =
            "Too low! Try a higher number.";

    }

    else {

        document.getElementById("message").innerText =
            "Too high! Try a lower number.";

    }

    if (attemptsLeft === 0 && !gameOver) {

        document.getElementById("message").innerText =
            "Game over! The number was " + randomNumber;

        gameOver = true;
    }

    document.getElementById("attempts").innerText =
        "Attempts left: " + attemptsLeft;

    if (gameOver) {

        document.getElementById("guessInput").disabled = true;

        document.querySelector(".guess-btn").disabled = true;

    }
}

newGame();

</script>

</body>
</html>







OUTPUT:
<img width="697" height="853" alt="image" src="https://github.com/user-attachments/assets/b19fa985-8ffd-4496-9805-a892bd430dd0" />


RESULT:
The program for designing a standard calculator using HTML, CSS, and JavaScript is executed successfully.
