# Third-party design skills

Copied on 3 December 2026 for design work on Ilm Track. Read through before adding: no hidden commands, and the scripts only read and write local files, except where noted.

## unslop
- Source: https://github.com/heydamir/unslop, commit 620163e, folder `skills/unslop` (tests and examples left out).
- By Damir Sokolovsky (@heydamir). Licence: Creative Commons Attribution 4.0 (`unslop/LICENSE.txt`). Keep this credit in any copy or adaptation.
- Use: audit and polish existing screens so they stop looking AI-generated. It asks before changing anything.
- `scripts/snapshot.mjs` and `scripts/story.mjs` need a local Chrome (and ffmpeg for the story video); `snapshot.mjs` downloads the stylesheets of the page you point it at.

## hallmark
- Source: https://github.com/Nutlope/hallmark, commit 04977e1, folder `skills/hallmark`.
- Licence: MIT, (c) 2026 Hallmark contributors (`hallmark/LICENSE.txt`).
- Use: designing new pages (a landing page, flyers). Its own rule: never use it on an existing design unless the owner names it.
- Removed from this copy: `scripts/install.mjs` (writes to the home Claude folder), `scripts/install-hook.mjs` (edits Claude's settings.json to add an automatic hook) and `scripts/imagegen.mjs` with its test (sends prompts to Together AI with an API key). `scripts/theme.mjs photos --save` downloads photos from Wikimedia Commons only.
- `scripts/sloplint.mjs` is a local design linter and can be run on `docs/index.html`.

## Project rules come first
Where these skills disagree with CLAUDE.md (the indigo and saffron palette, bold weights, 44px controls, Urdu right to left, the light paper progress report), CLAUDE.md wins unless the owner asks for a restyle.
