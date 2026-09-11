# Blueprint Design

A Claude Code skill for designing a product or feature from zero: generate hypotheses, converge them into concrete prototypes, and validate which ones the business actually needs. It encodes a step-by-step method for going from a raw brief to a deliverable ready for real stakeholders, developed by working through a real multi-asset trading platform case study end to end, but the method itself is general-purpose product design, not a test-taking trick. Use it for a graded case study or take-home assignment, a 0-to-1 feature, or a real discovery effort with a business team, they all run on the same underlying process.

A blueprint isn't the building, it's what makes the building sound enough to actually construct. This skill covers the reasoning and documentation phases that generate and narrow down hypotheses before committing real effort to one, but it's built to feed directly into the real hi-fi design work that follows, not to stop at a well-organized FigJam board.

The core idea: **good product design is judged on the visible thinking, not just the final screens, whether the judge is a stakeholder deciding what to fund or a grader scoring an assignment.** This skill pushes Claude to produce evidence of that thinking at every step, documented assumptions, traceable HMW statements, real UI references instead of guesses, and a coverage check that catches gaps before they become a deduction or a stakeholder objection.

## What it does

When triggered, Claude will work through a design brief in phases instead of jumping straight to screens:

1. Explain the brief in the user's terms, without assuming domain fluency
2. Lock explicit assumptions before designing (with research backing numbers, not guesses)
3. Confirm hard constraints (platform, format, language) explicitly rather than inferring them
4. Build personas grounded in the brief, with first-person pain points
5. Frame the problem as a numbered list where every line names whose problem it is, separating what the brief states from what you inferred
6. Define success metrics **before any ideation**, traced to problems and pain points, curated to 3-5 primary
7. Generate How Might We statements across themes, then run a three-way coverage check (pain point, problem, and metric)
8. Prioritize (P0-P3), using "does it move a primary metric" as the strongest available reasoning
9. Converge HMWs into concrete Solution Concepts, keeping more than one candidate per HMW
10. Run the first reference scan, flows before screens (Mobbin, Lazyweb, WebSearch), looping with the previous step rather than following it
11. Turn the solution concepts into a PRD, so requirements are written, prioritized, traced, and testable before any screen work starts, including the key journeys that fix what order things happen in
12. Run the second reference scan, pages only, narrow and per-requirement now that the PRD says what each one has to accomplish
13. Only then design the user flow, expanding those journeys into branches, error paths, and default states
14. Settle the design system, by adopting the one the user already owns, building only what the flow needs, or recommending one with the tradeoff named
15. Build the hi-fi screens, then audit whether the terminology and units actually read like the real domain instead of a consumer default
16. Present the deck as a product review for stakeholders rather than a case-study submission, cohesive with the product's own design language and traceable back to every requirement or validated decision

Three orderings in there are non-obvious and deliberate: personas come before problem framing, personas come before metrics, and metrics come before HMW. A framed problem is a problem belonging to someone, so framing first produces complaints nobody owns. You cannot say what "better" means before you know whose job you are improving. And you cannot reject an HMW without a metric to reject it against.

The raw inventory of what the brief claims is broken still happens first, while reading the brief. That is reading comprehension and needs no persona. What moves after the persona is the numbered problem list.

It also sets a strict tool split (thinking on the FigJam board, the PRD in Figma or Google Docs, screens in Figma Design, deck in Slides), a two-stage naming convention (a boring working name at the start, the real product name once the PRD exists), and describes how to keep a living markdown decision document and a parallel FigJam board in sync throughout, and how to handle reopening a decision when new information (or a stakeholder) invalidates something already "resolved."

## Install

Copy the folder into your personal skills directory:

```bash
cp -r blueprint-design ~/.claude/skills/
```

Or clone this repo directly into `~/.claude/skills/` if it's the only thing in it.

Claude Code picks up skills automatically from that directory. No restart or configuration needed.

## Usage

You don't need to invoke this by name. It's designed to trigger automatically when you:
- Are designing a product or feature from zero and want to generate hypotheses before committing to one
- Share a case study document or take-home design brief (a compressed instance of the same process)
- Ask to work through personas, HMW statements, problem framing, or prioritization for a design exercise
- Want a living decision log alongside a FigJam board while designing
- Are deciding on a UI interaction pattern and should check real references first
- Need to prep decisions or prototypes for a real discussion and validation with business stakeholders

You can also invoke it explicitly if you use it as a slash command or reference it by name, depending on your Claude Code setup.

## Notes

- This skill assumes access to FigJam (via the Figma MCP plugin) and web/visual research tools (WebSearch, and optionally Mobbin/Lazyweb MCP plugins) for the reference-gathering phases. Without those, the reasoning phases (assumptions, HMW, prioritization, gap analysis) still work fine, Claude will just skip the parts that need a specific tool it doesn't have.
- Written from one real case study, but the phases are domain-agnostic and apply equally to real 0-to-1 product work. It has not yet been tested across a wide variety of case study types or real business briefs (contribution and feedback welcome).

## License

MIT, see `LICENSE`.
