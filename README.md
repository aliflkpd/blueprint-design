# Blueprint Design

An agent skill for designing a product or feature from zero: generate hypotheses, converge them into concrete prototypes, and validate which ones the business actually needs. It works with any AI agent that supports the open Agent Skills format (Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, Hermes and many more), and the method can be followed in any AI chat. It encodes a step-by-step method for going from a raw brief to a deliverable ready for real stakeholders, developed by working through a real multi-asset trading platform case study end to end and refined on a real banking product design test, but the method itself is general-purpose product design, not a test-taking trick. Use it for a graded case study or take-home assignment, a 0-to-1 feature, or a real discovery effort with a business team, they all run on the same underlying process.

A blueprint isn't the building, it's what makes the building sound enough to actually construct. This skill covers the reasoning and documentation phases that generate and narrow down hypotheses before committing real effort to one, but it's built to feed directly into the real hi-fi design work that follows, not to stop at a well-organized FigJam board.

The core idea: **good product design is judged on the visible thinking, not just the final screens, whether the judge is a stakeholder deciding what to fund or a grader scoring an assignment.** This skill pushes the AI to produce evidence of that thinking at every step, documented assumptions, traceable HMW statements, real UI references instead of guesses, and a coverage check that catches gaps before they become a deduction or a stakeholder objection.

## What it does

When triggered, the AI works through a design brief in phases instead of jumping straight to screens:

1. Explain the brief in the user's terms, and list exactly which deliverables it asks for, so anything extra is a conscious choice
2. List the gaps in the brief first, then close each one: validate with users or stakeholders when you can reach them, otherwise write a labeled assumption (known, interview, design decision, open) with how to confirm it. When desk research is unclear, run a user interview or direct observation before deciding
3. Research with three kinds of sources, field interviews, the official text of rules and regulations, and how others do it, and record what was searched and not found
4. Confirm hard constraints (platform, format, language) explicitly rather than inferring them
5. Build personas grounded in the brief, with first-person pain points
6. Frame the problem as a numbered list where every line names whose problem it is, and rank the biggest problems with written criteria and a comparison table
7. Define success metrics **before any ideation**, traced to problems and pain points, curated to 3-5 primary
8. Generate How Might We statements across themes, then run a three-way coverage check (pain point, problem, and metric)
9. Prioritize (P0-P3), using "does it move a primary metric" as the strongest available reasoning
10. Converge HMWs into concrete Solution Concepts, keeping more than one candidate per HMW
11. Run the first reference scan, flows before screens (Mobbin, Lazyweb, WebSearch), looping with the previous step rather than following it
12. Write the requirements down before any screen work, as a PRD only when the brief or its readers need one
13. Run the second reference scan, pages only, narrow and per-requirement
14. Draw customer journeys per type of user, then merge them into the user flow as the last discovery step
15. Settle the design system and build it for real, in layers (`references/design-system.md`): foundations (primitive palette, semantic color variables, text styles, spacing and grid tokens), then atoms (Button, Icon, Input, Toggle, Status with properties and states as variants), then components grouped by job, then screens assembled only from instances, with an instance audit that reports zero stale overrides
16. Build the hi-fi screens in every state the brief requires, annotate the file, then audit the terminology against the real domain
17. Present the deck as a product review, with a slide that separates what is known from what is assumed
18. Hold every design to the quality rules in `references/design-quality.md`, covering WCAG 2.2 AA (computed contrast table, darker text variants for light or yellow brands, focus and input states, target sizes, error copy, reflow), the Laws of UX as concrete screen decisions, practical lessons from the Design Thinker course material (60:30:10 color, 4-based spacing, type scale, visual hierarchy, honest persuasion, no dark patterns), and an anti AI slop checklist, then report a pass, fix or not-checked line for each gate item

Three orderings in there are non-obvious and deliberate: personas come before problem framing, personas come before metrics, and metrics come before HMW. A framed problem is a problem belonging to someone, so framing first produces complaints nobody owns. You cannot say what "better" means before you know whose job you are improving. And you cannot reject an HMW without a metric to reject it against.

The raw inventory of what the brief claims is broken still happens first, while reading the brief. That is reading comprehension and needs no persona. What moves after the persona is the numbered problem list.

It also sets a strict tool split (thinking on the FigJam board, the PRD in Figma or Google Docs, screens in Figma Design, deck in Slides), a two-stage naming convention (a boring working name at the start, the real product name once the PRD exists), and describes how to keep a living markdown decision document and a parallel FigJam board in sync throughout, and how to handle reopening a decision when new information (or a stakeholder) invalidates something already "resolved."

## Install

### Any agent, one command (recommended)

Uses the open [skills CLI](https://skills.sh), which detects the agents on your machine (Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, Windsurf, Hermes and 70+ more) and installs to each one:

```bash
npx skills add aliflkpd/blueprint-design -g
```

Drop `-g` to install it for the current project only. Add `-a claude-code` (or `-a codex`, `-a cursor`, ...) to target one agent. Needs Node.js 22 or newer.

### Manual

Clone the repo into your agent's skills folder, for example:

```bash
# Claude Code
git clone https://github.com/aliflkpd/blueprint-design ~/.claude/skills/blueprint-design
# Codex and other agents that read ~/.agents/skills
git clone https://github.com/aliflkpd/blueprint-design ~/.agents/skills/blueprint-design
```

Agents pick up skills from that folder automatically.

### Claude apps (claude.ai, desktop)

Download this repo as a ZIP and upload it as a custom skill in Claude's settings.

### Any other AI chat

Attach `SKILL.md` to a project or conversation and ask the AI to follow it for your brief. You lose automatic triggering, but the method is the same.

## Usage

You don't need to invoke this by name. It's designed to trigger automatically when you:
- Are designing a product or feature from zero and want to generate hypotheses before committing to one
- Share a case study document or take-home design brief (a compressed instance of the same process)
- Ask to work through personas, HMW statements, problem framing, or prioritization for a design exercise
- Want a living decision log alongside a FigJam board while designing
- Are deciding on a UI interaction pattern and should check real references first
- Need to prep decisions or prototypes for a real discussion and validation with business stakeholders

You can also invoke it explicitly if you use it as a slash command or reference it by name, depending on your agent (for example `/blueprint-design` in Claude Code).

## Notes

- This skill assumes access to FigJam (via the Figma MCP plugin) and web/visual research tools (WebSearch, and optionally Mobbin/Lazyweb MCP plugins) for the reference-gathering phases. Without those, the reasoning phases (assumptions, HMW, prioritization, gap analysis) still work fine, the AI will just skip the parts that need a specific tool it doesn't have.
- Written from one real case study, but the phases are domain-agnostic and apply equally to real 0-to-1 product work. It has not yet been tested across a wide variety of case study types or real business briefs (contribution and feedback welcome).

## License

MIT, see `LICENSE`.
