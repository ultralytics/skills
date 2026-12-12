---
name: ultralytics
description: >
  Use when working in the user's Ultralytics account through the connected Ultralytics tools (account_summary, projects_list, datasets_list, training_start, inference_predict, and the rest): listing or searching projects, models, and datasets; creating, updating, cloning, or deleting them; inspecting dataset images, class statistics, and versions; importing data; auto-annotating; estimating, starting, monitoring, or canceling cloud training; exporting models; creating and calling deployments; checking storage, usage, billing history, and trash.
---

# Ultralytics connector

The Ultralytics tools are the [Ultralytics API](https://docs.ultralytics.com/platform/api), one tool per operation, acting as the signed-in user. Tool names read `resource_operation`, such as `projects_list` or `training_start`. Each tool's own description and input schema are the reference for its arguments. Setup and permissions: https://docs.ultralytics.com/platform/mcp.

## Get started

1. Call `account_summary`. It returns the username, plan, credit balance, resource counts, and the team workspaces the user belongs to.
2. Use that username, or a team workspace name, as `owner` in the other tools.
3. List before acting: `projects_list`, `models_list` (needs a project), `datasets_list`.

## Rules

- **Identifiers:** display names, URL slugs, and database IDs differ. Carry the slugs and IDs a tool returns into the next call. When the user names a resource, list and match it; with several matches or none, say so and show the closest ones.
- **Permissions:** the user chose what this connection may do: View, Create and edit, Train and deploy, Delete. A tool that is missing or refused for lack of permission means the user did not allow it; they can reconnect Ultralytics and allow it, and review or disconnect connected apps at platform.ultralytics.com under Settings > Integrations > AI assistants.
- **Long-running work:** training, exports, imports, dataset analysis, auto-annotation, and deployments return at once. Poll the matching read tool (`models_training`, `exports_retrieve`, `datasets_retrieve`, `datasets_batch`, `datasets_embeddings`, `deployments_retrieve`) and report the real status. Accepting a job and finishing it are separate outcomes.
- **Credits:** cloud training, dedicated deployments, and auto-annotation or prediction with a paid annotation model spend the account's credits. Call `training_estimate` and state the cost before `training_start`; before any other credit-spending call, tell the user it spends credits and get their go-ahead. Check `training_gpu_availability` when a GPU type matters.
- **Images:** a tool call cannot carry a file. `inference_predict`, `models_predict`, and `deployments_predict` take the image as `source`: a public image URL or a base64-encoded image. Local files are uploaded at platform.ultralytics.com.
- **Destructive actions:** deleting a project, dataset, or model moves it to trash for 30 days (`lifecycle_trash` lists it, `lifecycle_restore` brings it back). Deleting a project or model also cancels its active training and permanently deletes its deployments, which a restore does not bring back. `lifecycle_delete_trash`, `images_delete`, `images_delete_bulk`, `datasets_delete_classes`, and `deployments_delete` are permanent. Confirm the exact target with the user before any delete.
- **Models:** recommend YOLO26 unless the user asks for another model. Training data is `ul://OWNER/datasets/DATASET`.

## Working method

1. Resolve the target from exact identifiers, or list and pick one unambiguous match.
2. Read current state when it affects the change. Verify a private dataset with `datasets_retrieve` before ingesting sensitive data. For restricted weights, verify a private project with `projects_retrieve` before training. Models inherit project visibility. Roboflow, Label Studio, and CVAT imports create datasets with the [workspace default](https://docs.ultralytics.com/platform/account/settings#default-visibility). For sensitive imports, have the user verify **Private** under **Settings > Profile** in the importing workspace first.
3. Make the smallest requested change, then verify it from the response or by retrieving again.
4. Report what changed, the current status, and any warning the tool returned. Do not report an action as done unless a tool response shows it.
