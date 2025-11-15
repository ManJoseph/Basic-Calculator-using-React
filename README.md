# React Calculator

A simple calculator application built with React (functional components and hooks). This project demonstrates basic state management with useState and simple arithmetic operations in a small, easy-to-read codebase.

## Features
- Basic arithmetic: addition, subtraction, multiplication, division
- Division-by-zero handling with a friendly error message
- Results displayed immediately after pressing "="
- Clear button to reset inputs and result
- Uses numeric inputs (type="number") and parses values with parseFloat
- Division results formatted to 2 decimal places

## Demo
- Enter two numbers in the "First Number" and "Second Number" fields.
- Choose an operation by clicking one of the operator buttons (+, -, *, /).
- Click "=" to compute the result.
- Click "Clear" to reset both inputs and the result.

## Installation

Prerequisites:
- Node.js (v12+ recommended)
- npm or yarn

Install and run:
1. Clone the repository or copy the project files.
2. Install dependencies:
   - npm: `npm install`
   - yarn: `yarn`
3. Start the development server:
   - npm: `npm start`
   - yarn: `yarn start`
4. Open http://localhost:3000 in a browser.

## Project structure (relevant files)
- src/
  - App.js        - Main calculator component and logic
  - App.css       - Styles for the calculator UI
- public/
  - index.html
- package.json    - Scripts and dependencies

## Implementation notes
- State:
  - num1, num2: stored as strings (from input values) and converted with parseFloat for calculations.
  - operation: stores the selected operation as a string ('add', 'subtract', 'multiply', 'divide').
  - result: stores the computed result or an informational/error string.
- Division-by-zero:
  - If the second number is zero, the app sets result to "Error (divide by 0)".
- Formatting:
  - Division results are formatted with toFixed(2) to show two decimal places.
- Validation:
  - If no operation is selected when "=" is pressed, the app sets result to "Select an operation".
  - Empty inputs may produce NaN if parsed; ensure inputs are provided before computing.

## Potential improvements
- Improve input validation and display helpful messages for invalid inputs.
- Add keyboard support (Enter to calculate, numeric keypad handling).
- Allow chaining operations and operation history.
- Add unit tests for calculation functions.
- Improve UI/UX and accessibility (ARIA labels, focus management).

## Contributing
Contributions are welcome. Open an issue or submit a pull request with a clear description of changes or improvements.

## Origin
This project is provided by Joseph Manizabayo