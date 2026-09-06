# Why it is built to be citable

The chat is the surface people enjoy. The static pages are the point.

## The shape search engines and answer engines reward

Every knowledge-base entry compiles to its own URL at `/q/<slug>/`, and each page carries:

- **A question-shaped title and H1.** The canonical question, verbatim, which is what a query matches
- **`FAQPage` JSON-LD**, so the question and answer are machine-readable rather than inferred from the HTML
- **An entry in the sitemap**
- **A concept diagram as the OG card**, generated from `diagrams.json`

That is the format an AI answer engine can quote from with a citation, because there is one question, one answer and one URL. A single long page covering forty topics gives it nothing clean to point at.

## Why one URL per question beats one long page

The instinct is to write a comprehensive guide. For answer engines it is the wrong shape:

| One long page | One page per question |
| --- | --- |
| Ranks for one query, poorly for the rest | Each page competes on its own question |
| Citation has to point at a fragment | Citation points at the whole page |
| The answer is buried in context | The answer is the page |
| Adding a topic dilutes the page | Adding a topic adds a page |

With 683 entries this is 683 chances to be the cited source, and each of them is a page whose title is a question a human actually typed.

## `llms.txt` and `llms-full.txt`

Both are generated. They are the map an answer engine can read in one request instead of crawling: `llms.txt` as an index and `llms-full.txt` as the content.

Treat them as first-class output rather than a curiosity. A crawler that finds them gets a clean, complete view of what this site knows, in a format built for it.

## The deep link that closes the loop

`/?q=<id-or-slug>` opens the chat and asks that entry's canonical question. Every static page uses it for its "Chiedilo a FabGPT-FAQ" button.

So the funnel is: an answer engine cites the static page, a human lands on it, reads the answer, and one click puts them in the chat with the topic already loaded. The static page is the entrance and the chat is the reason to stay.

## What to check after publishing

1. **The page exists and is in the sitemap.** `build.py` generates both, so this is really a check that you ran it and pushed
2. **The JSON-LD validates.** A malformed `FAQPage` block is worse than none, since it is silently ignored
3. **The title is the question**, not a topic label. `Cos'è CertMate?` matches a query; `CertMate` does not
4. **The first sentence answers it.** That is what gets quoted
5. **In Search Console**, watch which questions get impressions. The gap between the questions you wrote and the questions people ask is your content plan

## The property that makes citation safe

Every answer is pre-written and human-verified. An answer engine citing this site is citing something a person wrote and checked, not a generation.

That is worth stating on the site itself, which is what `/trasparenza/` is for. The claim "no model, no hallucination" is credible only if the mechanism is visible, and being explicit about it is also what separates this from the machine-generated content the same engines are learning to discount.
