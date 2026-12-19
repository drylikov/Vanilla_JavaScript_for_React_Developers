








































































































































































































# Vanilla JavaScript for React Developers

![Updated](https://img.shields.io/badge/updated-December_2026-blue)
![Vanilla JS](https://img.shields.io/badge/JavaScript-100%25_vanilla-f7df1e?logo=javascript&logoColor=black)
![No build step](https://img.shields.io/badge/build_step-not_required-success)
![License](https://img.shields.io/badge/license-MIT-green)

> Re-implementing everyday React patterns with nothing but the web platform — so you understand what your framework actually does for you.

If you build apps with React but have never shipped anything non-trivial without it, this guide is for you. We'll rebuild the things you rely on daily — components, state, routing, effects, code splitting — using **plain JavaScript and browser APIs**. No framework, and for most of the book, no build step at all.

This is not an argument against React. It's the opposite: once you've written your own tiny store, router, and cleanup logic, you'll use React (or anything else) far more deliberately. And in 2026 the platform itself has caught up with a surprising number of "framework features" — native routing interception, view transitions, dialogs, popovers — all covered here.

**Edition: December 2026.** Verified against Vite 8 (Rolldown), Node 26 LTS, and the current [Baseline](https://web.dev/baseline) set of browser features. All examples run in current evergreen browsers (Chrome, Edge, Firefox, Safari).

Maintained by [Denis Rrylikov (@drylikov)](https://github.com/drylikov).

---

## Contents

1. [JavaScript Fundamentals](#1-javascript-fundamentals)
2. [The DOM: Views Without React](#2-the-dom-views-without-react)
3. [State Management](#3-state-management)
4. [Components and Composition](#4-components-and-composition)
5. [Client-Side Routing](#5-client-side-routing)
6. [Side Effects and Lifecycle](#6-side-effects-and-lifecycle)
7. [ES Modules](#7-es-modules)
8. [Dynamic Imports and Code Splitting](#8-dynamic-imports-and-code-splitting)
9. [Project 1: To-Do App](#9-project-1-to-do-app)
10. [Project 2: Movie Explorer (TMDB)](#10-project-2-movie-explorer-tmdb)
11. [Project 3: Notes App](#11-project-3-notes-app)
12. [Node.js for Front-End Developers](#12-nodejs-for-front-end-developers)
13. [Production Builds with Vite](#13-production-builds-with-vite)
14. [The 2026 Platform Addendum](#14-the-2026-platform-addendum)
15. [Vanilla vs. Frameworks: Choosing the Right Tool](#15-vanilla-vs-frameworks-choosing-the-right-tool)

[Changelog](#changelog) · [References](#references) · [License](#license)

## Running the examples

Every example is plain HTML + JS. Save the snippets into `index.html` and a `.js` file, then serve the folder over HTTP (ES modules don't load from `file://` due to CORS):

```bash
python3 -m http.server   # or: npx serve
```

Open `http://localhost:8000` and you're running a no-build setup. Type the code by hand at least once — muscle memory is the point. If you use an AI coding assistant, treat it as a reviewer, not a typist: build first, then compare.

---

## 1. JavaScript Fundamentals

React abstracts a few language mechanics away. Let's make them explicit again.

### 1.1 Closures and scope

A **closure** is a function that retains access to its lexical scope even after the outer function has returned. This is the vanilla equivalent of "a component remembers its state":

```js
function createCounter() {
  let count = 0;
  return function increment() {
    count++;
    console.log(count);
  };
}

const counter = createCounter();
counter(); // 1
counter(); // 2
```

`count` is private — nothing outside can touch it except through the returned function. React hooks capture render-scoped values the same way (React itself stores hook state between renders, but each render's callbacks close over that render's values — which is exactly why "stale closure" bugs exist). See [MDN on closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures).

### 1.2 The event loop

JavaScript runs on a single thread per agent. The runtime keeps a **call stack** and a **job queue**; when the stack empties, the next job runs to completion. In browsers, jobs come in two priorities: **microtasks** (promise callbacks, `queueMicrotask`) are drained completely before the next **task** (timers, DOM events, I/O callbacks) is picked. That's the whole secret behind "why did my `.then` run before that `setTimeout(fn, 0)`".

Practical consequences:

- A long synchronous loop blocks rendering and input — nothing else runs until it finishes.
- `fetch().then(...)` never interrupts current code; the callback waits for a clear stack.
- Each job runs to completion, so you get predictable ordering, not thread-style preemption.

Deep dive: [JavaScript execution model (MDN)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Event_loop).

### 1.3 Prototypes

Every object links to a prototype, and property lookup walks that chain. `[1, 2, 3].push(4)` works because `push` lives on `Array.prototype`, not on your array. ES6 classes are syntax over the same mechanism:

```js
class Car {
  constructor(model) {
    this.model = model;
  }
  drive() {
    console.log(`${this.model} is driving`);
  }
}
const c = new Car('Tesla');
c.drive(); // "Tesla is driving" — drive() lives on Car.prototype
```

Read [Inheritance and the prototype chain](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain) once and framework source code stops looking like sorcery.

### 1.4 The `this` keyword

`this` is the object a function is *invoked on*, not where it was defined:

```js
const player = {
  name: 'Alice',
  greet() {
    console.log(`Hello, ${this.name}`);
  }
};
player.greet();             // "Hello, Alice" — this === player

const hello = player.greet; // detach the method from its owner
hello();                    // strict mode (incl. all modules): this === undefined → TypeError
                            // sloppy mode: this === globalThis → no error, wrong name
```

In DOM handlers attached with `addEventListener`, `this` is the element the listener is bound to. Arrow functions ignore all of this and inherit `this` lexically — which is why we'll use them for callbacks throughout the book. When you need a detached method to keep its owner, use `player.greet.bind(player)`.

---

## 2. The DOM: Views Without React

In vanilla JS, **you are the framework**. You create, update, and remove nodes yourself.

### 2.1 Creating and rendering

```js
const appRoot = document.getElementById('app'); // <div id="app"></div> in HTML
const helloBtn = document.createElement('button');
helloBtn.textContent = 'Hello';
helloBtn.className = 'btn primary';
helloBtn.setAttribute('data-value', '42');
appRoot.appendChild(helloBtn);
```

Three lines instead of one line of JSX — explicit, but honest. Alternatives:

- `innerHTML` / `insertAdjacentHTML` for HTML strings — fine for **static, trusted** markup. Never interpolate user input into HTML strings; use `textContent` for anything a user typed.
- `<template>` elements cloned from JS (see [chapter 4](#4-components-and-composition)).

### 2.2 Updating efficiently

React re-renders and diffs. You can do the cheap version of that manually: keep a reference, mutate only what changed.

```js
let count = 0;
const counterEl = document.createElement('span');
counterEl.textContent = count;
appRoot.appendChild(counterEl);

const incButton = document.createElement('button');
incButton.textContent = 'Increment';
incButton.addEventListener('click', () => {
  count++;
  counterEl.textContent = count; // one text node updated, nothing rebuilt
});
appRoot.appendChild(incButton);
```

Performance note: many scattered DOM writes can trigger repeated layout work. Batch them (a `DocumentFragment`, or group writes inside one `requestAnimationFrame`). Correctness first — modern browsers are fast.

### 2.3 Events and delegation

```js
const star = document.createElement('span');
star.textContent = '☆';
star.style.cursor = 'pointer';
let starred = false;
star.addEventListener('click', () => {
  starred = !starred;
  star.textContent = starred ? '★' : '☆';
});
appRoot.appendChild(star);
```

That `starred` variable in a closure is your `useState`. For dynamic lists, don't attach a listener per row — **delegate** to the parent:

```js
// one listener on the <ul> serves every row, present and future
list.addEventListener('click', (e) => {
  const item = e.target.closest('li[data-id]');
  if (!item) return;
  toggleTodo(item.dataset.id);
});
```

One listener survives every add/remove. (React does the same thing internally at the root — you're not going low-level, you're going *under the hood*.)

### 2.4 Imperative vs. declarative

React: declare UI as a function of state. Vanilla: tell the DOM what to do step by step. You can still write declaratively-flavored vanilla code — small `renderUser(user)` functions that map data to DOM — and that's exactly how we'll structure the projects.

> **Practice:** build a like-button widget (button + counter, increments on click) before reading on. Five minutes, no libraries.

---

## 3. State Management

State is any data that drives the UI and changes over time. Without React you still need it — you just choose where it lives and how the UI hears about changes.

### 3.1 A tiny store with closures

The observer pattern in ~20 lines, Redux-shaped:

```js
const appState = (() => {
  let state = { count: 0 };
  const listeners = new Set();
  return {
    getState: () => state,
    setState(patch) {
      state = { ...state, ...patch };
      listeners.forEach(fn => fn(state));
    },
    subscribe(fn) {
      listeners.add(fn);
      return () => listeners.delete(fn); // unsubscribe
    }
  };
})();
```

Wiring it to the DOM — display and button, fully self-contained:

```js
const countDisplay = document.createElement('div');
const renderCount = (s) => { countDisplay.textContent = `Count: ${s.count}`; };
appState.subscribe(renderCount);
renderCount(appState.getState());

const incBtn = document.createElement('button');
incBtn.textContent = 'Increment';
incBtn.addEventListener('click', () => {
  appState.setState({ count: appState.getState().count + 1 });
});

appRoot.append(countDisplay, incBtn);
```

That's `useState` + re-render, demystified. Need immutable snapshots of nested state? The platform has [`structuredClone()`](https://developer.mozilla.org/en-US/docs/Web/API/structuredClone) built in — no lodash required.

### 3.2 The platform shortcut: `EventTarget`

You don't even need to hand-roll pub-sub. `EventTarget` is a ready-made event emitter you can extend:

```js
class Store extends EventTarget {
  #state;
  constructor(initial) {
    super();
    this.#state = initial;
  }
  get state() { return this.#state; }
  setState(patch) {
    this.#state = { ...this.#state, ...patch };
    this.dispatchEvent(new CustomEvent('change', { detail: this.#state }));
  }
}

const store = new Store({ count: 0 });
store.addEventListener('change', (e) => renderCount(e.detail));
store.setState({ count: 1 });
```

Private `#fields`, `CustomEvent`, inheritance from a browser built-in — three modern features in one small class.

### 3.3 Where state can live

- **Module scope** — an ES module is evaluated once, so `export const state = {...}` is a singleton shared by every importer. Simple, but no change notifications; pair it with the store above.
- **The DOM itself** — `input.value`, `checkbox.checked`. Fine for ephemeral UI state; keep application data in memory and pick a single source of truth.
- **`localStorage` / `sessionStorage` / IndexedDB** — persistence. `localStorage` is synchronous key-value with roughly 5–10 MB per origin; perfect for small app state:

```js
localStorage.setItem('todos', JSON.stringify(state.todos));

const saved = localStorage.getItem('todos');
if (saved) state.todos = JSON.parse(saved);
```

- **The URL** — query params and hash are state too (see [routing](#5-client-side-routing)).

### 3.4 Where this is heading: signals

The store above re-renders everything on every change. Frameworks like Solid, Angular, Vue, and Preact use **signals** — fine-grained reactive values that track exactly which computations depend on them. There is an active [TC39 proposal](https://github.com/tc39/proposal-signals) (Stage 1) to standardize a shared signal primitive for the platform, alongside the [Observable API proposal](https://github.com/WICG/observable) for event streams. Nothing to ship against yet — but the closure-store you just wrote is the conceptual ancestor, and knowing that lineage makes you fluent in every framework's state model.

---

## 4. Components and Composition

No built-in component system? Build your own conventions.

### 4.1 Functions that return DOM

```js
function createTodoItem(todo) {
  const li = document.createElement('li');
  li.textContent = todo.title;
  li.classList.toggle('done', todo.done);
  li.addEventListener('click', () => {
    todo.done = !todo.done;
    li.classList.toggle('done');
  });
  return li;
}

const list = document.createElement('ul');
state.todos.forEach(todo => list.appendChild(createTodoItem(todo)));
```

Data in, DOM out — props and JSX in a trench coat. Compose freely: a `TodoList` calls `createTodoItem`; a `Header` returns a `<header>`.

### 4.2 Classes for stateful widgets

```js
class CounterComponent {
  constructor(initialCount = 0) {
    this.count = initialCount;
    this.el = document.createElement('div');
    this.display = document.createElement('span');
    this.display.textContent = this.count;
    const incBtn = document.createElement('button');
    incBtn.textContent = '+1';
    incBtn.addEventListener('click', () => this.increment());
    this.el.append(this.display, incBtn);
  }
  increment() {
    this.count++;
    this.display.textContent = this.count;
  }
  mount(parent) { parent.appendChild(this.el); }
  unmount() { this.el.remove(); }
}

new CounterComponent(5).mount(document.body);
```

State, DOM, and behavior in one unit. The arrow function keeps `this` bound correctly. Add a `destroy()` that clears timers/listeners when the widget owns any (see [chapter 6](#6-side-effects-and-lifecycle)).

### 4.3 Templates

```html
<template id="itemTemplate">
  <li class="item">
    <span class="title"></span>
    <button class="delete">✕</button>
  </li>
</template>
```

```js
const template = document.getElementById('itemTemplate');
function renderItem(item) {
  const fragment = template.content.cloneNode(true);
  fragment.querySelector('.title').textContent = item.title;
  fragment.querySelector('.delete').onclick = () => removeItem(item);
  return fragment;
}
```

Structure in HTML, data via JS — the closest thing to JSX without a compiler.

### 4.4 Let the platform build your widgets

Before you hand-roll a modal class, know what 2026's HTML gives you for free:

```html
<!-- A real modal: focus trapping, Esc to close, ::backdrop — zero JS -->
<dialog id="confirm">
  <p>Delete this item?</p>
  <button commandfor="confirm" command="close">Cancel</button>
  <button id="reallyDelete">Delete</button>
</dialog>

<!-- Invoker commands: this button opens the dialog without any JS -->
<button commandfor="confirm" command="show-modal">Delete…</button>

<!-- Popovers: menus, tooltips, toasts — light-dismiss included -->
<button popovertarget="menu">Options</button>
<div id="menu" popover>
  <button>Rename</button>
  <button>Duplicate</button>
</div>
```

The classic JS API is `dialog.showModal()` / `dialog.close()` if you need logic before opening. The `command`/`commandfor` attributes and the [Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API) are supported in current Chrome, Edge, Firefox, and Safari. An entire category of "React component library" code is now markup. Docs: [`<dialog>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog).

### 4.5 Web Components

The browser's own component model — custom elements with optional Shadow DOM encapsulation:

```js
class HelloWorld extends HTMLElement {
  connectedCallback() {
    this.attachShadow({ mode: 'open' }).innerHTML = `
      <style>span { color: rebeccapurple; }</style>
      <span>Hello, World!</span>`;
  }
}
customElements.define('hello-world', HelloWorld);
```

Now `<hello-world></hello-world>` works anywhere — including inside React, Vue, or plain HTML. **Declarative Shadow DOM** (`<template shadowrootmode="open">`) lets you ship them server-rendered, and it's supported across modern browsers. Web Components shine for design systems shared across frameworks; for a single vanilla app, functions and classes are usually enough.

### 4.6 Parameterization = props

```js
function createButton(label, onClick) {
  const btn = document.createElement('button');
  btn.textContent = label;
  if (onClick) btn.addEventListener('click', onClick);
  return btn;
}
const saveBtn = createButton('Save', () => saveData());
```

Callbacks in, reusable UI out. That's the whole props model.

---

## 5. Client-Side Routing

Two eras of doing this without a library: the classic History API (educational, works everywhere) and the Navigation API (native, and as of January 2026 [Baseline](https://developer.mozilla.org/en-US/docs/Web/API/Navigation_API) across all major browsers). Learn both — the first explains the second.

### 5.1 History API basics

- `history.pushState(stateObj, unused, url)` — new history entry, no reload, same origin.
- `history.replaceState(...)` — replace the current entry.
- `popstate` — fires when the *active entry changes via traversal*: Back/Forward buttons, `history.back()`, `history.go()`.

> **Gotcha:** `pushState()` and `replaceState()` do **not** fire `popstate`. Only traversal does. That's why the router below re-renders manually after every `pushState` — a detail many home-grown routers get wrong. ([MDN: popstate](https://developer.mozilla.org/en-US/docs/Web/API/Window/popstate_event))

### 5.2 A minimal router

```js
function routeTo(path) {
  history.pushState({}, '', path);
  renderCurrentRoute(); // pushState won't trigger popstate — render explicitly
}

function renderCurrentRoute() {
  const path = location.pathname;
  appRoot.innerHTML = '';
  if (path === '/') {
    appRoot.appendChild(renderHome());
  } else if (path === '/about') {
    appRoot.appendChild(renderAbout());
  } else if (/^\/user\/(\d+)$/.test(path)) {
    appRoot.appendChild(renderUserProfile(path.split('/')[2]));
  } else {
    appRoot.appendChild(renderNotFound());
  }
}

window.addEventListener('popstate', renderCurrentRoute);
renderCurrentRoute(); // handle direct loads / refreshes
```

Intercept internal links with delegation:

```js
document.addEventListener('click', (e) => {
  const link = e.target.closest('a');
  if (!link) return;
  const href = link.getAttribute('href');
  const isInternal = href && href.startsWith('/') && !href.startsWith('//');
  if (isInternal && !e.metaKey && !e.ctrlKey) {
    e.preventDefault();
    routeTo(href);
  }
});
```

(The `//` check matters: `//evil.com` is a protocol-relative *external* URL that also "starts with /". The modifier-key check lets users open new tabs normally.)

For data-driven routes, keep a table of regexes and pass capture groups as params:

```js
const routes = [
  { path: /^\/$/, render: renderHome },
  { path: /^\/about$/, render: renderAbout },
  { path: /^\/user\/(\d+)$/, render: (id) => renderUserProfile(id) },
];
```

Server note: on a hard refresh at `/user/123`, your host must serve `index.html` for unknown paths (SPA fallback). If you can't configure the server, **hash routing** (`location.hash` + `hashchange`) needs no server support — we use it in the projects below.

### 5.3 The modern way: Navigation API

The [Navigation API](https://developer.mozilla.org/en-US/docs/Web/API/Navigation_API) intercepts **all** navigations — link clicks, `pushState`, Back/Forward — in one place. No click interception hack, no "did I forget to render after pushState" bugs:

```js
navigation.addEventListener('navigate', (event) => {
  const url = new URL(event.destination.url);
  if (!event.canIntercept || url.origin !== location.origin) return;

  event.intercept({
    handler: async () => {
      const view = await loadRoute(url.pathname); // may be async — the browser waits
      render(view);
    }
  });
});
```

`event.intercept({ handler })` turns a full page load into an SPA update; async handlers get built-in pending states, and `navigation.entries()` gives you the whole history stack. This is what React Router does under the hood — now it's just the platform.

### 5.4 Free polish: View Transitions

Wrap any re-render in [`document.startViewTransition()`](https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API) and the browser animates between the old and new DOM snapshots:

```js
function navigate(renderFn) {
  if (document.startViewTransition) {
    document.startViewTransition(renderFn);
  } else {
    renderFn();
  }
}
```

Same-document transitions work in all major browsers (Firefox since 144); cross-document (MPA) transitions are in Chrome and Safari, with Firefox still in progress. Animated route changes with zero animation code — the feature detection above keeps it progressive.

---

## 6. Side Effects and Lifecycle

React gives you `useEffect` with a cleanup return. In vanilla JS the rule is the same, but manual: **every setup owns its teardown**.

### 6.1 Data fetching with cancellation

```js
function renderUserProfile(userId) {
  const container = document.createElement('div');
  container.textContent = 'Loading…';
  const controller = new AbortController();

  fetch(`https://api.example.com/users/${userId}`, {
    signal: AbortSignal.any([controller.signal, AbortSignal.timeout(8000)])
  })
    .then(res => res.json())
    .then(data => {
      container.textContent = '';
      container.appendChild(renderUserDetails(data));
    })
    .catch(err => {
      if (err.name === 'AbortError') return; // we aborted — navigated away, expected
      container.textContent = err.name === 'TimeoutError'
        ? 'Request timed out.'
        : 'Error loading user.';
      console.error(err);
    });

  return { el: container, cleanup: () => controller.abort() };
}
```

Two subtleties worth internalizing: `AbortSignal.timeout()` aborts with a **`TimeoutError`**, while your own `controller.abort()` produces an **`AbortError`** — different names, different UX. And `AbortSignal.any()` composes them into one signal. All built in, no helpers. If the user navigates away mid-fetch, call `cleanup()` and the stale response never touches your UI — the vanilla answer to React's "ignore stale effects" pattern.

### 6.2 Timers

```js
function createClock() {
  const el = document.createElement('div');
  const update = () => { el.textContent = new Date().toLocaleTimeString(); };
  update();
  const timer = setInterval(update, 1000);
  return { el, cleanup: () => clearInterval(timer) };
}

const { el, cleanup } = createClock();
document.body.appendChild(el);
// later, on route change:
cleanup();
el.remove();
```

An interval you never clear keeps firing for the life of the page — removing the element does **not** stop it. Only a page unload kills everything for free; a long-lived SPA never gets that mercy.

### 6.3 Global listeners

Listeners on `window`/`document` outlive your component unless you remove them — and they keep the component's DOM alive in memory:

```js
function createResizableBox() {
  const el = document.createElement('div');
  const onResize = () => { el.style.width = window.innerWidth + 'px'; };
  onResize();
  window.addEventListener('resize', onResize);
  return { el, cleanup: () => window.removeEventListener('resize', onResize) };
}
```

Pattern for routed apps: each page returns an array of cleanup functions; the router runs them all before mounting the next page. That's `useEffect`'s return value, implemented by you.

### 6.4 Advanced: MutationObserver

You *can* watch for your root node's removal with a `MutationObserver` and auto-clean — but explicit cleanup wired into your router is simpler and easier to debug. Reach for observers when you don't control the code removing your nodes (embedding widgets into third-party pages).

> **The rule:** every time you create a timer, listener, subscription, or socket, ask "who calls the teardown, and when?" If you can't answer, you've written a leak.

---

## 7. ES Modules

Modules are the biggest enabler of framework-free architecture: real encapsulation, explicit dependencies, native browser support.

### 7.1 Basics

```html
<script type="module" src="app.js"></script>
```

```js
// app.js
import { initTodoApp } from './todoApp.js';
initTodoApp();
```

Each module has its own scope — no globals, no script-order roulette. Modules are deferred by default and support top-level `await`. Serve over HTTP; `file://` imports are blocked by CORS ([MDN modules guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)).

### 7.2 Import/export patterns

```js
import { funcA, funcB } from './module1.js';
import * as Utils from './utils.js';
export { Header } from './Header.js';   // re-export via an index.js barrel
```

Prefer named exports — easier to grep, easier to refactor. Watch for circular imports: they resolve, but bindings can be `undefined` at evaluation time if you're not careful.

### 7.3 Import maps: bare specifiers without a bundler

The missing piece for no-build apps — map short names to URLs, right in HTML:

```html
<script type="importmap">
{
  "imports": {
    "utils": "./lib/utils.js",
    "date-fns": "https://esm.sh/date-fns@4"
  }
}
</script>
<!-- the import map must come BEFORE any module script -->
<script type="module" src="app.js"></script>
```

```js
import { clamp } from 'utils';        // your code
import { format } from 'date-fns';    // a real package, straight from a CDN
```

Supported in all modern browsers ([MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script/type/importmap)). Your source code now looks exactly like bundled code — and if you later add Vite, the imports carry over unchanged.

### 7.4 JSON modules with import attributes

Since April 2025, importing JSON is Baseline ([MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import/with)):

```js
import config from './config.json' with { type: 'json' };
console.log(config.apiBase);
```

The `with { type: 'json' }` attribute is mandatory in browsers — it prevents a JSON URL from being sneakily executed as JavaScript. JSON modules have a single default export. (The old `assert` keyword is dead; don't copy pre-2024 snippets.)

### 7.5 Structuring a project

```
state.js      — data + mutations
todoView.js   — functions returning DOM
app.js        — wiring: initial render, event binding
```

Same separation you'd do with React + a store, minus the dependencies. When a bundler enters the picture ([chapter 13](#13-production-builds-with-vite)), it consumes these exact `import` statements.

---

## 8. Dynamic Imports and Code Splitting

`React.lazy` without React: [`import()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import) loads a module on demand and returns a promise of its exports.

### 8.1 Lazy features

```js
async function loadAdminPanel() {
  try {
    const { showAdminPanel } = await import('./adminPanel.js');
    showAdminPanel();
  } catch (err) {
    console.error('Failed to load admin panel', err);
    // show a retry button — networks fail
  }
}
```

Until that call happens, `adminPanel.js` costs zero bytes and zero parse time. Route-level splitting composes naturally with the router:

```js
if (path === '/movies') {
  const { renderMoviesPage } = await import('./pages/moviesPage.js');
  appRoot.appendChild(renderMoviesPage());
}
```

### 8.2 How it behaves with and without a bundler

- **No build:** the browser makes one more HTTP request when the import runs. That's genuine code splitting, for free.
- **With a bundler:** dynamic imports become separate chunks automatically (in Vite 8, Rolldown handles the chunking). Same source, optimized output.

Split along natural seams — pages, heavy optional features. Fifty micro-chunks is worse than one medium bundle. To warm up a likely-next module, hint it: `<link rel="modulepreload" href="./pages/moviesPage.js">`.

### 8.3 Legacy pattern: script injection

Before dynamic import, people injected `<script>` tags and relied on globals. You'll still see it for third-party widgets, but for your own code, `import()` wins: encapsulated exports, real error handling, no namespace pollution.

---

## 9. Project 1: To-Do App

DOM + events + state + persistence, in under 60 lines of logic.

### 9.1 HTML

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>To-Do App</title>
  <style>
    body { font-family: sans-serif; max-width: 400px; margin: 2em auto; }
    li.completed { text-decoration: line-through; color: gray; }
    button { margin-left: 0.5em; }
  </style>
</head>
<body>
  <h1>My To-Do</h1>
  <div id="app"></div>
  <script type="module" src="todo-app.js"></script>
</body>
</html>
```

### 9.2 State and render

```js
// todo-app.js
let todos = JSON.parse(localStorage.getItem('todos') ?? '[]');
const app = document.getElementById('app');

function saveTodos() {
  localStorage.setItem('todos', JSON.stringify(todos));
}

function render() {
  app.innerHTML = '';

  const form = document.createElement('form');
  form.innerHTML = `
    <input type="text" name="task" placeholder="New task" required />
    <button type="submit">Add</button>`;
  form.addEventListener('submit', (e) => {
    e.preventDefault();
    const input = form.elements.task;
    const text = input.value.trim();
    if (!text) return;
    todos.push({ text, completed: false });
    saveTodos();
    render();
  });
  app.appendChild(form);

  const ul = document.createElement('ul');
  todos.forEach((todo, index) => ul.appendChild(createTodoItem(todo, index)));
  app.appendChild(ul);
}

function createTodoItem(todo, index) {
  const li = document.createElement('li');
  li.textContent = todo.text;
  li.classList.toggle('completed', todo.completed);
  li.addEventListener('click', () => {
    todos[index].completed = !todos[index].completed;
    saveTodos();
    render();
  });

  const delBtn = document.createElement('button');
  delBtn.textContent = 'Delete';
  delBtn.addEventListener('click', (e) => {
    e.stopPropagation(); // don't also toggle completion
    todos.splice(index, 1);
    saveTodos();
    render();
  });
  li.appendChild(delBtn);
  return li;
}

render();
```

Notes on the mechanics:

- Full re-render on every change — the naive React strategy, and perfectly fine at this scale. The form is static trusted HTML; the task text goes through `textContent`, never `innerHTML`.
- `e.stopPropagation()` keeps a Delete click from bubbling into the row's toggle handler — event propagation control you normally never see in React.
- Refresh the page: `localStorage` restores everything.

**Extensions:** filters (all/active/completed), inline editing, keeping input focus across re-renders, or surgical updates (mutate one `<li>` instead of re-rendering — the "reconciliation" exercise).

---

## 10. Project 2: Movie Explorer (TMDB)

Async data, loading/error states, two views, hash routing — with the URL as the single source of truth.

### 10.1 Auth the current way

TMDB's legacy v3 `?api_key=...` query param still works, but the recommended approach is a **v4 read access token** sent as a Bearer header ([TMDB getting started](https://developer.themoviedb.org/docs/getting-started)):

```js
const API_TOKEN = 'YOUR_TMDB_READ_ACCESS_TOKEN';
const BASE_URL = 'https://api.themoviedb.org/3';
const auth = { headers: { Authorization: `Bearer ${API_TOKEN}` } };
```

> **Reality check:** anything shipped to the browser is public, token included. Fine for a learning project; for production, proxy TMDB through your own backend (see [chapter 12](#12-nodejs-for-front-end-developers)) and keep the token server-side.

Poster URLs come from the API's `poster_path`: `https://image.tmdb.org/t/p/w200${path}`.

### 10.2 Views driven by the URL

The flow: the form only changes the hash; the hash handler does the rendering and fetching. One direction, no double fetches, every state bookmarkable.

```js
const app = document.getElementById('app');
let resultsContainer;

function renderHomeView(query = '') {
  app.innerHTML = '';
  const form = document.createElement('form');
  form.innerHTML = `
    <input type="text" id="searchInput" placeholder="Search movies…" />
    <button type="submit">Search</button>`;
  const input = form.querySelector('#searchInput');
  form.addEventListener('submit', (e) => {
    e.preventDefault();
    const q = input.value.trim();
    if (q) window.location.hash = `search=${encodeURIComponent(q)}`;
    // no fetching here — hashchange drives everything
  });
  app.appendChild(form);

  resultsContainer = document.createElement('div');
  resultsContainer.id = 'results';
  app.appendChild(resultsContainer);

  if (query) {
    input.value = query;
    searchMovies(query);
  } else {
    loadPopularMovies();
  }
}

async function loadPopularMovies() {
  resultsContainer.textContent = 'Loading…';
  try {
    const res = await fetch(`${BASE_URL}/movie/popular`, auth);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const data = await res.json();
    displayMovieResults(data.results);
  } catch (err) {
    resultsContainer.textContent = 'Failed to load movies.';
    console.error(err);
  }
}

async function searchMovies(query) {
  resultsContainer.textContent = 'Searching…';
  try {
    const res = await fetch(
      `${BASE_URL}/search/movie?query=${encodeURIComponent(query)}`, auth);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const data = await res.json();
    displayMovieResults(data.results);
  } catch (err) {
    resultsContainer.textContent = 'Search failed.';
    console.error(err);
  }
}
```

Note `if (!res.ok) throw` — `fetch` only rejects on network failure, not on 401/404. Checking `res.ok` is the vanilla equivalent of your API client's error interceptor.

### 10.3 Cards and detail view

```js
function displayMovieResults(movies) {
  resultsContainer.innerHTML = '';
  if (!movies?.length) {
    resultsContainer.textContent = 'No results found.';
    return;
  }
  movies.forEach(movie => resultsContainer.appendChild(createMovieCard(movie)));
}

function createMovieCard(movie) {
  const card = document.createElement('div');
  card.className = 'movie-card';
  const img = document.createElement('img');
  if (movie.poster_path) img.src = `https://image.tmdb.org/t/p/w200${movie.poster_path}`;
  img.alt = movie.title;
  const title = document.createElement('p');
  title.textContent = movie.title;
  card.append(img, title);
  card.addEventListener('click', () => {
    window.location.hash = `movie/${movie.id}`;
  });
  return card;
}

async function renderDetailView(movieId) {
  app.textContent = 'Loading…';
  try {
    const res = await fetch(`${BASE_URL}/movie/${movieId}`, auth);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const movie = await res.json();

    app.innerHTML = '';
    const wrap = document.createElement('div');
    const h2 = document.createElement('h2');
    h2.textContent = movie.title;
    const info = document.createElement('p');
    info.textContent = `Release: ${movie.release_date} · Rating: ${movie.vote_average}`;
    const overview = document.createElement('p');
    overview.textContent = movie.overview;
    const backBtn = document.createElement('button');
    backBtn.textContent = '← Back';
    backBtn.addEventListener('click', () => { window.location.hash = ''; });
    wrap.append(h2, info, overview, backBtn);
    app.appendChild(wrap);
  } catch (err) {
    app.textContent = 'Failed to load movie details.';
    console.error(err);
  }
}
```

### 10.4 Hash routing

```js
function handleHashChange() {
  const hash = window.location.hash;
  if (hash.startsWith('#movie/')) {
    renderDetailView(hash.slice('#movie/'.length));
  } else if (hash.startsWith('#search=')) {
    renderHomeView(decodeURIComponent(hash.slice('#search='.length)));
  } else {
    renderHomeView();
  }
}

window.addEventListener('hashchange', handleHashChange);
handleHashChange();
```

Hash routing needs zero server config — every URL is still `index.html`. Loading text, error messages, async rendering: you've now hand-built what `useEffect` + conditional JSX does, and you can see every step.

**Extensions:** cache results in module state so Back doesn't re-fetch; guard against out-of-order responses (a request counter — the vanilla "stale closure" defense); pagination.

---

## 11. Project 3: Notes App

Multi-view CRUD with persistence and per-note URLs.

### 11.1 Data

```js
let notes = JSON.parse(localStorage.getItem('notes') ?? '[]');
const app = document.getElementById('app');

const saveNotes = () => localStorage.setItem('notes', JSON.stringify(notes));
```

Each note: `{ id, title, content }`. For IDs, skip the `Date.now()` hack — the platform has [`crypto.randomUUID()`](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/randomUUID), collision-free and available in every modern browser (secure contexts — `localhost` and HTTPS both qualify).

### 11.2 List view

```js
function renderListView() {
  app.innerHTML = '';
  const newBtn = document.createElement('button');
  newBtn.textContent = 'New Note';
  newBtn.addEventListener('click', () => {
    const id = crypto.randomUUID();
    notes.push({ id, title: 'Untitled', content: '' });
    saveNotes();
    window.location.hash = `note/${id}`;
  });
  app.appendChild(newBtn);

  const ul = document.createElement('ul');
  notes.forEach(note => {
    const li = document.createElement('li');
    li.textContent = note.title || '(Untitled)';
    li.style.cursor = 'pointer';
    li.addEventListener('click', () => {
      window.location.hash = `note/${note.id}`;
    });
    ul.appendChild(li);
  });
  app.appendChild(ul);
}
```

### 11.3 Editor view

```js
function renderEditorView(noteId) {
  const note = notes.find(n => n.id === noteId); // string IDs — strict equality
  if (!note) {
    app.textContent = 'Note not found.';
    return;
  }
  app.innerHTML = '';

  const titleInput = document.createElement('input');
  titleInput.value = note.title;
  titleInput.placeholder = 'Title';

  const contentArea = document.createElement('textarea');
  contentArea.rows = 10;
  contentArea.value = note.content;

  const saveBtn = document.createElement('button');
  saveBtn.textContent = 'Save';
  saveBtn.addEventListener('click', () => {
    note.title = titleInput.value;
    note.content = contentArea.value;
    saveNotes();
    window.location.hash = '';
  });

  const deleteBtn = document.createElement('button');
  deleteBtn.textContent = 'Delete';
  deleteBtn.addEventListener('click', () => {
    notes = notes.filter(n => n.id !== noteId);
    saveNotes();
    window.location.hash = '';
  });

  const cancel = document.createElement('a');
  cancel.href = '#';
  cancel.textContent = 'Cancel';

  app.append(titleInput, contentArea, saveBtn, deleteBtn, cancel);
}

function handleHashChange() {
  const hash = window.location.hash;
  if (hash.startsWith('#note/')) {
    renderEditorView(hash.slice('#note/'.length));
  } else {
    renderListView();
  }
}

window.addEventListener('hashchange', handleHashChange);
handleHashChange();
```

`find`/`filter` with new arrays instead of mutation-in-place — the same discipline that keeps React state updates predictable. Refresh mid-edit: the URL restores the exact note. Unsaved-changes confirmation is a natural extension.

---

## 12. Node.js for Front-End Developers

Same language, different host: no DOM, but a filesystem, sockets, and processes. Here's the 2026 lay of the land.

### 12.1 Where Node stands (December 2026)

| Line | Status |
|------|--------|
| **Node 26** | Active LTS since October 28, 2026 ("Lithium") — use this for new projects |
| Node 24 | Maintenance LTS |
| Node 22 | Maintenance LTS (EOL April 2027) |
| Node 18 / 20 | End-of-life — upgrade |

Source: [Node.js release schedule](https://nodejs.org/en/about/previous-releases). What this means in practice:

- **ESM is the default** for new code. `require()` still works — and since 20.19+/22.12+ it can even load synchronous ESM graphs — but write `import`.
- **`fetch` is stable** (since Node 21), plus a built-in WebSocket client (22+). No axios/node-fetch needed for basics.
- **TypeScript runs natively** via type stripping: current LTS lines execute `.ts` files directly, as long as the types are erasable (enums, namespaces, and parameter properties need a transform flag or a build step).
- Built-in batteries: `node --watch` (auto-restart), `node --run` (script runner), `node:test` (test runner), `node:sqlite` (embedded database).

### 12.2 A server in eight lines

```js
// server.js — run: node server.js
import { createServer } from 'node:http';

const server = createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('Hello, World!\n');
});

server.listen(3000, () => console.log('http://localhost:3000/'));
```

Add `"type": "module"` to `package.json` (or use the `.mjs` extension) so Node treats your files as ESM. The `node:` prefix makes built-in imports explicit and shadow-proof. Intro docs: [nodejs.org](https://nodejs.org/en/learn/getting-started/introduction-to-nodejs).

### 12.3 Express, ESM edition

```bash
npm init -y
npm install express
```

```js
// api.js
import express from 'express';
import { randomUUID } from 'node:crypto';

const app = express();
app.use(express.json());

let notes = [];

app.get('/api/notes', (req, res) => res.json(notes));

app.post('/api/notes', (req, res) => {
  const note = { id: randomUUID(), title: req.body.title, content: req.body.content };
  notes.push(note);
  res.status(201).json(note);
});

app.delete('/api/notes/:id', (req, res) => {
  notes = notes.filter(n => n.id !== req.params.id);
  res.sendStatus(204);
});

app.listen(3000, () => console.log('API on :3000'));
```

Now your Notes app from chapter 11 can `fetch('/api/notes')` instead of `localStorage` — congratulations, it's full-stack. (In-memory storage dies on restart; `node:sqlite` is the smallest next step.)

### 12.4 Why a front-end dev cares

- Your entire toolchain — Vite, ESLint, bundlers — is Node programs. Debugging them is easier when the runtime isn't a black box.
- Pure logic (validation, formatting, date math) can live in shared modules used by both sides.
- Need to hide that TMDB token from chapter 10? A ten-line proxy endpoint is the answer, and you now know how to write it.

---

## 13. Production Builds with Vite

No-build is great for learning and small apps. For production you usually want minification, chunking, hashed filenames, and asset handling.

### 13.1 Why bundle at all

- **Fewer requests** for many-module apps (HTTP/2 softens this, but waterfalls still hurt).
- **Minification + tree-shaking** — smaller payloads.
- **Code splitting** — dynamic `import()` becomes optimized chunks.
- **Assets** — CSS, images, hashed cache-busting filenames.
- **Compatibility** — optional transpilation for older targets.

Background: [Why Vite](https://vite.dev/guide/why).

### 13.2 Vite in 2026: the Rolldown era

Know the current architecture before copying older tutorials: **Vite 8 (released March 12, 2026) replaced the esbuild-dev + Rollup-prod duo with [Rolldown](https://vite.dev/blog/announcing-vite8)** — a single Rust-based bundler for both dev and production, with a Rollup-compatible plugin API (most existing plugins work unchanged) and builds up to 10–30× faster on large projects. An experimental **Full Bundle Mode** extends bundling to the dev server for very large apps.

Also worth knowing: **Create React App was officially deprecated on February 14, 2025** ([announcement](https://react.dev/blog/2025/02/14/sunsetting-create-react-app)). The React team recommends frameworks (Next.js, React Router) or a build tool like Vite. If a tutorial tells you to run `create-react-app`, close the tab.

### 13.3 Scaffolding and workflow

```bash
npm create vite@latest vanilla-movie-app -- --template vanilla
cd vanilla-movie-app
npm install
npm run dev       # dev server with HMR, default http://localhost:5173
```

Requirements: **Node 20.19+ or 22.12+** (in practice: use Node 26 LTS). Drop your chapter 10 code into the scaffold — relative imports and dynamic imports carry over as-is.

```bash
npm run build     # production build into dist/
npm run preview   # serve dist/ locally to verify
```

Output: minified, chunked JS with content-hashed names, an optimized `index.html`, extracted CSS. The default browser target is **Baseline Widely Available** — genuinely modern browsers; add `@vitejs/plugin-legacy` only if you must support ancient ones.

### 13.4 Configuration and deployment

- `vite.config.js` — `base` for subdirectory hosting, plugins, env variables via `import.meta.env` and `.env` files.
- Deploy `dist/` to any static host: GitHub Pages, Netlify, Vercel, S3, nginx.
- Using History-API routing? Configure the SPA fallback (unknown paths → `index.html`). Hash routing needs nothing.

The philosophy to keep: **start no-build, add the build when it earns its place.** Your module structure doesn't change — that's the payoff for writing standard ESM from day one.

---

## 14. The 2026 Platform Addendum

A snapshot of what the platform now does natively that React developers routinely reach for libraries to do. Statuses as of **December 2026**; "Baseline" is the cross-browser interoperability label ([web.dev/baseline](https://web.dev/baseline)).

| Feature | Status (Dec 2026) | Replaces / relates to |
|---|---|---|
| [Navigation API](https://developer.mozilla.org/en-US/docs/Web/API/Navigation_API) | Baseline — newly available since Jan 2026 | Hand-rolled routers, click interception, React Router's core |
| [Temporal](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal) | Baseline — newly available since Dec 2026 (check sub-feature support) | The broken `Date` object, date-fns/moment for most tasks |
| [Import attributes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import/with) (`with { type: 'json' }`) | Baseline — since Apr 2025 | JSON imports without a bundler |
| [View Transitions](https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API) (same-document) | All major browsers (Firefox 144+); cross-document still missing Firefox | Animation libraries for route/state changes |
| [`<dialog>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog), [Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API), invoker commands (`command`/`commandfor`) | Current evergreen browsers | Modal/menu/tooltip components |
| [Import maps](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script/type/importmap) | Widely available | Bare-specifier imports without a bundler |
| Iterator helpers, `Object.groupBy`, `Promise.try` | Baseline | lodash-style utilities |
| `structuredClone`, `crypto.randomUUID`, `AbortSignal.any` / `.timeout` | Widely available | Deep-clone libs, uuid, hand-rolled timeout logic |
| [Signals](https://github.com/tc39/proposal-signals) | TC39 Stage 1 proposal — watch, don't ship | Fine-grained reactivity, standardized across frameworks |
| [Observable API](https://github.com/WICG/observable) | WICG proposal — early | Event-stream/RxJS-lite patterns |

And a nod to CSS, which quietly absorbed another pile of JS: `:has()`, native nesting, container queries, `@starting-style` + `transition-behavior: allow-discrete` (animate elements *into* existence — including dialogs and popovers), with anchor positioning landing across browsers. Before writing JS for a UI behavior, check whether 2026's CSS already does it.

**The meta-lesson:** the platform is absorbing framework features on a rolling basis. This book's core skill — knowing what's underneath — is exactly what lets you delete dependencies instead of adding them.

---

## 15. Vanilla vs. Frameworks: Choosing the Right Tool

This book never argued for ditching React. It argued for *knowing what React does for you*:

- **Small apps, widgets, interactive pages:** vanilla is often the right call — zero dependencies, zero upgrade treadmill, instant load.
- **Large apps and teams:** frameworks earn their weight — conventions, ecosystem, routing/data/cache integration done well.
- **Either way, you win:** you'll debug stale closures, effect cleanup, key props, and hydration from first principles instead of folklore. And when a framework leaks, you can work underneath it.

### Next steps

1. Port one of your small React projects to vanilla — then decide honestly which version you'd rather maintain.
2. Rebuild the chapter 5 router on the Navigation API and add view transitions.
3. Replace the Notes app's `localStorage` with the chapter 12 API + `node:sqlite`.
4. Build one Web Component and drop it into a React app — feel the interop.

The web platform keeps getting better at being a framework. Your job is to know exactly where it stops — and to enjoy every layer beneath.

---

## Changelog

**December 2026 edition**

- Rewrote the build chapter for **Vite 8 / Rolldown** (earlier drafts described the esbuild + Rollup architecture); updated scaffolding command and Node requirements.
- Rewrote the Node.js chapter: **ESM-first** examples, current LTS table (Node 26 active LTS), stable `fetch`, native TypeScript via type stripping, built-in tooling; removed the outdated "no fetch by default" caveat.
- Removed **Create React App** references (deprecated February 2025).
- **Fixed a factual error:** `pushState()` does not fire `popstate`; documented traversal-only semantics.
- Corrected the detached-method `this` example (strict mode throws `TypeError`) and the fetch-cancellation example (`AbortSignal.timeout()` rejects with `TimeoutError`, not `AbortError`).
- Reworked Movie Explorer to URL-driven state (no double fetch on search); hardened link interception against protocol-relative URLs.
- Added the **Navigation API** (Baseline Jan 2026) as the modern routing path, plus **View Transitions**.
- Added native **`<dialog>`, popover, invoker commands**, import maps (with the ordering rule), JSON import attributes, `EventTarget`-based stores, and the signals/Observable proposals.
- TMDB examples use the recommended **v4 Bearer token**; added `res.ok` checks.
- Notes app uses **`crypto.randomUUID()`** instead of timestamp IDs.
- Replaced mirror links with canonical MDN URLs; added the 2026 platform addendum and Baseline statuses.

## References

This guide was compiled from public documentation and hands-on experiments. Primary sources:

**Language & runtime**
- [JavaScript execution model (event loop)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Event_loop) · [Closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures) · [Prototype chain](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain)
- [ES modules guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) · [Dynamic import()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import) · [Import attributes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import/with) · [Import maps](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script/type/importmap)
- [Temporal](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal) · [Signals proposal](https://github.com/tc39/proposal-signals) · [Observable proposal](https://github.com/WICG/observable)

**DOM & navigation**
- [History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API) · [popstate](https://developer.mozilla.org/en-US/docs/Web/API/Window/popstate_event) · [Navigation API](https://developer.mozilla.org/en-US/docs/Web/API/Navigation_API) · [View Transition API](https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API)
- [`<dialog>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog) · [Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API) · [AbortSignal](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) · [structuredClone](https://developer.mozilla.org/en-US/docs/Web/API/structuredClone) · [crypto.randomUUID](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/randomUUID)

**Tooling & backend**
- [Vite 8 announcement](https://vite.dev/blog/announcing-vite8) · [Why Vite](https://vite.dev/guide/why) · [Sunsetting Create React App](https://react.dev/blog/2025/02/14/sunsetting-create-react-app)
- [Node.js intro](https://nodejs.org/en/learn/getting-started/introduction-to-nodejs) · [Node.js releases](https://nodejs.org/en/about/previous-releases) · [TMDB API](https://developer.themoviedb.org/docs/getting-started)

**Status tracking**
- [Baseline](https://web.dev/baseline) · [MDN](https://developer.mozilla.org/) · [TC39 proposals](https://github.com/tc39/proposals)

## License

MIT — see the [LICENSE](LICENSE) file. Use it, fork it, teach from it.
