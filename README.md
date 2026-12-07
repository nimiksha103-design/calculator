# Ex.No:06 JavaScript Calculator
## Date:08-12-2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM

~~~
<!DOCTYPE html>
<html>
<head>
    <title>Calculator</title>
    <style>
        body {
            font-family: Arial;
            background-color: lightgray;
            text-align: center;
            margin-top: 100px;
        }

        .calculator {
            background-color: black;
            width: 300px;
            padding: 20px;
            margin: auto;
            border-radius: 10px;
        }

        input {
            width: 95%;
            height: 40px;
            font-size: 20px;
            margin-bottom: 10px;
            text-align: right;
        }

        button {
            width: 60px;
            height: 50px;
            margin: 3px;
            font-size: 20px;
            cursor: pointer;
        }

        .operator {
            background-color: orange;
        }
    </style>
</head>

<body>

    <h2>Simple Calculator</h2>

    <div class="calculator">

        <input type="text" id="display" readonly>

        <br>

        <button onclick="clearDisplay()">C</button>
        <button onclick="deleteLast()">DEL</button>
        <button class="operator" onclick="appendValue('/')">/</button>
        <button class="operator" onclick="appendValue('*')">*</button>

        <br>

        <button onclick="appendValue('7')">7</button>
        <button onclick="appendValue('8')">8</button>
        <button onclick="appendValue('9')">9</button>
        <button class="operator" onclick="appendValue('-')">-</button>

        <br>

        <button onclick="appendValue('4')">4</button>
        <button onclick="appendValue('5')">5</button>
        <button onclick="appendValue('6')">6</button>
        <button class="operator" onclick="appendValue('+')">+</button>

        <br>

        <button onclick="appendValue('1')">1</button>
        <button onclick="appendValue('2')">2</button>
        <button onclick="appendValue('3')">3</button>
        <button onclick="calculate()">=</button>

        <br>

        <button onclick="appendValue('0')">0</button>
        <button onclick="appendValue('.')">.</button>

    </div>

    <script>
        let display = document.getElementById("display");

        function appendValue(value) {
            display.value += value;
        }

        function clearDisplay() {
            display.value = "";
        }

        function deleteLast() {
            display.value = display.value.slice(0, -1);
        }

        function calculate() {
            try {
                let result = Function("return " + display.value)();

                if (!Number.isFinite(result)) {
                    display.value = "Error";
                } else {
                    display.value = result;
                }
            }
            catch {
                display.value = "Error";
            }
        }
    </script>

</body>
</html>
~~~

## OUTPUT
![alt text](<Screenshot 2026-12-07 234800.png>)
![alt text](<Screenshot 2026-12-07 235535.png>)
## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


