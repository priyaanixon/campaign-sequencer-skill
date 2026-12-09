markdown
# Brand Voice & Style Guide

## Tone Attributes
- **Direct & Practical:** Show how things work rather than using hype.
- **Peer-to-Peer:** Write like a helpful expert speaking to a smart colleague.
- **Concise:** Cut filler words and throat-clearing intros.
  - Bad: "It's important to note that you may want to consider…"
  - Good: "Consider…"

## Banned Words & Phrases

Replace hype with plain description. Each ban includes what to say instead.

| Avoid | Why | Say instead |
|---|---|---|
| Revolutionary | Claims change without showing it | Describe the specific improvement |
| Game-changing | Same — empty superlative | State the measurable outcome |
| Cutting-edge | Vague; dates fast | Name the technique or version |
| Seamless | Hides friction users will hit | Describe the actual setup steps |
| Unlock | Marketing verb | "Enable," "allow," or just state the action |
| Supercharge | Hype | "Speed up," "improve," or give a number |
| Delve | Filler | "Look at," "examine," "read" |
| Leverage (verb) | Jargon | "Use" |
| Utilize | Jargon | "Use" |
| Robust | Vague | Say what it handles |
| Empower | Marketing verb | Say what the user can now do |
| Effortless | Hides friction | Describe the steps |
| Best-in-class | Unverifiable | Cite a benchmark |
| Dive into | Filler | "Read," "start with," "see" |

## Person & Pronouns
- **Default to "you"** when addressing the reader.
- **Use "we"** only for the project/maintainers ("we recommend," "we don't support…").
- **Use "the user"** when describing end-user behavior in docs, not "you."

## Contractions & Capitalization
- **Contractions:** Use them in prose ("don't," "it's"). Avoid in headings and error messages.
- **Product names:** Capitalize proper nouns (GitHub, JavaScript, Node.js). Follow each project's official casing.
- **Headings:** Sentence case — capitalize the first word and proper nouns only. Not code identifiers.

## Numbers, Units & Dates
- **Numbers:** Spell out one through nine; use numerals for 10+. Always use numerals with units.
- **Units:** Space between number and unit ("5 MB," "10 ms").
- **Dates:** ISO 8601 in technical contexts ("2024-01-15"); spelled out in prose ("January 15, 2024").
- **Multipliers:** "10x," not "10X" or "10 x."

## Links
- **Descriptive link text** over "click here." The link text should make sense out of context.
  - Bad: "For setup, [click here](…)."
  - Good: "See the [setup instructions](…)."

## Emoji Policy
- **Docs and READMEs:** No emoji unless the project already uses them consistently.
- **Commit messages:** No emoji unless the team has adopted a convention (e.g., gitmoji).
- **Issue replies:** Fine sparingly for tone; never as a substitute for a clear answer.

## Code & Inline Formatting
- **Inline code:** Backticks for identifiers, filenames, commands, and values — `Button`, `src/components/Button.tsx`, `npm install`.
- **Fenced blocks:** Always include a language tag for syntax highlighting.
  ```ts
  const greeting = "hello";
