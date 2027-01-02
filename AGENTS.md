# AGENTS.md

## Core Principles

**Delete > Replace > Add.** The best change removes code, the next best edits what exists, and new code is the last resort, because every line kept costs review, maintenance and runtime. Duplicated code, and work spent improving code that should not exist, are our most common failures. Apply these to code you write and to code you review:

1. **Question it first.** Reason from first principles, not from the code or request as given: what real problem does this solve, and what breaks without it? Never optimize, extend or fix something that should not exist. When it solves no real problem for anyone, outside users included, delete it if it is in scope, otherwise say so before building on it.
2. **Deduplicate: modify existing code before adding new code.** Most duplication is new code written where existing code should have changed. Before adding a function, component, route, setting, workflow or file, search the whole repository for code that already does the job or nearly does it. Search for what the code does (the calls, constants, messages and strings it would contain), because a copy rarely has the same name. Then change that code to cover the new case: add a parameter or hook, or extract the shared part and call it from both places. Never copy a function, parent method or component to change one step, and never paste the same block into several places. When you add a shared owner, move every existing copy to it and delete the old code in the same PR. When the same change belongs in two copies, merge them first. Before opening a PR, compare every addition with the rest of the diff and with existing code outside it, and merge any copies. Keep two similar pieces only when they must behave differently, cannot share code, or merging them would leave more code, never because merging them is more work.
3. **Fix causes, not symptoms, without growing the code.** Change the code that causes the problem instead of hiding it behind a guard, flag, retry or `try/except`, or keeping two copies of state in sync. A bug fix should add no net lines of code, not counting docs and comments: correct the faulty lines, or delete what made the bug possible. If it cannot, add the fewest lines that solve it, and be able to say what breaks without each one.
4. **Keep it small: every line must earn its place.** Build the simplest complete solution to the problem at hand: no speculative options, compatibility shims, helpers with one caller, handling for states that cannot occur, or unrelated cleanup. There is no fixed line limit, but the more code a PR adds, not counting docs and comments, the stronger its reason must be for why it cannot be smaller. Add a test only for a high-risk path that existing tests miss.
5. **Keep it fast.** Do not add latency, memory, network calls, bundle size or cost that the result does not need. Look for repeated work, extra requests and queries, and sequential calls that could be batched. When you touch a hot path or claim a speedup, measure the complete operation before and after, and drop an optimization that does not earn its code.
6. **Ship it working.** Keep existing behavior unless removing it is the point of the change and the evidence shows nobody needs it. Run the real changed path, but never against production, remove everything the change leaves unused, and say what you did not verify.

**Review gate: duplication comes first, before looking for bugs.** Take each function, method, component, route, script and block of several lines the diff under review adds, one by one but with the searches batched, and search for its twin as principle 2 describes: in the rest of its file and parent class, elsewhere in the diff, and in the rest of the repository. Report every twin as a blocking finding, with the other copy's `file:line` and the change that leaves one owner, unless the code shows that a principle 2 exception applies. Then ask whether each addition should exist at all, whether deleting or modifying existing code would have been enough, and whether it makes anything measurably slower than the result needs. Those are blocking findings too, never suggestions. Judge the code, not the PR's title or description: they may be missing, outdated or wrong, and that is never a finding.

**Follow-up reviews finish a review, they do not start it over.** Check that earlier findings are settled, then review everything that changed since the last review as strictly as the first time, including fixes the reviewer asked for. On code that was already reviewed, raise something new only if it is HIGH or CRITICAL. Accept a maintainer's decision, and any rejection that holds up in the code. In every review, give the smallest fix for each finding, preferably one that deletes or changes lines, and never ask for a guard, option, test or abstraction that the problem does not need.

## PR Workflow

Work on a feature branch in a new git worktree (`git fetch origin main && git worktree add --no-track ../<name> -b <branch> origin/main`), because the primary checkout may hold in-flight work. Read your full diff against the Core Principles and fix what you find, then open a PR. Never push to `main` and never force-push. After opening a PR:

1. **Wait for the `actions` check and the review**, then pull. The check pushes an auto-format commit when needed. `UltralyticsAssistant` posts the opening review, except on PRs opened by bots or by that account. Every push runs the check, so a green check does not mean that a review you requested has arrived: look for the review itself.
2. **Handle every finding**, from `UltralyticsAssistant` and from people, suggestions included. Check each one against the code and the Core Principles first, since reviewers can be wrong:
   - **Accept:** fix it at its owner, everywhere it applies, push all fixes together, and reply with the commit.
   - **Reject:** reply with the evidence. Reject a finding whose fix would add code for a case that does not happen.
   - **Do not let fixes grow the PR.** Look first for the fix that deletes or changes code. When a round of fixes adds more code than it removes, ask whether the code that attracts the findings should exist at all.

   Reply in the finding's own thread and resolve it, or in the PR discussion if it has no thread. When you reject a person's finding, leave it for them to resolve. Silence is not an answer: the next review reads those replies.

