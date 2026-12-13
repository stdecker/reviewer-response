# reviewer-response

A Claude skill that turns a decision letter into a submittable point-by-point response, for your own manuscript or grant resubmission.

The editor reads the response to decide whether the paper is now acceptable; the reviewers read it to see whether they were heard. So a good letter is easy to check: every comment quoted, a direct answer, and exactly where the change is.

## What it does

1. Splits the reviews into atomic comments — one request each, even when a reviewer packs three into a paragraph — numbered R1.1, R1.2, and tagged by type, effort and overlap.
2. Shows the triage table and stops. Which comments to accept, which to rebut, and which experiments to actually run are scientific calls that belong to the author, and the letter commits them.
3. Drafts the replies: answer in the first sentence, then the evidence, then what changed and where.
4. Keeps a change log so page and line numbers can be filled in at the end.
5. Assembles the letter, the change list, and the open items.

Also covers the NIH A1 Introduction, which is organized by criticism rather than by reviewer and has its own page limit.

## The part that matters

**When the author says a reviewer is wrong, the reply says so.** It doesn't quietly become "we thank the reviewer and have softened the claim." If the rebuttal looks weak, the skill writes it as stated and raises the concern separately.

It also refuses to work on reviews of *someone else's* manuscript or grant — that material is confidential, and NIH prohibits putting applications under review into AI tools.

## Requirements

- `docx` skill for Word input and output
- `cite-check` for any citations added in replies
- `council` for an optional adversarial read of the finished letter
- Companion skills, not bundled: `lgtm` (especially its rule on stated positions) and `beep-boop-not`

## Install

```bash
git clone <this repo> ~/.claude/skills/reviewer-response
```

## Status

Not yet run end to end.

## License

Copyright (C) 2026 Stephen Decker

Licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE).

You may use, modify and redistribute this, including commercially. Derivative
works must carry the same license and keep this notice, so the credit and the
freedoms travel together.
