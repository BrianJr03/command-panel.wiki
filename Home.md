# Creating Themes ("Looks") with an AI Agent

Command Panel ships a **Look** system that re-skins the whole overlay — cards, tiles, gauges, sliders, nav bar, backdrop and fonts — live. This wiki shows how to add a new Look, ideally by handing the work to an AI coding agent (Claude Code, Cursor, etc.). It's written so you can paste a prompt, point the agent at a template, and iterate from screenshots.

> **One Look themes both surfaces.** The companion settings app reuses the same Look system via the companion's **Appearance → "Companion follows overlay look"** switch (off = the companion's default style). You do **not** write a separate theme for the companion — a single new Look restyles both the overlay and, when that switch is on, the companion.

## Contents

1. **[[The Look Model|The-Look-Model]]** — how a Look is built, the two levels of effort, and the in-app Theme Studio.
2. **[[Quick Start: Level 1|Quick-Start-Level-1]]** — add a remix-only Look (no renderer code), plus Level 2 extras.
3. **[[Driving an Agent|Driving-an-Agent]]** — the prompt and the screenshot workflow.
4. **[[Gotchas|Gotchas]]** — where themes break: palettes, fonts, layout, and licensing.
5. **[[Verification Checklist|Verification-Checklist]]** — what to check before opening a PR.

---

*This wiki is generated from [`GUIDELINE.md`](https://github.com/BrianJr03/command-panel/blob/main/GUIDELINE.md) in the repository — edit that file and regenerate, or edit the wiki pages directly.*
