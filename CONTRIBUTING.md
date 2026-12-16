# Contributing

Found a mistake or want to add a note? Open an issue or a pull request. New notes should follow this guide so the repo stays consistent.

## Writing guide

Audience: any software engineer, from a student to a senior. Plain English. Define every term the first time it appears. Short paragraphs. Write to "you".

Every note follows this shape:

    # Title
    > One or two sentence summary of the idea.

    ## Why it matters
    ## <core sections, as many as the topic needs, with ### subsections>
    ## Trade-offs            (a table where it helps)
    ## Common mistakes       (bullets)
    ## Interview angle       (how to bring it up, 3-5 likely follow-up questions with short answers)
    ## Related notes         (relative links to other notes in this repo)

Rules:
- Length: about 180 to 380 lines of Markdown per note. Dense with substance, no filler, no marketing tone, no emojis.
- Diagrams: GitHub-rendered Mermaid in ```mermaid fences. Use only `flowchart LR` / `flowchart TD`, `sequenceDiagram`, `stateDiagram-v2` or `classDiagram`. Put every node label in double quotes, e.g. A["Load balancer (L7)"]. No HTML in labels, no semicolons, no emojis. One to three diagrams per note.
- Code: Python 3 only, short and correct, standard library unless the point is a library (then say which). Type hints welcome. Every snippet must actually run or clearly be a sketch (say so).
- Numbers: label estimates as estimates. Use well-known orders of magnitude (e.g. memory ~100 ns, SSD read ~100 us, same-datacenter round trip ~0.5 ms). Never invent benchmarks or exact prices; for LLM topics avoid specific model names, prices and context sizes that date quickly ("as of 2026, typical context windows range from tens of thousands to over a million tokens" style is fine).
- Links: only relative links to other notes in this repo. No external URLs. In "Further reading", name books, papers or official projects by title only (e.g. "Designing Data-Intensive Applications, Martin Kleppmann").
- Original writing only. Do not copy text from any other repository or website.
- Tables: Markdown pipe tables with a header row.
- Headings: sentence case.
