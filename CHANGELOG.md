# Mind of Shantanu Studio

## v0.9 · 2026-11-29

Initial hosted baseline for Human in the Loop. Imported the approved v0.9 frontend: gold/sage dimensional orb, unified sans-serif typography, microphone-responsive invocation with manual fallback, thinking scene, narrated answer and final revelation.

The bundled episode and narrator audition text are neutral demonstrations. Real episodes are imported locally using **Load episode**, and prerecorded narration can be imported via **Narrator**. No private Atlas content, unpublished episode scripts, credentials, or API keys belong in this public repository.

GitHub Pages setup: Settings → Pages → Deploy from a branch → main → / (root). The main entry point is `index.html`.

## 2026-12-01 · Episode 02 typography refinement

Added opt-in `presentation: "balanced"` to align answer, reveal and follow-up headline sizes, with punch scenes only modestly larger and heavier. Added scene-level `unquoted: true` to suppress decorative reveal quotation marks. Episode 02 opts in; Episode 01 retains its original appearance. Narration, genuine attributed quotations, scene durations and orb animations are unchanged. Device playback remains to be checked.

## 2026-12-01 · Selective closing emphasis

Added optional `emphasis` for a literal word in follow-up scene titles, rendered with gold color and bold weight at the existing font size. Episode 02 highlights NOT and holds the last scene for 0.8 seconds after narration before blackout. Earlier episode styling and narration are unchanged.

## 2026-12-01 · Gradual ending

Optional `fade: true` on blackout scenes enables an 800 ms black overlay fade while preserving the preceding scene beneath it. Episode 02 uses a 1.8-second blackout scene (0.8-second fade and 1-second fully black hold); its preceding 0.8-second post-narration hold is unchanged. Existing episodes without this flag retain their original transitions.

## 2026-12-06 · Who Am I? and optional answer illustration

Added episode 004 with the locked solo narration and one constellation ship illustration reused across the three paradox beats. An optional `illustrations` map and answer-scene `illustration` reference replace the orb with an embedded image in its existing vertical slot; existing episodes retain their original markup and timing. The new episode uses a one-second thinking scene, balanced presentation and gradual ending. Murphy's Law remains unchanged. Device playback and Pages deployment require verification.

## 2026-12-06 · Direct-question grammar and vocal gaps

Corrected the three time-related questions in Who Am I? as approved by the founder. Added opt-in narration parts with a 0.5-second gap for local speech synthesis. The screen remains unchanged during the gaps; existing post-scene holds and other episodes are untouched. Imported audio clips retain their own timing.

## 2026-12-06 · Scene-level narrator speed

Added an optional `rateMultiplier` to local speech synthesis. Who Am I? uses 0.72 on “When?” only; the selected narrator and pitch are preserved. Corrected the ship question transition as approved. Imported audio clips retain their own timing. Device playback remains to be checked.


## 2026-12-06 · Optical Study 01

Added a standalone 15-second, silent 9:16 Canvas cinematic visual-essay proof of concept at `visual-essays/optical-study-01.html`. Continuous particle flow, selective deflection, gradual lens deformation and accumulating light structures. Generic artwork only; no unpublished essay or narration. Play, replay, seek and cinema view. HITL entry point, episodes and renderer untouched. JavaScript syntax and mocked render smoke test passed; real browser/device appearance and MP4 export remain unverified.


## 2026-12-06 · Visual Essay Studio first cut

New standalone `visual-essays/identity-film.html` renderer, with twelve continuous visual beats, optical glass/particles, original geometric pictograms, evolving compositions, local English speech synthesis, exact text overlay, cinema view and beat preview. Generic demonstration copy is stored in the public renderer; custom draft text is supplied through the local URL fragment and never fetched by the renderer. HITL and Optical Study 01 remain unchanged. Syntax and mocked render checks passed at all beat boundaries; real mobile playback, speech quality and video export remain unverified.


## 2026-12-06 · Visual Essay second cut: continuous abstract choreography

Founder requested more dynamic composition, a moderately faster and more fluid visual rhythm, and abstract rather than human imagery. Replaced fixed top-art/bottom-text layout with beat-specific caption anchors, shared morphing optical geometry, shifting camera scale/position/axis, rotating constellations, converging trajectories, evolving layered membranes, refraction, background waves, and a closing feedback orbit. Removed human silhouettes and pictograms. Ambient motion runs at 1.55× the former time scale, independent of narration; caption holds, exact local draft text, voice engine, text toggle and 9:16 canvas are unchanged. Script and mocked render checks passed across 72 sampled frames. Browser/device appearance and actual frame rate remain unverified; no MP4 export or publication. HITL and Optical Study remain untouched.


## 2026-12-06 · Visual Essay third cut: through the lens

Inspired by the founder's supplied reference: travel between scales, an organic environment, sparse text-led moments, expressive serif typography. Added depth-projected strands, moving membrane contours, foreground parallax, material grain, beat-specific dolly movement, and subdued opening/closing visuals. Gold italic emphasis and short, exact-copy phrases use device speech boundary events where available, with estimated timing otherwise. Retained the existing full narration, text toggle, voice selection, 9:16 format, optical palette and local-only draft fragment. Generic public copy only. Syntax and mocked rendering passed for 72 frames; complete draft text and passage concatenation checked. Device playback, caption timing, actual frame rate and MP4 export still need verification. HITL and Optical Study unchanged.


## 2026-12-06 · Visual Essay fourth cut: minimalist animated artwork

Separate `visual-essays/identity-film-v4.html` renderer with 10 story beats, stronger ivory/gold type, contrasting teal/coral/amber fields, animated abstract shapes, an embedded WebP crop of the generated minimal orb illustration, and moving light overlays. Local-only draft via URL fragment; generic demo on public page. Preserves cut 3 and HITL. Syntax and mock render checks (60 frames) and exact-copy segment verification passed. Device narration, live appearance and MP4 export remain unverified.
