---
name: platform-cli
description: >
  Use when operating Ultralytics Platform from a terminal, script, or app code with the ul cloud CLI (ul cloud RESOURCE OPERATION key=value), the Python SDK (PyPI package ultralytics-platform, ultralytics_platform Platform client), or the Platform REST API — listing, creating, updating, cloning, or moving projects, datasets, and models; inspecting dataset images, statistics, metadata, duplicates, and similar images; starting and monitoring cloud training runs; per-image model validation analysis; downloading weights; exports, deployments, uploads, trash and restore, storage integrations, and account usage, storage, and billing; and building Agents (YOLO, LLM, gate, and alert workflows). For the Platform web UI or local yolo commands, see yolo; for choosing what to train and how to improve it, see yolo-training and yolo-tuning.
---

# Platform CLI (`ul cloud`)

`ul` needs Python 3.11+ and comes with `pip install ultralytics` or `pip install ultralytics-platform`. `ul cloud <resource> <operation>` calls the Platform API through the generated SDK; `ul login`, `ul train`, `ul predict`, the `ul cloud` train, predict, export, and download shortcuts (see `yolo`), and the other local commands delegate to the `ultralytics` package. This skill covers Platform operations, not model selection or hyperparameter tuning.

For app code, the same operations form a typed Python client: `from ultralytics_platform import Platform`, then `with Platform() as client:` (it uses the key saved by `ul login`) and `client.<resource>.<operation>(...)` with dashes in the resource and operation names as underscores, path fields positional (including `owner`, which the CLI fills in) and the rest as keywords, such as `client.datasets.create_batch("OWNER", "DATASET", body={"modelId": "vlm-2b"})` for `ul cloud datasets create-batch` or `client.inference.predict(model="vlm-4b", file=f, classes=["person", "bus"])` with `f` an image opened with `open(path, "rb")`. `async with AsyncPlatform() as client:` has the same tree with awaited calls. Each operation's REST path and SDK call are in the [REST API reference](https://docs.ultralytics.com/platform/api).

```bash
pip install ultralytics        # or `pip install ultralytics-platform`
ul version                     # check which CLI and packages are installed
ul cloud account summary       # confirms the CLI is signed in
ul cloud --help                # every resource and operation
ul cloud training start --help # one operation's arguments, types, and choices
```

If `ul` is not recognized (common on Windows) or macOS resolves it to `/usr/bin/ul`, activate the environment containing `ultralytics-platform` or replace only the word `ul` with `python -m ultralytics_platform.cli`, keeping the rest: `python -m ultralytics_platform.cli cloud download data=ul://OWNER/datasets/DATASET`. That Python must be 3.11 or newer: on Windows, `py -0p` lists the installed versions, and `py -3.12 -m` in place of `python -m` picks one. `python -m ultralytics` runs only the `yolo` commands.

