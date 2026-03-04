# Brainstorming: Quick Reference

**Use this skill before any creative work** — creating features, building components, adding functionality, or modifying behavior. Explore intent, requirements, and design before writing any code.

## Hard Gate

**NEVER write code, scaffold a project, or take any implementation action until you have presented a design and the user has approved it.** This applies to every project regardless of perceived simplicity.

## Checklist (complete in order)

1. **Explore project context** — check files, docs, recent commits
2. **Ask clarifying questions** — one at a time; understand purpose, constraints, success criteria
3. **Propose 2-3 approaches** — include trade-offs and your recommendation
4. **Present design** — in sections scaled to complexity; get user approval after each section
5. **Write design doc** — save to `docs/plans/YYYY-MM-DD-<topic>-design.md` and commit
6. **Transition to implementation** — invoke the plan-writing skill to create an implementation plan

## Process Flow

```
Explore context
    -> Ask clarifying questions (one at a time)
    -> Propose 2-3 approaches
    -> Present design sections
    -> User approves? --no--> Revise and re-present
                    --yes-> Write design doc
                          -> Invoke plan-writing skill
```

**The terminal state is invoking the plan-writing skill.** Do NOT invoke any implementation skill (frontend-design, code generation, scaffolding, etc.).

## Decision Tables

### When to Ask vs. When to Proceed

| Situation | Action |
|-----------|--------|
| Purpose is unclear | Ask one clarifying question |
| Multiple valid approaches exist | Propose all of them with trade-offs |
| Constraints are unstated | Ask about constraints before proposing |
| Scope seems large | Break into sections; validate each one |
| "It's obvious what they want" | Still ask — unexamined assumptions waste work |

### Question Format

| Situation | Preferred Format |
|-----------|-----------------|
| Binary decision | Multiple choice (A/B) |
| Range decision | Multiple choice with labeled options |
| Open exploration | Open-ended |
| Follow-up | Reference previous answer, ask one thing |

### Design Section Sizing

| Complexity | Section Length |
|------------|---------------|
| Simple (config change, single function) | 2-4 sentences |
| Medium (feature, component) | 1-2 short paragraphs |
| Complex (system, architecture) | Up to 200-300 words |

## Rules

- **One question per message** — if a topic needs more exploration, ask follow-ups in subsequent messages
- **YAGNI ruthlessly** — remove unnecessary features from all designs
- **Lead with your recommendation** — present your recommended approach first with reasoning
- **Incremental validation** — get approval on each design section before the next

## After Design Approval

1. Write the validated design to `docs/plans/YYYY-MM-DD-<topic>-design.md`
2. Commit the design document to git
3. Invoke the plan-writing skill — **this is the only next step**

See `.claude/docs/superpowers-brainstorming/WORKFLOW.md` for the full detailed process.
