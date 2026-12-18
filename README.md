# Passenger Counter App

A simple, interactive passenger counter built with HTML, CSS, and JavaScript. Count people in real time and save each batch of entries right on the page.

## Features

- Live count display starting at **0**
- **INCREMENT** button to increase the current count on each click
- **SAVE** button to record the current count into a list of previous entries (e.g., `3 - 5 - 2 - `)
- Uses `textContent` for DOM updates so spacing between saved entries is preserved

## Tech Stack

- **HTML5** – Page structure, counter heading, and buttons
- **CSS3** – Layout and styling
- **JavaScript** – Variables, functions, `onclick` event handlers, and DOM manipulation
- **Vite** – Local development server and build tool

## What I Practiced

- Selecting HTML elements using `document.getElementById()`
- Connecting button clicks to JavaScript functions with `onclick`
- Updating the DOM with `textContent` vs. `innerText`
- Working with block-scoped variables (`let`, `const`) and string concatenation

## Project Structure

```text
counter-app/
├── index.html       # Counter markup and buttons
├── index.css        # Styling
├── index.js         # Counter logic and DOM updates
├── package.json     # Project dependencies and scripts
├── station.jpg      # Background image
├── vite.config.js   # Vite configuration
└── README.md        # Project documentation
```

## Getting Started

To run this project locally on your machine:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/prashant26945/counter-app.git](https://github.com/prashant26945/counter-app.git)
   ```
2. **Navigate into the project folder:**
   ```bash
   cd counter-app
   ```
3. **Install dependencies:**
   ```bash
   npm install
   ```
4. **Start the development server:**
   ```bash
   npm start
   ```

Head over to [vitejs.dev](https://vitejs.dev/) to learn more about configuring Vite.

## Future Improvements

- Add a **Reset / Clear** button to clear the counter and saved entries
- Add a decrement (`-1`) button to undo accidental taps
- Persist saved entries in the browser using `localStorage`

## Author

- **Prashant Singh** – [@prashant26945](https://github.com/prashant26945)
