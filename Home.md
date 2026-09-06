# fabgpt-faq Wiki

A FAQ that looks like an AI chat and is not one. Every answer is pre-written and human-verified, selected by a deterministic engine with typo tolerance, so the thing is **structurally incapable of hallucinating**. The same knowledge base compiles to static, crawlable pages, one URL per question.

The [README](https://github.com/fabriziosalmi/fabgpt-faq#readme) is the reference and an unusually complete one: the four resolution layers, the matching semantics, the JSON schema, all nine quality gates, deploy and reuse. This wiki covers what it leaves to judgement.

## Pages

- **[Writing an entry](Writing-An-Entry)**: which layer it belongs in, how to pick keywords that do not collide, and why the gates turn red when you get it wrong
- **[Why it is built to be citable](Built-To-Be-Cited)**: the answer-engine-optimisation reasoning behind one URL per question, and what to check after publishing
- **[Reusing the engine](Reusing-The-Engine)**: swapping the datasets for another domain, and which parts you keep
- **[FAQ](FAQ)**

**Live:** [fabriziosalmi.github.io/fabgpt-faq](https://fabriziosalmi.github.io/fabgpt-faq/)

## What is in it today

| Dataset | Holds | Count |
| --- | --- | --- |
| `faq.json` | Curated entries, the knowledge base | **683** |
| | Smalltalk, and rotating fallbacks | 34 and 7 |
| `commands.json` | Command cards, in 16 groups | **196** |
| `ground.json` | Ground-truth layer, chat only | **263** |
| `diagrams.json` | Inline theme-aware SVGs, one per entry id | |

Seven verticals: Cybersecurity, AI e LLM, Proxmox e self-hosting, Cloudflare, Strumenti e app, Musica e creatività, FabGPT-FAQ.

Across the knowledge base there are **5,371 keywords, 5,239 of them unique**, at an average of 7.9 per entry. That ratio is the health metric of the whole system: see [Writing an entry](Writing-An-Entry).

## The design property worth admiring

**Every gate loads every dataset.** So a layer that starts stealing queries from another one does not degrade quietly, it turns a gate red by construction.

That is the difference between a test suite that checks the code and one that checks the *system*. The four layers are ranked, each may only answer when the ones above decline, and the gates enforce that ranking rather than trusting it.
