# Automation

MultiBot automates a few recurring tasks using internal timers. You can tune these in **Options**.

- **Auto-Stats** – periodically whispers `stats` to each party member to refresh overlays.
- **Auto-Talent** – periodically ensures selected **talent specs** are applied to bots.
- **Auto-Invite** – runs invite cycles against the chosen roster.
- **Auto-Sort** – refreshes the group/raid ordering based on your rules.

All automated actions are **throttled** through a token‑bucket limiter to avoid spamming chat/whispers on the server.
