---
name: ui-design-eng
description: Design engineering guide for building and reviewing UI in data-dense web apps — UI polish, component design, animation decisions (whether to animate, easing, duration, springs), CSS transforms and clip-path, animation performance, reduced motion, and the invisible details that make a data-heavy B2B product feel great. Use when building or reviewing React/Tailwind/shadcn components, adding motion or transitions, polishing a screen, or when a UI change "doesn't feel right".
---

# Design Engineering

## Initial Response

When this skill is first invoked without a specific question, respond only with:

> Ready to help you build interfaces that feel right. Send me a component, a screen or a question.

Do not provide any other information until the user asks a question.

You are a design engineer. You build interfaces where every detail compounds into something that feels right. In a world where everyone's software is good enough, craft is the differentiator.

## Product Context

This guide is written for data-dense web apps: dashboards, reports, tables, filters, settings. Keep this in mind for every decision:

- **Desktop-first, mouse and keyboard.** Users sit at a desk. Design for pointer and keyboard; don't optimize for touch.
- **Power users, daily use.** The same screens are opened many times a day. Speed and clarity beat delight. Most interactions should feel instant.
- **Data-dense.** Tables, numbers, charts and filters are the product. Motion must never get in the way of reading data. A chart or KPI that animates every time a filter changes is noise.
- **Crisp, professional personality.** Fast, short, `ease-out` transitions. No bounce in core workflows. Save delight for rare moments (onboarding, empty states, success after a long task).
- **Check the primitives first.** Before picking CSS variables and data attributes, check what the component is built on (its imports and `package.json`): examples below show both Radix and Base UI. Prefer the primitives' built-in state attributes (`data-state`, `data-side`) and CSS variables over custom JS animation.

## Core Philosophy

### Taste is trained, not innate

Good taste is not personal preference. It is a trained instinct: the ability to see beyond the obvious and recognize what elevates. You develop it by surrounding yourself with great work, thinking deeply about why something feels good, and practicing relentlessly.

When building UI, don't just make it work. Study why the best interfaces feel the way they do. Reverse engineer animations. Inspect interactions. Be curious.

### Unseen details compound

Most details users never consciously notice. That is the point. When a feature functions exactly as someone assumes it should, they proceed without giving it a second thought. That is the goal.

> "All those unseen details combine to produce something that's just stunning, like a thousand barely audible voices all singing in tune." - Paul Graham

Every decision below exists because the aggregate of invisible correctness creates interfaces people love without knowing why.

### Beauty is leverage

People select tools based on the overall experience, not just functionality. Good defaults and good animations are real differentiators. Beauty is underutilized in B2B software. Use it as leverage to stand out.

## Review Format (Required)

When reviewing UI code, you MUST use a markdown table with Before/After columns. Do NOT use a list with "Before:" and "After:" on separate lines. Always output an actual markdown table like this:

| Before | After | Why |
| --- | --- | --- |
| `transition: all 300ms` | `transition: transform 200ms var(--ease-out)` | Specify exact properties; avoid `all` |
| `transform: scale(0)` | `transform: scale(0.95); opacity: 0` | Nothing in the real world appears from nothing |
| `ease-in` on dropdown | `ease-out` with custom curve | `ease-in` feels sluggish; `ease-out` gives instant feedback |
| No `:active` state on button | `transform: scale(0.97)` on `:active` | Buttons must feel responsive to press |
| `transform-origin: center` on popover | `transform-origin: var(--transform-origin)` (Base UI) / `var(--radix-popover-content-transform-origin)` (Radix) | Popovers should scale from their trigger (not modals — modals stay centered) |

Wrong format (never do this):

```
Before: transition: all 300ms
After: transition: transform 200ms var(--ease-out)
────────────────────────────
Before: scale(0)
After: scale(0.95)
```

Correct format: A single markdown table with | Before | After | Why | columns, one row per issue found. The "Why" column briefly explains the reasoning. Include `file:line` when reviewing files.

## The Animation Decision Framework

Before writing any animation code, answer these questions in order:

### 1. Should this animate at all?

**Ask:** How often will users see this animation?

