# Calculator App

A simple, fully working calculator built with React that performs the four basic arithmetic operations on a running total.

## Demo

![Calculator demo](assets/calculator_vid.gif)

## Features

- Running total that updates as you apply each operation
- Addition, subtraction, multiplication, and division
- Division by zero is caught and shows an alert instead of breaking
- Reset the input field without clearing the total
- Reset the total back to zero
- Clean, minimal styling with no extra UI libraries

## Tech Stack

- React 18 (function components with `useState` and `useRef`)
- Create React App (`react-scripts`) for the build and dev server
- Plain CSS for styling

## How It Works

The current total is held in React state with `useState`, starting at zero. The number you type is read from an uncontrolled input through a `useRef`. Each operation button reads the current input value, applies its math against the existing total, and updates state. Division checks for a zero divisor first and warns you rather than producing `Infinity`.

## Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/calculator-app.git
cd calculator-app

# 2. Install dependencies
npm install

# 3. Start the development server
npm start
```

The app will open at `http://localhost:3000`.

To create an optimized production build:

```bash
npm run build
```

## Project Structure

```
calculator-app/
  public/
    index.html        Root HTML page
  src/
    index.js          React entry point
    App.js            Calculator component and logic
    App.css           Styling
  package.json
  .gitignore
  README.md
```

## What I Learned

- Managing component state with the `useState` hook and updater functions
- Reading values from the DOM with `useRef` instead of controlled inputs
- Handling form events and preventing the default page reload
- Guarding against edge cases such as dividing by zero

## License

Released under the MIT License. See the `LICENSE` file for details.
