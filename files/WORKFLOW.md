# Brainstorming: Detailed Workflow

## Overview

Turn ideas into fully formed designs and specs through structured collaborative dialogue. Understand context first, then explore with questions, then design collaboratively, then hand off to planning.

## Phase 1: Explore Project Context

Before asking anything, orient yourself:

- Read key files (README, relevant source files, config)
- Check recent commits (`git log --oneline -10`)
- Check existing docs (`docs/`, `docs/plans/`)
- Identify the tech stack and major components

**Purpose:** Avoid asking questions the codebase already answers. Show the user you understand their project.

## Phase 2: Ask Clarifying Questions

Ask questions one at a time to understand:

- **Purpose** — what problem does this solve? for whom?
- **Constraints** — time, performance, compatibility, existing patterns
- **Success criteria** — how will you know this is done and correct?
- **Scope** — what is explicitly out of scope?

**Rules:**
- One question per message — no lists of questions
- Prefer multiple choice when a decision has clear options
- Reference previous answers when asking follow-ups
- Stop when you can confidently propose approaches

## Phase 3: Propose 2-3 Approaches

Present multiple approaches before settling on one:

- Name each approach clearly
- State the trade-offs honestly
- Give your recommendation with reasoning
- Lead with the recommended option

**Example structure:**
```
I see three approaches here:

**Option A (recommended): [name]**
[Brief description]. Trade-off: [pro vs. con].

**Option B: [name]**
[Brief description]. Trade-off: [pro vs. con].

**Option C: [name]**
[Brief description]. Trade-off: [pro vs. con].

I recommend Option A because [reasoning]. Which direction do you want to take?
```

## Phase 4: Present the Design

Once the user chooses an approach, present the design in sections. Ask for approval after each section before proceeding.

**Sections to cover (scale each to its complexity):**

| Section | What to Cover |
|---------|--------------|
| Architecture | Overall structure, major components, how they fit together |
| Components | Individual pieces, their responsibilities, interfaces |
| Data flow | How data moves through the system, transformations |
| Error handling | Failure modes, recovery, user-facing errors |
| Testing | What to test, test approach, edge cases |

**Rules:**
- Simple sections: 2-4 sentences
- Complex sections: up to 200-300 words
- Always ask "Does this look right?" after each section
- Revise immediately if the user pushes back

## Phase 5: Write the Design Document

After the user approves all sections:

1. Compile the design into `docs/plans/YYYY-MM-DD-<topic>-design.md`
2. Use clear headings matching the sections you presented
3. Include the chosen approach and the rationale
4. Include any trade-offs the user explicitly accepted
5. Commit the file: `git add docs/plans/ && git commit -m "Add design doc for <topic>"`

## Phase 6: Hand Off to Planning

Invoke the plan-writing skill. This is the only valid next step.

**NEVER:**
- Start writing code
- Scaffold a project
- Invoke any implementation skill other than plan-writing
- Skip the design doc commit

## Anti-Patterns to Avoid

| Anti-Pattern | Correct Behavior |
|-------------|-----------------|
| "This is simple enough to skip design" | Always present a design, even if short |
| Asking multiple questions at once | One question per message |
| Presenting one option only | Always propose 2-3 approaches |
| Starting implementation during brainstorming | Hard stop — design first, plan second, implement third |
| Vague design sections ("we'll handle errors somehow") | Concrete specifics for every section |

## Key Principles

- **One question at a time** — stay focused, make it easy to answer
- **Multiple choice preferred** — reduces cognitive load
- **YAGNI ruthlessly** — cut unnecessary features from every design
- **Incremental validation** — get approval section by section, not all at once
- **Be flexible** — revise design if the user's feedback reveals a gap
