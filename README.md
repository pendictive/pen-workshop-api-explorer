# Workshop: API Explorer

A hands-on workshop for frontend juniors to learn how to work with REST APIs, manage application state, and build interactive UIs with vanilla JavaScript.

## What You'll Build

A **Pokemon Explorer** app that fetches data from the [PokeAPI](https://pokeapi.co/), displays it in a responsive grid, and supports search, filtering, sorting, pagination, and shareable URL state.

## What You'll Learn

- `fetch`, `async/await`, and `Promise.all` for parallel requests
- Proper error handling (the `response.ok` footgun)
- Managing UI state (loading, error, empty, success)
- Debouncing user input (with a full closure explanation)
- Array methods: `.filter()`, `.sort()`, `.map()`
- URL state with the `URLSearchParams` API
- `AbortController` for cancellable requests
- XSS prevention with `escapeHTML`
- Basic accessibility for dynamic content
- Debugging with Chrome DevTools (Console + Network tabs)

## Prerequisites

- Basic HTML, CSS, and JavaScript knowledge
- A code editor (VS Code recommended, with the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension)
- A modern browser (Chrome 80+, Firefox 75+, Safari 14+, Edge 80+)

## Getting Started

1. Clone this repo:
   ```bash
   git clone https://github.com/pendictive/pen-workshop-api-explorer.git
   cd pen-workshop-api-explorer
   ```

2. Open **[WORKSHOP.md](WORKSHOP.md)** and follow the guide step by step.

3. You'll build the app incrementally — no frameworks, no build tools, just open `index.html` in your browser.

## Duration

~4-5 hours (with breaks)

## Repo Structure

```
├── WORKSHOP.md          ← Start here — the full workshop guide
└── solution/
    ├── index.html       ← Complete working solution
    ├── styles.css       ← All styles including type badges
    └── app.js           ← Full JS with all features
```

## Final Solution

When you're done (or stuck), open `solution/index.html` in your browser to see the finished app. Compare your code against the solution files to check your understanding.

> No build step needed — just open the HTML file directly.
