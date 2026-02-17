# JavaScript Introduction: Variables & Hoisting

This project is a beginner-friendly introduction to JavaScript, focusing on variable declarations and their specific behaviors. It covers the fundamental differences between `var`, `let`, and `const`.

## 📚 Concepts Covered

### 1. Variable Declarations
*   **var**: Used for global or function-scoped variables. Allows re-declaration and updating.
*   **let**: A block-scoped variable that can be updated but not re-declared within the same scope.
*   **const**: Used for fixed values (constants). It cannot be updated or re-declared.

### 2. Scope & Nature
*   Demonstrates how `let` and `const` provide block-level security compared to `var`.
*   Shows example of re-assigning values in `let` versus the fixed nature of `const`.

### 3. Hoisting
Hoisting is JavaScript's default behavior of moving declarations to the top.
*   **var**: Supports hoisting (returns `undefined` if accessed before initialization).
*   **let & const**: Do not support traditional hoisting (throws a `ReferenceError`).

## 🛠️ How to Run
1. Clone the repository.
2. Open `index.html` in any web browser.
3. Open the **Browser Console** (F12 or Right Click > Inspect > Console) to see the output.

## 💻 Code Snippet Example
```javascript
// var - Hoisting support
console.log(tax); // Result: undefined
var tax = 18;

// const - Fixed value
const nationality = "Indian";
// nationality = "American"; // This will throw an error