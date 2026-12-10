# Experiment walkthrough: Mind of Shantanu Studio

## Creative problem

Visual essays and narrated short-form stories require repeated decisions about timing, composition, typography, transitions and audio. This studio explores whether reusable browser-based renderers can separate story content from the visual treatment.

## Design decisions

| Decision | Rationale |
| --- | --- |
| JSON scene definitions | Let narrative and timing evolve without rewriting the renderer for every episode. |
| Browser-based rendering | Enable rapid previews and visual iteration with standard web technologies. |
| Optional device speech synthesis and imported narration | Experiment with voice and timing while retaining a local production path. |
| Standalone visual studies | Test new visual techniques independently of the existing episode renderer. |

## Explore the source

- [Human in the Loop renderer](../index.html)
- [Episode manifest](../episodes/manifest.json)
- [Optical Study 01](../visual-essays/optical-study-01.html)
- [Identity film, fourth iteration](../visual-essays/identity-film-v4.html)
- [Iteration history and verification notes](../CHANGELOG.md)

## What the experiment demonstrates

A reusable approach to visual storytelling, iterative interaction design, structured content, browser audio and procedural Canvas animation. The changelog records distinct experiments and the limitations encountered while evolving them.

## Evidence and limits

This is an experimental creative production tool. The documented syntax and mocked rendering checks are not equivalent to verified playback on all devices or reliable video export. No audience or commercial outcomes are claimed. Personal drafts and private research should be reviewed separately before publication.

## Architecture

```mermaid
flowchart TD
  MAN["Episode manifest"] --> JSON["JSON scene definitions"]
  JSON --> UI["Browser scene renderer"]
  UI --> AUDIO["Speech synthesis or imported audio"]
  UI --> FRAME["Canvas and typography"]
```

Local imports provide a separate route for testing material without committing it. A local import does not establish publication rights for that material.

## Contribution and AI assistance

Shantanu Srivastava's independent creative technology experiment, developed using AI-assisted tools. The case study focuses on translating an idea into a reusable production workflow and iterating on pacing, composition and narration.

## Demonstration protocol

Serve the root over HTTP, open the renderer, select a bundled episode and test play, pause and replay. Separately test one visual essay and imported synthetic narration. Request microphone access only when needed and never record another person without consent.

Capture screenshots and a short recording only after browser playback is checked. Real-device playback, caption synchronisation, accessibility, performance and video export remain verification priorities. No new browser tests were possible in this review.
