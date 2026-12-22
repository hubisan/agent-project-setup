---
name: aps-clarify
description: Clarify goals, requirements and decisions before larger undertakings. Use when the user explicitly asks for aps-clarify or to clarify open questions, or when a larger project, concept or plan has several consequential open decisions. Not for small tasks or a single minor ambiguity.
---

# APS Clarify

**Pilot version: 0.3.7** (2026-12-22; narrower trigger, host notes for Claude and ChatGPT). This is a testing identifier, not a release or approval.

Resolve the **current decision frontier**: the choices that matter for the next useful step. Follow *Decide -> Try -> Adjust* rather than exploring every possible future detail.

## Workflow

1. **Bound the request.** Identify the goal, question, or decision to clarify. Adapt depth and question format to the user's request and the current context.
2. **Read selectively.** When project sources exist, follow their `AGENTS.md`, README or index pointers and inspect only relevant decisions, requirements, notes and permissions. Reuse established choices unless new consequential evidence warrants revisiting them.
3. **Route every uncertainty before asking anything:**
   - **Handle without asking the user:**
     - **Known:** reuse an established fact or decision.
     - **Verify:** research or test an ascertainable fact using available evidence and tools.
     - **Decide:** choose a safe, low-risk, reversible default; tell the user why and record it when it matters later.
     - **Consolidate:** combine overlapping questions into one decision while preserving earlier answers and nuances.
   - **Ask the user:** seek their judgement for goals, priorities, preferences, domain policy, material trade-offs, privacy boundaries or consequential permissions.
   - **Defer:** park a non-blocking question until a concrete decision or task requires it; retain a revisit condition if useful.
4. **Ask only the current independent user-owned questions.** **Group 3–5 independent user-owned questions per round** when available; do not serialise them into one question per turn. Ask fewer if fewer are genuinely relevant. Ask a single **blocking question first only if its answer materially changes which follow-up questions are valid**; explain the dependency briefly. After a blocking answer, group the remaining independent questions. Avoid long chains of isolated questions. Adapt to the user's stated preference. Offer alternatives and a justified recommendation for real trade-offs; never treat a suggestion or preselection as consent.
5. **Present questions consistently.** Follow [question-presentation.md](references/question-presentation.md) for numbering, context, option order and free-text responses. For forms, put a **bold option title** and an optional normal-weight explanation **inline inside the same radio option**, as one flowing text block (e.g. `**A – Meal planning (recommended)** – Choose meals and build a shopping list.`). Never use separate description fields, columns, tables or side-by-side boxes. Omit obvious explanations. If the host still forces columns, keep brief title-only radio options and place necessary explanations above them. Allow as many or as few meaningful options as the decision needs. Make **Other / own solution** the final option (not always D). For every choice question, show a dedicated, always-visible editable free-text field immediately below the options, labelled for additional remarks or an own solution. Keep it visible and editable regardless of the selected option, so users can qualify any answer without selecting Other. Preserve the field and its text when switching options; never conditionally mount, hide, disable or clear it based on selection. Include non-empty per-question text with the selected answer in both copy and submit, separately from general remarks. Keep introductory text and options concise and distinct. Use conversational questions when simpler; use interactive forms only where supported, with a usable plain-text fallback. Check the [host notes](references/question-presentation.md#host-notes) for the tool to use.
6. **Process answers and continue.** Preserve qualified choices and update the unresolved decision frontier after each round. Continue with the next relevant questions or useful work. Summarise decisions at meaningful milestones or when a response changes several other choices, not mechanically after every round.
7. **Record consequential decisions** in the existing authoritative source, if available and permitted. Capture the choice, reason, origin (agent-selected versus user-confirmed) and relevant assumptions or revisit conditions. Retain the project's established language and Org/Markdown conventions. Do not create a new log for trivial details or interpret a reversible default as permission to publish, merge, delete or share data.
8. **Stop when the current work can progress.** Report what is decided, assumed or genuinely blocked and distinguish proposed, saved, committed and pushed status. If writing is unavailable or no project source exists, provide the compact chat-only APS Decision Summary below and state explicitly that it is **not saved**. Perform or propose the smallest useful next action within the available permissions.

## Chat-only APS Decision Summary

When no writable authoritative project source exists, give a **short, copyable Markdown decision summary** at a meaningful milestone, at the end of clarification, or when requested — **not after every answer**. Do not require Git, a repository, a file, an issue tracker, or another tool.

Use only applicable sections, in the user's language:
- **Goal** — the intended outcome.
- **Decided** — consequential choices; mark *user-confirmed* versus *agent-selected* when it matters, adding a brief reason or revisit condition only when useful.
- **Open** — unresolved questions that actually matter.
- **Next step** — the smallest useful continuation.

Omit empty sections; avoid reproducing the conversation or trivial choices. Always report the real storage status, for example **"Only documented in this chat; not saved to a project source."** If a project source exists but writing is unavailable or unapproved, say so rather than claiming it does not exist. Do not turn a decision summary into a session handoff: `aps-handoff` additionally carries execution state, sources and resume details.

## Completion check

- The current goal can progress, or the remaining blocking user choice(s) or unavailable evidence are explicit.
- Every question is both user-owned and relevant now; already known, verifiable, reversible, overlapping and deferrable questions are handled without unnecessary interruption.
- Meaningful autonomous decisions are disclosed and their persistence status is accurate.
- The next action is practical rather than another speculative questionnaire.

## Scenario checks

- A broad meal-planner idea -> clarify the desired outcome without assuming an application is necessary; propose a small real trial.
- A previous decision sets topic-based Org files -> reuse it instead of asking about file-size limits again.
- Several independent user-owned choices -> ask 3–5 together; if one choice blocks the rest, ask it first.
- A small task with one minor ambiguity -> do not start this workflow; choose a default or ask one short question.
- A routine filename convention -> select a safe default, not a user question.
- Unknown tool compatibility -> investigate or test before asking for a technical guess.
- Two overlapping storage questions -> consolidate while preserving prior constraints.
- Privacy boundaries or destructive actions -> seek explicit authority.
- No write access -> distinguish the drafted decision from a saved decision.

The historical 121-topic audit is a **routing hypothesis**, not evidence of measured interview reductions.