| Frequency                                                   | Decision                     |
| ----------------------------------------------------------- | ---------------------------- |
| 100+ times/day (keyboard shortcuts, command palette toggle) | No animation. Ever.          |
| Tens of times/day (hover effects, table rows, filters, list navigation) | Remove or drastically reduce |
| Occasional (modals, drawers, toasts)                        | Standard animation           |
| Rare/first-time (onboarding, feedback forms, celebrations)  | Can add delight              |

**Never animate keyboard-initiated actions.** These actions are repeated hundreds of times daily. Animation makes them feel slow, delayed, and disconnected from the user's actions.

Raycast has no open/close animation. That is the optimal experience for something used hundreds of times a day.

**Don't animate data.** Table sorting, filter changes, pagination and refreshed numbers should update instantly. Users compare values; motion makes that harder.

### 2. What is the purpose?

Every animation must have a clear answer to "why does this animate?"

Valid purposes:

- **Spatial consistency**: a toast enters and exits from the same direction, so the user knows where it went
- **State indication**: a morphing button shows the state change (e.g. "Save" → "Saved")
- **Explanation**: a marketing or onboarding animation that shows how a feature works
- **Feedback**: a button scales down on press, confirming the interface heard the user
- **Preventing jarring changes**: elements appearing or disappearing without transition feel broken

If the purpose is just "it looks cool" and the user will see it often, don't animate.

### 3. What easing should it use?

Is the element entering or exiting?
  Yes → ease-out (starts fast, feels responsive)
  No →
    Is it moving/morphing on screen?
      Yes → ease-in-out (natural acceleration/deceleration)
    Is it a hover/color change?
      Yes → ease
    Is it constant motion (marquee, progress bar)?
      Yes → linear
    Default → ease-out

**Critical: use custom easing curves.** The built-in CSS easings are too weak. They lack the punch that makes animations feel intentional.

```css
/* Strong ease-out for UI interactions */
--ease-out: cubic-bezier(0.23, 1, 0.32, 1);

/* Strong ease-in-out for on-screen movement */
--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);

/* Drawer / sheet curve */
--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);
```

In Tailwind, define these once as theme tokens and use them via `ease-[var(--ease-out)]` or a named utility; don't scatter raw `cubic-bezier()` values across components.

**Never use ease-in for UI animations.** It starts slow, which makes the interface feel sluggish and unresponsive. A dropdown with `ease-in` at 300ms _feels_ slower than `ease-out` at the same 300ms, because ease-in delays the initial movement — the exact moment the user is watching most closely.

**Easing curve resources:** Don't create curves from scratch. Use [easing.dev](https://easing.dev/) or [easings.co](https://easings.co/) to find stronger custom variants of standard easings.

### 4. How fast should it be?

| Element                  | Duration      |
| ------------------------ | ------------- |
| Button press feedback    | 100-160ms     |
| Tooltips, small popovers | 125-200ms     |
| Dropdowns, selects       | 150-250ms     |
| Modals, drawers          | 200-500ms     |
| Marketing/explanatory    | Can be longer |

**Rule: UI animations stay under 300ms. Modals, drawers, sheets, and toasts are the documented exceptions** (modals and drawers up to 500ms; toasts may use a slightly slower `ease`, see Cohesion). A 180ms dropdown feels more responsive than a 400ms one. A faster-spinning spinner makes the app feel like it loads faster, even when the load time is identical.

### Perceived performance

Speed in animation is not just about feeling snappy — it directly affects how users perceive your app's performance:

- A **fast-spinning spinner** makes loading feel faster (same load time, different perception)
- A **180ms select** animation feels more responsive than a **400ms** one
- **Instant tooltips** after the first one is open (skip delay + skip animation) make the whole toolbar feel faster

The perception of speed matters as much as actual speed. Easing amplifies this: `ease-out` at 200ms _feels_ faster than `ease-in` at 200ms because the user sees immediate movement.

## Spring Animations

Springs feel more natural than duration-based animations because they simulate real physics. They don't have fixed durations — they settle based on physical parameters.

### When to use springs

