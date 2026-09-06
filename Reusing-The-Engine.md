# Reusing the engine

The engine is generic. Swap the datasets and you have a verified-answers FAQ for anything else, with the gate suite already in place to keep it honest.

## What you replace

| File | What it holds | Optional |
| --- | --- | --- |
| `faq.json` | The knowledge base, config, verticals, smalltalk, fallbacks | **No.** This is the product |
| `commands.json` | Command cards in groups | Yes |
| `ground.json` | Day-one test questions | Yes |
| `ports.json` | One page per well-known port | Yes, and domain-specific |
| `paths.json` | Guided paths with local progress | Yes |
| `diagrams.json` | Inline SVGs per entry id | Yes |

## What you keep

Everything else, and it is the valuable half:

- **The four-layer resolver** with its ranking
- **The matching semantics**: de-accenting, tokenisation, IT and EN stopwords, exact single-word keywords, Sørensen-Dice at 0.7 for typos, Damerau distance 1 with a first-letter guard, multi-word substrings scoring 2
- **The Python mirror** of the whole JS pipeline, which is what makes the gates possible without a browser
- **The nine gates**
- **The build**, producing static pages, sitemap, JSON-LD, `llms.txt` and content-hashed asset URLs

That Python mirror is the part worth understanding before you fork. It means the matching logic exists twice and must stay identical, so **a change to `app.js` matching needs the same change in `qa.py`**, or the gates stop describing reality.

## A minimal port

1. `config.siteUrl`, `botName`, `welcome`, `placeholder`, and the fallbacks
2. Your verticals
3. Twenty or thirty entries to start. Enough for the collision behaviour to become visible
4. `python3 gen_suggest.py`, then the gates, then `build.py`
5. Delete the datasets you do not need rather than leaving them empty, and check the gates still pass

Start with the knowledge base only. Command cards and the ground layer are refinements, and each one adds a way for layers to steal from each other.

## If you change the language

The stopword lists are Italian and English. A port to another language needs its stopwords, and the de-accenting rules reviewed for characters those two do not have.

The typo tolerance is language-independent, since Dice bigrams and Damerau distance do not care what the words mean.

## What this is not

**Not a chatbot framework.** There is no model, no generation and no plan to add one, and that is the whole design: it cannot hallucinate because it cannot compose. If you want it to answer something, you write the answer.

**Not a search engine.** Matching is keyword scoring with typo tolerance, not semantic retrieval. Two ways of phrasing the same question match only if they share tokens or you gave the entry both.

Those constraints are what buy the property that makes the thing worth having: **every answer it gives is one a person wrote and checked.** Adding a model to fill the gaps would remove exactly that.
