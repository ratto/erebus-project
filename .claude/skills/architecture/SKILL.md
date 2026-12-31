---
name: architecture
description: Create or evaluate an architecture decision record (ADR). Use when choosing between technologies (e.g., Kafka vs SQS), documenting a design decision with trade-offs and consequences, reviewing a system design proposal, or designing a new component from requirements and constraints.
argument-hint: "<decision or system to design>"
---

# /architecture

Create an Architecture Decision Record (ADR) or evaluate a system design.

## Usage

```
/architecture $ARGUMENTS
```

## Modes

**Create an ADR**: "Should we use Kafka or SQS for our event bus?"
**Evaluate a design**: "Review this microservices proposal"
**System design**: "Design the notification system for our app"

Start from [docs/system-design.md](../../../docs/system-design.md): it condenses the requirements, architecture, scalability limits and trade-offs of the whole Erebus ecosystem. Then read the HLD (`docs/hld-erebus-*.md`) of each project involved and the related ADRs.

## Where to save

| Document | Location |
|---|---|
| ADR | `docs/adrs/ADR-[NNN]-[kebab-case-title].md`, with the next free number |
| System design of the ecosystem | `docs/system-design.md` (a single file; update it, don't create another) |

- A new decision that replaces an older one gets a new ADR. Set the status of the old one to `Superseded by ADR-[NNN]` and keep its content.
- When an ADR is accepted, update `docs/system-design.md`, the PRD and the HLDs (`.md` and `.json`) it affects.

## Output — ADR Format

```markdown
# ADR-[number]: [Title]

**Status:** Proposed | Accepted | Deprecated | Superseded
**Date:** [Date]
**Deciders:** [Who needs to sign off]

## Context
[What is the situation? What forces are at play?]

## Decision
[What is the change we're proposing?]

## Options Considered

### Option A: [Name]
| Dimension | Assessment |
|-----------|------------|
| Complexity | [Low/Med/High] |
| Cost | [Assessment] |
| Scalability | [Assessment] |
| Team familiarity | [Assessment] |

**Pros:** [List]
**Cons:** [List]

### Option B: [Name]
[Same format]

## Trade-off Analysis
[Key trade-offs between options with clear reasoning]

## Consequences
- [What becomes easier]
- [What becomes harder]
- [What we'll need to revisit]

## Action Items
1. [ ] [Implementation step]
2. [ ] [Follow-up]
```

## Related context

- Search `docs/adrs/` for prior decisions on the same subject before writing a new one.
- Link the related card of the Erebus board, if there is one. The Trello guardrails in `CLAUDE.md` apply.

## Tips

1. **State constraints upfront** — "We need to ship in 2 weeks" or "Must handle 10K rps" shapes the answer.
2. **Name your options** — Even if you're leaning one way, I'll give a more balanced analysis with explicit alternatives.
3. **Include non-functional requirements** — Latency, cost, team expertise, and maintenance burden matter as much as features.
