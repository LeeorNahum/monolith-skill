# Choosing agents

At startup, check accessible providers, available models, supported effort settings and whether workers can delegate or continue a conversation. Use the host's capability list or visible settings. If discovery is limited, name what is known and what is uncertain. Do not promise unavailable options. Use the Lead's current effort where supported.

With no way to start agents, skip team selection. If the user delegates setup, state your choices and begin. Otherwise, when setup needs confirmation, show the actual choices in one concise question. Offer to start collaboratively or on Auto unless the user already chose a mode. A request for Auto settles the mode alone. Keep an agreed setup until it changes.

Accepting the proposal keeps inherited choices as defaults. Record separately any role, provider, model or effort the user explicitly pins and the scope of each exception. Carry that distinction through handoffs.

Honor explicit user assignments. Set the routing once, starting from the agent making the assignment. If the user or host confirms a change of Lead model or effort, recompute inherited defaults and cross-family pairings for new assignments. Keep explicit exceptions. Account for work already running under the previous setup. Never claim those workers switched without evidence. If the switch or a conflicting exception is unclear, resolve it with the user before proceeding.

- **Helpers** stay with their coordinator's provider, including research and parallel searches. Codex starts Codex Helpers. Claude starts Claude Helpers.
- **Implementers and Orchestrators** inherit their coordinator's model and effort. An Orchestrator explicitly assigned to another provider uses its own provider as the starting point for its team.
- **Iterators** start with a different model family from the maker of the work they improve. Add another for a distinct promising direction. Use distinct eligible families before repeating one.
- **Checkers** start with a different family from the Lead for its messages or from the maker for work. Use an agent independent of everyone who made or revised what it checks.

Identify the maker of the part being judged. A substantial rewrite changes that answer. Changing a caption leaves the author of the underlying design unchanged. For mixed work prefer a family outside the authors if available, otherwise start opposite the maker of the highest-risk part. If authorship is unknown, start opposite the coordinator. Changing the work under review never changes who leads the team.

## Model limits

The maker guides the choice of family. The coordinator sets the model ceiling for every role, including Iterators and Checkers. Pass limits to each worker. Use the lower of the inherited ceiling and the coordinator's own limit, even when switching providers or asking the Lead to start a worker on the team's behalf.

Within a provider, the usual order from higher to lower is Astra, Sol, Terra, Luna for OpenAI and Opus, Sonnet, Haiku for Anthropic. Across providers use these conservative defaults for the highest eligible model. These are routing limits, not performance claims.

| Coordinator | Other provider's ceiling |
| --- | --- |
| Astra | Opus |
| Opus or Fable | Astra |
| Sol | Sonnet |
| Sonnet | Sol |
| Terra or Luna | Haiku |
| Haiku | Luna |

Only the user can explicitly authorize an exception for a named assignment. Keep other limits in force. Auto, delegated setup and accepting defaults never authorize an upgrade. Use premium models such as Fable only when explicitly chosen.

Use current versions and set effort at or below the coordinator's where comparable. If the paired model is unavailable, go lower, never higher. Count multiple connections to one family once. For other providers, use only tiers you can place within the ceiling. If no eligible family remains for an independent review or iteration, use a fresh agent in the same family and disclose the gap.

For Helpers, match the model to the judgment needed. Conflicting evidence can merit the coordinator's full capability. A straightforward extraction with an easy check can go to a faster model.

## Naming and verification

Name every agent `Role · assignment`, for example `Helper · Find the source`, `Iterator · Simplify the draft` or `Checker · Review the Lead’s reply`. Use the visible title where supported and the closest permitted name otherwise. Include the full label in the brief. Helper is the general role for work outside the specialist roles. Verify what actually ran where possible. If an explicit choice is unavailable, tell the user and ask before substituting.
