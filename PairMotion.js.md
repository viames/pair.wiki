# PairMotion.js

PairMotion is an optional browser library for animating values, selection, progress, ranked lists, disclosures, and progressive regions. Pair 4.2.0 includes it as two static assets. It also runs on plain HTML pages, without a build step or runtime dependencies.

## Install

In a Pair application, the standard asset copy step copies both files from the installed package:

```sh
php vendor/viames/pair/scripts/copy-assets.php public/assets
```

Outside Pair, copy `assets/PairMotion.js` and `assets/pair-motion.css` to the directory served by the application. Load the stylesheet and deferred script on pages that use the components. Adapt the URLs to the application's public base path.

```html
<link rel="stylesheet" href="/assets/pair-motion.css">
<script src="/assets/PairMotion.js" defer></script>
```

The same API is available as `window.PairMotion` and `window.Pair.Motion`. Use the source and documentation that match the Pair version installed in the application. For an interactive page, open the repository's `docs/examples/pair-motion.html` through a local static server.

## Rolling counter

```html
<span id="contracts" data-pair-motion-counter>
  <span data-pair-motion-value aria-live="polite" aria-atomic="true">10</span>
</span>
```

```js
PairMotion.counter.set(document.getElementById('contracts'), '50');
```

Give the helper the already formatted value. It updates the text in the DOM immediately and rolls the changed ASCII digits in a separate layer hidden from assistive technology. Add `aria-live="polite"` and `aria-atomic="true"` only where updates warrant an announcement. No-JavaScript rendering shows the server value directly.

The default is 340 ms. Each digit takes the shorter path, including wrapping between 9 and 0. A new update interrupts the current roll from the visible frame. Text, signs and separators are preserved exactly. Digits are matched from the right, so use consistent decimal precision for a series of formatted values. The previous width is reserved during the roll. Set `--pair-motion-counter-min-width` on the component when there is a known maximum width to reserve across updates.

## Sliding selection

```html
<div id="status" data-pair-motion-selection="vertical" role="group" aria-label="Order status">
  <label data-pair-motion-item><input name="status" type="radio" checked> Open</label>
  <label data-pair-motion-item><input name="status" type="radio"> In progress</label>
  <label data-pair-motion-item><input name="status" type="radio"> Complete</label>
</div>
```

```js
const status = document.getElementById('status');
PairMotion.selection.mount(status);
```

Use direct item children. A native radio can be a direct child of its item. For an existing selection control, reflect selection on the item using its established `aria-current`, `aria-pressed` or `aria-selected` value. The library follows radio changes automatically and measures the active item after resizing. Call `selection.sync(root)` after a programmatic selection change or after reconciling the item's children. Use one selected item per group.

The indicator moves in 180 ms. The controls retain their geometry, semantics and existing keyboard behavior. Omit `vertical` for the inline layout. Set `--pair-motion-selection-fill`, `--pair-motion-selection-radius` and `--pair-motion-focus-color` to the application's theme tokens where appropriate. Call `selection.unmount(root)` before removing a mounted group during partial navigation.

## Progress

```html
<div id="production" data-pair-motion-progress>
  <progress value="35" max="100" aria-label="Orders processed">35%</progress>
</div>
```

```js
PairMotion.progress.set(document.getElementById('production'), 80, 100);
```

The native progress value is updated immediately. A decorative fill moves from the current proportion to the new one in 180 ms. Pass a finite number for the value and, if supplied, a positive finite maximum. Pass `null` for an indeterminate state. Update any visible text around the bar with the exact source amount, especially when it exceeds the maximum and the native fill is full.

Use `--pair-motion-progress-fill`, `--pair-motion-progress-track`, `--pair-motion-progress-height` and `--pair-motion-progress-radius` to adapt the visuals to the application. Progress starts at the markup value and forced colors uses the native presentation.

## Keyed list updates

```html
<ol id="rank">
  <li data-pair-motion-key="north">North</li>
  <li data-pair-motion-key="central">Central</li>
</ol>
```

```js
const rank = document.getElementById('rank');
PairMotion.layout.update(rank, () => {
  rank.append(rank.firstElementChild);
});
```

