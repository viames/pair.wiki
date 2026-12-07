# PairNavigation.js

PairNavigation provides an optional bottom navigation bar for compact web layouts. The CSS works with ordinary links. The JavaScript can resume the last URL, scroll position and optional view state for each destination within the current browser tab. Your application still renders links, checks permissions and opens any secondary menu with its dialog component.

PairNavigation is available from Pair 4.4.8.

## Install the assets

Copy `assets/PairNavigation.js` and `assets/pair-navigation.css` to a public directory. If the installed package contains these files, use `php vendor/viames/pair/scripts/copy-assets.php`. Load the CSS and defer the script before your application initializes the navigation.

```html
<link rel="stylesheet" href="/assets/pair-navigation.css">
<script defer src="/assets/PairNavigation.js"></script>
<nav id="main-navigation" class="pair-navigation" aria-label="Main navigation">
  <a class="pair-navigation__item" href="/today" data-pair-destination="today" aria-current="page">Today</a>
  <a class="pair-navigation__item" href="/orders" data-pair-destination="orders">Orders</a>
  <a class="pair-navigation__item" href="/calendar" data-pair-destination="calendar">Calendar</a>
</nav>
```

Provide a navigation alternative at larger widths. Set `aria-current="page"` on the active destination when rendering. Each item can contain a label and an `aria-hidden="true"` icon. An optional `pair-navigation__badge` can show a count or use the `pair-navigation__badge--dot` modifier. Include the meaning of the badge in the accessible name when it carries information.

Reserve space at the bottom of the application's content for the fixed bar and `env(safe-area-inset-bottom)`. Configure `--pair-navigation-height`, `--pair-navigation-columns` and `--pair-navigation-target` for the layout. Theme tokens include `--pair-navigation-surface`, `--pair-navigation-border`, `--pair-navigation-text`, `--pair-navigation-accent`, `--pair-navigation-highlight`, `--pair-navigation-badge-surface` and `--pair-navigation-badge-text`.

## Remember destinations

```js
const stopNavigation = PairNavigation.mount(document.querySelector("#main-navigation"), {
  scope: "operations",

  /** Classify only the read-only pages that can be resumed. */
  section(url) {
    return {"/today": "today", "/orders": "orders", "/calendar": "calendar"}[url.pathname];
  },

  /** Prefer an explicit list URL if filters are normalized by the server. */
  pageUrl() {
    return document.querySelector("[data-list-url]")?.dataset.listUrl ?? location.href;
  }
});
```

- `section(url)` is required. Return the matching `data-pair-destination` value for pages you want to resume and an empty value for details, forms or action URLs. Stored destinations are checked against this function, the current origin and the application's base path.
- `pageUrl()` optionally supplies the current canonical URL. Return `null` to skip saving the current page. With no callback, the helper uses `location.href`.
- `capture(section)` can return small serializable metadata stored alongside `url` and `scroll`. Use it for view state such as an expanded filter panel. Keep sensitive data and form contents out of it.
- `beforeRestore(state, section)` can restore that metadata or return a promise that resolves when the page is laid out. Scroll restoration runs after it resolves.
- `scope` separates the saved state of different views or effective accounts on the same origin. `base` defaults to the document base. `storagePrefix` can preserve keys from an earlier application adapter. `enabled()` can override the default compact-width behavior.

The helper uses `sessionStorage` and falls back to the original links when it is unavailable. An ordinary switch from the bar can restore scroll. An initial direct link, a modified click or browser Back retains standard browser behavior. Call the returned function if you remove or replace the navigation.
