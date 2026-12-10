# PairCodeScanner.js

An opt-in camera session for reading barcodes or QR codes in a web app. Load
`assets/PairCodeScanner.js` with `defer` and supply the decoder used by your
application. Pair handles cancellation and camera cleanup. Your decoder defines
the formats it reads, and your application decides what to do with the raw text.

```html
<script src="/assets/PairCodeScanner.js" defer></script>
```

```js
let session;
scanButton.addEventListener("click", () => {
  video.hidden = false;
  session = PairCodeScanner.start(video, {
    connect: connectDecoder,
    onCode(code) {
      searchInput.value = code;
    },
    onError() {
      status.textContent = "Camera or code reader unavailable. Enter the code manually.";
    },
    onClose() {
      video.hidden = true;
    },
  });
});
closeButton.addEventListener("click", () => session?.stop());
```

- Before starting, make the preview visible. Use a user-initiated action and serve
  from HTTPS or a trusted local origin. Always offer manual entry.
- Implement `connect(video, {signal, read, fail})` as a function returning a
  disposer or a promise of one. Check `signal.aborted` before starting capture
  after any asynchronous setup. The disposer must release only the resources
  that belong to that connection and be safe to run after cancellation.
- Call `read(rawText)` only when a code has been decoded. Use `fail(error)` for a
  terminal reader error and ignore ordinary frames without a readable code. A
  rejected connection reaches `onError(error, "connection")`, while a reader
  failure reaches `onError(error, "reading")`.
- `start()` returns `{ready, stop}`. `ready` resolves to `true` after the
  connection opens, or `false` if it closes or fails before opening. Use
  `stop()` when a dialog or dynamically replaced view closes.
- A new scan replaces the previous one in the same document. Hiding or leaving
  the page stops the active scan. On a successful read, `onClose` runs before
  `onCode`, and the decoder cannot deliver a second code.
- Pair leaves normalization, matching, field validation and confirmation to the
  application. Treat the decoded string as input and validate it before acting.

## Example decoder adapter

With the ZXing Browser bundle loaded on demand, use the decoder on the video
element while letting Pair own the attached stream:

```js
async function connectDecoder(video, {signal, read, fail}) {
  const reader = new ZXingBrowser.BrowserMultiFormatReader();
  const stream = await navigator.mediaDevices.getUserMedia({
    audio: false,
    video: {facingMode: {ideal: "environment"}},
  });
  if (signal.aborted) {
    for (const track of stream.getTracks()) track.stop();
    return () => {};
  }

  video.srcObject = stream;
  const controls = await reader.decodeFromVideoElement(video, (result, error) => {
    if (result) read(result.getText());
    else if (error && !["NotFoundException", "ChecksumException", "FormatException"].includes(error.constructor.kind)) {
      fail(error);
    }
  });
  return () => controls.stop();
}
```

See [PairUI](PairUI.js) for other browser components.
