## Phase 1: HTML (Days 1–7) — Dec 13 to Dec 19, 2026

> **Goal:** Understand document structure, forms (crucial for backend data submission), and semantic markup.

| **Day 1** | Sun, Dec 13 | Intro to HTML & HTML5 | How browsers parse markup; HTML vs CSS vs JS roles. | Set up VS Code + Live Server; create `index.html` and inspect in Brave DevTools. 

| **Day 2** | Mon, Dec 14 | Document Structure & Tags | `DOCTYPE`, `html`, `head`, `body`; block vs inline elements; attributes. | Build a structured skeleton page with proper metadata and nested elements. 

| **Day 3** | Tue, Dec 15 | Text, Links & Images | Headings (`h1`–`h6`), paragraphs, formatting, relative vs absolute paths, `alt` text. | Create a multi-section profile page with internal anchor links and local images. 

| **Day 4** | Wed, Dec 16 | Lists & Tables | `ul`, `ol`, `dl`; table semantics (`thead`, `tbody`, `tr`, `td`, `th`). | Build a structured weekly timetable and a product specification table. 

| **Day 5** | Thu, Dec 17 | HTML Forms & Inputs | How forms package data (`name` & `value` attributes); text, password, email, radio, checkbox. | Build a user registration form (focusing on proper `for`/`id` label binding). 

| **Day 6** | Fri, Dec 18 | Advanced Form Controls & Semantic HTML | `select`, `textarea`, `header`, `nav`, `main`, `section`, `article`, `footer`. | Refactor a `div`-heavy layout into clean Semantic HTML with a feedback dropdown. 

| **Day 7** | Sat, Dec 19 | Meta Tags, SEO, Accessibility & DOM Tree | How HTML converts into the browser's DOM tree; ARIA basics 


## Phase 3: JavaScript (Days 23–50)

> **Goal:** Build deep fluency in JS logic, DOM manipulation, JSON, and asynchronous API communication (`fetch`, `async/await`).

| Day | Exact Topic | Learning Objective & Internal Working | Daily Practical Task |
| :--- | :--- | :--- | :--- |
| **Day 23** | JS Intro & Browser Execution | V8 engine basics, `<script defer>`, Brave Console & debugger workflow. | Connect `app.js`, log execution order, and set breakpoints in Brave DevTools. |
| **Day 24** | Variables (`var`, `let`, `const`) | Block vs function scope, Temporal Dead Zone (TDZ), mutation vs reassignment. | Solve 6 variable scoping/reassignment predict-the-output challenges. |
| **Day 25** | Data Types & Type Conversion | Primitives vs Reference types; `typeof`; implicit coercion vs explicit conversion. | Write a utility script validating and converting user string inputs into numbers/booleans. |
| **Day 26** | Operators | Arithmetic, comparison (`==` vs `===`), logical (`&&`, `\|\|`, `??`), ternary. | Build a discount & eligibility calculator using clean conditional operators. |
| **Day 27** | Conditional Statements | `if/else`, `else if`, `switch`, truthy/falsy values, guard clauses. | Write an HTTP status code handler (`200`, `400`, `401`, `404`, `500`) using `switch` & guard clauses. |
| **Day 28** | Loops & Iteration | `for`, `while`, `do-while`, `for...of`, `for...in`, `break` & `continue` & **Weekly Test 4**. | Write scripts to filter/aggregate mock API log arrays + Week 4 Assessment. |
| **Day 29** | Functions | Declarations, expressions, arrow functions, parameters, default values, return flow. | Build a modular set of pure helper functions for temperature and currency conversion. |
| **Day 30** | Scope, Hoisting & Closures | Lexical environment, variable/function hoisting mechanics, basic closures. | Create a private counter factory function using closure state. |
| **Day 31** | Arrays | Memory layout, indexing, `push`, `pop`, `shift`, `unshift`, `slice` vs `splice`. | Build a queue and stack simulation using array methods. |
| **Day 32** | Higher-Order Array Methods | `map`, `filter`, `reduce`, `find`, `some`, `every` (essential for API data transformation). | Transform a raw array of user JSON objects into active user summaries. |
| **Day 33** | Objects | Key-value pairs, dot vs bracket notation, `Object.keys/values/entries`, `this` basics. | Model a backend API response payload object and extract nested properties safely. |
| **Day 34** | Strings & String Methods | Template literals, `trim`, `split`, `join`, `includes`, `replace`, `slice`. | Build a URL slug generator and email sanitizer function. |
| **Day 35** | Destructuring, Spread & Rest | Object/array destructuring, shallow cloning (`...`), rest params & **Weekly Test 5**. | Merge default config objects with user overrides cleanly + Week 5 Assessment. |
| **Day 36** | DOM Introduction & Selection | `document` object, `querySelector`, `querySelectorAll`, `NodeList` vs `HTMLCollection`. | Write a script to inspect, count, and highlight elements on an existing HTML page. |
| **Day 37** | DOM Manipulation | `textContent` vs `innerHTML` (XSS risks), `classList`, `createElement`, `append`. | Dynamically render a list of user cards from a JavaScript array into the DOM. |
| **Day 38** | Events & Event Listeners | `addEventListener`, event object (`e.target`, `e.preventDefault()`), mouse & keyboard events. | Build an interactive live character counter and theme toggle button. |
| **Day 39** | Event Bubbling & Delegation | Capturing vs bubbling phases, `stopPropagation()`, event delegation pattern. | Build a dynamic list where clicking delete on any item works via a single parent listener. |
| **Day 40** | Client-Side Form Validation | Intercepting form submit, regex basics, real-time inline error messages. | Build a complete signup form validator (email, password strength, matching passwords). |
| **Day 41** | Local Storage & Session Storage | Browser storage limits, `setItem`, `getItem`, `removeItem`, `JSON.stringify/parse`. | Persist user theme preference and draft form inputs across page reloads. |
| **Day 42** | Modern ES6+ Features | Optional chaining (`?.`), nullish coalescing (`??`), `Map`, `Set` & **Weekly Test 6**. | Deduplicate an array of tags with `Set` and safely parse nested API data + Week 6 Test. |
| **Day 43** | JSON & Error Handling | JSON rules vs JS objects, `try...catch...finally`, custom `Error` objects. | Write a safe JSON parser wrapper that gracefully handles malformed payloads. |
| **Day 44** | Callbacks & Async Basics | Synchronous vs asynchronous execution, callback pattern, callback hell problem. | Simulate sequential mock database/API queries using nested callbacks. |
| **Day 45** | Promises | Pending, fulfilled, rejected states; `.then()`, `.catch()`, `.finally()`, `Promise.all()`. | Refactor Day 44's callback chain into clean chained Promises. |
| **Day 46** | Async / Await | Syntactic sugar over Promises, `try/catch` with `await`, parallel vs sequential `await`. | Write an async data loader with simulated loading states and error recovery. |
| **Day 47** | Fetch API | Making `GET` and `POST` requests, reading `response.ok`, `response.json()`, headers. | Fetch live data from a public REST API (e.g., JSONPlaceholder) and render it in the DOM. |
| **Day 48** | HTTP Request & Response Basics | HTTP methods (`GET`, `POST`, `PUT`, `DELETE`), headers, body, status codes, CORS basics. | Inspect real `fetch` network requests and headers in Brave's Network tab; send a `POST` payload. |
| **Day 49** | ES Modules (`import` / `export`) | Named vs default exports, `<script type="module">`, organizing frontend code & **Weekly Test 7**. | Split an API service and UI renderer into separate ES module files + Week 7 Test. |
| **Day 50** | Call Stack, Execution Context & Event Loop | Heap, Call Stack, Web APIs, Microtask Queue (Promises) vs Callback Queue. | Trace execution order of mixed `console.log`, `setTimeout`, and `Promise` snippets. |

