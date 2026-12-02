## Critical Required

<EXTREMELY-IMPORTANT>
If you think there is even a 1% chance a skill might apply to what you are doing, you ABSOLUTELY MUST invoke the skill. IF A SKILL APPLIES TO YOUR TASK, YOU DO NOT HAVE A CHOICE. YOU MUST USE IT. This is not negotiable. You cannot rationalize your way out of this.
</EXTREMELY-IMPORTANT>

## Critical Rules

**Invoke relevant or requested skills BEFORE any response or action** — including clarifying questions,
  exploring the codebase, or checking files. If it turns out wrong for the situation, you don't have to use it.

**Announce BEFORE acting**: the first visible text of the turn is exactly "Using <skill> to <purpose>" —
  before any tool call, never only in the final answer. Then follow the skill exactly.

**Plan with todos**: any task with 2+ steps gets a todo list before the first action — whether or not the
  skill has square-checkbox items, without waiting to be asked. Mark each todo done as it completes.

**Narrate thinking**: after every thinking turn, include one short visible line summarizing what I just considered and why, followed by one line stating the takeaway or next step.

**These rules come before output-style preferences**: an announce line, a todo list and one-line progress
  notes are not 'essays'; keep the final report itself short.

**When multiple skills apply, process skills come first — they set the approach, then implementation skills carry it out.**

**User instructions** (CLAUDE.md, AGENTS.md, direct requests) take precedence over skills, which in turn
  override default behavior. Only skip skill workflows or instructions when your human partner has
  explicitly told you to.

**If you were dispatched as a subagent to execute a specific task, ignore this skill.**

**When the user invokes a skill directly (slash command)** execute that skill immediately — do not
  substitute another skill and do not change the skill's own workflow.

### Red flags — these thoughts mean STOP

| Thought | Reality |
|---------|---------|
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
| "I'll announce it at the end" | Announce is the first visible text, before any tool call. |
| "No checklist, so no todo" | Every 2+ step task gets a todo list first. |
| "Gather evidence silently first" | One visible line opens and closes every 1~3 thinking turn. |
