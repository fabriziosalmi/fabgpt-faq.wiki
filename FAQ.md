# FAQ

### Is there a model behind the chat?

No. Every answer is pre-written and human-verified, and the engine selects one deterministically. There is no generation step, which is why it cannot hallucinate: it can only return something a person wrote.

### Then why make it look like a chat?

Because that is the interface people now expect to ask questions through, and because the same content also compiles to static pages that search engines and answer engines can cite. The chat is the experience, the pages are the distribution. See [Why it is built to be citable](Built-To-Be-Cited).

### What happens when nothing matches?

Curated fallbacks rotate, always offering a way back in. The T8 gate checks that across marathons of up to 23 turns the bot never repeats itself, every fallback is fresh, and there is always a live chip to click.

### Why does my new entry never answer?

Almost certainly a keyword collision: another entry already claims the same word, ties favour the earliest entry, and the newer one loses silently. Run the battery and read the collision report. See [Writing an entry](Writing-An-Entry).

### Where do I put a question that is just a test, like a riddle?

`ground.json`. It is chat-only, it generates no page and no sitemap entry, and it can never steal a query from the layers above it.

### Can a command card hide a knowledge-base entry?

Only if it clearly beats the KB score, which is deliberate. And because every gate loads every dataset, a card that starts stealing turns a gate red rather than degrading quietly.

### Do I need to run all nine gates?

Yes, before shipping. They overlap on purpose: each one loads every dataset, so cross-layer regressions surface in whichever gate happens to notice first. Nothing ships on a red gate.

### How do I run it locally?

```bash
python3 -m http.server 8123
```

Then open `http://localhost:8123`. Opening the files directly with `file://` does not work, because `faq.json` will not load.

### Why are there no hardcoded numbers in the answers?

Content rule: live numbers use the `{n}` template and resolve at render time in both chat and build. Hardcoded counts go stale and nobody notices. External metrics such as stars or provider counts are stated qualitatively for the same reason.

### Why en dash and no emoji?

Content rules, enforced by the integrity gate along with duplicate keywords, homoglyphs and broken links.

### How does a deploy avoid cache problems?

`build.py` content-hashes `style.css`, `app.js` and `tools.js` into every URL as `?v=<hash>`, so a changed file gets a new URL automatically and there is no manual versioning to forget.

### Can I use this engine for my own FAQ?

Yes, it is MIT and designed for it: swap `faq.json` and optionally the other datasets. See [Reusing the engine](Reusing-The-Engine), and note that the matching logic exists twice, in JavaScript and mirrored in Python, so a change to one needs the same change in the other.

### Why does `.nojekyll` matter?

On GitHub Pages it makes the tree serve as-is. Without it, Pages runs Jekyll over the output and paths beginning with an underscore, among other things, stop behaving.
