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

Use the strongest current general model in the other family, usually OpenAI Astra or Anthropic Opus. Count multiple connections to the same family once. For another check with a distinct purpose, try the next provider, wrapping back to the original one. If only one family is available, use fresh agents at the coordinator's level for iteration and checking. Say when a cross-family comparison was unavailable.

Use current versions of the chosen models. Set effort explicitly when switching. Stay at or below the Lead's effort where comparable. Within a provider, never exceed the coordinator's model tier. Carry that ceiling when returning to that provider. Across providers, use the agreed model for that role. Do not infer permission for a premium tier from an unrelated provider's ranking.

For Helpers, weigh how much judgment the assignment needs. An open question or conflicting evidence can merit the Lead's full capability. A well-defined extraction with an easy check can go to a faster model. The usual order from higher to lower capability is Astra, Sol, Terra, Luna for OpenAI and Opus, Sonnet, Haiku for Anthropic. Use specialist or premium lines such as Fable when explicitly chosen. Check current availability and suitability before choosing. Price, release date and the highest advertised tier alone tell you little about fit.

Name every agent `Role · assignment`, for example `Helper · Find the source`, `Iterator · Simplify the draft` or `Checker · Review the Lead’s reply`. Use the visible title where supported and the closest permitted name otherwise. Include the full label in the brief. Helper is the general role for work outside the specialist roles. Verify what actually ran where possible. If an explicit choice is unavailable, tell the user and ask before substituting.
