# PairUI.js

`/assets/PairUI.js` is a lightweight client-side helper for **server-rendered Pair applications**.  
It provides small, practical building blocks (reactive state, `data-*` bindings, event actions, and fetch helpers) to progressively enhance pages **without** turning your project into a Single Page Application.

---

## Why PairUI (instead of a SPA framework)

PairUI is intentionally **not** a full SPA framework. It’s meant for Pair apps where:

- Rendering stays **server-first** (templates, routing, auth, SEO, fast first paint).
- JavaScript is used only where it adds real value (small interactive “islands”).
- You want **no bundler**, **no compilation**, **no build step**, and minimal runtime.

### Key advantages

- **Progressive enhancement**: HTML works even if JS is disabled or fails.
- **No build toolchain**: include one script and go.
- **Server-driven UX**: Pair remains the source of truth for pages and data.
- **Small mental model**: direct DOM bindings; fewer moving parts than a SPA.
- **Scoped interactivity**: add reactivity to a component, not the entire site.

When you truly need a SPA (offline-first UX, complex client routing, huge client-side state), a SPA framework may be the right tool. For most Pair backoffice/admin tools and classic web apps, PairUI keeps things simpler and faster to maintain.

---

## Installation

Place the file in your public assets:

- `public/assets/PairUI.js`

Include it in your main layout (recommended: before page-level scripts):

```html
<script src="/assets/PairUI.js"></script>
```

PairUI is exposed as:

- `window.PairUI`
- `window.Pair.UI`

So both are valid:

```js
PairUI.version
Pair.UI.version
```

---

## Core concept: reactive "islands"

PairUI works best when you mount it on a specific section of the page (an “island”).

### Example: Counter (HTML + JS)

**HTML (server-rendered):**
```html
<div class="card" id="counter">
  <h3>Counter</h3>

  <div>
    Value: <b data-text="count"></b>
  </div>

  <button type="button" data-on="click:inc">+</button>
  <button type="button" data-on="click:dec">-</button>
</div>
```

**JS:**
```html
<script>
  PairUI.createApp({
    root: document.getElementById("counter"),
    state: { count: 0 },
    actions: {
      inc: ({ store }) => { store.state.count += 1; },
      dec: ({ store }) => { store.state.count -= 1; },
    }
  });
</script>
```

---

## Bindings (directives)

Bindings are declared using `data-*` attributes.

### `data-text` and `data-html`

```html
<span data-text="user.name"></span>
<div data-html="htmlSnippet"></div>
```

### `data-show` (toggle visibility)

```html
<div data-show="isLogged">Visible when true</div>
<div data-show="!isLogged">Visible when false</div>
```

### `data-if` (conditional rendering)

`data-if` can remove/insert nodes based on a condition.

```html
<div data-if="isLogged">
  Welcome, <b data-text="user.name"></b>
</div>

<div data-if="!isLogged">
  Please log in
</div>
```

### `data-class` (conditional classes)

```html
<button data-class="is-loading:loading is-danger:hasError">
  Save
</button>
```

### `data-attr` and `data-prop`

```html
<a data-attr="href:user.profileUrl title:user.name">Profile</a>

<button data-prop="disabled:loading">Save</button>
```

### `data-style`

```html
<div data-style="opacity:opacityValue display:displayValue"></div>
```

---

## Two-way binding with `data-model`

Use `data-model` to keep input values in sync with your store.

```html
<input type="text" data-model="search.query" placeholder="Search..." />
<p>You typed: <b data-text="search.query"></b></p>
```

```html
<script>
  PairUI.createApp({
    root: document,
    state: { search: { query: "" } },
    actions: {}
  });
</script>
```

Notes:
- Checkboxes and radios bind to booleans via `checked`.
- `input[type="number"]` is parsed to a number (or `null` if empty).

---

## Events with `data-on`

Bind DOM events to actions:

```html
<button data-on="click:save">Save</button>
<button data-on="click:save($user.id, 'profile')">Save profile</button>
```

### Arguments (safe parsing)

