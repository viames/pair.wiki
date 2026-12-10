# Pair section list

Load `pair-section-list.css` from the copied Pair assets. Use headings for groups and native links when a row opens another page. The stylesheet needs no JavaScript and works with server-rendered fragments. Use a static element for a row without an action, such as a skeleton.

```html
<link rel="stylesheet" href="assets/pair-section-list.css">

<main class="page-content">
  <div class="pair-section-list pair-section-list--full-width">
    <section class="pair-section-list__section" aria-labelledby="today">
      <h2 class="pair-section-list__heading" id="today">Today</h2>
      <ul class="pair-section-list__rows" role="list">
        <li class="pair-section-list__item">
          <a class="pair-section-list__row" href="/orders/detail/42">
            <span class="pair-section-list__content">14:00 · Work order 42</span>
            <span class="pair-section-list__accessory" aria-hidden="true">›</span>
          </a>
        </li>
      </ul>
    </section>
  </div>
</main>
```

The example assumes the parent already has a `1rem` horizontal gutter. The `--full-width` modifier extends the surface to that parent's edges while keeping headings, text, and inset dividers aligned. Omit the modifier inside an existing surface or an unpadded parent. Put responsive visibility on the list container when the page presents a different view at another breakpoint.

Configure the component through application theme tokens. `--pair-section-list-gutter` matches the horizontal gutter of the parent (defaults to the list inset). `--pair-section-list-inset` is the horizontal spacing inside rows and headings (defaults to `1rem`). Row and heading rhythm use `--pair-section-list-row-padding`, `--pair-section-list-gap`, `--pair-section-list-spacing` and `--pair-section-list-target`. Theme colors use the `--pair-section-list-surface`, `--pair-section-list-heading`, `--pair-section-list-text`, `--pair-section-list-divider`, `--pair-section-list-highlight` and `--pair-section-list-focus` tokens.

Keep secondary controls beside a link as sibling elements, outside the link. Add `role="list"` to preserve list announcements in Safari when the visual list markers are removed. A [Pair skeleton](PairUI.js#skeletons-for-an-area) can reuse the section, row and content classes with static placeholders so the loading and rendered layouts stay aligned.
