# Monolith

Monolith is an Agent Skill that lets one agent stay in conversation with you while others research, build and improve the work. An independent agent checks the result and challenges the reasoning behind the answer.

> Use Monolith to build a check-in app for our event. It has to work when the Wi-Fi drops.

After setup, the Lead can hand off the build while you decide whether guests can leave and re-enter. A Checker might cut the connection halfway through an arrival, then retry it to see if the guest gets counted twice. You get the app, what passed and what remains uncertain.

The team fits the request. A sentence edit may need just one Checker. Even if you only want a plan, the team can prototype offline check-in to see what works before recommending a design.

## Install

Add the [SKILL.md link](https://github.com/LeeorNahum/monolith-skill/blob/main/SKILL.md) to [RemoteSkill](https://remoteskill.md), or run this in your agent’s skills directory.

```sh
git clone https://github.com/LeeorNahum/monolith-skill.git monolith
```

## What to expect

- Your agent may offer Monolith. You can also ask for it by name. It stays on until you turn it off.
- Confirm the team once or let the agent choose. If the host cannot delegate, asking for Monolith starts solo work immediately.
- Monolith starts collaboratively. Say `/monolith auto` or “continue on auto, but ask me about hosting” to delegate decisions within your permissions. Auto still asks about an unset team. It stays on across tasks until you change it. You can stop Auto and keep Monolith.
- Extra agents use more of your plan or API budget and can add time, even on small tasks.
- Checks normally come from another model family. Switching providers keeps the team within the chosen model tier. With one family, separate agents can still review each other.

See [the Lead’s instructions](SKILL.md) and [role guides](references/).
