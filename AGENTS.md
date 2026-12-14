# AGENTS.md

Repository guidance for coding agents.

## Core Principles (CRITICAL)

**Less is more. The simplest solution is the best solution.** The action hierarchy for every change: **Delete > Replace > Add**.

1. **Solve at the owner**: Put behavior in the code path that owns or observes it. For fixes, never guard a symptom with a staleness check, initialization flag, skip-first-call branch, or `try/except` around broken logic; relocate the trigger and delete the wrong path. For features, extend the existing owner rather than creating a parallel abstraction.
2. **Search and reuse first**: Search the whole repository before creating a feature, component, helper, workflow, or utility. Reuse or adapt what exists, consolidate in-scope duplication in the shared owner, and delete duplicate paths. Three similar lines beat a helper nobody else calls.
3. **Delete and modify existing code before creating new code**: Bugfixes are net-negative by default unless deletion and relocation are demonstrably impossible. A new file must first prove it cannot fit cleanly in an existing owner.
4. **Keep scope minimal**: Implement only the simplest complete solution. Avoid impossible-state handling, speculative flags, compatibility shims, policy scaffolding, and unrelated cleanup. Tests are out of scope by default — rely on existing coverage and focused validation; only an uncovered, high-risk regression path justifies minimal new test code.
5. **Ship zero-regression, production-ready changes**: Understand what you remove instead of retaining broken code as insurance. Remove unused imports, functions, types, files, and comments; run relevant cleanup checks; and thoroughly debug and validate the changed owner. Do not break existing features or workflows unless the PR intentionally removes them with evidence.

**Review gate:** for every addition, the reviewer decides whether deleting or changing existing code would have fixed the problem instead — if it would, that is a blocking finding. A missing or thin PR description is never itself a finding.

NEVER push to `main`. NEVER force push. Always start work in a new git worktree (`git worktree add`) on a feature branch and open a PR — never edit the primary checkout directly, it may hold in-flight work.

## PR Workflow

After opening a PR:

1. Wait for the automated PR review and auto-format commit from Ultralytics Actions (`format.yml`), then pull and address every finding.
2. Review the full diff in-session against the Core Principles, performance, and the review gate above, then batch the fixes into one commit and push. After each round of bot or human commits, pull and resume the same reviewer on `<last-reviewed-sha>..HEAD` plus anything that delta could have invalidated. Repeat until the local head matches the live head.
3. Hand off or merge only on a clean final pass: one cold full-diff review returning LGTM with no findings, on a head that is still live at merge time.
4. Never fight other commits: Ultralytics Actions may push commits, and multiple users may work on the same PR. `git pull --rebase` before pushing; never reset or revert commits you did not author.
5. After the PR merges, clean up: remove local worktrees and branches for it, then `git checkout main && git pull`.

## Commands

```bash
python3 -c "import yaml; exec(yaml.safe_load(open('.github/workflows/ci.yml'))['jobs']['Lint']['steps'][2]['run'])"
claude --plugin-dir plugins/yolo
```

The first runs the CI `Lint` validator (format, metadata, and manifests only, never examples or facts); the second loads this checkout instead of the cached installed plugin. Ground package facts in `yolo checks`, `yolo cfg`, and the `ultralytics` source at the pinned version, and Platform facts in the live docs and `ul cloud <resource> <operation> --help`.

## Where to look

- Skills → `plugins/yolo/skills/<name>/` (`SKILL.md`, `agents/openai.yaml`, flat companion `.md` catalogs). Every directory there is treated as a skill.
- Manifests → `plugins/yolo/.claude-plugin/plugin.json` and `.codex-plugin/plugin.json` must agree on `name`, `version`, `description`, `skills`; root marketplaces `.claude-plugin/` and `.agents/plugins/` point at `./plugins/yolo`.
- Releasing → bump `version` in all three `plugins/yolo` manifests; on merge `publish.yml` tags `vX.Y.Z` and releases with the Codex ZIP and an SBOM. Antigravity CLI installs from `main` without a release.
- `plugins/ultralytics/` → separate connector plugin with one skill and the same MCP endpoint in `.codex-plugin/mcp.json` (OpenAI) and `mcp_config.json` (Antigravity). Keep OpenAI review cases in `.codex-plugin/plugin.json` and upload the OpenAI ZIP manually at https://platform.openai.com/plugins.
- Adding or renaming a skill → also update the skill tables in both READMEs, the routing table in `plugins/yolo/skills/yolo/SKILL.md`, and the Skill dropdowns in `.github/ISSUE_TEMPLATE/`.

## Conventions

- `SKILL.md` frontmatter is exactly `name` and `description` and must be the file's first bytes (no license header, blank line, or vendor keys). House style: `description: >` with one indented line saying when to use the skill (trigger keywords, not workflow) and which sibling to use instead where skills border.
- Keep each `SKILL.md` body under Antigravity CLI's 24,000-byte limit. Version-volatile catalogs (weights, arguments, export matrix, Solutions) live in flat companion `.md` files linked from `## Related pages`; update those, not the bodies, when defaults change.
- Package facts are pinned to `ultralytics` v8.4.235 (READMEs, this file, bug-report placeholder, catalog headings); grep for it when re-pinning. `platform-cli` is unpinned and defers to the installed CLI and live `/openapi.json`.
- Stage skills open with a Platform section, then the local path (`yolo-tuning` puts `## Compare experiments in Platform` after its playbook); training, inference, and export have a `## Troubleshooting` table. House style: `key=value` arguments (never `--flags`), YOLO26 as the default, no "v" in YOLO11/YOLO26 (only YOLOv8/YOLOv10), `best.pt` for inference and `last.pt` only with `resume=True`, `stream=True` for video, `quantize=` rather than the deprecated `half=`/`int8=`.
- Markdown prose is one line per paragraph or list item; Prettier never rejoins hard-wrapped lines. Markdown and JSON files carry no license header. Use canonical Ultralytics URLs without trailing slashes.

## Pitfalls

- `plugins/yolo/` is what Anthropic's and OpenAI's directories receive: keep CI, scripts, and contributor docs out. Anthropic refuses files there by content type (only Markdown, text, JSON, YAML, common images; the `icon` SVG is exempt), `#!` scripts, package manager configs, and `AGENTS.md`/`CLAUDE.md`/`CLAUDE.local.md`; the `Lint` job checks only names, content types, and the prose patterns below.
- Shipped text must not show download-and-run commands or tell users to put a credential in their environment or on a command line. Anthropic's credential scanner reads prose as shell: never write a bare `export`, `env`, `set`, `printenv`, or `pass` right after `|` or `;`. Treat Platform sign-in as needed only to run commands, link https://docs.ultralytics.com/platform/account/api-keys, and write keys as `YOUR_API_KEY`. Anthropic refused v0.5.1 for these; validate shipped-text changes in the Source step of a new submission at https://claude.ai/directory/manage (path `plugins/yolo`; submits nothing).
