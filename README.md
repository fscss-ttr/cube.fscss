# cube.fscss

> Pure CSS 3D cube module for the FSCSS ecosystem.
> No JavaScript. No SVG. No canvas — just `transform-style: preserve-3d` doing the work.

**MIT Licensed** · [github.com/fscss-ttr/cube.fscss](https://github.com/fscss-ttr/cube.fscss)
Requires FSCSS **v1.1.24+**

---

## Table of Contents

1. [What is cube.fscss?](#1-what-is-cubefscss)
2. [How It Works](#2-how-it-works)
3. [Installation](#3-installation)
   - [CDN / Runtime](#cdn--runtime)
   - [CLI / Compiled](#cli--compiled)
4. [Design Tokens — `@cube-root`](#4-design-tokens--cube-root)
5. [Resizing — `@cube-size`](#5-resizing--cube-size)
6. [Structure](#6-structure)
   - [`@cube-scene`](#cube-scene)
   - [`@cube-wrapper`](#cube-wrapper)
   - [`@cube-face`](#cube-face)
   - [`@cube-inner`](#cube-inner)
7. [Face Positions](#7-face-positions)
8. [Content Micros](#8-content-micros)
   - [`@cube-micro-fire`](#cube-micro-fire)
   - [`@cube-micro-matrix`](#cube-micro-matrix)
   - [`@cube-micro-neon`](#cube-micro-neon)
   - [`@cube-micro-float`](#cube-micro-float)
   - [`@cube-micro-glass`](#cube-micro-glass)
   - [`@cube-micro-holo`](#cube-micro-holo)
   - [`@cube-micro-glitch`](#cube-micro-glitch)
   - [`@cube-micro-dice`](#cube-micro-dice)
9. [Full Examples](#9-full-examples)
   - [Minimal spinning cube](#minimal-spinning-cube)
   - [Dice cube](#dice-cube)
   - [Themed cube (mixed micros per face)](#themed-cube-mixed-micros-per-face)
10. [Design Token Reference](#10-design-token-reference)
11. [Tips & Patterns](#11-tips--patterns)

---

## 1. What is cube.fscss?

**cube.fscss** is a lightweight, pure CSS 3D cube system built on [FSCSS](https://fscss.devtem.org). It renders a spinnable 6-face cube using nothing but `perspective`, `transform-style: preserve-3d`, and `translateZ`/`rotateX`/`rotateY` — no JavaScript, no 3D library, no canvas.

**Key ideas:**

- Geometry lives in two CSS custom properties: `--cube-size` and `--cube-half`.
- One helper, `@cube-size()`, resizes the entire cube — faces, offsets, and dice dots all scale together.
- Face content is decoupled from face geometry: any of 8 "micro" mixins can be applied to a face to give it an animated material (fire, matrix rain, neon, dice pips, etc).
- Everything compiles to plain `.css` via the FSCSS CLI for zero-runtime production output.

**Components at a glance:**

| Mixin                 | What it builds                                          |
| ---------------------- | -------------------------------------------------------- |
| `@cube-root`           | Design token variables on `:root`                        |
| `@cube-size`           | Resizes the cube — geometry + dice dots scale together   |
| `@cube-scene`          | Full-viewport flex-center perspective wrapper            |
| `@cube-wrapper`        | The 3D space the faces live in                           |
| `@cube-face`           | Shared box styling for all 6 faces                        |
| `@cube-inner`          | Optional inner wrapper for independently-animated content |
| `@cube-face-front/back/top/bottom/right/left` | Positions one face in 3D space   |
| `@cube-micro-fire`     | Pulsing gradient-text fire material                       |
| `@cube-micro-matrix`   | Digital rain background                                   |
| `@cube-micro-neon`     | Pulsing cyber-glow border                                  |
| `@cube-micro-float`    | Subtle bounce/rotate on any content                        |
| `@cube-micro-glass`    | Frosted glass (backdrop-filter)                            |
| `@cube-micro-holo`     | Holographic shifting gradient text                         |
| `@cube-micro-glitch`   | Glitch-shift text animation                                 |
| `@cube-micro-dice`     | CSS-only dice pip faces (1–6)                               |

---

## 2. How It Works

A cube is 6 absolutely-positioned faces sharing one parent with `transform-style: preserve-3d`. Each face is pushed out from the center by half the cube's size, then rotated to face outward:

```
front  → translateZ(half)
back   → rotateY(180deg) translateZ(half)
top    → rotateX(90deg)  translateZ(half)
bottom → rotateX(-90deg) translateZ(half)
right  → rotateY(90deg)  translateZ(half)
left   → rotateY(-90deg) translateZ(half)
```

`--cube-half` is always `--cube-size / 2`. You never set it directly — `@cube-size()` (or the `cube-root` default) keeps them in sync. Rotating or animating the **wrapper** (not the faces) spins the whole assembled cube as one rigid object.

**Faces vs. content:** the face mixins (`@cube-face-front`, etc.) only handle *position*. What renders inside the face — a plain color, fire, dice pips — is a separate "micro" mixin applied to the same element (or a `.cube-inner` child of it). This split means any material can go on any face.

---

## 3. Installation

### CDN / Runtime

```html
<script src="https://cdn.jsdelivr.net/npm/fscss@1.1.24/exec.min.js" defer></script>
```

Then import inside any `<style>` block:

```css
@import((*) from cube)
```

All `@cube-*` mixins are now available.

### CLI / Compiled

```bash
npm install -g fscss
fscss dashboard.fscss dashboard.css
```

```html
<link rel="stylesheet" href="dashboard.css">
```

No runtime, no remote request — plain CSS output.

---

## 4. Design Tokens — `@cube-root`

Call once at the top of your stylesheet. Writes all tokens to `:root` (or any selector you pass).

```css
@cube-root()
/* writes to :root by default */

@cube-root(root.html)
/* writes to html element */
```

**What it sets:**

```
Geometry: --cube-size        200px
          --cube-half        100px

Material: --cube-bg          rgba(255,255,255,0.85)
          --cube-border      #489
          --cube-text        #1a2a3a

Motion:   --cube-speed       5s

Dice:     --cube-dot-color   #1a2a3a
          --cube-dot-size    8px
```

Override globally or scoped to one cube:

```css
:root {
  --cube-bg: #1c1a2e;
  --cube-border: #9d7eff;
}

.dark-cube {
  --cube-bg: #111;
  --cube-text: #eee;
}
```

---

## 5. Resizing — `@cube-size`

Call inside a cube's own selector to resize the whole assembly — faces, offsets, and dice dots all update together:

```css
.my-cube {
  @cube-size(150px)
}
```

Do **not** set `--cube-size` directly with plain CSS — `@cube-size()` also recalculates `--cube-half` and `--cube-dot-size` for you.

---

## 6. Structure

### `@cube-scene`

Full-viewport flex-center wrapper with `perspective` set — useful for demos.

```css
@cube-scene(body)
```

### `@cube-wrapper`

The 3D space itself. Apply your own rotation/animation to this element.

```css
@cube-wrapper(.my-cube)
```

```css
.my-cube {
  transform: rotateX(20deg) rotateY(40deg);
  animation: spin 5s ease-in-out infinite alternate;
}
```

### `@cube-face`

Shared box styling for all faces — background, border, centered flex content.

```css
@cube-face(.my-cube div)
```

### `@cube-inner`

Optional. Wrap a face's content in `.cube-inner` when you want a micro (fire, glitch, float) to animate independently of the face box itself.

```html
<div class="cube f1"><div class="cube-inner fire">2</div></div>
```

---

## 7. Face Positions

One mixin per face — call once each, targeting the element that should sit at that position.

```css
@cube-face-front(.my-cube .f1)
@cube-face-back(.my-cube .f2)
@cube-face-top(.my-cube .f3)
@cube-face-bottom(.my-cube .f4)
@cube-face-right(.my-cube .f5)
@cube-face-left(.my-cube .f6)
```

```html
<div class="my-cube">
  <div class="cube f1">2</div>
  <div class="cube f2">4</div>
  <div class="cube f3">1</div>
  <div class="cube f4">6</div>
  <div class="cube f5">3</div>
  <div class="cube f6">5</div>
</div>
```

---

## 8. Content Micros

Apply any of these to a face (or its `.cube-inner`) to give it an animated material. Multiple faces can use different micros in the same cube.

### `@cube-micro-fire`

Gradient text that pulses and floats — good for numbers/icons.

```css
@cube-micro-fire(.my-cube .f1)
```

### `@cube-micro-matrix`

Digital-rain background with scrolling binary texture.

```css
@cube-micro-matrix(.my-cube .f2)
```

```html
<div class="cube f2 matrix">
  <span class="inner-text">4</span>
</div>
```

### `@cube-micro-neon`

Pulsing cyan-to-magenta glow border, uppercase letter-spaced text.

```css
@cube-micro-neon(.my-cube .f3)
```

### `@cube-micro-float`

Subtle bounce + rotate — layer onto any other micro or plain content.

```css
@cube-micro-float(.my-cube .f4)
```

### `@cube-micro-glass`

Frosted glass panel via `backdrop-filter`. Best over a colorful `cube-scene` background so the blur has something to show through.

```css
@cube-micro-glass(.my-cube .f5)
```

### `@cube-micro-holo`

Holographic shifting gradient text.

```css
@cube-micro-holo(.my-cube .f6)
```

### `@cube-micro-glitch`

Glitch-shift text with red/cyan shadow offset.

```css
@cube-micro-glitch(.my-cube .f1)
```

### `@cube-micro-dice`

CSS-only dice pips, no font glyphs. Apply the mixin once, then add a `.dice-1`–`.dice-6` class per face.

```css
@cube-micro-dice(.my-cube .cube)
```

```html
<div class="cube f1 dice-1"></div>
<div class="cube f2 dice-2"></div>
<div class="cube f3 dice-3"></div>
<div class="cube f4 dice-4"></div>
<div class="cube f5 dice-5"></div>
<div class="cube f6 dice-6"></div>
```

Dot size and color come from `--cube-dot-size` / `--cube-dot-color`, so they scale automatically with `@cube-size()`.

---

## 9. Full Examples

### Minimal spinning cube

```html
<script src="https://cdn.jsdelivr.net/npm/fscss@1.1.24/exec.min.js" defer></script>

<style>
@import((*) from cube)

@cube-root()
@cube-scene(body)
@cube-wrapper(.my-cube)
@cube-face(.my-cube div)
@cube-face-front(.my-cube .f1)
@cube-face-back(.my-cube .f2)
@cube-face-top(.my-cube .f3)
@cube-face-bottom(.my-cube .f4)
@cube-face-right(.my-cube .f5)
@cube-face-left(.my-cube .f6)

.my-cube {
  animation: spin 5s ease-in-out infinite alternate;
}

@keyframes spin {
  0%   { transform: rotateX(20deg) rotateY(40deg); }
  100% { transform: rotateX(380deg) rotateY(400deg); }
}
</style>

<div class="my-cube">
  <div class="cube f1">2</div>
  <div class="cube f2">4</div>
  <div class="cube f3">1</div>
  <div class="cube f4">6</div>
  <div class="cube f5">3</div>
  <div class="cube f6">5</div>
</div>
```

### Dice cube

```html
<script src="https://cdn.jsdelivr.net/npm/fscss@1.1.24/exec.min.js" defer></script>

<style>
@import((*) from cube)

@cube-root()
@cube-wrapper(.my-cube)
@cube-face(.my-cube div)
@cube-face-front(.my-cube .f1)
@cube-face-back(.my-cube .f2)
@cube-face-left(.my-cube .f3)
@cube-face-right(.my-cube .f4)
@cube-face-top(.my-cube .f5)
@cube-face-bottom(.my-cube .f6)
@cube-micro-dice(.my-cube .cube)

.my-cube {
  @cube-size(80px)
  transform: rotateY(50deg) rotateX(30deg);
  animation: spin 5s linear infinite;
}

@keyframes spin {
  0%   { transform: rotateX(20deg) rotateY(40deg); }
  100% { transform: rotateX(380deg) rotateY(400deg); }
}
</style>

<div class="my-cube">
  <div class="cube f1 dice-1"></div>
  <div class="cube f2 dice-2"></div>
  <div class="cube f3 dice-3"></div>
  <div class="cube f4 dice-4"></div>
  <div class="cube f5 dice-5"></div>
  <div class="cube f6 dice-6"></div>
</div>
```

### Themed cube (mixed micros per face)

```html
<style>
@import((*) from cube)

@cube-root()
@cube-wrapper(.my-cube)
@cube-face(.my-cube div)
@cube-face-front(.my-cube .f1)
@cube-face-back(.my-cube .f2)
@cube-face-top(.my-cube .f3)
@cube-face-bottom(.my-cube .f4)
@cube-face-right(.my-cube .f5)
@cube-face-left(.my-cube .f6)

@cube-micro-fire(.my-cube .f1)
@cube-micro-matrix(.my-cube .f2)
@cube-micro-neon(.my-cube .f3)
@cube-micro-glass(.my-cube .f5)
@cube-micro-holo(.my-cube .f6)

.my-cube {
  animation: spin 6s ease-in-out infinite alternate;
}
</style>

<div class="my-cube">
  <div class="cube f1">2</div>
  <div class="cube f2"><span class="inner-text">4</span></div>
  <div class="cube f3">1</div>
  <div class="cube f4">6</div>
  <div class="cube f5">3</div>
  <div class="cube f6">5</div>
</div>
```

---

## 10. Design Token Reference

| Variable            | Default                   | Purpose                          |
| -------------------- | -------------------------- | --------------------------------- |
| `--cube-size`         | `200px`                     | Cube edge length                  |
| `--cube-half`         | `100px`                     | Face offset — always size ÷ 2     |
| `--cube-bg`           | `rgba(255,255,255,0.85)`    | Default face background           |
| `--cube-border`       | `#489`                      | Default face border               |
| `--cube-text`         | `#1a2a3a`                   | Default face text color           |
| `--cube-speed`        | `5s`                        | Suggested animation duration      |
| `--cube-dot-color`    | `#1a2a3a`                   | Dice pip color                    |
| `--cube-dot-size`     | `8px`                       | Dice pip radius                   |

---

## 11. Tips & Patterns

**Always resize with the helper, never by hand:**

```css
/* ✅ */
.my-cube { @cube-size(150px) }

/* ❌ — --cube-half and --cube-dot-size won't update */
.my-cube { --cube-size: 150px; }
```

**Rotate the wrapper, not individual faces:**
Spinning `.my-cube` (the `@cube-wrapper` element) keeps all 6 faces rigid relative to each other. Rotating a single face breaks the cube geometry.

**Mixing micros:**
Any micro can be layered with `@cube-micro-float` for extra motion — apply both classes to the same element.

**Scoped themes:**

```css
.dark-cube {
  --cube-bg: #1c1a2e;
  --cube-border: #9d7eff;
  --cube-text: #e8e3ff;
}
```

---

MIT License · Built with [FSCSS](https://fscss.devtem.org) · [fscss-ttr](https://github.com/fscss-ttr)
