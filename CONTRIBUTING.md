# Contributing

PRs welcome. Before you open one, check the list — both [README.md](./README.md) and [README.zh.md](./README.zh.md) — and the search — your tool may already be here, possibly under a different category.

## Criteria

A project qualifies if it:

1. Is source-available under an open license, or explicitly licensed in the repo
2. Actually runs — you can install and execute it yourself
3. Does SEO/GEO work (tools, not content, not courses)
4. Is not a fork of an entry already listed
5. Does not require a paid API sold by the same company that maintains the repo. Reselling someone else's data does not count as an independent data layer.
6. Shows evidence of use: either 30 days of maintenance after the first release, or at least one independent user or third-party write-up. A project published this week is not rejected on merit — it is simply too early to tell, and accepting every launch would fill this list with abandonware. Come back once it has run for a while.

Criterion 6 is about curation, not gatekeeping: a nine-check script published on Monday is not a bad script, it is an unproven one, and the monthly refresh has no history to judge.

Criterion 5 is the one that keeps this list useful. Open software plus a third-party data provider (OpenSEO with a DataForSEO account, a crawler that reads your Search Console) is a working combination and belongs here. Open software whose every operation bills to the vendor that publishes it is a sales funnel with a free frontend, and the reader only finds that out after cloning it.

Self-promotion is allowed but disclose it in the PR, like everyone else does.

## Entry format

One line per tool, placed in the right category (create a subcategory only if you're adding 3+ tools that fit it). Add it to **both** language versions — `README.md` and `README.zh.md`:

```markdown
- [name](https://github.com/owner/repo) ![CLI][CLI Icon] ![Active][Active Icon] — One-sentence description of what it does and why it matters. (1.5k★, MIT)
```

```markdown
- [name](https://github.com/owner/repo) ![CLI][CLI Icon] ![Active][Active Icon] — 一句话说清它做什么、为什么值得用。(1.5k★, MIT)
```

Rules:

- **Both languages**: the Chinese line is a real translation, not a machine dump, and goes in the same category as the English one. PRs that only touch one file are asked to add the other

- **Star count** comes from the live API — any number works, the bot will correct it on the next monthly refresh
- **License** goes inside the parens after the star count, if the repo states one
- **Badges**: add `![CLI][CLI Icon]` (runs from a terminal), `![Self-host][Self-host Icon]` (self-hostable web app), `![GEO/AI][GEO Icon]` (targets AI-search visibility) as applicable. **Don't add `![Active][Active Icon]` manually** — the bot adds or removes it based on the last 12 months of commits
- Describe what the tool does, not marketing copy

## What happens after you PR

A GitHub Action runs [`scripts/refresh.py`](./scripts/refresh.py) monthly: star counts update, Active badges are re-evaluated, archived repos get flagged with ⚠️, and 404s get reported for removal. Your entry stays honest without anyone hand-editing numbers.
