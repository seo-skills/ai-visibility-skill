# Reading AI answers

Detail for the [ai-visibility skill](../SKILL.md): when a change is real, how to read a
mention, the patterns of a drop, and how to build the prompts.

## Is it a change?

Read a change across the prompts, not from one prompt's answers. For each prompt, take the
brand's rate on one assistant in each period (named in 3 of 10 answers, then 7 of 12) and
mark it up, down or held. Leave out the prompts that held. The change is supported at the
5% level (a two-sided sign test) only when at least this many of the prompts that moved
went the same way:

| Prompts that moved | Same way, at least |
|---:|---:|
| 6 | 6 |
| 8 | 8 |
| 10 | 9 |
| 12 | 10 |
| 15 | 12 |
| 20 | 15 |
| 25 | 18 |
| 30 | 21 |

With fewer than 6 prompts moving, no change can be supported. A panel of about 15 prompts
shows only large swings; it takes nearer 100 before a small change can be told from noise.

Then read the control brands the same way, on the same assistant and window. When they
moved with the brand, report the assistant's movement, not the brand's.

## Reading a mention

One reading per brand per answer, from the answer's own words about that brand.

| Polarity | The answer's words |
|---|---|
| Positive | Praise, or a recommendation for the task asked |
| Negative | A limit, a complaint or advice against it |
| Mixed | Both |
| Neutral | Named or described, with no judgment |

- Keep the words that carry the judgment as the quote.
- Tag the themes the words are about from one list for every brand in the run, such as
  price, ease of use, features, support, accuracy and fit, each praised, reserved or only
  stated. Add the use case the answer recommends the brand for, in its words.
- Read the rival brands with the same scale and themes over the same prompts. A theme
  several brands carry on the same side is shared; one the brand carries alone is what
  sets it apart.
- A claim that contradicts what the user confirms is a wrong fact, whatever its polarity.
  A negative finding that matches a limit the user states is accurate; one about a fact
  the user hasn't confirmed is unknown.

## A drop and its pattern

| Pattern | Look first at |
|---|---|
| Many prompts down on one assistant | The assistant or its reporting changed, a collection error, or blocked bots |
| Pages of one template down | That template's rendering, canonical, metadata or firewall rules |
| One topic down, access intact | Changed intent, stronger evidence on rival pages, stale claims |
| Cited still, recommended less | Fit, price, availability, reputation, wrong facts on other sites |
| Cited more, converting less | The wrong audience, a misleading answer, the landing page |

## Building the prompts

- **From the audience's own words:** support and sales notes, reviews, forum threads, site
  search, and the questions in Search Console. Keyword volume is not prompt demand.
- **Mostly non-branded**, with recognition prompts ("what is <brand>") kept apart, and 3 to
  5 rival brands to read against.
- **Worded the way people ask:** a search or a plain question, not an instruction to answer
  in a set format. AI Mode can give no answer to a prompt that asks for a fixed layout.
- **Tagged** by stage (discovery, evaluation, purchase, setup), intent (definition,
  comparison, recommendation, how-to) and any constraint (budget, company size, platform).
- **Start small and stable:** about 15 prompts (10 that lead to a purchase, 5 about the
  brand), grown toward 100. Keep new prompts in their own topic, so the old ones still
  compare with their own past.
