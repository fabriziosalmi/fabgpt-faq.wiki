# Writing an entry

The README documents the schema and the matching semantics precisely. This page is about the judgement calls the schema cannot express.

## First: which layer?

Four layers, ranked. An answer belongs in exactly one.

| The question is | Layer | Why |
| --- | --- | --- |
| Something to **compute**: a CIDR, a `chmod` mask, a cron expression, a JWT payload | **Deterministic tools** (`tools.js`) | Never guess what can be calculated |
| A real explanation someone would search for | **Knowledge base** (`faq.json`) | It gets a static page and a URL |
| An operational one-liner, part of a cheat-sheet | **Command card** (`commands.json`) | Grouped, and only answers when it clearly beats the KB |
| A day-one test question: a benchmark staple, a riddle, a myth | **Ground truth** (`ground.json`) | Chat only, no page, no sitemap |

The test that decides it: **would you want this to be a page that ranks?** If yes, it is a knowledge-base entry. If it only exists so the chat handles someone poking at it, it is ground truth, which deliberately has no URL and can never steal a query from the layers above.

Putting a real explanation in `ground.json` costs you a page you wanted. Putting a riddle in `faq.json` publishes a page nobody should find.

## Keywords: the part that breaks things

Across 683 entries there are 5,371 keywords and **5,239 unique**. That gap is the collision surface, and the battery gate reports on it for a reason.

**Every keyword you add is a claim that this entry is the best answer for that word.** Two entries claiming the same word means a scoring tie, and ties favour the earliest entry, so the newer one loses silently.

Rules that keep it healthy:

- **Be specific before being general.** `certmate` belongs to the CertMate entry. `tls` belongs to whichever entry is genuinely *about* TLS, and to nothing else
- **Multi-word keywords are cheap and precise.** They match as exact substrings of at least 5 characters, scoring 2, so `ca privata` is worth more than `ca` and steals nothing
- **Do not add synonyms defensively.** Typo tolerance is already there: Sørensen-Dice bigram similarity at 0.7 and Damerau distance 1 with a first-letter guard. Adding `certmat` as a keyword duplicates work the engine already does
- **Roughly 8 keywords per entry** is where this corpus sits. Well above that and you are claiming territory that belongs to entries you have not written yet

When you add an entry to a crowded area, **run the battery and read the collision report** before anything else. It is faster than discovering the collision through a wrong answer weeks later.

## Writing the answer

- **Answer the question in the first sentence.** Both a reader and an answer engine decide there whether to keep going
- **Give at least two variants.** They rotate on re-asks, and a bot that repeats itself verbatim breaks the illusion the interface is selling. The T8 gate checks exactly this over marathons of up to 23 turns
- **Markdown is minimal on purpose**: bold, italic, code, fenced blocks, links, lists, paragraphs. Inline code is click-to-copy everywhere, which makes a command in backticks genuinely useful
- **Never hardcode a count.** Use the `{n}` template and let it resolve at render time. This is a content rule and it exists because hardcoded numbers rot
- **En dash, never an em dash. No emoji.** Also a content rule, and the integrity gate enforces it

## The suggestion chips

`suggest` holds the follow-up chips. `gen_suggest.py` fills the gaps, and the T-series gates check the chip graph for orphans and trap pockets.

Two properties worth keeping in mind while writing:

- **No orphans**: an entry nothing points to is a page only search can reach
- **No trap pockets**: a cluster of entries whose chips only point at each other leaves the reader circling

Write two or three chips by hand for a new entry, aiming *outward* into other verticals rather than into the neighbours you just wrote. The generator can fill the rest.

## The editing loop

```bash
# edit content
python3 gen_suggest.py     # rebuild the suggestion graph
python3 qa.py              # battery + collision report
python3 bench.py           # G1-G5
python3 traj.py            # T1-T5
node tools_test.mjs        # T6
python3 cmdcheck.py        # T7
python3 convcheck.py       # T8
python3 groundcheck.py     # T9
python3 build.py           # generate the static surfaces
```

Nothing ships on a red gate. The build content-hashes `style.css`, `app.js` and `tools.js` into every URL, so a deploy is cache-safe without touching version numbers.
