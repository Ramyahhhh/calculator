# Ex.No:06 JavaScript Calculator
## Date:12-12-2026
## RG NO: 26017329
## NAME: M RAMYA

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
            background-color: lightblue;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .calculator {
            background-color: white;
            padding: 20px;
            border-radius: 15px;
            width: 280px;
        }

        input {
            width: 95%;
            height: 45px;
            font-size: 25px;
            text-align: right;
            margin-bottom: 10px;
        }

        button {
            width: 55px;
            height: 50px;
            margin: 3px;
            font-size: 20px;
            cursor: pointer;
            border: none;
            border-radius: 8px;
            background-color: lightgray;
        }

        button:hover {
            background-color: skyblue;
        }

        .equal {
            background-color: orange;
        }
    </style>
</head>

<body>

<div class="calculator">

    <h2 align="center">Calculator</h2>

    <input type="text" id="display" readonly>

    <br>

    <button onclick="clearDisplay()">C</button>
    <button onclick="deleteLast()">DEL</button>
    <button onclick="add('/')">/</button>
    <button onclick="add('*')">*</button>

    <br>

    <button onclick="add('7')">7</button>
    <button onclick="add('8')">8</button>
    <button onclick="add('9')">9</button>
    <button onclick="add('-')">-</button>

    <br>

    <button onclick="add('4')">4</button>
    <button onclick="add('5')">5</button>
    <button onclick="add('6')">6</button>
    <button onclick="add('+')">+</button>

    <br>

    <button onclick="add('1')">1</button>
    <button onclick="add('2')">2</button>
    <button onclick="add('3')">3</button>
    <button onclick="calculate()" class="equal">=</button>

    <br>

    <button onclick="add('0')">0</button>
    <button onclick="add('.')">.</button>

</div>

<script>
    function add(value) {
        document.getElementById("display").value += value;
    }

    function clearDisplay() {
        document.getElementById("display").value = "";
    }

    function deleteLast() {
        let display = document.getElementById("display");
        display.value = display.value.slice(0, -1);
    }

    function calculate() {
        let display = document.getElementById("display");

        try {
            if (!/^[0-9+\-*/.() ]+$/.test(display.value)) {
                throw new Error("Invalid");
            }

            display.value = Function(
                '"use strict"; return (' + display.value + ')'
            )();

        } catch {
            display.value = "Error";
        }
    }
</script>

</body>
</html>
~~~



## OUTPUT
## <img width="887" height="587" alt="image" src="https://github.com/user-attachments/assets/aafb9c59-fdfd-4fac-bf4d-89b68f212cba" />
## <img width="940" height="542" alt="image" src="https://github.com/user-attachments/assets/12b3100d-2eda-444e-8742-3c5e405ee15b" />



## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
