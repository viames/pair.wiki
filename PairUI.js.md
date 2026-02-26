# Pair framework: PairUI.js

`/assets/PairUI.js` is a lightweight client-side helper for server-rendered Pair applications.

It provides:

- reactive state (`createStore`)
- declarative DOM bindings (`data-*`)
- action/event wiring (`data-on`)
- small HTTP helpers (`PairUI.http`)
- utilities for gradual enhancement without SPA complexity

## Installation

```html
<script src="/assets/PairUI.js"></script>
```

Global aliases:

```js
window.PairUI
window.Pair.UI
```

Version:

```js
console.log(PairUI.version);
```

## Quick start

```html
<div id="counter">
  Count: <b data-text="count"></b>
  <button type="button" data-on="click:inc">+</button>
  <button type="button" data-on="click:dec">-</button>
</div>

<script>
PairUI.createApp({
  root: document.getElementById('counter'),
  state: { count: 0 },
  actions: {
    inc: ({ store }) => { store.state.count += 1; },
    dec: ({ store }) => { store.state.count -= 1; }
  }
});
</script>
```

## Directives (`data-*`)

### `data-text` and `data-html`

```html
<span data-text="user.name"></span>
<div data-html="safeHtml"></div>
```

### `data-show` and `data-if`

```html
<div data-show="isLogged">Visible when true</div>
<div data-if="isAdmin">Rendered only when true</div>
<div data-if="!isLogged">Please sign in</div>
```

### `data-class`

```html
<button data-class="is-loading:loading is-danger:hasError">Save</button>
```

### `data-attr`, `data-prop`, `data-style`

```html
<a data-attr="href:user.profileUrl title:user.name">Profile</a>
<button data-prop="disabled:loading">Submit</button>
<div data-style="opacity:opacityValue display:displayMode"></div>
```

### `data-model` (two-way binding)

```html
<input type="text" data-model="search.query" />
<input type="number" data-model="filters.minPrice" />
<input type="checkbox" data-model="acceptTerms" />

<p data-text="search.query"></p>
```

Behavior notes:

- checkbox binds to boolean via `checked`
- radio updates model with selected input value
- `input[type="number"]` writes numeric value or `null` when empty/invalid

### `data-on` (events + safe args)

```html
<button data-on="click:save">Save</button>
<button data-on="click:updateStatus($user.id, 'active', true, 10)">Update</button>
<input data-on="input:search($query), blur:validate('query')" />
```

Action receives `args` parsed without `eval`.

### `data-each` with template

```html
<ul data-each="items" data-each-item="row" data-each-index="i">
  <template>
    <li>
      <span data-text="i"></span>
      <b data-text="row.name"></b>
      <button data-on="click:remove($i)">Remove</button>
    </li>
  </template>
</ul>
```

## Store API (`PairUI.createStore`)

Signature:

```js
const store = PairUI.createStore(initialState, getters)
```

### `state` (reactive)

```js
store.state.count += 1;
store.state.user.name = 'Ada';
```

### `subscribe(fn)`

```js
const unsubscribe = store.subscribe(() => {
  console.log('State changed', store.state);
});
```

### `effect(fn, { immediate = true })`

```js
const stop = store.effect(({ state }) => {
  document.title = `Cart (${state.cartCount})`;
});
```

### `get(path, scope?)` / `set(path, value)`

```js
const name = store.get('user.name');
store.set('user.name', 'Ada Lovelace');
store.set('items.0.qty', 4);
```

### `patch(obj)`

```js
store.patch({ loading: true, error: null });
```

### `action(name, fn)` and `actions`

```js
store.action('reset', ({ store }) => {
  store.patch({ count: 0, items: [] });
});

store.actions.reset({ store });
```

### `notify()`

Use when you need a manual re-render trigger.

```js
store.notify();
```

### Example with getters

```js
const store = PairUI.createStore(
  { price: 20, qty: 3 },
  {
    total: (state) => state.price * state.qty
  }
);

console.log(store.state.total); // 60
```

## Mounting APIs

### `PairUI.mount(root, store)`

Binds directives/events to existing DOM and returns unmount callback.

```js
const store = PairUI.createStore({ count: 0 });
store.action('inc', ({ store }) => { store.state.count += 1; });

const unmount = PairUI.mount(document.getElementById('counter'), store);

// later
unmount();
```

### `PairUI.createApp({ root, state, getters, actions, plugins })`

Convenience wrapper for `createStore + mount`.

```js
const app = PairUI.createApp({
  root: document,
  state: { query: '', users: [], loading: false },
  getters: {
    hasResults: (state) => state.users.length > 0
  },
  actions: {
    async search({ store }) {
      store.patch({ loading: true });
      try {
        const payload = await PairUI.http.get(`/api/users?q=${encodeURIComponent(store.state.query)}`);
        store.patch({ users: payload.users || [] });
      } finally {
        store.patch({ loading: false });
      }
    }
  }
});

// app.store / app.unmount
```

With plugins:

```js
const app = PairUI.createApp({
  root: document,
  state: {},
  actions: {},
  plugins: [{
    install(PairUI) {
      PairUI.$log = (...args) => console.log('[ui]', ...args);
    }
  }]
});
```

### `PairUI.island(selector, factory)`

Mount multiple repeated widgets.

```js
const cleanup = PairUI.island('.js-like', (root) => {
  return PairUI.createApp({
    root,
    state: { count: Number(root.dataset.count || 0) },
    actions: {
      inc: ({ store }) => { store.state.count += 1; }
    }
  }).unmount;
});

// later
cleanup();
```

## HTTP helpers (`PairUI.http`)

