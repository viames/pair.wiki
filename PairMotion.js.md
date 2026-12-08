# PairMotion.js

PairMotion is an optional browser library for animating values, selection, progress, ranked lists, disclosures, page entrances, chart reveals, and progressive regions. Pair includes it as static assets from 4.2.0. Page entrances and chart reveals are available from 4.3.0. Pair 4.4.0 adds configurable page tempo, chart updates, list exits, related-element transitions, action confirmation, and selection arrival accents. Pair 4.4.1 adds staged card contents, lift and flip entrances, and a settling motion for the sliding selection background. Pair 4.4.5 adds interactive control presets, progressive writing, card coloring, spatial page entrances and chart reveals. PairMotion also runs on plain HTML pages, without a build step or runtime dependencies.

Pair 4.4.9 adds declarative controls, region updates and the [standalone animation catalog](https://viames.github.io/pair/docs/examples/pair-motion-recipes.html).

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

The same API is available as `window.PairMotion` and `window.Pair.Motion`. Use the source and documentation that match the Pair version installed in the application. Try the [operations dashboard](https://viames.github.io/pair/docs/examples/pair-motion-dashboard.html) for a complete example, or open the [individual component examples](https://viames.github.io/pair/docs/examples/pair-motion.html). The source is in the repository under `docs/examples`.

## Update a card from data

With a build containing `PairMotion.update`, load the two assets above, render the initial values in HTML and name the fields that should react to new data.

```html
<section id="orders">
  <strong data-pair-motion-counter="fulfilled">64</strong>
  <div data-pair-motion-progress="fulfilled"><progress max="100" value="64" aria-label="Weekly target"></progress></div>
  <p data-pair-motion-label="delivery">Ships tomorrow</p>
</section>
```

```js
PairMotion.update(document.getElementById('orders'), { fulfilled: 82, delivery: 'Ships today' });
```

Call this after selecting a product variant, receiving a response or changing a period. The method looks inside the supplied container. Omitted keys and unchanged values keep their current presentation. Multiple components can share a key. The semantic value changes immediately, including with reduced motion.

| Attribute | Markup and value | Effect |
| --- | --- | --- |
| `data-pair-motion-counter="key"` | Plain text or the existing counter markup. Supply a finite number or formatted string. | Changed digits roll. |
| `data-pair-motion-progress="key"` | Wrapper around a direct native `progress` child with the desired maximum. Supply a finite number or `null` for indeterminate progress. | The fill follows the native value. |
| `data-pair-motion-label="key"` | A dedicated text-only element. Supply a string or finite number. | Changed text fades into place. |
| `data-pair-motion-series="key"` | An SVG `polyline` inside a sized `viewBox`. Supply an array of finite numbers. | Fits the series and traces the new line. An empty array clears it. Set `data-pair-motion-max` on the line for a common upper bound across periods (larger values extend it). Include a text equivalent in the SVG or nearby. |

Try the [reusable patterns](https://viames.github.io/pair/docs/examples/pair-motion-recipes.html) for a weekly KPI and a product variant selector. Each example exposes the working HTML and JavaScript. For Chart.js canvases, use the chart integration below.

## Buttons, switches, dialogs and notifications

The [interactive controls playground](https://viames.github.io/pair/docs/examples/pair-motion-controls.html) includes five presets per family, adjustable timing and amplitude, and a snippet for the selected configuration. All four families work on standalone HTML pages. The [composed sequences demo](https://viames.github.io/pair/docs/examples/pair-motion-sequences.html) combines a confirmed save with a revision reel and receipt, a priority switch with keyed row movement, and a report with staggered bars and a word-by-word caption. The Studio scene coordinates three concentric meters, a traced waveform and a tempo counter. The Harmonic Engraver synchronizes a rotary dial with a native timbre selector. The Punched Score plays one of three eight-step patterns using spatial entrances. Use playback speed, overlap and spacing to compare the phases. Pair 4.4.6 includes these scenes and the [Production card](https://viames.github.io/pair/docs/examples/pair-motion-sequences.html#produzione), whose daily curve expands into the month and returns to the first week.

### Button activation

```js
saveButton.addEventListener('click', () => {
  PairMotion.button.press(saveButton, { effect: 'press', duration: 240, strength: 1, easing: 'ease-out' });
});
```

Choose `press` (compression and rebound), `lift` (hop and land), `tilt` (rock and settle), `elastic` (squash, stretch and land), or `flick` (anticipation followed by a lateral arc in the reading direction). Duration accepts 0–1000 ms, strength 0–2, and easing accepts `ease-out`, `ease-in-out` or `linear`. A new click supersedes its previous animation. The native button still owns activation, submission and focus.

### Mobile cart and delivery tracking

The stepper, action bar and `path.track()` described here are available from Pair 4.4.8.

The [delivery example](https://viames.github.io/pair/docs/examples/pair-motion-delivery.html) combines native quantity buttons, a sticky cart total, a modal sheet and a simulated delivery. Mark a group of minus/value/plus controls with `data-pair-motion-stepper` for touch targets. Put `data-pair-motion-actionbar` on the cart summary inside the scrolling menu to keep it near the bottom safe area. Use `hidden` when empty. The application owns quantities, bounds, names, and totals.

Call `PairMotion.path.track(marker, path, fraction, options)` with a dedicated SVG group centered on its local origin and a path in the same SVG coordinate system. The helper owns the group's transform. Put any artwork transforms on its children. Fractions are numbers from 0 to 1. The first call places the marker immediately. Subsequent calls travel from its current position, including in reverse and during an unfinished movement.

```js
PairMotion.path.track(marker, route, 0);
PairMotion.path.track(marker, route, 0.65, { duration: 900, easing: 'ease-in-out' });
```

Duration accepts 0–2400 ms (default 460). Choose `ease-out`, `ease-in-out` or `linear`. The scoped tempo applies. Zero duration and reduced motion position the marker immediately. Keep the delivery stage and arrival information available in text.

### Particle feedback

The `effect.burst()` API is available from Pair 4.4.8.

Place an empty decorative origin inside a positioned button or icon. Update the real state or confirmation message first, then play the burst.

```html
<button type="button" style="position:relative">
  Save <span data-pair-motion-burst aria-hidden="true"></span>
</button>
```

```js
PairMotion.effect.burst(button.querySelector('[data-pair-motion-burst]'), {
  shape: 'fountain', count: 12, distance: 46, duration: 600
});
```

Choose `ring` (default, all directions) or `fountain` (upward arc with a falling tail). Count accepts 0–24 particles, distance 0–120 CSS pixels and duration 0–1200 ms. Defaults are 10, 32 and 480 respectively. The usual `easing` and scoped tempo apply. Style the dots with `--pair-motion-particle-size`, `--pair-motion-particle-color` and `--pair-motion-particle-accent`. A new call replaces the current burst. A zero count clears it, and reduced motion skips it. See the [interactive ticket example](https://viames.github.io/pair/docs/examples/pair-motion-booking.html).

### Native switch

```html
<label data-pair-motion-switch="spring">
  <input type="checkbox" role="switch" name="updates">
  <span data-pair-motion-track aria-hidden="true"></span>
  Delivery updates
</label>
```

Load the stylesheet. Choose `slide`, `spring` (overshoot) `roll` (a rotating thumb marker), `liquid` (the leading edge travels ahead of the trailing edge), or `relay` (the thumb at one end shrinks as the other appears). Set `--pair-motion-switch-travel` on the label to tune the travel and track width, or customize `--pair-motion-switch-on`, `--pair-motion-switch-off` and `--pair-motion-switch-thumb`. The checked state, form submission, RTL layout and keyboard focus use the native input. Forced-colors mode uses the browser checkbox.

### Modal dialog

```html
<dialog data-pair-motion-dialog="fold" aria-labelledby="summary-title">
  <h2 id="summary-title">Order summary</h2>
  <form method="dialog"><button autofocus>Close</button></form>
</dialog>
```

Call the native `dialog.showModal()` from the trigger. Escape, `dialog.close()` and `method="dialog"` follow the browser lifecycle. The `lift`, `zoom` and `fold` presets use `--pair-motion-control-distance`, `--pair-motion-control-scale` and `--pair-motion-control-angle` respectively. The bottom-aligned `sheet` uses the distance setting. The `iris` opens around a horizontal focus set with `--pair-motion-control-focus` (default 50%). The backdrop fades with the surface.

### Inline or stacked notifications

```html
<div data-pair-motion-notification="slide" hidden inert>Report ready</div>
```

Choose `slide` (from the logical end), `drop` (from above) or `pop` (scale). Slide and drop use `--pair-motion-control-distance`. Pop uses `--pair-motion-control-scale`. Two angular variants use `--pair-motion-control-angle`: `unroll` rotates from the top edge in perspective, while `fan` opens from the lower reading-start corner. Clear both `hidden` and `inert` to show the notification and set both to dismiss it. Keep the node attached during the exit. Move focus back to the trigger before dismissing a focused action. For an announcement, update text in an existing `role="status"` region when the notification appears. The application controls stacking, dismissal and lifetime.

Switches, dialogs and notifications read `--pair-motion-control-duration` (220 ms for switches, 260 ms for surfaces) and inherit the page tempo. Dialogs and notifications also accept a CSS timing function via `--pair-motion-control-easing`. Reduced motion shows the resting state immediately. Browser support for CSS starting styles, discrete display transitions and top-layer retention determines which entrances and exits animate; the native state change works independently.

## Card appearance

Load `pair-motion.css` in the head and mark the card in its HTML. The stylesheet handles its first render, insertion into an existing page, and redisplay after `hidden` or `display: none`. No JavaScript initialization is needed.

```html
<article data-pair-motion-appear="rise">Out for delivery</article>
```

Use `fade` for opacity alone, `rise` for opacity plus a short upward movement, `zoom` for opacity plus a gentle increase in scale, `glide` for a slide from the reading start edge, or `tilt` for a small rotation and scale. Set `--pair-motion-appear-angle` (default `-3deg`) to tune tilt. Glide uses the distance setting and mirrors in RTL. The default duration is 260 ms and follows the inherited page tempo. Customize a card or container using CSS:

```css
.deliveries {
  --pair-motion-appear-duration: 320ms;
  --pair-motion-appear-distance: 16px;
  --pair-motion-appear-opacity: .4;
  --pair-motion-appear-scale: .94;
  --pair-motion-appear-easing: ease-out;
}
```

The entrance uses CSS `@starting-style`. Browsers without it show the card immediately, as does reduced-motion mode. Focusing the card or a descendant settles the entrance. Mark a wrapper if the card already owns CSS transitions. Use `page.enter()` instead for viewport-triggered or staggered groups, and choose one entrance per element.

## Card color and progressive writing

Call `effect.highlight()` after an update to tint a card and fade back to its computed background. Choose a CSS color with sufficient text contrast, a duration from 0 to 2000 ms, and an easing of `ease-out`, `ease-in-out` or `linear`. Omitting options uses the existing theme highlight and 480 ms duration.

```js
PairMotion.effect.highlight(card, { color: 'var(--card-accent-soft)', duration: 700 });
PairMotion.text.write(message, { unit: 'word', duration: 1200 });
```

For writing, use a heading or paragraph containing one plain text node. The complete text stays available for layout, copying and assistive technology. The stylesheet and CSS Custom Highlight API mask the unwritten range. The default reveals one grapheme at a time over 800 ms. Use `word` for a phrase at reading speed. Duration accepts 0–4000 ms and follows page tempo. Calling `write()` again restarts the effect. Call `PairMotion.text.finish(message)` to show the whole text immediately. Focus, reduced motion and leaving the tab also settle it. Rich text, strings over 4096 UTF-16 code units and browsers without the required APIs display the original text.

### Two-color emphasis

```js
PairMotion.effect.highlight(card, {
  mode: 'duotone', color: 'var(--soft-teal)', accent: 'var(--soft-violet)',
  duration: 900, peak: .4, easing: 'linear'
});
```

Define the two theme colors in CSS. The default `fade` starts tinted. A `pulse` moves from the painted background into the primary tint and settles back. A `duotone` passes from the primary tint through the accent on its return. The primary stop defaults to 35% of the keyframe timeline; `peak` accepts 0.1–0.8. The accent defaults to `--pair-motion-accent` with a translucent current-color fallback.

### Writing rhythm

```js
PairMotion.text.write(message, { unit: 'sentence', pauseWeight: 3, duration: 1800 });
```

Choose `grapheme`, `word` or `sentence`. The browser segments the original text. A `pauseWeight` of 3 adds three timing units between a revealed punctuation mark and the next unit. Zero gives an even cadence. Values up to 12 redistribute the same total duration. Use graphemes for a typing effect, words for short notices and sentences for a paragraph that should emerge in phrases.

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

The default is 340 ms. Each digit takes the shorter path, including wrapping between 9 and 0. A new update interrupts the current roll from the visible frame. Text, signs and separators are preserved exactly. Digits are matched from the right, so use consistent decimal precision for a series of formatted values. The counter keeps the widest value it has shown in font-relative space, so a shorter value keeps its units column after the roll and on fragment replacement. Set `--pair-motion-counter-min-width` to reserve the expected maximum from the first paint, including for numbers that grow.

Use `PairMotion.counter.enter(root)` to roll the server-rendered digits forward from zero on first view. Pass `{ after: PairMotion.page.ready(page, root) }` when the reel should stay at zero until the surrounding entrance settles. Add `{ phase: 'reveal' }` as the third argument to `page.ready()` to start the roll while that card is still entering. The formatted server value remains in the markup and stays available to assistive technology. Cancellation, reduced motion and unavailable animation show the final text. Use `counter.set()` for subsequent data changes. An unchanged value at rest has no roll.

For a more mechanical roll, pass a fourth options argument to `counter.set(root, value, snapshot, options)`, or pass options as the second argument to `counter.enter()`. `duration` sets each reel's travel time. `stagger` offsets the changed reels starting with the units digit. `rollNewDigits: true` rolls a newly added digit from zero. The [live component examples](https://viames.github.io/pair/docs/examples/pair-motion.html) let you compare the timing at normal and half speed.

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

The indicator moves as one surface in 360 ms at normal speed. The leading edge advances first, the tail follows, and a smaller cross-axis wave softens the landing. Fast changes continue from the currently painted geometry and outline. Text, native controls and focus retain their own geometry throughout.

The layout and selection semantics are the same in vertical and inline groups. Set `--pair-motion-selection-fill`, `--pair-motion-selection-radius` and `--pair-motion-focus-color` to use the application's theme tokens. Call `selection.unmount(root)` before removing a mounted group during partial navigation. When the outline cannot be animated or forced colors are active, the indicator uses the 180 ms ease-in-out slide. Reduced motion aligns the selected background immediately.

### Elastic radio groups

Elastic radio groups and `pair-motion-choice.css` are available from Pair 4.4.8.

Load `PairMotion.js` and `pair-motion-choice.css`. The latter provides the standalone choice styles and animated check without requiring the other PairMotion styles. In a server-rendered form, use the same radio name and distinct input IDs:

```html
<fieldset>
  <legend>Delivery method</legend>
  <div class="pair-motion-choice-group" data-pair-motion-selection data-pair-motion-selection-effect="elastic">
    <div data-pair-motion-item>
      <input id="pickup" name="delivery" type="radio" value="pickup" checked>
      <label for="pickup">Pickup</label>
    </div>
    <div data-pair-motion-item>
      <input id="courier" name="delivery" type="radio" value="courier">
      <label for="courier">Courier delivery</label>
    </div>
  </div>
</fieldset>
```

Mount the root with `PairMotion.selection.mount(root)`. The radio value and keyboard behavior belong to the native control. The surface stretches on the main axis and retains its rounded outline during the 250 ms trip. An ease-in-out curve softens the start and landing. The check is drawn with a short spring and a fading ring, starting 160 ms into the trip. The first selection has a 160 ms entrance and a 45 ms confirmation cue. A new choice starts from the painted surface and cancels the previous check. Initial checked values, resets synchronized with `selection.sync(root, true)`, layout changes, reduced motion and forced colors render without the elastic effect.

Use `data-pair-motion-selection="vertical"` to stack the choices. For existing two-state buttons, make each button a marked item and update its mutually exclusive `aria-pressed` state before calling `selection.sync(root)`. Use `--pair-motion-choice-fill`, `--pair-motion-choice-track`, `--pair-motion-choice-border`, `--pair-motion-choice-radius`, `--pair-motion-choice-shadow` and `--pair-motion-choice-check-color` to match product tokens. Applications with their own styles can omit `pair-motion-choice-group`; supply a positioned group, size and style `.pair-motion-selection-indicator`, and reserve space for `.pair-motion-selection-check` in the option. See the [standalone example](https://viames.github.io/pair/docs/examples/pair-motion-choice.html).

## Progress

```html
<div id="production" data-pair-motion-progress>
  <progress value="35" max="100" aria-label="Orders processed">35%</progress>
</div>
```

```js
PairMotion.progress.set('#production', 80, 100);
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
PairMotion.region.replace('#report', '12 orders processed.');
```

Keep the region wrapper in the document and give it one direct content wrapper. A string updates a text-only content wrapper via `textContent`. An unchanged string preserves any running effect. Pass a rendering callback for structured content. PairMotion runs the render callback synchronously and returns its result. The incoming content fades in while the region moves from its visible height to its natural height over 180 ms. A second update starts from the height already on screen. Use `--pair-motion-region-min-block-size` to reserve a common amount of space across states and keep adjacent controls fixed when both states fit. Give an empty initial region a minimum size if it should animate on the first update.

Fetch, validate and resolve competing responses before calling this helper. The callback owns the DOM change and any focus or busy state associated with it. When motion ends, the region uses its normal layout again.

### Directional steps

```js
PairMotion.region.replace(wizard, () => renderStep(nextStep), {
  direction: nextStep > currentStep ? 'forward' : 'backward'
});
```

The incoming content starts 12 px away along the reading direction and moves into place while fading. The sign reverses for backward navigation and for right-to-left layouts. Use this for sequential steps and move focus to the new heading or relevant control in the application. Omit the direction to use only the fade and height transition.

## Page entrance

Mark a container with `data-pair-motion-page` and mark the blocks that should enter with `data-pair-motion-enter`. Leave controls that should be visible in their resting position immediately outside the sequence.

```html
<main id="dashboard" data-pair-motion-page>
  <section data-pair-motion-enter="0">Summary</section>
  <div class="overview-grid">
    <section data-pair-motion-enter="1">Production</section>
    <section data-pair-motion-enter="1">Open tasks</section>
  </div>
  <section data-pair-motion-enter="2">Goals</section>
</main>
```

```js
PairMotion.page.enter(document.getElementById('dashboard'), {
  duration: 220,
  stagger: 40,
  distance: 8,
  origin: 'bottom'
});
```

Call `enter(root, options)` after the rendered page is attached. Empty or omitted marker values use the block's zero-based DOM index among marked blocks in the same container. Give blocks the same non-negative step number to start together, or change the numbers to control entrance order without reordering the DOM. A nested marked container owns its own blocks. Mark non-overlapping wrappers for a single entrance at each level.

| Option | Default | Accepted values |
| --- | --- | --- |
| `focalX`, `focalY` | `0.5` | For radial and angular sequences, set the focus within the batch bounds. Coordinates range from 0 (left/top) to 1 (right/bottom). |
| `effect` | `slide` | `slide`, `lift` for a rise and a slight scale change, or `flip` for marked two-sided cards. |
| `duration` | `220` (`310` for lift, `360` for flip) | Duration per block, 0–800 ms. Zero disables the entrance. |
| `stagger` | `40` | Interval between steps, 0–200 ms. Zero starts all blocks together. |
| `sequence` | Markup order | `center` uses the geometric center of the batch instead of step numbers. Equidistant cards start together. `edges` reverses those rings. `diagonal` crosses the batch from its top reading-start corner and mirrors in RTL. From Pair 4.4.6, `clockwise` and `counterclockwise` sweep from twelve o’clock around the chosen focus. A card at the focus starts first, and cards on the same ray start together. Viewport mode measures each arriving batch independently. |
| `maxDelay` | `160` | Cap on the start delay, 0–400 ms. |
| `distance` | `8` | Offset, 0–32 px. Zero leaves only the fade. |
| `origin` | `bottom` | `bottom`, `top`, `start`, `end`, or `none`. Start and end follow text direction. |
| `opacity` | `0.7` | Starting fraction of the resting opacity, 0–1. |
| `easing` | `ease-out` (`ease-in-out` for flip) | `ease-out`, `ease-in-out`, or `linear`. |

Slide and lift animate opacity and visual offset. Lift also starts at 98.5% of the original size, with a default offset of 14 px and starting opacity of 0.52. All entrances preserve layout and DOM order. Hidden blocks and blocks that already hold focus are skipped. A block settles immediately if it receives focus during entrance. PairMotion leaves existing individual CSS translations in place. The normal markup is shown with reduced motion or without JavaScript.

Calling `enter` again replaces the current sequence. Use `page.cancel(root)` to settle it before replacing the container. Call `enter` once for a page opening. On a filter or data refresh, use the relevant local effects instead.

`enter()` returns a promise that resolves to `true` after the requested blocks have finished or motion has been skipped. It resolves to `false` if the entrance is cancelled or superseded before finishing. To run another effect after the entrance, await the promise and check its result.

Use `PairMotion.page.ready(root, element)` to start an effect inside a card once its entrance and the card entrances already playing have finished. It takes the marked card or a descendant. With viewport entrances, each card waits for its own group without waiting for cards still offscreen. The promise resolves to `false` if the page entrance is cancelled while waiting.

```js
PairMotion.page.enter(dashboard, { effect: 'lift', trigger: 'viewport' });
PairMotion.counter.enter(counter, { after: PairMotion.page.ready(dashboard, counter) });
```

### Prepare the first paint

Load the optional `PairMotionBoot.js` in the head before the body, without `async` or `defer`, and add `data-pair-motion-prepaint` to the opening `data-pair-motion-page` root. PairMotion starts the initially visible cards in the same frame that releases the guard. Reserve space for controls and media that become interactive after initialization. The guard applies only to opted-in pages and expires after 650 ms. With JavaScript unavailable, reduced motion enabled, or initialization arriving after the guard expires, the server-rendered layout stays visible. Explicit replays still use the normal entrance.

### Compose cards, then contents

Pass `contents: true` to `page.enter()` and mark non-overlapping sections inside each card with `data-pair-motion-content-enter`. Each card starts revealing its sections as soon as its entrance begins, with a short stagger between sections. Pass `contentsOverlap` as a fraction from `0` to `1` to adjust the timing. A value of `0` waits until the card finishes, and the default `1` starts the first section with the card. The normal layout, controls and server data remain in place. Focus restores the card contents immediately. In viewport mode, a new group waits if the preceding cards have settled and their contents are still moving.

```html
<section data-pair-motion-enter="0">
  <h2 data-pair-motion-content-enter>Orders fulfilled</h2>
  <div data-pair-motion-content-enter>
    <span id="orders" data-pair-motion-counter>
      <span data-pair-motion-value>51</span>
    </span>
  </div>
</section>
```

```js
PairMotion.page.enter(dashboard, {
  effect: 'lift', trigger: 'viewport', contents: true, contentsOverlap: 1
});
PairMotion.counter.enter(orders, {
  after: PairMotion.page.ready(dashboard, orders, { phase: 'reveal' })
});
```

By default `page.enter()` and `page.ready()` include the contents phase in their completion promises. `page.ready(root, element, { phase: 'reveal' })` resolves as the card contents become visible and follows the card's stagger, overlap and tempo. Use this earlier signal for rolling counters while keeping bars and plotted series after the completed entrance. Pass the same promise to `chart.reveal({ after })` to trace the series as the last phase. The page duration multiplier applies to all three phases.

### Card flip

Mark each card's wrapper with `data-pair-motion-flip` and its visible face with `data-pair-motion-flip-front`. Leave the wrapper free of transforms and clipping so its faces can rotate. The front stays in the server markup and defines the card size. PairMotion adds an empty decorative back during the turn.

```html
<div data-pair-motion-enter="1" data-pair-motion-flip>
  <section class="card" data-pair-motion-flip-front>
    <h2>Daily deliveries</h2>
  </section>
</div>
```

```js
const cards = PairMotion.page.enter(dashboard, { effect: 'flip' });
const reveal = PairMotion.chart.reveal({ after: cards });
```

The card turns 180° around its vertical axis. Unmarked blocks still slide in. With reduced motion or keyboard focus inside the card, the front is shown at once. Set `--pair-motion-flip-back-background`, `--pair-motion-flip-back-border-color` and `--pair-motion-flip-back-radius` on a page or card to match its theme. The [dashboard demo](https://viames.github.io/pair/docs/examples/pair-motion-dashboard.html) compares the two entrances at adjustable speeds.

### Play on scroll

Set `trigger: 'viewport'` to reveal each block once when it first intersects the viewport. Blocks that enter in the same batch share the same stagger rules. The earliest step in each batch starts immediately. Sections hold their normal layout before and during the effect.

```js
PairMotion.page.enter(document.getElementById('dashboard'), {
  trigger: 'viewport',
  stagger: 35
});
```

By default the viewport is the browser window. Pass a scroll container as `viewport` to watch intersections inside a pane. With reduced motion or without Intersection Observer, the content keeps its normal appearance. Call `page.cancel(root)` before removing a page or replacing its marked children. This also disconnects the observer.

In viewport mode the promise normally waits for all marked blocks, including those below the fold. Pass a marked block as `waitFor` to resolve when that block and all card entrances already playing have settled. Other blocks can still enter later on scroll.

## SVG stroke drawing

Available in Pair 4.4.6. Call `PairMotion.path.draw(path, options)` on a rendered solid SVG stroke, such as a route or waveform. A new call cancels the previous draw on that element. The stroke returns to its authored appearance on completion or cancellation. An explicit positive SVG `pathLength` determines the dash units.

```js
const run = PairMotion.path.draw(document.querySelector('path.route'), {
  duration: 650, delay: 80, direction: 'reverse', easing: 'linear'
});
// When leaving the scene, the caller can use run?.cancel().
```

Duration defaults to 600 ms (0–4000). Delay defaults to zero (0–2000). Use `reverse` to draw from the end or omit the direction to draw from the start. Both timings follow the inherited tempo. Set `fraction` between 0 and 1 for a partial stroke, for example on a circular meter with a matching resting dash offset. An optional `after` promise holds the first frame until a card is ready. A rejection or a result of `false` restores the resting appearance. The method returns the running Web Animation, or `null` for reduced motion, zero duration or unmeasurable geometry.

## Chart.js series reveal

Add an instance of the optional plugin to a Chart.js 4 line or bar chart. Set `animation: false` on the chart when using the reveal on its own.

```js
const reveal = PairMotion.chart.reveal({ duration: 400, origin: 'start' });
const chart = new Chart(canvas, {
  type: 'line',
  data,
  options: { animation: false },
  plugins: reveal ? [reveal] : []
});
```

The plugin clips the drawing of the datasets while keeping chart axes, grid, legend, and data coordinates available. It defaults to 400 ms and accepts durations from 0 to 1000 ms, with 0 disabling the effect. Choose `start`, `end`, `top`, `bottom` or `center` as the origin. Start and end follow the chart's text direction. Center opens horizontally towards both edges. Two shaped masks are also available. `iris` expands a circle around `focalX` and `focalY` (0–1, default 0.5). `diagonal` draws a curtain from the top reading-start corner. Both masks stay inside the plot. All origins accept `easing` of `ease-out` (default), `linear` or `ease-in-out`.

```js
const iris = PairMotion.chart.reveal({
  origin: 'iris', focalX: .25, focalY: .7, duration: 800, easing: 'ease-in-out'
});
```

Pass the entrance promise as `after` to keep axes, grid and legend visible during composition and begin drawing the series once the cards settle.

```js
const cards = PairMotion.page.enter(dashboard, {
  trigger: 'viewport',
  waitFor: canvas.closest('[data-pair-motion-enter]')
});
const reveal = PairMotion.chart.reveal({ after: cards, duration: 400 });
```

The `after` option also accepts a promise from another effect. A result of `false`, a rejection or reduced motion while waiting displays the final series immediately. Try the checkbox and replay button in the [operations dashboard demo](https://viames.github.io/pair/docs/examples/pair-motion-dashboard.html).

Create one plugin instance per chart. Keep it local to that chart and dispose of the chart through its normal `destroy()` method before replacing the canvas. The factory returns `null` when the effect is disabled, reduced motion is requested or animation frames are unavailable. PairMotion can be used without loading Chart.js on other pages.

## Rows entering and leaving

Pass `{ exit: true }` to `layout.update(root, apply, options)` to animate a keyed list's removals and incoming items. With progressive fragments, pass the same option to `layout.capture(oldRoot, options)` and `layout.play(newRoot, snapshot, options)`.

```js
PairMotion.layout.update(table.tBodies[0], () => replaceRows(), {
  exit: true, duration: 180, distance: 5
});
```

Rows leave the semantic list immediately. A bounded number of visible rows fade in a decorative layer which is removed after at most 160 ms, on scroll, or on another update. Use stable keys and pass a synchronous render callback. The layer has no focusable content and the remaining rows keep their real layout. As with other fragment effects, the application owns focus recovery if it removes a focused row.

## Related elements across a change

Capture the position of a heading or badge before rendering, then animate the corresponding element after the destination is attached.

```js
const from = PairMotion.element.capture(selectedTitle);
renderDetail();
detailHeading.focus();
PairMotion.element.enter(detailTitle, from, { duration: 200, distance: 96 });
```

Use a dedicated inner wrapper for the moving part so the semantic heading and its focus remain in their normal position. The translation is bounded and settles immediately if the moving element receives focus. Choose a smaller distance or pass zero for a fade.

## Action confirmation

Keep the native button label and form lifecycle. Add two decorative icons inside `data-pair-motion-feedback-icon`, marking the normal icon `data-pair-motion-idle` and the initially hidden check `data-pair-motion-confirmed`. Provide a persistent `role="status"` for the text.

```js
PairMotion.effect.confirm(saveButton, {
  status: saveStatus, message: 'Changes saved.', duration: 180, hold: 950
});
```

Call after the successful response. The text is set synchronously, the check replaces the idle icon in its existing slot, and only the icon resets after the hold. Repeated confirmations restart the effect. Use `effect.clearConfirmation(button)` to clear the timer when disposing of the control.

## Chart.js data updates

Capture before replacing the old chart, then wrap the new Chart.js 4 config.

```js
const previous = PairMotion.chart.capture(chart);
chart.destroy();
const config = PairMotion.chart.transition(nextConfig, previous, {
  morph: samePeriod, duration: 250, fadeDuration: 180
});
chart = new Chart(canvas, config);
```

Use a positioned chart container and disable the chart's own entrance animation in `nextConfig`. Matching line series must have the same labels, unique series keys and a comparable linear Y scale. The series key is `dataset.pairMotionKey`, with the dataset label as fallback. The effect interpolates plotted coordinates from the last visible frame while parsed data and tooltip values are already current. When the data or scale cannot be compared, or `morph: false` describes a different period, the chart crossfades. The former plot is decorative and removed when its animation finishes or the chart is destroyed.

For list, related-element and confirmation effects, `easing` accepts `ease-out`, `ease-in-out` and `linear`. The chart update uses equivalent Chart.js curves. All four effects respect reduced-motion preferences.

## Page tempo

Set the inherited CSS custom property `--pair-motion-duration-factor` on a page or component to tune its pace. A value of `1.3` makes durations and entrance intervals 30% longer, including Chart.js effects and CSS transitions for selection, progress and disclosure. The default is `1`. Use a numeric value from `0.25` to `3`. Reduced-motion support remains active.

```css
.dashboard {
  --pair-motion-duration-factor: 2;
}
```

A factor of `2` doubles the duration and plays at half speed. The speed slider in the [operations dashboard demo](https://viames.github.io/pair/docs/examples/pair-motion-dashboard.html) replays the sequence and shows the CSS declaration for the chosen speed.

## Accessibility and fallback

With `prefers-reduced-motion: reduce`, the result is shown immediately. Active effects settle if the preference switches while they run. The indicator, progress fill and chevron use CSS transitions that respect this preference. Absent animation support, the helpers still apply their semantic updates. Initial values come from the HTML. Screen readers can read the true value and controls retain their native operation.

## Portable controls and one-line calls

The **Use in your site** section on each example shows the public call next to a working example and its minimal HTML. In the Travel ticket example, **Issue** and **Retract** operate the displayed ticket. The complete scene source is available separately.

Load the matching library and stylesheet once. The opt-in script attribute connects native controls after the markup is available.

```html
<link rel="stylesheet" href="/assets/pair-motion.css">
<script defer data-pair-motion-auto src="/assets/PairMotion.js"></script>
```

| Use | Markup | Application call |
| --- | --- | --- |
| Issue or retract a receipt | Button with `aria-controls` referencing a `data-pair-motion-panel="ticket"` sleeve. Inside it, wrap the receipt in one clipping element. Start the sleeve with `inert` when closed. Mark an optional seal with `data-pair-motion-stamp`. | `PairMotion.panel.set('#issue', true)` or `PairMotion.panel.set('#issue', false)` |
| Open a bottom sheet | Reference a native `dialog[data-pair-motion-dialog="sheet"]` from the button. Put `data-pair-motion-grip` on its drag handle and provide a native close button. | `PairMotion.panel.set('#details', true)` |
| Show a notification | Reference a `data-pair-motion-notification` element, initially `hidden inert`. | `PairMotion.panel.set('#notify', true)` |
| Expand and return along the same curve | Mark the panel with `data-pair-motion-panel="plot"`, its SVG with `data-pair-motion-plot`, and the series group with `data-pair-motion-curve`. An optional `data-pair-motion-detail` wraps a single child and starts inert in the overview. | `PairMotion.panel.set('#expand', true)` |
| Follow a delivery or job along a route | Mark an SVG path with `data-pair-motion-line` and the marker group with `data-pair-motion-marker`. | `PairMotion.route.set('#route', 0.75)` |
| Reorder a queue | Mark every direct row with a unique `data-pair-motion-key` and supply the complete new order. Missing, unknown and duplicate keys leave the list untouched. | `PairMotion.layout.order('#queue', [2, 1])` |
| Move rows between containers | Supply the existing nodes that may move and a synchronous DOM change. | `PairMotion.layout.move(rows, () => queue.append(order))` |
| Native selection, disclosure and buttons | Use the selection/disclosure markup in this guide, or add `data-pair-motion-press="elastic"` to a button. | `PairMotion.mount('#filters')` |

For automatic button activation, add `data-pair-motion-toggle` and `type="button"` to the controlling button. The framework updates `aria-expanded` on ticket, plot and notification controls. A non-dialog panel emits a bubbling `pairmotion:toggle` event with `event.detail.open` when its state changes. Native dialogs keep their own focus, Escape and close events.

Call `PairMotion.mount(fragment)` after inserting markup and `PairMotion.unmount(fragment)` before removing a fragment permanently. Mounting the same controls twice is safe. A native range with `data-pair-motion-scrub` and `aria-controls="route"` maps its min/max to the entire SVG route. For custom drag visuals, `PairMotion.gesture.pull(handle, { axis, start, move, end })` captures the primary pointer. The default axis is vertical. Return false from `start(event)` to ignore the gesture. `move(delta)` receives pixels, and `end(delta, cancelled)` runs after release. Use the returned handle's `cancel()` to drop capture silently or `destroy()` to release the listeners as well. Choose an appropriate CSS `touch-action` on custom handles.

For tickets, set `--pair-motion-paper-travel` and `--pair-motion-stamp-delay`. For plots, set `--pair-motion-plot-zoom` to the full horizontal extent divided by the overview extent. The default is 3. Optional `--pair-motion-plot-width`, `--pair-motion-plot-height` and `--pair-motion-plot-detail-height` control the two layouts. These presets respect reduced motion. DOM methods accept an element or a CSS selector. A selector resolves to the first match in the current document. Pass a node when addressing a shadow root or another document. For a transfer, `layout.move` accepts an iterable of nodes or a selector matching all participating nodes. Both the marker and path in `path.track`, both elements in `page.ready`, and the optional status element in `effect.confirm` accept selectors. The Chart.js helpers take a chart instance, options or a chart configuration.

The [complete JavaScript API index](https://viames.github.io/pair/docs/examples/pair-motion-recipes.html#api) shows a one-line example for each public operation, including capture, synchronization and cleanup. The same catalog includes runnable examples and CSS-only entrances and switches.
