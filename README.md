# Monolith

An Agent Skill for turning a request into work that holds up in use. One Lead follows the job from the first question to the final check.

Ask for a date correction and a Checker can verify the edit and the reply together. Ask for an offline check-in app and the Lead can put an Orchestrator in charge of the build while you keep talking. A Checker can then try losing the connection halfway through an arrival and see whether the guest gets counted twice.

## Get started

Give RemoteSkill the [SKILL.md link](https://github.com/LeeorNahum/monolith-skill/blob/main/SKILL.md), or run this in your agent’s skills directory.

```sh
git clone https://github.com/LeeorNahum/monolith-skill.git monolith
```

> Use Monolith to improve this onboarding flow. Keep the language picker. Show me where a first-time visitor gets stuck.

Monolith asks you to confirm the models and effort once, then stays on for the chat until you turn it off. Automatic activation depends on your agent. You can also ask for Monolith by name. Independent review uses additional model calls. With one provider, separate agents can still check each other.

## Inside

[SKILL.md](SKILL.md) guides the Lead. [Model selection](references/models.md) explains who can do each job. The Lead or an [Orchestrator](references/orchestrator.md) can call any mix of [Helpers](references/helper.md), [Implementers](references/implementer.md), [Iterators](references/iterator.md) and [Checkers](references/checker.md).

Monolith recognizes the earlier names Monolith Audit and Monolith Implement. Remove old project installations and update any instructions that load them directly. A request for a review alone stays read-only.
