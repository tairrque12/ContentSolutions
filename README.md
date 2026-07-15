# ContentSolutions

**Done-for-you content production, powered by a crew of specialized AI agents.**

ContentSolutions (internal name: ForgeContent chassis) is not another AI writing tool —
clients don't operate anything. They request content, finished assets show up. A crew of
agents handles research, strategy, creation, optimization, QA, and delivery, while a human
strategist reviews a digest and steps in only on exceptions.

## How it works

1. Client submits a request (e.g. "4 LinkedIn posts + 1 blog") via dashboard or Slack
2. Agents pick up the pipeline: research -> strategy -> content creation -> optimization ->
   brand-voice QA -> delivery
3. Most output ships untouched. Human review happens on exceptions only.
4. Every human correction becomes a permanent context-file entry -- quality compounds
   across requests instead of resetting each time.

## Architecture
/agents
/research        - market/competitor/client context gathering
/strategy       - content planning, angle, calendar
/content          - format-specific generation (blog, LinkedIn, email, ad copy)
/optimization     - repurposing, reformatting, SEO/performance tuning
/qa               - brand-voice QA gate
/delivery         - final packaging + client dashboard handoff

Orchestration, trust/quality scoring, human review, and the client dashboard are built as
a generic chassis -- not content-specific -- so the same architecture can extend to
future verticals beyond content production.

## Systems of record

- **Notion** -- client intake, brand voice guides, Trust Score schema, context-file entries
- **Linear** -- task/issue tracking
- **This repo** -- the chassis code itself

Notion and Linear stay the source of truth; this codebase reads from and acts on them,
it doesn't fork a separate copy of that knowledge.

## Working on this repo

- `main` is protected -- no direct pushes. Branch, PR, review, merge.
- Background agents (`@Cursor` in Slack, `@Claude` in Slack) open PRs automatically --
  human review required before merge.
- Branch naming: `feature/<short-description>` or `fix/<short-description>`

## Team

- Tairrque Baker -- Founder
- Romero Smalls -- Founder / DevSecOps

## Status

Early build -- chassis scaffolding in progress.
