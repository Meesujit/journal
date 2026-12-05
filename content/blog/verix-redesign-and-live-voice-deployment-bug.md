---
title: "Redesigning Verix Around a Real Figma File, Then Finding the Bug That Was Silently Breaking Voice"
date: "2026-12-05"
excerpt: "A full visual rebuild of Verix off a new Figma file — a central animated orb, a from-scratch wave-mesh component, a scroll-aware nav, three dedicated workspaces — followed by a LiveKit deployment bug that let the live voice demo 'start fine' every time while quietly never actually connecting."
---

# Redesigning Verix Around a Real Figma File, Then Finding the Bug That Was Silently Breaking Voice

Verix is a portfolio piece I'm building for a Frontend Developer application to **Synthio Labs** — a grounded drug-information agent that has to call the real [openFDA Drug Label API](https://open.fda.gov/apis/drug/label/) before it's allowed to answer anything. This session was two very different kinds of work back to back: a full visual redesign off a new Figma file, and then a deployment bug in the live voice demo that was the quiet, dangerous kind — it never threw an error on startup, it just silently never worked.

![Verix's redesigned hero: a central animated orb flanked by Talk and Ask panels](/blog/verix/redesign-hero.jpg)

---

## A full redesign, not a touch-up

The previous version of Verix was one long scrolling page — hero, architecture diagram, demo, stack. The new Figma file called for something structurally different: a hero built around a single focal object, and each mode promoted to its own real page instead of a shared scroll.

What actually changed:

- **A central animated orb**, flanked by two symmetric panels — "Talk to Verix" and "Ask a question" — connected to it by dashed tether lines instead of sitting in a generic grid.
- **`/ask`, `/talk`, and `/label-explorer`** became dedicated routes with their own workspace layouts, instead of three sections of one long page.
- **A from-scratch animated wave-mesh component** (`wave-mesh.tsx`) replacing a static background image, used both as the orb's internal texture and the page's ambient background.
- **A nav that's a plain bar at the top of the page and becomes a floating rounded capsule once you scroll**, rather than always looking the same.

None of this was "restyle the same divs" — the architecture and stack sections got deleted outright, not hidden, and the old single-scroll composition is just gone.

---

## Building water out of sine waves

The wave-mesh started as the obvious approach: draw a periodic SVG pattern, animate it with `transform: translateX`, done. It looked fine in a static screenshot and wrong the moment it moved — every strand shared one transform, so the whole thing read as **one rigid pattern sliding sideways**, not water.

The fix was to stop treating it as a texture and actually simulate it: each strand gets its own phase, advanced continuously over real time, mutating the SVG path's `d` attribute directly via `requestAnimationFrame` rather than going through React state:

```typescript
function samplePath(strand: Strand, width: number, height: number, t: number) {
  const points: [number, number][] = [];
  for (let s = 0; s <= STEPS; s++) {
    const x = (s / STEPS) * width;
    const xNorm = (x / width) * Math.PI * 2;
    const y =
      height / 2 +
      strand.centerOffset +
      Math.sin(xNorm * strand.frequency + strand.phase + strand.speedRadPerSec * t) * strand.amp +
      Math.sin(xNorm * strand.frequency2 + strand.phase2 - strand.speed2RadPerSec * t) * strand.amp2;
    points.push([x, y]);
  }
  return smoothPath(points);
}
```

Two sine waves per strand, different frequency, amplitude, and **opposite travel direction**, is what actually breaks the "one rigid shape" look — a single pure sine just slides, but two interfering frequencies moving against each other is a cheap, convincing approximation of a real water surface, without needing WebGL. A Catmull-Rom-to-Bezier conversion smooths the sampled points into one path string so it doesn't look like a faceted polyline at 40 samples.

There's a Tailwind v4 gotcha baked into this file as a comment, because I've now hit it twice on this project: **any custom `@keyframes` block gets silently pruned from the shipped CSS if no scanned class name references it** — an inline `style={{ animation: "..." }}` string is invisible to that scanner. The sway animation on the wave-mesh's outer wrapper is driven through a real `.wave-mesh-sway-slow` utility class for exactly that reason, never an inline animation string.

---

## A bug that only showed up live, not in the diff

Here's the one I actually want to write about. Partway through the session, I added a convenience script — `npm run dev:all` — to start the Next.js app and the Python LiveKit agent worker together instead of juggling two terminals. The agent came up clean: registered worker, no errors, listening on its port. I called it done.

It wasn't done. The next time the live voice demo was tested for real, every single call failed the same way: the browser connected to the LiveKit room in about 550ms, the mic published fine, and then — nothing. Ten seconds later, two console errors:

```
preconnect buffer timed out, stopping recording automatically
error sending preconnect buffer
```

The room connection itself was healthy. `webrtc stats` showed the publisher side fully connected — ICE, DTLS, round-trip time all normal — but `subscriber: undefined`, meaning there was nothing to subscribe to. No agent had ever joined the room to talk back.

The actual cause was one CLI flag. `lk agent dev --help` explains it plainly once you go looking:

> `--deployment NAME` — Deployment NAME to register the agent under. **Defaults to a random `dev-` ID so dev traffic is isolated from production**; pass `production` to explicitly serve production traffic.

Verix's token route uses **named agent dispatch**, which targets production:

```typescript
token.roomConfig = new RoomConfiguration({
  agents: [new RoomAgentDispatch({ agentName: "verix" })],
});
```

Running the worker with plain `lk agent dev` — which is exactly what I'd simplified the convenience script down to — registers it under an isolated `dev-xxxxx` deployment that **never receives that dispatch**. The room still connects instantly, because connecting to a room and getting an agent dispatched into it are two separate things; only the second one was silently broken. "Starts without error" and "actually joins a call" turned out to be two different claims, and I'd only verified the first one.

The fix was putting the flag back:

```bash
lk agent dev --deployment production --yes
```

verified by actually placing a call afterward — state went straight to `SPEAKING`, with a real spoken reply in the transcript, instead of timing out. I added a one-line comment in both the README and the npm script explaining *why* the flag matters, specifically so a future "simplification" doesn't quietly delete it again.

---

## A quieter one: React Strict Mode and an AudioContext

Smaller, but worth naming: ending a call sometimes logged `InvalidStateError: Cannot close a closed AudioContext`. Not a real bug for users — React's dev-only Strict Mode intentionally mounts a component, tears down every effect once to check for cleanup bugs, then mounts it again, all on the *same* fiber. Refs survive that synthetic cycle, so if the `AudioContext` already existed by the time the synthetic cleanup ran, it got closed there, and the *real* unmount on call-end tried to close the same context a second time.

```typescript
if (audioCtxRef.current && audioCtxRef.current.state !== "closed") {
  void audioCtxRef.current.close();
}
audioCtxRef.current = null;
```

Checking `state` and nulling the ref makes the teardown idempotent, so a repeat invocation is a safe no-op instead of a thrown error.

---

## What's left

- No dedicated mobile-viewport pass yet against the Figma file's mobile screen, beyond what Tailwind's responsive utilities give for free.
- The text demo's model-judged `safetyFlag` still occasionally comes back `"none"` for a boxed-warning question even though the citation clearly surfaces it — an open question of whether the system prompt should force that up, carried over from the previous session.
- Neither agent has been deployed to a public URL or load-tested yet; everything above was verified locally.

The redesign is the part that's visible in a screenshot. The deployment flag is the part that isn't — and it's the one that would have quietly made the entire live-voice demo look broken to anyone trying it, for a reason that had nothing to do with the code the demo actually runs.
