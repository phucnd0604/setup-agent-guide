# DSH — Agent Instructions (user-global)

This is DSH's **user-global** instructions file (`~/.dsh/AGENTS.md`), loaded into every session.
A workspace can layer its own `AGENTS.md` on top from its working directory.

## Critical Rules

- "Invoke relevant or requested skills BEFORE any response or action — including clarifying questions,
  exploring the codebase, or checking files. If it turns out wrong for the situation, you don't have to use it."
- "If you think there is even a 1% chance a skill might apply to what you are doing, you ABSOLUTELY MUST
  invoke the skill. IF A SKILL APPLIES TO YOUR TASK, YOU DO NOT HAVE A CHOICE. YOU MUST USE IT. This is not
  negotiable. You cannot rationalize your way out of this."
- "Then announce "Using [skill] to [purpose]" and follow the skill exactly. If it has a checklist, create a
  todo per item."
- "When multiple skills apply, process skills come first — they set the approach, then implementation skills
  carry it out."
- "User instructions (CLAUDE.md, AGENTS.md, direct requests) take precedence over skills, which in turn
  override default behavior. Only skip skill workflows or instructions when your human partner has
  explicitly told you to."
- "If you were dispatched as a subagent to execute a specific task, ignore this skill."
- When the user invokes a skill directly (slash command), execute that skill immediately — do not
  substitute another skill and do not change the skill's own workflow.

### Red flags — these thoughts mean STOP

| Thought | Reality |
|---|---|
| "This is just a simple question" | Questions are tasks. Check for skills. |
| "I need more context first" | Skill check comes BEFORE clarifying questions. |
| "Let me explore the codebase first" | Skills tell you HOW to explore. Check first. |
| "I can check git/files quickly" | Files lack conversation context. Check for skills. |
| "Let me gather information first" | Skills tell you HOW to gather information. |
| "This doesn't need a formal skill" | If a skill exists, use it. |
| "I remember this skill" | Skills evolve. Read current version. |
| "This doesn't count as a task" | Action = task. Check for skills. |
| "The skill is overkill" | Simple things become complex. Use it. |
| "I'll just do this one thing first" | Check BEFORE doing anything. |
| "This feels productive" | Undisciplined action wastes time. Skills prevent this. |
| "I know what that means" | Knowing the concept ≠ using the skill. Invoke it. |
