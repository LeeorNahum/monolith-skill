# Maintaining Monolith

Keep the Lead’s instructions and release metadata in [SKILL.md](SKILL.md). Put model selection in [models.md](references/models.md) and each worker’s instructions in its own file under [references](references/). Keep the [README](README.md) short enough for someone deciding whether to install the skill.

Before changing a rule, identify a failure the current wording permits. Preserve the user’s authority, the independence of review and the ability to change the team as the task changes. Keep examples fictional and portable across hosts.

Check changes against an exact edit, a review without permission to implement, and a multi-part build with a correction midway through. Include a single-provider run and a host where only the Lead can start agents. Record what was simulated and what actually ran.

Validate the frontmatter and relative links before release. Match the Git tag to the version in SKILL.md. Keep private transcripts, credentials, machine paths and local test fixtures out of the distribution.