In `data-on`, you can pass arguments:

- `$path.to.value` resolves from the store (e.g. `$user.id`)
- literals: numbers, `true/false`, `null`, quoted strings
- bare tokens become strings

Example:

```html
<button data-on="click:updateStatus($user.id, 'active', true, 10)">
  Update
</button>
```

Action receives:

```js
updateStatus: ({ args }) => {
  // args => [ userId, "active", true, 10 ]
}
```

---

## Lists with `data-each`

Use `data-each="items"` with a `<template>`.  
Inside the template you can reference:

- `item` (default item)
- `index` (default index)

```html
<ul data-each="items">
  <template>
    <li>
      <span data-text="index"></span> -
      <b data-text="item.name"></b>
      <button type="button" data-on="click:remove($index)">Remove</button>
    </li>
  </template>
</ul>
```

```html
<script>
  PairUI.createApp({
    root: document,
    state: { items: [{ name: "A" }, { name: "B" }] },
    actions: {
      remove: ({ store, args }) => {
        const idx = args[0];
        store.state.items.splice(idx, 1);
      }
    }
  });
</script>
```

### Custom item/index variable names

```html
<ul data-each="items" data-each-item="row" data-each-index="i">
  <template>
    <li>
      <b data-text="row.name"></b> (<span data-text="i"></span>)
    </li>
  </template>
</ul>
```

---

## HTTP helpers (`PairUI.http`)

PairUI includes tiny `fetch()` wrappers (same-origin credentials, XHR header).

### JSON POST

```js
await PairUI.http.postJson("/api/users/save", {
  id: 10,
  name: "Marino"
});
```

### Form POST

```js
const form = document.querySelector("#profileForm");
await PairUI.http.postForm("/api/profile/update", form);
```

If the response is JSON (`content-type: application/json`), it is parsed automatically.

---

## Multiple components with `PairUI.island()`

For repeated widgets on the same page, mount an app per root element.

```html
<div class="js-like" data-id="10">
  Likes: <b data-text="count"></b>
  <button type="button" data-on="click:inc">Like</button>
</div>

<div class="js-like" data-id="11">
  Likes: <b data-text="count"></b>
  <button type="button" data-on="click:inc">Like</button>
</div>

<script>
  PairUI.island(".js-like", (root) => {
    const id = root.dataset.id;

    const app = PairUI.createApp({
      root,
      state: { count: 0, id },
      actions: {
        inc: async ({ store }) => {
          store.state.count++;
          // optionally sync with server
          // await PairUI.http.postJson("/ajax/like", { id: store.state.id });
        }
      }
    });

    // return unmount callback (optional)
    return app.unmount;
  });
</script>
```

---

## Plugins

PairUI provides a minimal plugin system.

```js
PairUI.use((PairUI, options) => {
  // extend PairUI or register helpers
}, { /* options */ });
```

Or:

```js
PairUI.use({
  install(PairUI, options) {
    // ...
  }
});
```

You can also pass plugins into `createApp()`:

```js
PairUI.createApp({
  root: document,
  state: { },
  actions: { },
  plugins: [ /* plugins */ ]
});
```

---

## Utilities (quick reference)

Common helpers:

- `PairUI.ready(fn)`
- `PairUI.qs(selector, root?)` / `PairUI.qsa(selector, root?)`
- `PairUI.on(el, type, handler)` / `PairUI.off(...)`
- `PairUI.delegate(root, type, selector, handler)`
- `PairUI.emit(el, name, detail?, opts?)`
- `PairUI.debounce(fn, wait?)` / `PairUI.throttle(fn, wait?)`
- `PairUI.escapeHtml(str)`
- `PairUI.setClass(el, className, enabled)`

Core APIs:

- `PairUI.createStore(initialState)`
- `PairUI.mount(root, store)`
- `PairUI.createApp({ root, state, actions, plugins })`
- `PairUI.island(selector, factory)`
- `PairUI.http.get(url)` / `PairUI.http.postJson(url, data)` / `PairUI.http.postForm(url, formOrObj)`

---
