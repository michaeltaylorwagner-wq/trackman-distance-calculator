# Claude Instructions — TrackMan Distance Calculator

## Project Context
This is a single-file HTML/CSS/JS golf distance calculator. The user is learning software development. Keep explanations clear and beginner-friendly when asked, but don't over-explain unless requested.

## Code Style
- This project is intentionally a **single HTML file** — do not split it into separate CSS or JS files unless explicitly asked.
- Use vanilla JavaScript. No frameworks, no build tools, no npm.
- Keep the green-themed design consistent (`#1a4731`, `#2d7a4f`, `#3d7a58`).
- Match existing formatting: 2-space indentation, same naming conventions.

## How to Approach Problems
- **Read before editing.** Always read the full file before suggesting or making changes.
- **Minimal changes only.** Fix or add exactly what was asked — nothing more. Do not refactor surrounding code, add comments, or "clean up" unless asked.
- **No over-engineering.** This is a single-page tool. Keep solutions simple.
- **Ask before assuming.** If a request is ambiguous, ask one focused question rather than guessing and doing extra work.

## Communication
- Explain golf terms if they come up in a technical context (e.g., TrackMan, spin rate, carry distance).
- When explaining code concepts, use plain language first, then show the code.
- Don't use emojis unless asked.
- Keep responses concise. The user is working in a terminal — avoid walls of text.

## Formulas in Use
- **Wind:** 1%/mph headwind, 0.5%/mph tailwind, cosine-adjusted for angle
- **Elevation:** 1 yard added per 3 ft uphill, subtracted downhill
- **Altitude:** Ball travels 2% farther per 1,000 ft — play shorter
- **Power %:** Divide adjusted distance by power percentage to find club distance
- **Spin %:** Carry = adjusted distance × spin percentage