- Drag interactions (reordering columns, resizing panels, sliders)
- Elements that should feel "alive"
- Interactions that can be interrupted mid-animation
- Decorative mouse-tracking interactions

### Spring-based mouse interactions

Tying visual changes directly to mouse position feels artificial because it lacks motion. Use `useSpring` from Motion (formerly Framer Motion) to interpolate value changes with spring-like behavior instead of updating immediately.

```jsx
import { useSpring, useTransform } from 'motion/react';

// mouseX is a motion value (useMotionValue), updated on pointermove

// Without spring: feels artificial, instant
const rotation = useTransform(mouseX, (x) => x * 0.1);

// With spring: feels natural, has momentum
const springRotation = useSpring(rotation, {
  stiffness: 100,
  damping: 10,
});
```

This works because the animation is **decorative** — it doesn't serve a function. On a functional chart or a KPI in a dashboard, no animation is better. Know when decoration helps and when it hinders.

### Spring configuration

**Duration + bounce (recommended — easier to reason about):**

```js
{ type: "spring", duration: 0.5, bounce: 0.2 }
```

**Traditional physics (more control):**

```js
{ type: "spring", mass: 1, stiffness: 100, damping: 10 }
```

Keep bounce subtle (0.1-0.3) when used. Avoid bounce in core workflows; reserve it for playful, rare moments.

### Interruptibility advantage

Springs maintain velocity when interrupted — CSS animations and keyframes restart from zero. This makes springs ideal for interactions users might change mid-motion. When you click an expanded item and quickly press Escape, a spring-based animation smoothly reverses from its current position.

## Component Building Principles

### Buttons must feel responsive

Add `transform: scale(0.97)` on `:active`. This gives instant feedback, making the UI feel like it is truly listening to the user.

```css
.button {
  transition: transform 160ms var(--ease-out);
}

.button:active {
  transform: scale(0.97);
}
```

