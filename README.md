# avoid-ai-writing

[![skills.sh](https://skills.sh/b/LazyBuild/avoid-ai-writing)](https://skills.sh/LazyBuild/avoid-ai-writing)

A skill for AI coding agents that helps them write in a natural, human-sounding
voice and avoid the recognizable tells of low-quality AI-generated text — puffery,
overused AI vocabulary, formulaic structures, leaked chatbot markup, and invented
citations.

Distilled from
[Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
and includes a self-update procedure so it stays current as models evolve.

## Install

```bash
npx skills add LazyBuild/avoid-ai-writing
```

Or copy `SKILL.md` manually into your agent's skills directory:

```bash
# Command Code (global, all projects)
mkdir -p /usr/local/lib/node_modules/command-code/skills/avoid-ai-writing
cp SKILL.md /usr/local/lib/node_modules/command-code/skills/avoid-ai-writing/SKILL.md
```

```bash
# Claude Code / agents that read .agents/skills
mkdir -p .agents/skills/avoid-ai-writing
cp SKILL.md .agents/skills/avoid-ai-writing/SKILL.md
```

## What it covers

- No puffery, promotional buzzwords, or vague attributions
- Avoids overused AI vocabulary ("delve", "pivotal", "tapestry"...)
- No formulaic "Challenges and Future Outlook" sections
- Simple copulas, human hedging, sentence-case headings
- Real citations only — never invented DOIs/URLs or leaked chatbot markup

See [`SKILL.md`](./SKILL.md) for the full checklist.

## License

MIT — see [LICENSE](./LICENSE).