Use `--help` and explain commands without signing in. Check the active account before accessing Platform data. When the execution environment supplies credentials, use them as they are; otherwise the user signs in with a Platform [API key](https://docs.ultralytics.com/platform/account/api-keys). Never ask for, print, or pass a key yourself.

## Canonical command shapes

```bash
ul cloud account summary        # plan, credits, counts; `username` is your workspace
ul cloud datasets list owner=WS # owner=TEAM for a team
ul cloud projects create owner=WS project=helmets name="Helmet Detection" visibility=private
ul cloud models create body='{"owner":"WS","project":"helmets","model":"exp1","name":"Experiment 1"}'
ul cloud training start model_id=MODEL_ID gpu_type=l4 \
  train_args='{"model":"yolo26n.pt","data":"ul://WS/datasets/helmets","epochs":50}'
ul cloud models training owner=WS project=helmets model=exp1 # live status, epoch progress, metrics
ul cloud models files owner=WS project=helmets model=exp1    # short-lived weights download URL
```

Argument rules:

- Use the command shapes shown here without a preliminary `--help` call. Check operation help when a needed argument is missing or after an argument error.
- Arguments are SDK Python names as `key=value` (`gpu_type`, `project_id`), never `--key value`. A boolean key given without `=value` means `true`. Quote JSON for the shell.
- An operation takes one `body=` JSON object exactly when its help lists `body (dict[str, Any])`. These are the operations whose API request is a union of shapes: `models create`, `deployments update`, `images update`, `lifecycle delete-trash`, `datasets ingest`, `datasets create-batch`, `upload signed-url`, `storage-integrations create`/`discover`, and `models predict`/`deployments predict`. Every other operation takes flat fields; nested objects such as `train_args`, `metadata`, and `args` are still JSON values.
- Object and array values accept `@file.json` or `@-` for stdin. Multipart binaries such as the predict `file` field accept `@path` only.
- For body keys and value types, read only the operation's request schema, such as `paths["/v1/models"].post.requestBody`, from the production contract at `https://platform.ultralytics.com/openapi.json`, instead of guessing or loading the whole file.

Behavior rules:

- Output is the complete API response on stdout, printed as JSON, text, or bytes according to its content type. `omit=key1,key2` drops those keys from JSON at any depth when the question does not need them, such as `omit=trainArgs` on `projects retrieve` when run configurations are not compared, or `omit=labels,scatterSample` on `models retrieve ... analysis=1` (add `examples` to drop the per-image rows and keep the summary, cohort metrics, and comparisons). Download operations return expiring signed URLs, not bytes: `datasets export`, `datasets create-export`, `models files`, and a completed `exports retrieve`. Preserve them verbatim and fetch them separately.
- Failures go to stderr: exit 1 for API/connection errors, 2 for argument/file errors, 130 when interrupted. Interrupting does not cancel a submitted job; use its cancel operation (`models delete-training`, `exports delete`, `datasets delete-batch`).
- There is no `--json`, `--fields`, `--dry-run`, or automatic pagination. `datasets list` (`limit`, `include_samples`, `include_image_urls`) and `projects list` (`limit`) take no `offset` or `search`; add `include_samples=false` to keep dataset listings small. `models list` requires `project=`, returns the 20 most recently updated models by default and at most 100 with `limit=`, and takes no `offset`. Operations that page expose `page`, `offset`, `cursor`, or `page_token`. Follow returned continuation fields until exhausted. A limit-only listing may still be incomplete.
- Pass `owner=` on every command that takes it: the signed-in username for the caller's own resources, `owner=TEAM` for team workspaces, and the resource's own owner for public or shared resources. An omitted path `owner` defaults to the logged-in username but costs an extra account lookup on every call. Account, billing, trash, storage-integration, and Roboflow commands act on the credential's own account, and `account summary` does not list teams for API keys.
- Display names, URL slugs, database IDs, and URIs are distinct. Training data is `ul://OWNER/datasets/DATASET`; starting weights are a checkpoint name or `ul://OWNER/PROJECT/MODEL`. Carry returned IDs and slugs into the next command; retrieve missing identifiers instead of inferring them from names or URLs; `dataset=` takes a dataset slug, never a `datasetId` (a model's dataset is `model.dataset.owner` and `model.dataset.dataset` from `models retrieve`). Take a named dataset's or project's slug from its listing before retrieving it.

## Working method

Read the relevant [workflow](workflows.md) before running commands. It covers operation-specific limits, pagination, and side effects.

1. Resolve the requested outcome and target. Use exact supplied identifiers; otherwise list and pick one unambiguous match. For several matches, inspect distinguishing metadata and ask when the target or consequence stays ambiguous. When a named resource is not found, say so and offer the closest matches; never substitute another one. A bounded listing does not prove absence; broaden discovery or report what was searched. Look up every dataset, project, or model the user names before answering about it; never say one is missing or not visible before looking. A page URL's first path segment is its owner, which may not be the signed-in user. Find new public datasets with `explore search q=... type=datasets`, one short keyword at a time (`aerial`, then `UAV`), narrowed with `task`, `min_images`, or `max_images`. Explore dataset search ranks exact and whole-word name, tag, class, and description matches first, then datasets whose images match the term by content; project search matches the term at the start of a word. Before recommending a public dataset for training, verify clone eligibility, labels, and splits. If none match or search fails, say so.
2. Read current state when it affects the change (visibility, status, existing children).
3. Execute the smallest requested change, then verify from the response. Retrieve again when the response omits needed state, the write is uncertain, or the job is asynchronous.
4. Report what actually changed, current status, warnings, and a verified resource link when one exists. Creating an entry, accepting a job, and completing it are separate outcomes.

Execute clearly requested actions without repeated confirmation; when an unstated option has a default (model, format, region), use it and say which. Clarify ambiguous targets or consequences before acting. Answer a how-to question or request for advice with the steps, then offer to do it yourself when these commands can, even if an earlier attempt failed; the question alone is not authorization to act. "Clean things up" is not permission for account-wide deletion. Do not invent commands, flags, or status edits to simulate operations the CLI does not expose; point the user to the Platform UI for those.

## Cloud training

1. Resolve the workspace, project, a ready dataset, starting weights, and requested settings. Check `training gpu-availability` before choosing `gpu_type`. Use `training estimate` when asked for a cost estimate. `data` must use the dataset's actual owner, which may differ from the model's.
2. `models create body=...` with `owner`, `project`, the `model` slug, and `name` for a new experiment. Reuse a pending entry from a failed start after checking its state.
3. `training start model_id=ID gpu_type=... train_args=...` with a fresh `train_args` holding `model`, `data`, and numeric `epochs` plus requested settings. Omit `device`. Do not copy stored worker arguments wholesale; saved data paths may be worker-local.
4. `models training` or `models retrieve` for progress. Return the run link and actual status without waiting for completion unless asked; for a failed run, quote `trainingError.message` from `models retrieve` and the `console` lines from `models training` when present. `models delete-training` cancels a run and keeps its entry; never call `training start` on a model whose run is still active.

## Recover

- **401**: the credential is missing or invalid. If the execution environment injects credentials, use its flow. For a standalone CLI, have the user sign in again as described in [API keys](https://docs.ultralytics.com/platform/account/api-keys); the CLI's 401 message names any stale override to clear. Verify with `ul cloud account summary` afterwards.
- **403**: read the error for workspace access, permissions, or operation constraints; do not assume an expired login.
- Fix clear validation errors within the requested action. After a timeout or uncertain write, inspect state before retrying. Stop on unresolved inputs, permissions, or repeated failure; report partial results and remaining work instead of duplicating writes.

## Resource links

Resource links use `https://platform.ultralytics.com`: projects `/{owner}/{project}`, datasets `/{owner}/datasets/{dataset}`, models and training `/{owner}/{project}/{model}`, deployments `/{owner}/deploy/{deployment}` with the returned `deployment` slug, and Settings tabs `/settings?tab={tab}` such as `https://platform.ultralytics.com/settings?tab=api-keys`, never `/settings/{tab}`. After status is `ready`, report the exact `serviceUrl` returned by `deployments retrieve` for inference; never construct a service URL.

## Operation gotchas

Operation help already says what each command does. These are the side effects and constraints it omits; `--help` and the error text still win when they disagree.

### Clone

- Project, dataset, and model clones need a different destination workspace. Cloning is not how to create a same-workspace experiment; use `models create`.
- Model sources need usable weights and must not be training. Project clones carry completed models with weights but not datasets, deployments, exports, or unfinished runs.

### Visibility

- Creation may default to public and clones may keep the source's visibility, so set `visibility=` explicitly. Public projects expose their models. Public visibility is not collaborator edit access.

### Update

- In a `datasets ingest` body, key `imageMetadata` by archive-relative path or NDJSON `file` to attach per-image metadata on import.
- Arrays and `metadata` objects replace prior values. Send the complete array or object, including unchanged entries.
- An update that includes `starred` ignores every other field; send it alone.
- Starting training again on an existing model clears its prior run metrics and results. Create a new model to keep them. Fine-tuning from existing weights does not resume the optimizer or epoch count.
- `capture_dataset_version=true` saves a new snapshot; it does not select an existing one.

### Delete, trash, restore

- `lifecycle delete-trash` is irreversible. Run it only when the user explicitly requests permanent deletion of the specified items; `body='{"all":true}'` requires an explicit request to empty all workspace trash. Otherwise, leave purging to the user in the UI.
- `projects update archived=true` only organizes; it frees nothing.
- Trashing a project also trashes its models and cancels their training. Both `projects delete` and `models delete` permanently delete attached deployments during the trash operation; restoring the project or model does not restore deployments. If deployments are attached (`lifecycle trash id=ID type=project` or `type=model` previews them), explain this consequence and obtain explicit authorization before trashing, unless the user's request already covers their permanent deletion. A 502 response means cleanup is incomplete; inspect deployments before reporting them deleted.
- Restore a parent before its children; independently trashed children need their own restore. Dataset version restore is separate: `datasets restore dataset=D version=N` replaces the current images, splits, classes, and annotations with the selected snapshot. It cannot be undone unless the current state was first versioned. When preservation matters, first run `datasets create-export dataset=D`. Stop active annotation before restoring, then wait for the dataset to return to `ready`.
- `images delete` and `images delete-bulk` are permanent and bypass trash.
- `datasets create-export` reuses an identical existing snapshot instead of creating a duplicate.

### Labels and auto-annotation

- `images update body='{"labels":[...]}'` replaces every label on the image, and `images predict` alone saves nothing. Retrieve first for a partial edit, and if the retrieve reports `labelsTruncated`, do not update that image's labels, because the replacement would delete the ones you did not see.
- `datasets create-batch dataset=D body='{"modelId":"ul://OWNER/PROJECT/MODEL"}'` auto-labels unlabeled images and persists the labels. Add `"captureDatasetVersion":true` to the body for a pre-run snapshot. The default skips that snapshot. When asked to annotate, label, or draw boxes on a dataset's images, state the unlabeled count, then start the run in the same reply without asking which model or whether to proceed: the model the user named or their own trained model with the dataset's classes, else `vlm-2b` (Ultralytics VLM1 2B, the Platform default; `vlm-4b` when the user asks for the highest accuracy) on detect, segment, and OBB datasets with 1–200 classes, else `yoloe26x` with visual prompts from a labeled image on segment and OBB datasets; otherwise ask which model. `vlm-2b` and `vlm-4b` are free for a limited time; any other model costs $1 per 1,000 processed images, charged even when nothing is found. A billed run is refused (402) unless the workspace's credits cover the whole fee: then say the fee, the balance (the 402's `balanceCents` when present, else `creditsCents` from `account summary`), and how many images the balance covers, and offer a run of that many (`maxImages` in the body, when the 402 reports `affordableImages`), the free `vlm-2b` (detect, segment, and OBB datasets with 1–200 classes), labeling a few chosen images here with `images predict` and `images update`, or adding credits. Hosted models on detect datasets with 1–200 classes (`vlm-2b` and `vlm-4b` also on segment and OBB) are prompted with the class names as written, so offer English names (`datasets update class_names=`, same order) when they are codes or another language: `vlm-2b`, `vlm-4b`, `sam3.1` (SAM 3.1 Text), `sam3`, `gemma`, `nemotron`, `moondream`, `wevisone`, `lens`, `florence2`, `owlv2`, `yoloe26x`, or `groundingdino`. On detect, segment, and OBB datasets, `yoloe26x` with `visualPrompts` (existing annotations) and `referenceImageId` (the image they are on) finds similar objects instead. Add `"includeAnnotated":true` to the body to also process labeled images (their existing labels are kept). `datasets delete-batch` cancels or dismisses a run without undoing labels already saved. Before claiming completion, read `datasets batch`: an `activeJob` is still running, and `lastRun` is the latest finished run; report its `failed`, `stopped`, `error`, `results.processed`, and `results.partialImages`.
- `datasets create-batch dataset=D body='{"operation":"blur"}'` blurs faces in the dataset's images (or a single image when the body includes `"imageId"`) and saves no version; run `datasets create-export` first when the originals matter.
- Annotation prediction needs compatible tasks and classes, or an explicit mapping: `class_mapping=` for `images predict`, `classMapping` inside `body=` for `datasets create-batch`. It rejects On Premise, depth, and more-than-three-channel datasets.

### Classes, splits, task

- `class_names` replaces names by index; keep the order for a rename. Merging or deleting classes remaps or removes labels and shifts IDs. `datasets delete-classes dataset=D class_ids='[0,1]'` permanently deletes those classes and their annotations on every image (`datasets create-export` first keeps a snapshot); to clear all labels but keep the class list, pass every class ID, then restore the names with `datasets update class_names=`.
- `datasets redistribute-splits` reshuffles the whole dataset. `images update-bulk split=val` moves the images in `image_ids`, or those that `where='{"owner":"WS","dataset":"D","labels":"all","split":"train"}'` matches (also by `classId`), 1,000 a call: repeat with its `nextCursor` as `cursor` inside `where`. To move exactly N random matches (5,000 at most), add `sample='{"size":N,"total":M}'` instead, where M is the `total` of `datasets images` with the same filters and `has_error=false`. Conflict policy `replace` may remove target images.
- `datasets adopt-images` (in the app: Copy or Cut images, then Paste them into the other dataset) adds image references as unlabeled train images, skipping existing images; only `release=false` (copy), `release=true` (move), or `class_mapping` carries labels, metadata, and splits from a dataset you can edit.
- Changing `task` converts no annotations. Switching to or from depth needs an empty dataset. A segment dataset trains detect, OBB, semantic, or segment models as is; do not convert its polygons or change its task for that.

### Connected storage

- Connected datasets (cloud storage or On Premise) are indexed in place, not copied. They cannot take appended uploads, versions, clones, or face blurring. Annotation prediction and embedding analysis work on cloud storage datasets unless `integrationProcessing` is `false` (AI features are off in **Settings > Integrations**), and never on On Premise datasets.
- Disconnecting an integration leaves provider objects intact but breaks dataset access until the same account reconnects. Roboflow and Label Studio credentials are separate from Platform credentials; without a saved key, have the user connect one in **Settings > Integrations** instead of pasting it into chat.

### Usage and billing

- `account storage` returns quotas as `usage.<resource>.current/limit/percent`, where `limit=-1` is unlimited; `details=true` adds the ten largest `breakdown.topItems`, not a full inventory. `billing usage-summary` returns plan usage and credits.
- `billing transactions from_=START to=END` uses `from_`, not `from`, and needs full ISO datetimes such as `2026-09-01T00:00:00Z`; bare dates are rejected. Timestamps are in `createdAt`.

### Compute

- Editing a model's `status` starts or stops nothing.
- `deployments list model=P/M` filters by a project's model, not a model ID or bare name. Use the returned `deployment` slug for `deployments retrieve`, `logs`, and `metrics`. Logs page with `nextPageToken` as `page_token`; `metrics range=` selects the window and `sparkline=true` returns the compact dashboard summary instead of the full response.
- Deployment `delete` is permanent; there is no trash for deployments.
- Export `delete` cancels a running conversion or removes the finished file; the source model is untouched.

## Related pages

- [`workflows.md`](workflows.md) — [dataset inspection](workflows.md#dataset-inspection-and-analysis) and [model analysis and similarity](workflows.md#model-analysis-and-similarity).

The installed CLI is the authority: `ul version` shows the versions, `ul cloud <resource> <operation> --help` lists valid arguments and choices, and error text beats any command shape or caveat in this file. For endpoint semantics, the [Platform API reference](https://docs.ultralytics.com/platform/api) and the live `/openapi.json` win over memory.
