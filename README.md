# OpenSkydive Agent

**The fast action layer: see the screen, click, type, recover.**

> **Not affiliated with OpenAI.** This is an independent, community open-source project inspired by the
> public demo of OpenAI's Skydive (livestream "Use your computer at the speed of thought", December 2026).
> "Skydive" is used here only to describe what this project aims to be an open alternative to.

**Status: planning.** This repo holds the plan only; no code yet. Star or watch it to follow along.

## What it is
The action layer of [OpenSkydive](https://github.com/themanojdesai/openskydive): it turns a model's intent
("click Send", "type this", "drag here") into real mouse and keyboard events, as fast as possible.

## Planned features
- **Accessibility first:** find buttons, fields and menus by name through the OS accessibility tree, with no
  screenshot round-trip.
- **Visual grounding fallback:** a small vision model to locate elements when the tree has nothing useful
  (canvases, games, video players).
- **Streaming actions:** execute actions as the model streams them; re-check the screen after each one.
- **Self-correction:** compare the expected vs actual screen and retry when a click misses.
- **Safety rules:** a policy layer that holds send / delete / purchase / post for confirmation.
- **Learn new apps:** read the visible UI or the app's manual and try things in a safe way.

## Interfaces
- A small, model-agnostic action schema (click, type, key, scroll, drag, draw, wait, confirm).
- Usable on its own as a library by any agent framework.

## Roadmap
- [ ] macOS input + accessibility tree
- [ ] Action schema v0
- [ ] Visual grounding fallback
- [ ] Miss detection and retry
- [ ] Windows / Linux backends

## The project family
| Repo | Role |
|---|---|
| [openskydive](https://github.com/themanojdesai/openskydive) | Core engine: the live see-hear-think-act loop |
| [openskydive-desktop](https://github.com/themanojdesai/openskydive-desktop) | Desktop app (macOS first, then Windows/Linux) |
| [openskydive-agent](https://github.com/themanojdesai/openskydive-agent) | Action layer: mouse, keyboard, accessibility, screen grounding |
| [openskydive-voice](https://github.com/themanojdesai/openskydive-voice) | Real-time voice: streaming speech in and out, turn-taking |
| [openskydive-web](https://github.com/themanojdesai/openskydive-web) | Website, docs and demos |
| [freedive](https://github.com/themanojdesai/freedive) | Fully local, offline edition (open-weight models only) |
| [skydive](https://github.com/themanojdesai/skydive) · [open-skydive](https://github.com/themanojdesai/open-skydive) · [skydive-oss](https://github.com/themanojdesai/skydive-oss) | Pointers to the main repo |

## License
Planned: MIT.
