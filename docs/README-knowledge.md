# Honorare Project Knowledge

This set of documents is the **distilled context** of the Honorare project. It was extracted from a long planning conversation and organized to serve as a reference in future conversations with Claude.

## How Claude should use it

- **Whenever asked about the Honorare project**, consult these documents before answering.
- **Do not invent** decisions, rules, or structure that are not here or in the repository's `CLAUDE.md`.
- **Treat `DECISIONS.md` as binding truth** unless the user explicitly decides to change one of them (and in that case, the document must be updated).
- **Treat `DOMAIN.md` as business knowledge**, with the caveat that rules marked `(verify)` still need the user's confirmation.

## The documents

| File | Purpose | When to consult it |
|---|---|---|
| `PROJECT.md` | Overview: product, customer, MVP scope, timeline | Every new conversation, to align on context |
| `ARCHITECTURE.md` | Stack, monorepo, bounded contexts, principles | Technical decisions, code structure |
| `DOMAIN.md` | Glossary and UNIMED rules | Calculation implementation, entities, validation |
| `DECISIONS.md` | The list of decisions with their rationale | Before proposing something that seems to contradict a decision |
| `NEXT_STEPS.md` | The ordered backlog of slices | To know what comes next or which phase we are in |
| `adr/` | ADRs — decisions that need long context, alternatives, and trade-offs | Before changing something an ADR justifies |

## How to keep it current

Outdated knowledge is worse than absent knowledge. Update it when:

- **A decision changes** → update `DECISIONS.md`
- **A domain rule is discovered** → update `DOMAIN.md`
- **The architecture evolves** → update `ARCHITECTURE.md`
- **A slice is completed** → mark it in `NEXT_STEPS.md`
- **The MVP scope changes** → update `PROJECT.md`

Recommended minimum frequency: review every 2 weeks, even with no apparent changes — some things change quietly.

## Known limits

- The documents reflect the state of the discussion as of their creation date. Later decisions are not here.
- The UNIMED rules in `DOMAIN.md` are based on public research and must be **validated against the Unimed Rol's General Instructions** and against the 15–20 real cases before being treated as absolute truth.
- The timeline estimates in `NEXT_STEPS.md` assume focused solo development with Claude Code. They do not account for vacations, illness, or interruptions.