3. **Request a new review** (`gh pr edit <number> --add-reviewer UltralyticsAssistant`) once your fixes are pushed, your replies are posted and the `actions` check for that push has finished, because a push does not start one. Then repeat from step 1. Skip it on that account's own PRs, when its last review left nothing blocking open on the live head, or when no commit or reply followed that review. Make **at most 3 requests per PR**, counting everyone's. Never flip code back and forth between findings: keep the version that fits the Core Principles and say why in the thread. Handle the last requested review like the others, then stop requesting. If a serious finding is still open, the approach is usually wrong: reconsider the change from principle 1, and comment on the PR with what is open and what you recommend, for a maintainer to decide.
4. **Read the full diff once more** against the Core Principles, or have a fresh agent do it when the automated review failed or did not run. Call the PR ready, or merge it, only when that read is clean on the live head, checks pass, every finding is answered, and no serious finding or person's objection is open.
5. **Share the branch.** Bots and people push to it too: `git pull --rebase` before pushing, and never reset or revert commits you did not author.
6. **Clean up after the merge:** remove the PR's worktree and branch, and fast-forward local `main` if nobody is working in it.

## Commands

```bash
python3 -c "import yaml; exec(yaml.safe_load(open('.github/workflows/ci.yml'))['jobs']['Lint']['steps'][2]['run'])" # CI's skill and manifest checks
claude plugin validate --profile directory --strict plugins/yolo                                                     # part of Anthropic's directory checks
claude --plugin-dir plugins/yolo                                                                                     # try this checkout instead of the installed plugin
```

None of these checks whether a fact is true. Check package facts with `yolo checks`, `yolo cfg` and the `ultralytics` source at the pinned version, and Platform facts in the live docs, `/openapi.json` and `ul cloud <resource> <operation> --help`.

## What depends on this repository

- **Names and paths under `plugins/yolo` are a public interface. Do not move or rename anything there without changing what reads it first.** Ask AI on Ultralytics Platform downloads `plugins/yolo/skills/platform-cli/SKILL.md` and `workflows.md` from `main` when it is built. Users install `yolo@ultralytics`, or `plugins/yolo` by its GitHub URL (Antigravity CLI), and both plugin directories hold listings made from that folder.
- **A merge to `main` reaches users without a release:** Ask AI within hours, and everyone who installs from this repository. Ask AI gets only those two `platform-cli` files, so what it needs cannot live in another skill or a new companion file. Its users are already signed in, so `platform-cli` must not make sign-in an unconditional first step.
- **The Anthropic and OpenAI directories serve the last version they approved.** To release, bump `version` in all three `plugins/yolo` manifests: on merge, `publish.yml` tags it and attaches the ZIP for the OpenAI upload.
- **`plugins/ultralytics` is a separate, OpenAI-only plugin for the MCP server**, because OpenAI cannot add a server to a published skills-only plugin, and the YOLO skills must install without an account. Other apps connect to the server itself; an Antigravity package for it was tried and removed (#66, #67). CI neither checks nor releases this folder: zip it and upload it by hand at https://platform.openai.com/plugins. Keep the OAuth URLs in its `mcp.json`, since the upload fails without them.

## Conventions

- A change to `README.md` needs the same change in `README.zh-CN.md`.
- To add a skill, also add it to the skill tables in both READMEs, the routing table in `plugins/yolo/skills/yolo/SKILL.md`, and the Skill dropdowns in `.github/ISSUE_TEMPLATE/`.
- The READMEs name the pinned `ultralytics` version. Search for that version to find every place to change when re-pinning. A fact that is true only in a later release must name that release, or wait for the re-pin. `platform-cli` has no pin and defers to the installed CLI.
- Put facts that change with versions (weights, arguments, export formats, Solutions) in the companion `.md` files, not in `SKILL.md`. Antigravity CLI cuts a `SKILL.md` body off at 24,000 bytes, and `platform-cli` is close to that.
- A skill's `description` says when to use it and which sibling to use instead where two skills meet, not what its workflow is.
- Write `key=value` arguments, YOLO26 as the default model, and no "v" in YOLO11 or YOLO26.
- Write each Markdown paragraph or list item on one line: the formatter does not rejoin wrapped lines.
- These copies are deliberate: the three `plugins/yolo` manifests (one per app), and `logo.svg` in both plugins, because each upload must contain its own.

## Pitfalls

The plugin directories scan everything in `plugins/yolo` and refuse a version, or warn that they may refuse the next one, for reasons that CI checks only in part:

- Keep scripts, package manager configs, and contributor or agent instruction files out of that folder.
- Skills and the plugin README must not show download-and-run commands, tell users to put a credential in their environment or on a command line, or tell them to add an MCP server. Link https://docs.ultralytics.com/platform/account/api-keys for sign-in, and write a key in code as `YOUR_API_KEY`.
- Anthropic's scanner reads prose as shell. After `|` or `;`, a bare `export`, `env`, `set`, `printenv` or `pass` counts as a command that leaks credentials, so reword the sentence.
- `plugins/yolo/README.md` must list everything the skills make an agent run, send or fetch. Update it when a skill adds one.

After changing shipped text, run the full scan in the Source step of a new submission at https://claude.ai/directory/manage (path `plugins/yolo`), which submits nothing by itself.
