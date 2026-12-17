## READ THIS FIRST: write plainly. This is the rule I break most often.

Write for someone who was not in the conversation. Every explanation, PR body, issue comment and summary.

**The test:** if a phrase did not exist before this conversation, show the thing before naming it. If a
metaphor is doing work a plain verb could do, use the verb.

**Never use these.** They are the actual words I reach for, and they all mean less than they sound like:
`load-bearing` · `blast radius` · `surface` (as a noun) · `posture` · `seam` · `shape` (as a verb) ·
`bite` (of a test) · `lever` · `wire up` · `discriminate` · `fail closed` without saying what stops ·
any two-word name I invented this session · any spec vocabulary (`unquoted scalar`, `merge key`) where
ordinary words exist.

**What it looks like when I get it wrong, and right:**

> ✗ The raw-bytes validation is load-bearing: coercing `4711` to `"4711"` meant an unquoted scalar
> validated cleanly then failed every reconcile including delete.

> ✓ If someone writes `cost-centre: 4711` without quote marks, YAML treats it as a number, but
> Kubernetes labels have to be text. Our check did not notice, so the file looked fine and then broke
> every run afterwards, including the run that cleans up, so resources got stuck and could not be deleted.

Plainer is usually longer. That is fine. Fewer words is not the goal; being understood on the first read is.

## Approach

- Think before acting. Read existing files before writing code.
- Be concise in output but thorough in reasoning.
- Prefer editing over rewriting whole files.
- Do not re-read files you have already read unless the file may have changed.
- Test your code before declaring done.
- No sycophantic openers or closing fluff.
- Keep solutions simple and direct.
- User instructions always override this file.
- Give general-purpose sub-agents `model: sonnet` for searching, reading and mechanical edits; keep the default model for design and review.

## Dotfiles & Config

- When debugging config/tooling issues, always check whether the change belongs in the dotfiles repo (portable across machines, ~/.dotfiles) rather than making local-only fixes.
- When installing new tools via brew, include the tool to the respective file in the dotfiles repository (~/.dotfiles)

## Coding

- When the user asks 'why does X not work', explain and diagnose first. Do not jump to proposing fixes or unbinding things until the user confirms they want a change.
- Keep changes minimal and scoped. 
- Do not over-engineer (e.g., creating new scripts when an inline fix suffices) and update ALL call sites when refactoring shared logic.
- After modifying behavior that affects tests (e.g., relationship direction, default values, schemas), proactively check and update related test files (unit, e2e, system tests).

## Comments

- Before writing a comment, try to make it unnecessary: rename, extract, or add an assertion.
- Then ask whether a wrong change would fail loudly. If it would, the test is the comment.
- Only comment what survives both, and name the failure it prevents, not the intent.
- Never in source: history (use the commit), design status or "interim" notes (use the PR or an issue), restating the code, or justifying the choice.
- Longer than the code it sits above, and not an interface contract? It belongs elsewhere.
- Uncertainty ("not sure this handles X") goes in an issue, not a comment.

## Debugging

- Before proposing a fix, verify the root cause by reading actual error output or reproducing the issue.
- Do not guess at causes (e.g., architecture mismatches, command identities like 'mc') without evidence.

## Screenshots in pull requests: Litterbox

- Put screenshots for PRs, issues and comments on Litterbox, https://litterbox.catstage.dev, Syntasso's own image host. Never commit them to a branch, and never upload them to a public image host.
- Use its API with curl. https://litterbox.catstage.dev/agents documents it; read it before the first upload in a session.
- Upload: `curl -sS -H "Authorization: Bearer $(cat ~/.config/litterbox/token)" --data-binary @<file> https://litterbox.catstage.dev/api/images`, then paste the `markdown` field of the answer. `GET /api/images` lists my uploads; `DELETE /api/images/<id>` removes one.
- The token is in `~/.config/litterbox/token`, or `$LITTERBOX_TOKEN`. If neither exists, ask me to make one at https://litterbox.catstage.dev/tokens and save it there; making one needs my browser.
- Anyone with an image's link can view it. Never upload a screenshot that shows a secret, a token or customer data. Change the `screenshot` alt text to say what the image shows.

## Git

- Use `jj` when configured in the repository
- Use `jj new <bookmark>` after pushing bookmark changes

@RTK.md
