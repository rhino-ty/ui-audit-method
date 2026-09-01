# Render Verification

Measuring what static grep cannot see — actual widths, overflow, computed
colors, and whether a class is genuinely applied.

**When to use.** Layout is suspect, color or contrast needs confirming, or a
screenshot shows something clipped. Skip it for audits that only count class
names.

---

## 0. Do not argue from a screenshot

**This produced a false bug report in practice.** A window capture showed the
right side cut off; the conclusion was horizontal overflow. There was none.

At 125% display scaling a window renders its 1200 CSS px viewport onto a
**1500x1000 physical pixel** surface. Capturing into a bitmap sized to the
window's logical rect (1214x838) yields only the top-left corner — roughly 300px
vanishes on the right.

```powershell
# Wrong — bitmap sized to the window's logical rect
$bmp = New-Object System.Drawing.Bitmap ($wr.R-$wr.L), ($wr.B-$wr.T)

# Right — multiply by the scale factor
$scale = 1.25   # devicePixelRatio
$bmp = New-Object System.Drawing.Bitmap `
  ([int](($wr.R-$wr.L)*$scale)+8), ([int](($wr.B-$wr.T)*$scale)+8)
```

**Deriving the scale factor.** Measure a known element inside the capture and
compare with the browser. A button that is 106px in the browser and 132px in the
capture means a factor of 1.245 — nothing overflowed, the photo is undersized.

> **When a screenshot and a measurement disagree, believe the measurement.**

Also avoid whole-screen capture APIs (`CopyFromScreen`): they include whatever
window happens to sit on top. Use one that renders the target window itself
(`PrintWindow` on Windows).

## 1. Start the dev server

```bash
npm run dev
```

If the port is taken, find out who holds it before killing anything — it may
belong to another session.

```powershell
Get-NetTCPConnection -LocalPort 5173 -State Listen |
  ForEach-Object { (Get-CimInstance Win32_Process -Filter "ProcessId=$($_.OwningProcess)").CommandLine }
```

## 2. Bypass the data layer when the app cannot boot in a browser

Apps built on a native bridge (Electron, Tauri) throw on IPC in a plain browser
and stall on their first screen, usually an error state. **Concluding "layout is
fine" from that screen means you never saw the real UI.**

Installing a stub global from the console and reloading **does not work** — the
reload wipes it. Patch the source temporarily instead.

```ts
// skip the entry route
export const page = writable<PageName>("main"); // TEMP-DIAG

// stub the data loader
export async function listItems(): Promise<Item[]> {
  // TEMP-DIAG
  return [{ id: "a", title: "a deliberately long title to provoke overflow" }] as any;
}
```

**Always tag it `TEMP-DIAG`.** Revert when finished.

```bash
git checkout src/lib/stores.ts src/lib/commands.ts
grep -rn "TEMP-DIAG" src/    # must be 0
```

**Measuring with an empty list is meaningless.** Overflow usually needs content.
Put deliberately long strings in the mock.

## 3. Measure overflow

Never test a single width. Check the minimum width, the nominal width, and the
effective width under display scaling (a 1200-logical window is 960 CSS px at
125%).

```js
const de = document.documentElement;
const off = [];
for (const el of document.querySelectorAll('*')) {
  const r = el.getBoundingClientRect();
  if (r.right > de.clientWidth + 0.5) off.push({
    tag: el.tagName.toLowerCase(),
    cls: (el.getAttribute('class') || '').slice(0, 90),
    left: Math.round(r.left), right: Math.round(r.right), w: Math.round(r.width)
  });
}
({ vp: de.clientWidth, scroll: de.scrollWidth,
   overflow: de.scrollWidth - de.clientWidth, count: off.length,
   offenders: off.slice(0, 10) })
```

`overflow: 0` and `count: 0` passes.

## 4. Confirm classes actually apply

**A class being present does not mean it took effect.** When a color utility
works through inheritance (SVG `currentColor`, for instance), children that do
not inherit silently ignore it. A design that communicates state through color
can be running at half strength with markup that looks correct.

Check the **computed value**, not the class list.

```js
[...document.querySelectorAll('svg')].map(s => ({
  w: Math.round(s.getBoundingClientRect().width),
  stroke: getComputedStyle(s).stroke,
  fill:   getComputedStyle(s).fill,
}))
```

It must equal the color class on the parent. If the token is `#3dd68c`, expect
`rgb(61, 214, 140)`. **Convert the token and compare** — "it looks green" is not
verification.

### What static grep cannot see

Comments, string literals, and dead branches are hard to separate with grep.
Reading the rendered text counts only what is actually visible.

```js
document.body.innerText.match(/<your pattern>/gu) || []
```

If a baseline metric is "this string must not appear on screen", count it here.
A mismatch against grep usually means a comment or a dead branch.

## 5. Confirm tokens are readable from JS

Chart, waveform, and canvas libraries depend on this path. It verifies the CSS
variables actually reach `:root`.

```js
const cs = getComputedStyle(document.documentElement);
['--color-muted', '--color-accent', '--font-sans']
  .map(k => [k, cs.getPropertyValue(k).trim()])
```

An empty string means the token setup is broken, and that color disappears
silently.

## 6. Clean up

```bash
git checkout <the files you patched>
grep -rn "TEMP-DIAG" src/
```

Reset any viewport emulation you enabled.
