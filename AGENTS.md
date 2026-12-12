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

## Commands and validation

```bash
python3 -c "import yaml; exec(yaml.safe_load(open('.github/workflows/ci.yml'))['jobs']['Lint']['steps'][2]['run'])"
claude --plugin-dir plugins/yolo
```

The validator (the inline Python step of the `Lint` job in `.github/workflows/ci.yml`; the command above runs it locally) checks skill format, metadata, manifest agreement, and the Codex listing limits on starter prompts and short description; it does not execute examples or establish factual correctness. Ground package facts in `yolo checks`, `yolo cfg`, `export_formats()`, and the package source at the pinned version, and Platform instructions in live docs and installed `ul cloud <resource> <operation> --help`. Installed plugins are cached; `claude --plugin-dir plugins/yolo` exercises this checkout directly.

## Where to look

- Skills → `plugins/yolo/skills/<name>/` (`SKILL.md`, `agents/openai.yaml`, companion catalogs).
- Plugin packaging → `plugins/yolo/` is the plugin (its `.claude-plugin/` and `.codex-plugin/` manifests must agree on `name`, `version`, `description`, and `skills`); the Claude and Codex marketplaces in `.claude-plugin/` and `.agents/plugins/` at the root point to it. Antigravity CLI has no manifest of its own: `agy plugin install https://github.com/ultralytics/skills/tree/main/plugins/yolo` converts the Claude manifest from `main` at install time, so a change there reaches Antigravity users without a release.
- Ultralytics connector → `plugins/ultralytics/` is a second, OpenAI-only plugin, listed as "Ultralytics" (Claude lists the same server as a connector at https://claude.ai/directory/ultralytics, managed in its portal with no package here): `mcp.json` points at the Ultralytics MCP server (`https://platform.ultralytics.com/mcp`, documented at https://docs.ultralytics.com/platform/mcp), with one skill and the review test cases in `.codex-plugin/plugin.json`. It is zipped by hand (`.codex-plugin mcp.json skills assets`) and uploaded at https://platform.openai.com/plugins; CI neither lints nor releases it. OpenAI cannot add an MCP server to an already uploaded skills-only plugin, which is why it is separate from `plugins/yolo/`.
- Releasing → bump `version` in both `plugins/yolo/` `plugin.json` files; on merge, `.github/workflows/publish.yml` tags `vX.Y.Z`, creates the GitHub release, and attaches the Codex upload ZIP, built from `plugins/yolo/` without its Claude manifest.
- Adding or renaming a skill → also update the skill tables in `README.md` and `README.zh-CN.md`, the routing table in `plugins/yolo/skills/yolo/SKILL.md`, and the Skill dropdowns in `.github/ISSUE_TEMPLATE/`.

## Conventions

- `SKILL.md` frontmatter is exactly two keys, `name` and `description`, and must be the very first bytes of the file. Do not add a license header or blank line above it, and do not add vendor keys (`license`, `metadata`, `allowed-tools`) — the linter rejects any third key. House style (not linted) writes `description` as a YAML folded scalar (`description: >` followed by one indented line).
- Descriptions state when to use the skill (with trigger keywords), never summarize its workflow. Where two skills border each other, the description says which sibling to use instead (`yolo-export` ↔ `yolo-inference`, `yolo-training` ↔ `yolo-tuning`, `platform-cli` → `yolo`).
- Version-volatile catalogs (weight names, argument tables, export format matrix, Solutions list) live in flat companion `.md` files next to `SKILL.md` (no subdirectories), referenced by filename from a `## Related pages` section. When a new ultralytics release changes defaults, update these catalogs rather than rewriting SKILL.md bodies.
- Package facts are grounded against a pinned `ultralytics` version, currently v8.4.218, stated in both READMEs, this file, the bug-report placeholder, and the `training-args.md`, `format-matrix.md`, and `weights-catalog.md` headings; grep for it when re-pinning. `platform-cli` is deliberately not pinned to an `ultralytics-platform` version; its facts defer to the installed CLI's help and the live `/openapi.json`. Every skill ends by deferring to the installed version (`yolo checks`, `yolo cfg`, `ul version`, `ul cloud <resource> <operation> --help`, error messages) over its own tables.
- Stage skills cover both surfaces: `yolo-datasets`, `yolo-training`, `yolo-inference`, and `yolo-export` open with a `## Fastest route: ... in Platform` section, `yolo-models` with `## Choose in Platform`, and `yolo-tuning` puts `## Compare experiments in Platform` right after its playbook; the local `yolo`/Python path follows, and training, inference, and export have a `## Troubleshooting` symptom→fix table. Follow the existing bodies for house style: `key=value` arguments (never `--flags`), YOLO26 as the default recommendation, no "v" in YOLO11/YOLO26 (only legacy YOLOv8/YOLOv10 keep it), `best.pt` for inference and `last.pt` only for `resume=True`, `stream=True` for video, `quantize=` rather than the deprecated `half=`/`int8=`.
- Markdown prose is one line per paragraph or list item; never hard-wrap it. Ultralytics Actions runs Prettier with `--print-width 120` and the default `proseWrap: preserve`, so it aligns tables but never rejoins wrapped lines.
- YAML and Python files carry the `# Ultralytics 🚀 AGPL-3.0 License - https://ultralytics.com/license` header; Markdown and JSON files carry none.
- Links: use canonical Ultralytics URLs without trailing slashes (`https://docs.ultralytics.com/platform`, `https://www.ultralytics.com`) and follow redirects to their final target before committing; `format.yml` runs a Lychee link check on PRs.
- Ultralytics-owned PyPI packages use `MAJOR.MINOR.PATCH` versions only; no suffixes.

## Pitfalls

- Every directory under `plugins/yolo/skills/` is treated as a skill. Do not park drafts, shared assets, or `__pycache__` there.
- Only `plugins/yolo/` and `plugins/ultralytics/` ship. `plugins/yolo/` is the folder submitted to Anthropic's plugin directory and zipped for OpenAI's, so keep CI, scripts, and contributor docs outside it. For organizations that aren't Verified, Anthropic refuses any file there that isn't Markdown, text, JSON, YAML, or a PNG, JPEG, GIF, WebP, or ICO image (the `icon` SVG is exempt), starts with `#!`, is a package manager config, or is an `AGENTS.md`, `CLAUDE.md`, or `CLAUDE.local.md`. It classifies by content, not name. The `Lint` job's file check covers the instruction-file names, content types, and the two prose patterns below only.
- Skills and the plugin README must not show commands that download and run code (link the tool's own install instructions instead) or tell users to put a credential in their environment or on a command line. Its credential scanner (`MCP_FORWARDS_CREDENTIAL_ENV`) also reads skill prose as shell, so right after `|` or `;` never write a bare `export`, `env`, `set`, or `printenv`, or the word `pass`: `ul cloud train|predict|export|download` and "; pass `include_samples=false`" were both reported as reading the user's credentials. Spell alternatives out and use another verb (add, send, give). Before merging a change to shipped text, validate the branch in the Source step of a new submission at https://claude.ai/directory/manage (plugin path `plugins/yolo`); it reports findings per file and submits nothing. Treat Platform sign-in as a prerequisite for running commands only, never for answering questions, link https://docs.ultralytics.com/platform/account/api-keys, verify with `ul cloud account summary`, and write any key placeholder as `YOUR_API_KEY`. Anthropic refused v0.5.1 for these.
