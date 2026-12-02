# iQ-Studio Page Types

Standard sections for each type of iQ-Studio page. Use this when creating or restructuring a page. Headings follow the rules in `SKILL.md` (Title Case, no questions), so some existing pages differ; those differences are listed as known deviations and are not a pattern to copy.

A section is required when most pages of that type have it. Order matters for required sections.

## Application

Example: `tutorials/applications/iqs-streampipe/README.md`. Based on `iqs-streampipe`, `iqs-vlm`, `iqs-qvadk`.

Required, in order:
- Page title: the product name, such as `iQS-Streampipe`, followed by a short description and the demo image or GIF
- `## How to Deploy`
  - `### Supported Versions`: which iQ-Studio version matches which BSP
  - `### What You Need`: disk space, display, camera
  - `### How to Start`: clone and `./install.sh`
- `## How to Use`: the `iqs-launcher --autotag <name>` command and what you see

Optional: `## Known Issue`, `## Troubleshooting`, `## Performance`, `## Reference`, and a final section that points to the matching SDK guide.

Known deviations: `iqs-yolov10n` is organized as a platform comparison (`Platform information`, `Conclusion`), not as an application page.

## Model-deploy

Example: `tutorials/model-deploy/cv/detect/README.md`. All four task pages (`detect`, `pose`, `segment`, `classify`) follow it.

Required, in order:
- Page title: `Model Deploy: How to Convert, Optimize, and Perform Inference with <Model> <Task> Models`
- `## Overview`
- `## Requirements`: a table of host OS, target, connection, and account tokens
- `## Step 1. Connect Device`
- `## Step 2. Clone the Repository and Prepare the Host`
- `## Step 3. Authenticate with Qualcomm AI Hub`
- `## Step 4. Run the Modes`, with `### 1. QC`, `### 2. Eval`, and `### 3. Test`
- `## Use iQ-Foundry for More Options`

## Benchmark

Benchmarks have two shapes. Use the one that matches the report.

Platform comparison. Example: `benchmarks/iq-9075/multi-stream/iqs-streampipe/README.md`. Based on the three `multi-stream` reports.

Required, in order:
- Page title: a sentence describing what is compared and on which platforms
- `## Hardware`
- `## AI Model`
- `## Videos`
- `## Results`, with `### Measurement Summary`
- `## Conclusion`
- `## How to Use`: how to reproduce the measurement

Known deviations: `benchmarks/iq-9075/model/perception_model/README.md` uses `Platforms Information`, `Benchmark Results`, and `How to Deploy and Use`.

Model benchmark. Example: `benchmarks/iqf-models/detect/README.md`. All four `iqf-models` task pages follow it.

Required, in order:
- Page title: `iQ-Foundry <Task> Model Benchmark`
- `## Overview`
- `## Hardware and Benchmark Environment`
- `## How to Read the Results (Metrics)`
- `## Benchmark Overview`
- `## Results`, with one `###` per runtime
- `## Conclusion`
- `## Benchmark and Deploy Your Model`

Both shapes end results with `## Conclusion`. A new benchmark index row goes in `benchmarks/README.md`.

## AVL

Example: `tutorials/avl/camera-adapter-boards/README.md`. The four pages share no sections beyond a short list, so keep these minimal.

Required:
- Page title: the category, such as `MIPI Camera`
- One `## Supported <Category>` section per kind of device, holding a table of tested devices

Optional: a short introduction before the first table.

## Starting guide

Starting guides have three shapes.

Quick start. Example: `tutorials/starting-guides/iq-9075/README.md`.
- Page title: `<Platform> Platform Quick Start Guide`
- `## Overview`, `## BSP Version`, the box contents, the hardware description
- `## Step 1. Prepare Required Items`, then `## Step 2. Power On`
- `## Interact with the System`, then `## Next Steps`

Interaction guide. Example: `tutorials/starting-guides/iq-9075/yocto.md`. `yocto.md` and `ubuntu.md` follow it.
- Page title: `<Platform> — <OS> Interaction Guide`
- `## Interact with the System`, with one `###` per connection method: default credentials, DP display, SSH, ADB, UART

Procedure guide. Example: `tutorials/starting-guides/flash-image/README.md`.
- Page title: `<Platform> <Task> Guide`
- `## Requirements`, optional one-time host setup, numbered `## Step N.` sections
- `## Troubleshooting`, `## Reference`

Known deviations: `tutorials/starting-guides/ota/README.md` uses `Core Software Stack & Architecture` and two `How to Use - ...` sections.

## SDK

The four SDK pages have no common skeleton, so only these rules apply.

- Page title: `<Application>: <what the reader can do>`, such as `iQS-Streampipe: How to Change the Custom Model and Video Source`
- Add `## Supported Versions` first when behavior depends on the iQ-Studio version
- Use one `## How to ...` section per task, written as a short phrase, not a sentence
- Put `## Known Issue` last when there is one
