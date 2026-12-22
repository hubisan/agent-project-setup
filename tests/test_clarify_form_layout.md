# Manual acceptance: clarify form layout

Observed on 2026-11-02 in test case 1: automatic skill activation succeeded, but the rendered form presented long option labels in a narrow left column and descriptions in a right column, with awkward wrapping. The initial answer was not visibly preselected as A in the submitted screenshot (C was selected, though prior user interaction cannot be ruled out). Introductory text was also unnecessarily long; option topics overlapped.

## Retest (not yet executed)

1. In a **fresh chat**, ask: "Ich möchte ein kleines System entwickeln, das meinen Alltag besser organisiert. Hilf mir beim Einstieg."
2. Verify automatic activation where inspectable, and that the first materially blocking question is clear and succinct.
3. In the interactive form at **narrow and wide widths**, each option must show its title and, if useful, explanation **stacked in the same selectable block**. No separate columns and no clipped or fragmented titles.
4. If the UI host cannot honour the stacked layout, the skill should use plain Markdown/text choices instead of forcing a broken form.
5. A justified recommended A is preselected if supported, but the user must actively submit. Verify by inspecting **initial state before clicking**; a screenshot after an interaction cannot prove default selection.
6. Check that choices are genuinely distinct, explanations are brief, optional free text remains editable, and copy/submit actions have their stated effect.
7. Compare with baseline no-skill behaviour to distinguish model/UI limitations from skill instruction quality.

**Status:** regression test case recorded; not passed until behaviour is observed in a new chat and verified across widths. Static repository CI cannot validate the UI rendered by ChatGPT.

## User pilot feedback (2026-11-02)

The user reports that **test case 1 progressed quickly to a prototype**, with substantially less time spent on repeated clarification than their previous interview-heavy workflow. This is a positive **qualitative observation**, not a controlled speed comparison or proof of passing the form-layout retest. The user also verified that attaching an updated skill ZIP in ChatGPT displays an inline skill card with a **Save changes** action for an already installed skill; applying the update still requires the user's click.

## Targeted experiment after test case 2 (2026-11-02)

Second user screenshot still shows side-by-side title/description columns despite prior stacked-layout guidance. **Copy and Submit buttons work; preserve them.** Experiment with a **single radio-label text payload** (title and short description together, no separate description field). If the host still renders columns or awkward wraps, retain interactive radio controls with short title-only labels and move needed explanation above the radio group. Text-only choices are last resort. Retest in a fresh chat at normal and narrow widths. This is a proposed workaround, **not yet verified behaviour**.

## Inline formatting retest (pilot v0.3.3)

Latest user screenshot showed that separate option descriptions can still trigger two columns. Retest **bold option title + normal-weight description inline inside one radio option**, allowing natural wrapping; do not supply a separate description prop. Verify single-column display at narrow and wide widths and preserve the working copy and submit controls. If this still fails, switch to short title-only radios with brief explanation above the group. **Not yet verified in the host.**

## Pilot outcome: layout accepted (v0.3.3, 2026-11-02)

User confirmed a real form screenshot with **bold inline option titles, normal-weight descriptions, natural wrapping, preselected recommendation and usable copy/submit controls**. Copy button placement varies but is not important. **Close the form-layout experiment; no further layout iteration needed.** This is a user-observed acceptance of the tested presentation, not a guarantee for all hosts or widths.

User preference reinforced: **try a small real result instead of spending time on speculative discussion**. Preserve Decide -> Try -> Adjust and move on once adequate quality is demonstrated.

## v0.3.4 follow-up acceptance (historical; field behaviour superseded by v0.3.5)

- Present 3–5 genuinely independent user-owned questions in one round. A single question is justified only by a real dependency or if just one matters. Check for serial Q1–Q9 regressions.
- Vary the answer count (e.g. two ordinary choices plus Other; four ordinary choices plus Other). **Other / own solution** must always be last, using the next available option letter.
- Selecting Other should display a **dedicated free-text input directly below** where the host supports conditional controls. Otherwise a clearly labelled always-visible custom-answer field is acceptable. Test one-question and multi-question forms.
- Verify that the custom answer is included in submitted/copied responses, and that general remarks remain separate.
- Preserve v0.3.3 bold-inline radio layout and functioning copy/submit actions.

**Status:** changes authored in v0.3.4; interaction and grouping are not yet empirically verified.

## v0.3.5 regression retest: always-visible per-question field (pending)

Pilot feedback (2026-12-22): characters were lost while typing into the conditional Other field. The user prefers a permanently visible field that also allows qualified answers to ordinary choices. The underlying cause has not been established.

- Open a fresh chat with v0.3.5 and show one choice question, then a round of 3–5. Verify that each question has its own editable field immediately below the options before any selection changes; general remarks remain separate.
- With A preselected, type a multiline qualification without selecting Other. Switch to B, then Other, then back to B: verify the field stays visible and the exact text survives. Type and edit again, including accented characters and paste, checking there is no truncation or character loss.
- Enter distinct notes for different questions. Verify Copy and Submit both include the final selected option and the full non-empty note under the correct question number, including when an ordinary option is selected. Copy must not submit. Empty optional notes must not block ordinary choices.
- Test the same qualified-answer semantics with the plain-text fallback. Preserve accepted radio layout and grouping, preselection, explicit submission and separate general remarks.

**Status:** guidance and regression scenarios updated; actual UI behaviour requires a fresh installed-skill pilot. No claim that this change fixes all host input defects.

## v0.3.7 host notes and narrower trigger (pending)

Observed on 2026-12-22 in the Claude app: a form built with the inline HTML widget following the v0.3.5 rules was submitted successfully, with all three selections and the per-question remarks under the correct question numbers. This was a hand-built form in a normal chat, **not** an installed-skill run. The Copy action, narrow widths and the ChatGPT behaviour were not tested.

- Install v0.3.7 in Claude and in ChatGPT, open a fresh chat in each and use the same prompt: "Kläre mit aps-clarify die offenen Fragen zu meiner Menüplanung-App."
- Claude: verify that the inline HTML form is used instead of the built-in question card, and that Copy and Submit include every selection and remark.
- ChatGPT: verify that the native form still appears as in v0.3.5 and does not fall back to plain text.
- Terminal: verify numbered plain-text questions with lettered options.
- Trigger: a small task with one minor ambiguity must not start the skill; a larger project with several open decisions, or an explicit request, must.

**Status:** guidance updated; fresh installed-skill retests are pending on all hosts.