Use stable, unique keys on direct children. Match by entity identity, such as a persistent agent identifier. The helper measures positions before and after the synchronous callback and animates the displacement for 180 ms. New visible items fade in. Removed items leave immediately. Ambiguous duplicate keys are skipped when measuring each state.

Fetch and validate data before calling `update`. The library calls the callback once and returns its result. The application retains responsibility for stale responses, focus when replacing nodes and releasing any mounted widgets. For the best interruption behavior reuse the keyed nodes and reserve space for UI whose size can vary.

## Fragment replacement and feedback

Read the old element before the app replaces it. Use the resulting snapshot on the new element after the app has attached it:

- `const from = PairMotion.counter.capture(oldCounter)` and `PairMotion.counter.set(newCounter, formattedValue, from)` carry the visual reel positions across replacement. The new markup already contains the authoritative value.
- `const from = PairMotion.progress.capture(oldProgress)` and `PairMotion.progress.set(newProgress, value, max, from)` use the previous visual ratio. Apply this only when both bars have a comparable scale and meaning.
- `const from = PairMotion.layout.capture(oldList)` and `PairMotion.layout.play(newList, from)` carry keyed child positions across replacement. Positions are relative to the list, so movement of the enclosing page does not animate all items.
- `PairMotion.effect.fade(element)` reveals newly rendered contents in 180 ms. Use it for new chart data or a changed scale. `PairMotion.effect.highlight(element)` fades a soft background highlight in 480 ms. Set `--pair-motion-highlight` on the element to use a theme color.

## Anchored disclosure

```html
<details id="delivery" data-pair-motion-disclosure>
  <summary><span data-pair-motion-chevron aria-hidden="true">▸</span>Delivery details</summary>
  <div data-pair-motion-disclosure-body>
    <p>Two parcels are ready to ship.</p>
  </div>
</details>
```

```js
const delivery = document.getElementById('delivery');
PairMotion.disclosure.mount(delivery);
```

Mount enhances the existing summary action for pointer and keyboard input. The direct body wrapper grows or collapses below the summary over 180 ms. The optional chevron rotates in the same interval. Activating the summary again reverses from the visible height. Put padding or borders inside the body wrapper so it can collapse fully.

Use `PairMotion.disclosure.set(details, true)` or `false` for programmatic changes while mounted. Closing returns focus to the summary when focus was inside the body. The body becomes inert during the close, and the native `open` property clears at the end of the animation. In a native named group, opening one disclosure can close another immediately. Call `disclosure.unmount(details)` before replacing a mounted group or its markup. Initial and no-JavaScript behavior comes from the native element.

## Stable region replacement

```html
<div id="report" data-pair-motion-region aria-live="polite">
  <div data-pair-motion-content>Loading report…</div>
</div>
```

```js
const report = document.getElementById('report');
PairMotion.region.replace(report, () => {
  report.firstElementChild.textContent = '12 orders processed.';
});
```

Keep the region wrapper in the document and give it one direct content wrapper. PairMotion runs the render callback synchronously and returns its result. The incoming content fades in while the region moves from its visible height to its natural height over 180 ms. A second update starts from the height already on screen. Use `--pair-motion-region-min-block-size` to reserve a common amount of space across states and keep adjacent controls fixed when both states fit. Give an empty initial region a minimum size if it should animate on the first update.

Fetch, validate and resolve competing responses before calling this helper. The callback owns the DOM change and any focus or busy state associated with it. When motion ends, the region uses its normal layout again.

### Directional steps

```js
PairMotion.region.replace(wizard, () => renderStep(nextStep), {
  direction: nextStep > currentStep ? 'forward' : 'backward'
});
```

The incoming content starts 12 px away along the reading direction and moves into place while fading. The sign reverses for backward navigation and for right-to-left layouts. Use this for sequential steps and move focus to the new heading or relevant control in the application. Omit the direction to use only the fade and height transition.

## Accessibility and fallback

With `prefers-reduced-motion: reduce`, the result is shown immediately. Active effects settle if the preference switches while they run. The indicator, progress fill and chevron use CSS transitions that respect this preference. Absent animation support, the helpers still apply their semantic updates. Initial values come from the HTML. Screen readers can read the true value and controls retain their native operation.
