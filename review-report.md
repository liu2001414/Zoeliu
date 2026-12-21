# 08 Review report

## Scope and sources

Codex reviewed one paragraph on 21 December 2026 in [Trace a README change to its commit](user-guide.md#trace-a-readme-change-to-its-commit). The review focused on the result check for technical writing students using GitHub.com in a desktop browser. I used [GitHub's Blame documentation](https://docs.github.com/en/repositories/working-with-files/using-files/viewing-and-understanding-files#viewing-the-line-by-line-revision-history-for-a-file) and the [FAQ link commit](https://github.com/liu2001414/Zoeliu/commit/64801639dab13bb721a47421840870f1abd18bbb) as evidence.

## AI review and decision

**Prompt.** Review only the result-check paragraph under “Trace a README change to its commit.” Follow the [project editing instructions](AGENTS.md). Suggest one wording change that helps a first-time reader identify the correct lines in the GitHub diff. Preserve product facts, conditions, and interface labels. State what the browser check needs to confirm.

**Original.** In the `README.md` diff, confirm that your new wording appears in the added lines. If you replaced text, confirm that the old wording appears in the removed lines. Check that the commit message describes that same change.

**Codex suggestion.** Find your new wording on a line marked `+` in the `README.md` diff. If you replaced text, find the previous wording on a line marked `-`. Check that the commit message describes the change you found.

**Decision.** Accepted. The markers give a first-time reader something specific to look for. The replacement instruction still applies only when earlier wording was replaced.

## Feedback and checks

- **Peer feedback recorded.** In [Session 7 PR #1](https://github.com/liu2001414/Zoeliu/pull/1), a classmate said the second FAQ explained why a preview needs a commit and why the reader should reopen README on the same branch. The [reply](https://github.com/liu2001414/Zoeliu/pull/1#issuecomment-7904710698) recorded the decision to keep that answer.
- **Task test passed.** From the repository home page in desktop Edge, Codex opened `README.md`, selected **Blame**, and found the line linking the FAQ. The commit message beside that line opened `6480163`. Its `README.md` diff showed the FAQ link as a `+` line, and the message described the change. The original heading appeared with a `-` marker in an [earlier README replacement diff](https://github.com/liu2001414/Zoeliu/commit/78463ce71f084e10d4f5f2756450c846711092ad).
- **Navigation passed.** The project’s README links point to the quick start, user guide, FAQ, editing instructions, and this report. The user guide’s Blame screenshot and the earlier practice tutorial resolve in the repository. The [FAQ answer on Blame](faq.md#how-can-i-find-the-commit-that-last-changed-a-readme-line) matches the route tested above.

## Limits

This test used a signed-in desktop browser and an existing commit. Saving a new README draft, branch restrictions, and the workflow on mobile were outside this test. Codex proposed the wording and carried out the checks described above.
