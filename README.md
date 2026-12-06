## 2.0 consolidation — phase 1
Shared `studio.css` for academic, arcade and woodwork; responsive controls and focus styles. Woodwork guards overlapping strikes and consumes coalesced sanding pointer events. Inline JS syntax checked for all four current pages. Pending: licensed recorded audio, browser/device acceptance, material physics and classic page audit. No new rooms during consolidation.

## Alpha.9.1–9.2 foundation
Woodwork: downward gesture velocity controls peg insertion, increasing depth reduces travel, tap/button alternatives remain. Optional sample engine `wood-audio.js` supports decoded recording banks, randomized pitch, gain and stereo position. Recording bank intentionally empty pending licensed assets; synthesized fallback remains active. Syntax checked only; browser and listening tests pending.

## Alpha.8.0 / Woodwork alpha.7.2
Grouped responsive homepage navigation, consolidated studio links, muted charcoal palette, paper gesture guard. Woodwork adds progressive local sanding, optional friction audio and brief peg impact feedback. Syntax checked; browser and deployment testing pending. Sanding is a 2D approximation; no force simulation or open world yet.

## Woodwork — alpha.7.1 refinement
Removed shape-fitting from the public interface per user feedback; peg tapping is now the sole accessible woodwork activity. Added shaded wood grain and cylindrical peg rendering. Legacy fitting code remains inactive. JavaScript syntax checked; browser and audio verification pending.

## Woodwork — alpha.7.0 expansion
Standalone `woodwork.html`: four rotatable wooden shapes with proximity snapping, four incremental pegs, procedural wood sounds (off by default), touch and keyboard alternatives. JavaScript syntax checked; browser, audio and deployment verification pending. No rigid-body simulation yet. Future 3D sandbox is experimental, not AAA scope.

## Academic Chaos — alpha.6.0 expansion
Standalone `academic.html`: custom local-only labels, gesture-based report tearing, approximate exam crumpling, task removal and swipe-away notifications, optional synthesized paper ASMR and keyboard-accessible alternative buttons. Browser testing pending. No real tasks or messages are modified.

## Pixel Arcade — alpha.5.0 expansion
Standalone `arcade.html`: pixel straw dummy, continuous gesture-based cell removal, bounded particles, optional synthesized arcade audio, effect intensity, keyboard and reduced-motion controls. Main experience remains alpha.4.3.1. Browser and audio testing pending; no anatomical gore or clinical claims.

# Let It Out — 給自己一點空間

Current version: 2.0.0-alpha.4.3.1

Psychology-informed recreational interaction prototype; not a clinical intervention.

## Modes
- Squeeze: pointer-driven elastic deformation with damped spring recovery.
- Flow: freeform sand-like line drawing with bounded stroke history.
- Still: optional 4-second inhale / 6-second exhale visual rhythm; pause anytime.
- Classic: original v1.4.0 straw doll preserved at `classic.html`.

- Slice: straight gesture chord clips a convex polygon into two pieces.
- Break: location-based crack marks and five-hit radial fragment prototype.
- Slice and Break currently require pointer input; keyboard parity and animated fragment physics pending.

- Release: optional private note, directional drag or accessible buttons to tear, crumple or fade; clears text after the effect or on mode exit. CSS prototype, not paper physics.

- Alpha.4.1: fragment gravity, damped motion, boundary bounce, gradient shading and optional synthesized slice/break audio. No inter-fragment collisions; reset restores a complete object. Browser tests pending.

- Alpha.4.2: 80 coupled radial springs, localized deformation and gel/slow-rebound foam presets. Approximate contour simulation, not a volumetric soft-body solver; device testing pending.

- Alpha.4.3: sand texture, gesture-triggered fading water rings and optional soft/odd synthesized ASMR timbres. No actual fluid or granular physics; audio and device tests pending.

- Alpha.4.3.1: repeated slicing of existing fragments in current screen coordinates, finite gesture intersection, minimum fragment area and conservative fragment budget. Browser validation pending.

## Design principles
Autonomy, noncompetitive exploration, optional relaxation, no accounts or persisted emotional ratings. Optional before/after self-ratings are not a validated clinical measure.

## Technical approach
Native Canvas, Pointer Events, ResizeObserver and requestAnimationFrame. No dependencies or backend for this alpha. Vite, Vitest and physics libraries are deferred pending prototype feedback.

## Verification
Remote commits confirmed; browser, accessibility, device and deployment tests pending. No efficacy claims.

## Roadmap
Alpha.2: Slice and Break; Alpha.3: Release and usability refinement; Beta: automated tests and user feedback.

## Previous version documentation
# straw-doll
A playful interactive space to let out emotions and unwind.


# 今天不想忍了。 | Let It Out

Version: v1.4.0

A small, fictional straw-doll interaction game. No accounts, backend, analytics, or stored notes.

## Features
- Click or swipe to interact with the doll; slash, hammer and punch modes.
- Optional synthesized audio and vibration; browser support varies.
- Ten-hit burst, session counter, reset, temporary note and rest mode.
- Four wear stages, straw particles, hit zones and automatic recovery after 2.2 seconds of inactivity.
- Optional fullscreen and reduced-motion CSS.

- Responsive touch controls, tool-specific cursors and impact animations.
- Optional synthesized ambient noise; ambient audio and burst stop when the tab is hidden.

- Temporary combo display, arena feedback, pointer capture cleanup and decorative particle accessibility improvements.

## Run
Open `index.html` in a modern browser, or enable GitHub Pages from `main` / root.

## Verification
Remote source updated. Manual browser, mobile, accessibility and deployment checks are pending. Wear and particles are visual effects, not a physics simulation.
