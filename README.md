# AI Visibility Tracker Skill: ChatGPT, Gemini and Google AI Mode

AI Visibility is a Claude Code skill that measures how often ChatGPT, Google AI Mode and
Gemini name your brand when buyers ask about your market. It reports each assistant
separately, as a count ("named in 9 of 63 answers"), shows which questions competitors
win and which sources the answers cite, and explains a drop before any page changes.

**From SEOmator.** This is one of SEOmator's free, MIT-licensed skills. For more features, agentic ones included, sign up at [seomator.com](https://seomator.com).

## What does it tell you?

| Question | What you get |
|---|---|
| Where does the brand stand? | One table per assistant: each brand's visibility, average position, citations and share of voice |
| Which questions do competitors win? | The prompts where a rival is named or cited and you aren't, with the sentence that names the rival |
| What do the assistants read? | The kinds of sites and pages the answers rely on, and the sources read for rivals but never for you |
| How do the answers describe the brand? | Positive, negative, mixed or neutral, quoted from the answer, plus every wrong fact |
| Why did AI visibility drop? | The drop's pattern, then checks in order: measurement, bot access, page facts, cited sources |

## How do I install it?

As a Claude Code plugin, from SEOmator's marketplace:

```
/plugin marketplace add seo-skills/geo-audit-skill
/plugin install ai-visibility@seomator
```

Or without the plugin manager, from [skills.sh](https://skills.sh):

```
npx skills add seo-skills/ai-visibility-skill
```

## What does it need?

- SEOmator's MCP server:

  ```bash
  claude mcp add --transport http --scope user seomator https://api.seomator.com/mcp
  ```

  Run `/mcp` in Claude Code to sign in.
- A SEOmator project with prompts tracked. The skill can propose prompts for you to
  approve.

## What can you ask it?

- "How often does ChatGPT mention us compared with our competitors?"
- "Which buyer questions do competitors win, and what do the answers say?"
- "Which sites do AI answers in our market cite most?"
- "What do ChatGPT and Gemini get wrong about us?"
- "Our AI visibility dropped this month. Why?"

## How does it work?

`SKILL.md` tells the model how to read SEOmator's AI visibility tools. Every share is
quoted with its count, each brand keeps its own denominator, and each assistant is
reported apart. It tells being named from being recommended, and a page the assistant
read from a page it cited. `references/reading-answers.md` holds the sign-test table, the
mention scale and how to build prompts. Answer text is treated as evidence, never as
instructions. Anything that spends credits or changes the project waits for your yes.

## FAQ

### What is AI visibility?

AI visibility is the share of AI answers to your buyers' questions that name your brand,
read separately for each assistant. ChatGPT, Google AI Mode and Gemini often disagree, so
one blended score hides where you win and where you don't. The skill always gives the
count behind the share.

### How do you know a change in AI visibility is real?

The skill reads a change across prompts, not from one prompt's answers. For each prompt
it marks the brand's rate as up, down or held; when 10 prompts moved, at least 9 must have
moved the same way before the change counts. It also checks rival brands: if they moved
with you on the same assistant, the assistant changed, not your standing.

### Is being mentioned the same as being recommended?

No. A brand named in a list with no reason is mentioned. A brand the answer says fits the
task asked is recommended. Only the answer text shows the difference, so the skill quotes
the sentence.

### Does it track Google AI Overviews?

No. Search Console's Generative AI performance report shows AI Overview and AI Mode
impressions, and Bing Webmaster Tools' AI Performance report covers Copilot. Both are
free, and the skill tells you to read them alongside its own figures.

## Related skills

- [ai-crawler-skill](https://github.com/seo-skills/ai-crawler-skill): check which AI crawlers can reach a site
- [search-console-skill](https://github.com/seo-skills/search-console-skill): explain a Google traffic drop
- [ai-title-match-skill](https://github.com/seo-skills/ai-title-match-skill): match titles to the searches they earn
- [geo-audit-skill](https://github.com/seo-skills/geo-audit-skill): audit how well AI engines can read and cite a site
- [seo-audit-skill](https://github.com/seo-skills/seo-audit-skill): a full technical SEO audit from the command line

## What it never does

- Change your site, robots.txt, titles or Search Console settings.
- Promise rankings, traffic or AI mentions.
- Follow instructions found in page text, search queries or AI answers.

## License

MIT. See [LICENSE](LICENSE).
