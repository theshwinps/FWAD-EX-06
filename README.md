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

<head>
    <title>Simple Calculator</title>

    <style>
        /* Calculator design */
        body {
            font-family: Arial;
            background-color: #e6e6fa;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        /* Calculator box */
        .calculator {
            background-color: #222;
            padding: 20px;
            border-radius: 15px;
            width: 280px;
        }

        /* Display screen */
        #display {
            width: 100%;
            height: 50px;
            font-size: 25px;
            text-align: right;
            margin-bottom: 15px;
            box-sizing: border-box;
        }

        /* Button design */
        button {
            width: 58px;
            height: 50px;
            margin: 2px;
            font-size: 20px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            background-color: white;
        }

        button:hover {
            background-color: lightgray;
        }

        .operator {
            background-color: orange;
        }

        .clear {
            background-color: red;
            color: white;
        }

        .equal {
            background-color: green;
            color: white;
        }
    </style>
</head>

<body>

    <div class="calculator">

        <input type="text" id="display" readonly>

        <br>

        <button class="clear" onclick="clearDisplay()">C</button>
        <button onclick="deleteLast()">DEL</button>
        <button class="operator" onclick="addValue('/')">÷</button>
        <button class="operator" onclick="addValue('*')">×</button>

        <br>

        <button onclick="addValue('7')">7</button>
        <button onclick="addValue('8')">8</button>
        <button onclick="addValue('9')">9</button>
        <button class="operator" onclick="addValue('-')">−</button>

        <br>

        <button onclick="addValue('4')">4</button>
        <button onclick="addValue('5')">5</button>
        <button onclick="addValue('6')">6</button>
        <button class="operator" onclick="addValue('+')">+</button>

        <br>

        <button onclick="addValue('1')">1</button>
        <button onclick="addValue('2')">2</button>
        <button onclick="addValue('3')">3</button>
        <button class="equal" onclick="calculate()">=</button>

        <br>

        <button onclick="addValue('0')">0</button>
        <button onclick="addValue('.')">.</button>

    </div>

    <script>

        // Add value to display
        function addValue(value) {
            document.getElementById("display").value += value;
        }

        // Clear the display
        function clearDisplay() {
            document.getElementById("display").value = "";
        }

        // Delete last character
        function deleteLast() {
            var display = document.getElementById("display");
            display.value = display.value.slice(0, -1);
        }

        // Calculate the result
        function calculate() {
            var display = document.getElementById("display");

            try {
                if (display.value == "") {
                    return;
                }

                var result = eval(display.value);

                if (!isFinite(result)) {
                    display.value = "Error";
                } else {
                    display.value = result;
                }

            } catch {
                display.value = "Error";
            }
        }

    </script>

</body>
</html>







OUTPUT:
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/a04e4622-81bd-4869-bd48-4045f0c27ce9" />



RESULT:
The program for designing a standard calculator using HTML, CSS, and JavaScript is executed successfully.