### `request(url, opts)`

Low-level helper used by other methods.

- sends `credentials: 'same-origin'`
- adds `X-Requested-With: XMLHttpRequest`
- auto-parses JSON responses
- returns plain text for non-JSON responses
- throws error for non-2xx and includes `error.status` + `error.payload`

```js
try {
  const payload = await PairUI.http.request('/api/health', { method: 'GET' });
  console.log(payload);
} catch (error) {
  console.error(error.status, error.payload);
}
```

### `get(url, opts)`

```js
const data = await PairUI.http.get('/api/orders?page=1');
```

### `postJson(url, data, opts)`

```js
await PairUI.http.postJson('/api/orders/save', {
  customerId: 42,
  amount: 99.90
});
```

### `postForm(url, formElOrObj, opts)`

```js
const form = document.querySelector('#profileForm');
await PairUI.http.postForm('/api/profile/update', form);

await PairUI.http.postForm('/api/profile/update', {
  firstName: 'Ada',
  lastName: 'Lovelace'
});
```

## Plugin API (`PairUI.use`)

You can install plugins globally.

```js
PairUI.use((PairUI, options) => {
  PairUI.$track = (event, payload = {}) => {
    console.log('track', event, payload, options.channel);
  };
}, { channel: 'ui' });
```

Object-style plugin:

```js
PairUI.use({
  install(PairUI) {
    PairUI.$hello = () => 'hello';
  }
});
```

## Utility methods

### `PairUI.ready(fn)`

```js
PairUI.ready(() => {
  console.log('DOM ready');
});
```

### `PairUI.qs` / `PairUI.qsa`

```js
const form = PairUI.qs('#orderForm');
const buttons = PairUI.qsa('[data-action]');
```

### `PairUI.formRoot(el)` and `PairUI.ctx(el)`

```js
PairUI.delegate(document, 'click', '[data-save]', (event, el) => {
  const { root, qs } = PairUI.ctx(el);
  const status = qs('[data-status]', root);
  status.textContent = 'Saving...';
});
```

### `PairUI.on` / `PairUI.off` / `PairUI.delegate`

```js
const button = document.getElementById('refresh');
const handler = () => console.log('refresh');

PairUI.on(button, 'click', handler);
PairUI.off(button, 'click', handler);

const stopDelegation = PairUI.delegate(document, 'click', '[data-remove]', (_e, el) => {
  el.closest('li')?.remove();
});

// later
stopDelegation();
```

### `PairUI.emit`

```js
window.addEventListener('pair:cart:updated', (event) => {
  console.log(event.detail.total);
});

PairUI.emit(document, 'pair:cart:updated', { total: 4 });
```

### `PairUI.debounce` / `PairUI.throttle`

```js
const onInput = PairUI.debounce(async (event) => {
  const q = event.target.value;
  await PairUI.http.get(`/api/search?q=${encodeURIComponent(q)}`);
}, 250);

document.querySelector('#search').addEventListener('input', onInput);

window.addEventListener('scroll', PairUI.throttle(() => {
  console.log('scroll sampled');
}, 200));
```

### `PairUI.escapeHtml` and `PairUI.setClass`

```js
const safe = PairUI.escapeHtml('<script>alert(1)</script>');
PairUI.setClass(document.body, 'is-loading', true);
```

## Full example: searchable list

```html
<div id="usersApp">
  <input type="text" data-model="query" placeholder="Search users" />
  <button data-on="click:search">Search</button>

  <p data-show="loading">Loading...</p>
  <p data-show="error" data-text="error"></p>

  <ul data-each="users" data-each-item="u" data-each-index="i">
    <template>
      <li>
        <span data-text="i"></span>
        <b data-text="u.name"></b>
      </li>
    </template>
  </ul>
</div>

<script>
PairUI.createApp({
  root: document.getElementById('usersApp'),
  state: { query: '', users: [], loading: false, error: '' },
  actions: {
    async search({ store }) {
      store.patch({ loading: true, error: '' });
      try {
        const payload = await PairUI.http.get('/api/users?q=' + encodeURIComponent(store.state.query));
        store.patch({ users: payload.users || [] });
      } catch (error) {
        store.patch({ error: 'Search failed' });
      } finally {
        store.patch({ loading: false });
      }
    }
  }
});
</script>
```

## Recipe: form submit + optimistic UI

```html
<form id="profileForm">
  <input name="firstName" data-model="firstName" />
  <input name="lastName" data-model="lastName" />
  <button data-on="click:saveProfile">Save</button>
  <p data-text="status"></p>
</form>

<script>
PairUI.createApp({
  root: document.getElementById('profileForm'),
  state: { firstName: '', lastName: '', status: '' },
  actions: {
    async saveProfile({ event, store, el }) {
      event.preventDefault();
      const form = PairUI.formRoot(el);

      store.patch({ status: 'Saving...' });
      try {
        await PairUI.http.postForm('/api/profile/update', form);
        store.patch({ status: 'Saved' });
      } catch (_error) {
        store.patch({ status: 'Save failed' });
      }
    }
  }
});
</script>
```

## Notes

- PairUI is not a virtual-DOM framework; it updates bound nodes directly.
- Prefer server-rendered HTML and add PairUI only to interactive islands.
- `data-html` should only render trusted/sanitized content.
- Always handle HTTP helper errors (`status`, `payload`) in actions.

## Related pages

- [PWA](PWA)
- [PairPush.js](PairPush.js)
- [PairPasskey.js](PairPasskey.js)
- [API](API)
- [Request](Request)
- [ApiResponse](ApiResponse)