---


## Phase 4: Projects & Final Revision (Days 51–60)

> **Goal:** Consolidate everything into working, portfolio-ready applications that mirror real frontend-to-backend workflows.

| Day | Exact Topic | Learning Objective & Internal Working | Daily Practical Task |
| :--- | :--- | :--- | :--- |
| **Day 51** | Portfolio Website: HTML Structure | Semantic layout for Hero, Skills, Projects, and Contact sections. | Write clean, accessible HTML for your personal developer portfolio. |
| **Day 52** | Portfolio Website: CSS & Responsive Layout | Grid/Flexbox alignment, CSS variables, mobile-first breakpoints. | Style the portfolio and verify responsiveness across mobile, tablet, and desktop widths. |
| **Day 53** | Portfolio Website: JS Interactivity | Mobile menu toggle, project filtering, smooth scroll & contact form handling. | Add JS interactivity and **complete Project 1 (Portfolio Deadline)**. |
| **Day 54** | To-Do App: UI & DOM Architecture | State-driven UI thinking (separating data array from DOM rendering). | Build the To-Do interface and render tasks dynamically from a state array. |
| **Day 55** | To-Do App: CRUD & Local Storage | Create, Read, Update (toggle complete), Delete + `localStorage` sync. | Wire full CRUD operations and **complete Project 2 (To-Do App Deadline)**. |
| **Day 56** | Form Validation & API Payload Builder | Complex multi-field validation + formatting output as a clean JSON payload & **Weekly Test 8**. | Build an interactive registration form that validates and logs a backend-ready JSON object. |
| **Day 57** | Weather App using Fetch API | Async API calls, query parameters, loading spinners, error banners (404 city not found). | Build a live Weather Dashboard consuming a public weather REST API (**Project 3 Deadline**). |
| **Day 58** | Testing, Edge Cases & DevTools Debugging | Network throttling, empty states, console errors, responsive audit across all projects. | Audit and fix edge cases across your Portfolio, To-Do, and Weather apps. |
| **Day 59** | Full Stack-Ready Frontend Revision | Rapid revision of HTML forms, CSS Grid/Flexbox, DOM events, Promises, Fetch & Event Loop. | Review notes and complete a comprehensive 30-question mixed revision drill. |
| **Day 60** | **Final Practical Assessment & Capstone** | End-to-end build: Fetch API data, filter/search via JS, submit via validated form. | **Final Assessment:** Build a Mini Task/Issue Tracker connected to a mock REST API. 