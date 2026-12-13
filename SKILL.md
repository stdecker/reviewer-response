---
name: reviewer-response
description: Build a point-by-point response to reviewers for the user's own manuscript or grant resubmission - parse the decision letter into numbered comments, map each to the manuscript change, draft replies in the user's academic voice that keep their rebuttals firm, and produce the response letter plus a change list. Use whenever the user shares reviewer comments, a decision letter, a "major/minor revision", a summary statement, or asks to respond to reviewers, write a rebuttal, draft an Introduction to a resubmitted application, or track revisions, even if they only paste the reviews. Not for writing a peer review of someone else's work.
---

# reviewer-response

Turn a decision letter into a response letter the user can submit. The editor reads it to decide whether the paper is now acceptable; reviewers read it to see whether they were heard. A good response is easy to check: every comment quoted, a direct answer, and exactly where the change is.

Follow `lgtm` closely here. Section 2 of it is the important part: **when the user says a reviewer is wrong, the reply says so**, politely and with evidence. It doesn't turn into "we thank the reviewer and have softened the claim." If you think the rebuttal is weak, write it as the user stated it and flag your concern separately. Prose follows `beep-boop-not`, Academic register.

## Confidentiality check first

This skill is for responses to reviews of **the user's own** work. If the material is a manuscript or grant they have been asked to review, stop and say so. Confidential peer-review material shouldn't go into AI tools, and NIH prohibits it for applications under review. The reviews of their own paper are theirs to work with, but don't send them or unpublished data to outside search tools; search with keywords.

## Step 1: Parse

Read the decision letter, reviews, summary statement (for grants) and current manuscript. Split the reviews into atomic comments: one request or criticism each, even when a reviewer packs three into a paragraph. Number them R1.1, R1.2, R2.1... (Editor comments as E.1). Quote each verbatim.

Tag each comment:
- **Type**: new experiment/analysis, clarification, text change, citation, presentation (figures, typos), or disagreement/misunderstanding
- **Effort**: quick, moderate, major (new data)
- **Overlap**: note when reviewers ask for the same thing, so the answers stay consistent and can cross-reference ("see also our response to R1.3")

## Step 2: Triage with the user

Show the numbered list as a compact table (ID, one-line summary, type, effort, overlap). Then ask how the user wants to handle the ones that aren't obvious: which to accept, which to rebut, which new experiments they will actually do. Don't draft rebuttals or promise experiments before they decide. Those are scientific calls that belong to the author, and the letter commits them.

For a comment that looks like a misunderstanding, say what in the manuscript probably caused it. Often the right answer is a rebuttal plus a clarifying sentence in the text.

## Step 3: Draft the replies

Each reply follows the same shape:

> **Reviewer 1, Comment 3.** [verbatim comment, in italics]
>
> **Response:** [direct answer in the first sentence: we agree and have done X / we respectfully disagree because Y] [evidence: data, citation, or reasoning] [what changed and where]
>
> **Changes:** Page X, lines Y–Z (or Methods, "Statistical analysis"; Figure 4C). [Quote the new or revised text when it's short.]

Writing rules:
- Thank reviewers once at the top of each reviewer's section, not in every reply. "We thank the reviewer for this comment" twenty times reads as filler.
- Answer first, explain second.
- For a rebuttal, give the evidence (their data, a cited paper, a methodological reason). Acknowledge what's fair in the comment if the user agrees it is, then hold the position. "We respectfully disagree" is fine. Apologizing for the design is not, unless the user wants it.
- For new data, report the result with numbers in the user's style and point to the new figure or supplement.
- Don't promise anything the user didn't decide to do. Placeholders for anything they haven't supplied: "[new n]", "[p value]", "[page/line]".
- Citations added in replies go through `cite-check`.

## Step 4: Manuscript changes

If the user wants the manuscript edited too, make only the changes the replies describe, nothing else (lgtm scope). Keep a change log of each edit (comment ID, location, old → new text) so page and line numbers in the letter can be filled in at the end. Remind the user to regenerate line numbers after the final edit, because they shift.

For journals that want a tracked-changes version, produce the edited .docx and say which changes to accept in Word, or a marked-up copy if the `docx` skill can produce tracked changes.

## Step 5: Assemble

Output:
1. **Response letter** (.docx or Markdown): short cover paragraph to the editor (what was done overall, 3–5 sentences, in the user's voice), then all replies in order. Grant resubmissions get the NIH Introduction format instead (see below).
2. **Change list**: comment ID → location → status (done / placeholder / pending new data).
3. **Open items**: placeholders and decisions still needed, at the top.

Offer, in one line, a `council` review-mode pass on the letter, with the role set to the toughest reviewer.

## NIH resubmission (A1) Introduction

The Introduction to a resubmitted application is limited to 1 page (check the current NOFO and the SF424 instructions, since limits can change). It summarizes the substantial changes in response to the summary statement, organized by the main criticisms rather than reviewer by reviewer. It must not argue with the reviewers at length. Changes in the Research Strategy are marked as the instructions say (bracketing, indenting or a change of typeface, not color alone). Use `nih-grant-check` on the full application afterward.
