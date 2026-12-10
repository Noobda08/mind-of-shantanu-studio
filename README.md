# Mind of Shantanu Studio

[Project walkthrough and portfolio overview](docs/portfolio-overview.md)

**A browser-based creative production lab for philosophical visual essays and narrated short-form storytelling.**

## The idea

Explore how abstract ideas can be translated into visual rhythm, typography, motion and sound through a reusable production system rather than manually assembling every scene.

## What is inside

- **Human in the Loop:** a scene-based renderer for conversational, narrated episodes, with an animated orb, timed transitions, device speech synthesis and imported narration support.
- **Visual essays:** experimental 9:16 cinematic renderers using Canvas, procedural geometry, particles and animated typography.
- **Episode definitions:** structured JSON files describing scene content and presentation.
- **Iteration history:** design changes, technical decisions and verification limits in the [changelog](CHANGELOG.md).

## Explore

| Experiment | Source |
| --- | --- |
| Human in the Loop | [index.html](index.html) |
| Optical Study 01 | [visual-essays/optical-study-01.html](visual-essays/optical-study-01.html) |
| Identity Film | [visual-essays/identity-film.html](visual-essays/identity-film.html) |
| Identity Film, iteration 4 | [visual-essays/identity-film-v4.html](visual-essays/identity-film-v4.html) |
| Episode manifest | [episodes/manifest.json](episodes/manifest.json) |

## Technical approach

HTML, CSS, JavaScript, Canvas, browser audio and speech APIs. Scene definitions separate narrative content from presentation, making it possible to iterate on visual treatments and timing without rebuilding the entire experience.

To explore locally, serve the repository root with a static HTTP server and open `index.html`. Individual visual essays have separate entry points.

## Project status

An evolving independent creative technology experiment. The changelog documents the tested behavior and remaining limitations; real-device playback and video export have not been fully verified. Private research, unpublished personal material and credentials are not intended for public distribution.

## Local preview

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

From the repository root, open http://127.0.0.1:8000/. Serving over HTTP allows the renderer to load its episode JSON. The visual essays have their own paths under /visual-essays/. Stop the server after use.

GitHub Pages is configured for this repository and a successful deployment is recorded. Browser playback, microphone permissions, imported narration, export and mobile behaviour still require direct testing; a successful deployment is not an end-to-end demonstration result.

## Development and rights

An independent creative product experiment by Shantanu Srivastava, developed with AI assistance. The project documents narrative structure, interaction decisions, visual iteration and reusable rendering concepts.

No project software licence has been selected. Review narration, quotations, illustrations, fonts and other third-party assets separately before redistribution. Only approved public content belongs here; keep personal working notes in the private archive.