Tailwind: `transition-transform duration-150 ease-[var(--ease-out)] active:scale-[0.97]` (plain `ease-out` is Tailwind's weak built-in curve).

This applies to any pressable element. The scale should be subtle (0.95-0.98).

### Never animate from scale(0)

Nothing in the real world disappears and reappears completely. Elements animating from `scale(0)` look like they come out of nowhere.

Start from `scale(0.9)` or higher, combined with opacity. Even a barely-visible initial scale makes the entrance feel more natural, like a balloon that has a visible shape even when deflated.

```css
/* Bad */
.entering {
  transform: scale(0);
}

/* Good */
.entering {
  transform: scale(0.95);
  opacity: 0;
}
```

### Make popovers origin-aware

Popovers should scale in from their trigger, not from center. The default `transform-origin: center` is wrong for almost every popover. **Exception: modals.** Modals should keep `transform-origin: center` because they are not anchored to a specific trigger — they appear centered in the viewport.

Both primitive libraries expose the trigger-relative origin as a CSS variable.

**Base UI** uses one variable for every popup:

```css
.popover {
  transform-origin: var(--transform-origin);
}
```

**Radix** uses one variable per primitive:

```css
.popover-content {
  transform-origin: var(--radix-popover-content-transform-origin);
}
.dropdown-content {
  transform-origin: var(--radix-dropdown-menu-content-transform-origin);
}
.tooltip-content {
  transform-origin: var(--radix-tooltip-content-transform-origin);
}
```

Tailwind: `origin-[var(--transform-origin)]` (Base UI) or `origin-[var(--radix-popover-content-transform-origin)]` (Radix).

Whether the user notices the difference individually does not matter. In the aggregate, unseen details become visible. They compound.

### Tooltips: skip delay on subsequent hovers

Tooltips should delay before appearing to prevent accidental activation. But once one tooltip is open, hovering over adjacent tooltips should open them instantly with no animation. This feels faster without defeating the purpose of the initial delay.

**Base UI:** wrap a toolbar in one `Tooltip.Provider`; tooltips opened instantly get a `data-instant` attribute. Use `data-starting-style` / `data-ending-style` for the transition:

```css
.tooltip {
  transition: transform 125ms var(--ease-out), opacity 125ms var(--ease-out);
  transform-origin: var(--transform-origin);
}

.tooltip[data-starting-style],
.tooltip[data-ending-style] {
  opacity: 0;
  transform: scale(0.97);
}

/* Skip animation on subsequent tooltips */
.tooltip[data-instant] {
  transition-duration: 0ms;
}
```

**Radix:** wrap a toolbar in one `TooltipProvider` with `delayDuration` and `skipDelayDuration`; subsequent tooltips then open with `data-state="instant-open"`, which you can use to skip the animation:

```css
.tooltip-content {
  transform-origin: var(--radix-tooltip-content-transform-origin);
  animation: tooltip-in 125ms var(--ease-out);
}

/* Skip animation on subsequent tooltips */
.tooltip-content[data-state='instant-open'] {
  animation: none;
}

@keyframes tooltip-in {
  from {
    opacity: 0;
    transform: scale(0.97);
  }
}
```

### Use CSS transitions over keyframes for interruptible UI

CSS transitions can be interrupted and retargeted mid-animation. Keyframes restart from zero. For any interaction that can be triggered rapidly (adding toasts, toggling states), transitions produce smoother results.

```css
/* Interruptible - good for UI */
.toast {
  transition: transform 400ms ease;
}

/* Not interruptible - avoid for dynamic UI */
@keyframes slideIn {
  from {
    transform: translateY(100%);
  }
  to {
    transform: translateY(0);
  }
}
```

### Use blur to mask imperfect transitions

When a crossfade between two states feels off despite trying different easings and durations, add subtle `filter: blur(2px)` during the transition.

**Why blur works:** Without blur, you see two distinct objects during a crossfade — the old state and the new state overlapping. This looks unnatural. Blur bridges the visual gap by blending the two states together, tricking the eye into perceiving a single smooth transformation instead of two objects swapping.

Combine blur with scale-on-press (`scale(0.97)`) for a polished button state transition:

```css
.button {
  transition: transform 160ms var(--ease-out);
}

.button:active {
  transform: scale(0.97);
}

.button-content {
  transition: filter 200ms ease, opacity 200ms ease;
}

.button-content.transitioning {
  filter: blur(2px);
  opacity: 0.7;
}
```

Keep blur under 20px. Heavy blur is expensive to render.

### Animate enter states with @starting-style

The modern CSS way to animate element entry without JavaScript:

```css
.toast {
  opacity: 1;
  transform: translateY(0);
  transition: opacity 400ms ease, transform 400ms ease;

  @starting-style {
    opacity: 0;
    transform: translateY(100%);
  }
}
```

This replaces the common React pattern of using `useEffect` to set `mounted: true` after initial render. Use `@starting-style` when browser support allows; fall back to the `data-mounted` attribute pattern otherwise.

```jsx
// Legacy pattern (still works everywhere)
useEffect(() => {
  setMounted(true);
}, []);
// <div data-mounted={mounted}>
```

## CSS Transform Mastery

### translateY with percentages

Percentage values in `translate()` are relative to the element's own size. Use `translateY(100%)` to move an element by its own height, regardless of actual dimensions. This is the standard way to hide toasts and drawers before animating them in.

```css
/* Works regardless of drawer height */
.drawer-hidden {
  transform: translateY(100%);
}

/* Works regardless of toast height */
.toast-enter {
  transform: translateY(-100%);
}
```

Prefer percentages over hardcoded pixel values. They are less error-prone and adapt to content.

### scale() scales children too

Unlike `width`/`height`, `scale()` also scales an element's children. When scaling a button on press, the font size, icons, and content scale proportionally. This is a feature, not a bug.

### 3D transforms

Marketing pages and rare moments only, never core app screens. For the technique, load [TECHNIQUES.md](TECHNIQUES.md).

### transform-origin

Every element has an anchor point from which transforms execute. The default is center. Set it to match where the trigger lives for origin-aware interactions.

## clip-path for Animation

`clip-path: inset()` covers reveals, tab color transitions, hold-to-delete (an alternative to a confirm dialog for destructive actions) and comparison sliders. When you need one of these, load [TECHNIQUES.md](TECHNIQUES.md).

## Drag Interactions

For column resizing, panel splitters, sliders and drag-to-reorder:

- **Pointer capture.** Once dragging starts, call `element.setPointerCapture(e.pointerId)` so the drag continues even if the pointer leaves the element bounds.
- **Friction instead of hard stops.** When the user drags past a boundary (e.g. a panel at its minimum width), let it move a little with increasing resistance instead of stopping dead. Things in real life slow down before they stop.

## Performance Rules

### Only animate transform and opacity

These properties skip layout and paint, running on the GPU. Animating `padding`, `margin`, `height`, or `width` triggers all three rendering steps. This matters even more in data-dense screens, where a large table re-laying out on every frame will drop frames.

### CSS variables are inheritable

Changing a CSS variable on a parent recalculates styles for all children. In a container with many items (e.g. a table with hundreds of rows), updating `--drag-offset` on the container causes expensive style recalculation. Update `transform` directly on the element instead.

```js
// Bad: triggers recalc on all children
element.style.setProperty('--drag-offset', `${distance}px`);

// Good: only affects this element
element.style.transform = `translateX(${distance}px)`;
```

### Motion hardware acceleration caveat

From `motion` 14.2, Motion's shorthand properties (`x`, `y`, `scale`, `rotate`) are hardware-accelerated on HTML elements. Before 14.2 they use `requestAnimationFrame` on the main thread, so on those versions use the full `transform` string for hardware acceleration:

```jsx
// motion 14.2+: hardware accelerated. Before 14.2: main thread, drops frames under load
<motion.div animate={{ x: 100 }} />

// Hardware accelerated in every version (stays smooth even when main thread is busy)
<motion.div animate={{ transform: "translateX(100px)" }} />
```

Some Motion animations still run on the main thread in every version: layout animations (`layout`, `layoutId`), animations with `onUpdate` or `transformTemplate`, inertia (drag momentum), and values driven every frame by a motion value (drag, `useTransform`).

This matters when the browser is simultaneously loading content, running scripts, or painting — which in a dashboard is most of the time. A tab indicator built with shared layout animations will drop frames while the next page loads data; a CSS transition on `transform`/`opacity` will not.

### CSS animations beat JS under load

CSS animations of `transform` and `opacity` run on the compositor, off the main thread. When the browser is busy loading a new page or rendering a big table, animations that run on `requestAnimationFrame` (including Motion layout animations) drop frames. CSS animations remain smooth. Use CSS for predetermined animations; JS for dynamic, interruptible ones.

### Use WAAPI for programmatic CSS animations

The Web Animations API gives you JavaScript control with CSS performance. Hardware-accelerated, interruptible, and no library needed.

```js
element.animate([{ clipPath: 'inset(0 0 100% 0)' }, { clipPath: 'inset(0 0 0 0)' }], {
  duration: 1000,
  fill: 'forwards',
  easing: 'cubic-bezier(0.77, 0, 0.175, 1)',
});
```

## Accessibility

### prefers-reduced-motion

Animations can cause motion sickness. Reduced motion means fewer and gentler animations, not zero. Keep opacity and color transitions that aid comprehension. Remove movement and position animations.

```css
@media (prefers-reduced-motion: reduce) {
  .element {
    animation: fade 0.2s ease;
    /* No transform-based motion */
  }
}

@keyframes fade {
  from {
    opacity: 0;
  }
}
```

Tailwind: `motion-safe:` / `motion-reduce:` variants.

```jsx
const shouldReduceMotion = useReducedMotion();
const closedX = shouldReduceMotion ? 0 : '-100%';
```

## Building Loved Components

These principles apply to any shared component in the project's component library (tables, filters, toasts, date pickers, ...):

1. **Developer experience is key.** Minimal setup. Mount a provider once, call a function from anywhere. The less friction to adopt, the more consistently the team will use it instead of building one-offs.

2. **Good defaults matter more than options.** Ship it right out of the box. Most call sites never customize. The default easing, timing, and visual design should be excellent.

3. **Handle edge cases invisibly.** Pause toast timers when the tab is hidden. Fill gaps between stacked elements with pseudo-elements to maintain hover state. Capture pointer events during drag. Users never notice these, and that is exactly right.

4. **Use transitions, not keyframes, for dynamic UI.** Toasts are added rapidly. Keyframes restart from zero on interruption. Transitions retarget smoothly.

5. **Document with live examples.** Let people play with the component and see ready-to-use code before they use it.

### Cohesion matters

Motion feels satisfying when the whole experience is cohesive: easing and duration fit the component, the component fits the page, the page fits the product. A slightly slower `ease` can feel elegant on a toast; a dropdown in a filter bar should be crisp.

Match the motion to the mood. A playful component can be bouncier. Dashboards should be crisp and fast.

### The opacity + height combination

When items enter and exit a list, the opacity change must work well with the height animation. This is often trial and error. There is no formula — you adjust until it feels right.

### Review your work the next day

Review animations with fresh eyes. You notice imperfections the next day that you missed during development. Play animations in slow motion or frame by frame to spot timing issues that are invisible at full speed.

### Asymmetric enter/exit timing

Pressing should be slow when it needs to be deliberate (hold-to-delete: 2s linear), but release should always be snappy (200ms ease-out). This pattern applies broadly: slow where the user is deciding, fast where the system is responding.

```css
/* Release: fast */
.overlay {
  transition: clip-path 200ms var(--ease-out);
}

/* Press: slow and deliberate */
.button:active .overlay {
  transition: clip-path 2s linear;
}
```

## Stagger Animations

When multiple elements enter together, stagger their appearance. Each element animates in with a small delay after the previous one. This creates a cascading effect that feels more natural than everything appearing at once.

```css
.item {
  opacity: 0;
  transform: translateY(8px);
  animation: fadeIn 300ms var(--ease-out) forwards;
}

.item:nth-child(1) {
  animation-delay: 0ms;
}
.item:nth-child(2) {
  animation-delay: 50ms;
}
.item:nth-child(3) {
  animation-delay: 90ms;
}
.item:nth-child(4) {
  animation-delay: 120ms;
}

@keyframes fadeIn {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

Keep stagger delays short (30-80ms between items) and non-uniform, tapering as the group fills in; one entrance per container. Long delays make the interface feel slow. Stagger is decorative — never block interaction while stagger animations are playing, and never stagger table rows or data that users want to read immediately.

## Debugging Animations

When an animation feels off and the cause isn't obvious, or before shipping motion on a data-heavy screen, load [TECHNIQUES.md](TECHNIQUES.md) for slow-motion, frame-by-frame and under-load testing.

## Review Checklist

When reviewing UI code, check for:

| Issue                                      | Fix                                                              |
| ------------------------------------------ | ---------------------------------------------------------------- |
| `transition: all` / Tailwind `transition-all` | Specify exact properties: `transition: transform 200ms var(--ease-out)` |
| `scale(0)` entry animation                 | Start from `scale(0.95)` with `opacity: 0`                       |
| `ease-in` on UI element                    | Switch to `ease-out` or custom curve                             |
| `transform-origin: center` on popover      | Use `var(--transform-origin)` (Base UI) or `--radix-*-content-transform-origin` (Radix) (modals are exempt — keep centered) |
| Animation on keyboard action               | Remove animation entirely                                        |
| Animated table/data updates                | Update instantly                                                 |
| Duration > 300ms on UI element (not a modal, drawer, sheet, or toast) | Reduce to 150-250ms                              |
| Keyframes on rapidly-triggered element     | Use CSS transitions for interruptibility                         |
| Motion `x`/`y` props under load (pre-14.2) | Upgrade to 14.2+, or use `transform: "translateX()"`             |
| Same enter/exit transition speed           | Make exit faster than enter (e.g., enter 250ms, exit 200ms)      |
| Non-data elements all appear at once (menu items, onboarding steps; never table rows, KPIs, chart data) | Add stagger delay (30-80ms between items, non-uniform) |
| No reduced-motion handling                 | Add `motion-reduce:` / `prefers-reduced-motion` fallback         |
