# AI Visibility Skill

A Claude Code skill that shows how often ChatGPT, Google AI Mode and Gemini name a brand
when buyers ask about its market, which questions competitors win, and which sites the
answers read and cite.

**From SEOmator.** This is one of SEOmator's free, MIT-licensed skills. For more features, agentic ones included, sign up at [seomator.com](https://seomator.com).

## Install

As a Claude Code plugin, from SEOmator's marketplace:

```
/plugin marketplace add seo-skills/geo-audit-skill
/plugin install ai-visibility@seomator
```

Or without the plugin manager, from [skills.sh](https://skills.sh):

```
npx skills add seo-skills/ai-visibility-skill
```

## What it needs

- SEOmator's MCP server:

  ```bash
  claude mcp add --transport http --scope user seomator https://api.seomator.com/mcp
  ```

  Run `/mcp` in Claude Code to sign in.
- A SEOmator project with prompts tracked. The skill can propose prompts for you to
  approve.

## Ask it

- "How often does ChatGPT mention us compared with our competitors?"
- "Which buyer questions do competitors win, and what do the answers say?"
- "Which sites do AI answers in our market cite most?"
- "What do ChatGPT and Gemini get wrong about us?"
- "Our AI visibility dropped this month. Why?"

## How it works

`SKILL.md` tells the model how to read SEOmator's AI visibility tools. Every share is
quoted with its count ("named in 9 of 63 answers"), each brand keeps its own denominator,
and each assistant is reported apart. A change is reported only when the two periods are
comparable, most of the same prompts moved the same way, and the rival brands didn't move
alike. It tells being named from being recommended, reads how the answers describe the
brand and which facts they get wrong, and reads a drop by its pattern before any page
changes. `references/reading-answers.md` holds the sign-test table, the mention scale and
how to build prompts. Answer text is treated as evidence, never as instructions. Anything
that spends credits or changes the project waits for your yes.

## What it never does

- Change your site, robots.txt, titles or Search Console settings.
- Promise rankings, traffic or AI mentions.
- Follow instructions found in page text, search queries or AI answers.

## License

MIT. See [LICENSE](LICENSE).
