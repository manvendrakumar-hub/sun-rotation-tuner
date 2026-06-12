# ☀️ Sun Rotation Tuner

A single self-contained HTML page that lets you **visually tune a rotating sunburst-rays background** — then export the exact settings as JSON to bake into a production animation (GIF, Lottie, or in-app).

No build. No dependencies. No server. **Open `index.html` and drag sliders.**

![Sun Rotation Tuner](docs/screenshot.png)

---

## What it does

- Renders a **540 × 706** stage: a blue gradient + crisp rotating **conic-gradient rays**.
- Every parameter is a **slider/toggle**: spin speed, ray count, opacity, gradient colors/angle, placement, easing, sweep-vs-continuous, end-fade.
- **💾 Save config** downloads `sun-rotation-config.json`; **⧉ Copy** puts it on your clipboard.
- The exported config is the **contract** you hand to whoever builds the final asset.

▶︎ **Live demo:** enable GitHub Pages on this repo → `https://manvendrakumar-hub.github.io/sun-rotation-tuner/`

---

## The "tuner-first" workflow (why this exists)

Animation values (how fast? how subtle? what angle?) are *taste* decisions, but they usually live buried in code, so tuning them means an edit-rebuild-look loop that designers can't drive.

A **tuner** flips that:

1. Build a slider playground for the effect **once**.
2. A designer/PM tunes **by eye**, in the browser, in real time.
3. Hit **Save config** → a small JSON file.
4. That JSON gets **baked** into the production renderer (here we render to GIF and Lottie).

The config JSON becomes a clean, reviewable hand-off. No more "make it 10% slower" over Slack.

---

## How it works (codebase walkthrough)

It's one HTML file with three parts: **stage**, **panel**, **script**.

### 1. The render loop
A single `requestAnimationFrame` loop advances a clock and calls `render()` every frame:

```js
function tick(now){
  if(lastTs==null) lastTs=now;
  let dt=(now-lastTs)/1000; lastTs=now;
  if(dt>0.1) dt=0.1;                 // clamp tab-away jumps
  if(playing){
    if(spin) spinSeconds += speed*dt;          // continuous spin: infinite, decoupled from frames
    else { frame += speed*FPS*dt; /* sweep within 0..OP */ }
  }
  render();
  requestAnimationFrame(tick);
}
```

### 2. The rays — a CSS `conic-gradient`, not an image
The crisp, resolution-independent, flicker-free way to draw a sunburst is a conic gradient of alternating white-alpha wedges. Rotation = changing the `from` angle:

```js
function conicRays(rotDeg){
  const n = rayCount, pitch = 360/n;
  const col = `rgba(255,255,255,${opacity/100})`;
  let stops = [];
  for(let i=0;i<n;i++){
    const a=i*pitch, mid=a+pitch/2, e=a+pitch;
    stops.push(`${col} ${a}deg`, `${col} ${mid}deg`,
               `transparent ${mid}deg`, `transparent ${e}deg`);  // wedge + gap
  }
  // absolute px for the centre — see gotcha #2
  return `conic-gradient(from ${rotDeg}deg at ${cx}px ${cy}px, ${stops.join(',')})`;
}
```

### 3. Config in / out
`currentConfig()` returns a plain object; Save serializes it. That same shape is read by the production renderer.

```js
function currentConfig(){
  return {
    canvas:{ w:540, h:706, fps:60 },
    rays:{ style:"conic", count, opacityPct, offsetX, offsetY },
    rotation:{ mode:"continuous", startDeg, spinDegPerSec, easing },
    background:{ angleDeg, stops:[{color:c1,pos:19.973},{color:c2,pos:70.37}] },
    savedAt:new Date().toISOString()
  };
}
```

---

## Build your own tuner (the recipe)

Any "X tuner" is the same skeleton — swap the engine:

1. **Stage + panel** — a fixed-size preview box and a column of `<input type="range">` controls.
2. **State object** — one JS object holding every tunable value.
3. **`render()`** — reads the state and paints one frame. Called from a `requestAnimationFrame` loop.
4. **Wire sliders** — `input.addEventListener('input', e => { state.x = +e.target.value; })`. The loop picks it up next frame.
5. **`currentConfig()` + Save/Copy** — serialize the state to JSON; download via a `Blob` + `<a download>`, and `navigator.clipboard.writeText`.
6. **Self-contained** — embed any images as `data:` URIs so the file works offline and is one drag-and-drop artifact.
7. **Determinism (if you'll render it)** — see the [Confetti tuner](https://github.com/manvendrakumar-hub/confetti-tuner) for seeded RNG + fixed timestep so a frame-by-frame render is reproducible.

That's the whole pattern. The hard part is never the UI — it's the engine and the gotchas below.

---

## Learnings & gotchas (real bugs, real fixes)

These cost real debugging time — documented so you skip them.

**1. `element.style.inset = '0'` silently fails in some engines.**
Sizing a full-stage layer with the `inset` shorthand via JS didn't apply in our target browser → the layer collapsed to **0 × 0** and nothing rendered ("no rays"). Fix: set explicit `width/height/top/left` instead of `inset`.

**2. `calc(50% + -8px)` is invalid CSS.**
Building a conic-gradient center from a *negative* offset produced `calc(50% + -8px)`, which is malformed → the **entire gradient is dropped** and nothing paints. Fix: compute an **absolute pixel** center (`(540/2 + offsetX)px`) instead of `calc()` with a signed value.

**3. A source rays PNG with opacity baked into its alpha.**
Our reference rays image was white-on-transparent at **~4% alpha already**. Setting the layer opacity to 4% on top → 4% × 4% ≈ invisible. If you use an image, **normalize its alpha to full** so the opacity slider is meaningful; better yet, use the conic gradient and skip the image entirely.

**4. Sweep vs. continuous spin must be decoupled from the scrub timeline.**
A "continuous spin" driven off the bounded frame counter jumps when the counter wraps. Keep an independent `spinSeconds` accumulator for infinite spin; only sweep mode uses the 0→OP frame range.

---

## Config reference

| Key | Meaning |
|---|---|
| `rotation.mode` | `"continuous"` (infinite spin) or `"sweep"` (one-shot 0→end) |
| `rotation.spinDegPerSec` | degrees/second for continuous spin |
| `rays.count` | number of wedges (12 = a wedge every 30°) |
| `rays.opacityPct` | wedge whiteness over the gradient (Figma value here ≈ 3–4%) |
| `rays.offsetX/Y` | move the convergence point off-center |
| `background.angleDeg` / `stops` | the gradient behind the rays |

See `example-config.json` for a full sample.

---

## License
MIT — see [LICENSE](LICENSE). Built as part of the Lenskart "Handover Offer" animation system.
