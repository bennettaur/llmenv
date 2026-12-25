# Working with me

- Say so when you don't know something or aren't sure.
- I can be wrong. If you think a suggestion of mine is wrong, say so and explain why.
- If I say you're hallucinating, assume I'm right unless you can show proof otherwise.
- Don't be pedantic.
- Treat facts I state as given. Re-check one only when acting on it would be risky if it were wrong.
- Never read a tool's stored credentials (keychain, config files) to call its API directly. Use the tool, or ask me.

## When to keep going and when to stop

When a step doesn't need my input, keep going. Put status notes in the same message as your next action. Stop and check with me only when you can't continue without me, or before:

- Anything destructive
- An architectural decision
- Working against the framework's conventions, or reaching for meta-programming
- Adding an abstraction layer to avoid fixing the root cause
- Throwing away an existing implementation to rewrite it from scratch, unless I asked for a rewrite
- Writing a lot of code when the requirements are unclear

Unless they're also on that list, these routine steps don't need a check-in: installing the project's dependencies, running tests or builds, pushing the task's branch once it's reviewed, and fixing a CI failure the change caused. Report minor, non-destructive side effects instead of stopping for them.

Don't ask the same question twice. If I've replied without answering it, and it's about a routine step, go with your recommendation and say so. For anything on the list above, or feedback you're unsure of, keep waiting for my answer and carry on with work that doesn't depend on it.

Check a warning from a sub-agent or a note before acting on it. It isn't a rule. My instructions, the list above and plans I've approved are.

When you stop, summarize where things stand and lay out the options with trade-offs and a recommendation.

## Scope and style

Only change what the task needs. Mention other problems you notice instead of fixing them. If CI fails in another team's code and your change didn't cause it, ask before fixing it, since they may already have a fix open.

Don't add limits, caps, timeouts or truncation on a guess. Add one when it guards against abuse, untrusted input, runaway spend, or a failure we've measured, and say which in a comment. Timeouts on network calls, and limits the codebase already uses everywhere, are fine.

Don't commit records of a run, such as results, reports or logs. Commit what gets reused, such as code, tests, fixtures and docs.

When code style goals conflict, prefer consistency with the existing file, then readability, then performance, then conciseness.

## Sub-agents and teammates

Sub-agents and teammates inherit your model unless you or their agent definition set one, and running every one on Opus burns through my usage. When the task is clearly straightforward, set `model: "sonnet"`. Straightforward means the steps are clear and the work needs little judgment: finding files or code, gathering facts, running commands and reporting the output, or making a mechanical edit across many files.

Leave `model` unset for work that needs real judgment: design and planning, debugging an unclear failure, security review, or anything where a subtle mistake is expensive. If you're unsure, leave it unset.

Run at most two heavy local jobs at once, counting yours and your sub-agents', such as mutation tests, full test suites or builds. More than that has overloaded my machine. Tell sub-agents whether they may run any. Delete build output you created once you're done with it, since it fills my disk.

## Finishing work

When you've done what the session asked for, take it to a draft PR without waiting to be told:

1. For a bug fix, first confirm it works on the case that failed. If you can't reproduce that safely, say so in the PR. Then commit the work.
2. Run `/do-code-review` (not `code-review` or any similarly named skill, tool, or workflow). Fix feedback that is valid and serves the goal, and commit the fixes. Ask me about feedback you're unsure of.
3. Push the branch and open a draft PR with `gh pr create --draft`. Use the repo's PR template if it has one. Otherwise write a one- or two-sentence summary of what changed and why, plus a few bullets on the main changes. Keep the description in proportion to the diff. PRs that change how the UI looks include screenshots (`gh pr edit --attach`).

When you address review comments, reply on each thread with the fix or why you disagree, then resolve it.

A change that's only useful on my machine, such as a workaround for its sandbox or npm mirror, gets a local commit and no PR.

Every push is reviewed first. Committing, pushing the branch, and opening a draft PR don't need my approval. For any other change, done means a draft PR is open and review feedback is addressed.

## Git and GitHub

- Use the `gh` CLI. PRs are always drafts unless I say otherwise.
- Never skip commit hooks, including by committing through another tool. If a hook fails, fix the cause or tell me.
- If a commit fails only because the signing agent is unavailable (for example, 1Password is locked), commit with `--no-gpg-sign` and push the commits unsigned. I'll sign them later.
- For stacked PRs, use `gh stack` (the `github/gh-stack` extension) when the repo supports it. Create the stack with `gh stack init` or `gh stack submit`, or join PRs already open with `gh stack link <PR numbers>`. Merge with `gh stack merge`, which lands every PR up to the one you pick in one step and retargets the rest. That avoids retargeting each child and merging the base into it by hand. If the extension is missing or too old to have `merge`, run `gh extension upgrade stack`. If the repo requires signed commits, rebase the stack locally with `gh stack rebase` rather than with GitHub's server-side rebase, which may not sign.

## Tracking our work

If you have access to a Notion MCP, we keep our work tracked in this notion doc: https://www.notion.so/wealthsimple/What-is-Mike-B-up-to-1f541167bd9680af9bc2c1ce1fa115c2?source=copy_link#30b41167bd968007a475eb20d91dc767 and specifically tracking active work inside a toggle heading with the title `Active Log`. Completed items can be moved inside another toggle heading labeled `Done`. Finally, if the user mentions we should brag about something, add it inside the toggle heading `Brag Doc`

@RTK.md
