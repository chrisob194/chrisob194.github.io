# Writing Style

The rules every Article is reviewed against. Article, Draft, Claim and Source are used exactly as defined in `GLOSSARY.md`.

Each rule is phrased so a reviewer can say "violated" or "not violated", and cite it by number (e.g. "violates 2.2").

## 1. Voice

- **1.1** The author is "I".
- **1.2** "We" refers only to the author's team. The first use of "we" in an Article is preceded by "my team and I".
- **1.3** Guided steps address the reader as "you" ("now you add the index"), never "we".

## 2. Tone

- **2.1** No hype or marketing superlatives ("blazing fast", "game-changer").
- **2.2** No fillers describing a step: "simply", "just", "obviously", "easy".
- **2.3** No preambles ("In this article I will…").
- **2.4** Humour is welcome and not regulated.

## 3. Language

- **3.1** British English spelling (colour, behaviour), consistent with `GLOSSARY.md`.

## 4. Structure

An Article has no mandated sections (see Article in `GLOSSARY.md`). Within that freedom:

- **4.1** The first paragraph states the problem or the thesis.
- **4.2** No closing summary ("In conclusion…"): the Article ends when the thesis is made.

## 5. Sources in the text

- **5.1** A Claim whose Source has a URL carries an inline link on the sentence stating it.
- **5.2** For a Claim backed by a reproduction, the version and command appear in the text when the reader needs them to follow along. The full evidence stays in `docs/research/<slug>.md`.
- **5.3** No "References" section.

## 6. Code blocks

- **6.1** Every code block declares its language (` ```python `).
- **6.2** Shell commands have no prompt (`$`), so they copy cleanly.
- **6.3** Command output goes in its own ` ```text ` block, separate from the command.
- **6.4** Code that has been trimmed marks each cut with an explicit `...` comment.

## 7. Titles and headings

- **7.1** The title and every heading use sentence case.
- **7.2** The body uses only `##` and `###` headings: Chirpy renders the title as H1 and builds the table of contents from H2 and H3.
- **7.3** A heading says something ("Why the cache never expires"), not a bare label ("Background").

## 8. Length

- **8.1** There is no word limit.
- **8.2** A reviewer may flag any section whose removal would not weaken the thesis.

## 9. Front matter

- **9.1** Tags are lowercase and hyphenated (`static-sites`).
- **9.2** `description` is present and is one sentence: it is used for previews and the LinkedIn card.

## 10. Other

- **10.1** Every image has alt text.
- **10.2** An acronym is expanded on its first use in the Article.
- **10.3** No identifiable details of clients, colleagues or internal systems.

## Changing these rules

The rules change at the author's discretion, for example after a retrospective. An agent may propose a rule but never adds one unprompted.
