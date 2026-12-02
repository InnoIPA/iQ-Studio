<!--
 Copyright (c) 2026 Innodisk Corp.

 This software is released under the MIT License.
 https://opensource.org/licenses/MIT
-->

# Changelogs

## v1.0.0
### Feat

- Reworked the entry README into a landing page with a Performance section (a chart of iQS-Streampipe FPS per channel on EXMP-Q911 compared with another platform), a Demos table with launch commands and requirements, and a new iQ-Studio badge that follows the light and dark theme
- Added model deploy tutorials for pose estimation, instance segmentation, and image classification under `tutorials/model-deploy/cv/`, with an overview page and screenshots for each of the `qc`, `eval`, and `test` modes
- Added per-task iQ-Foundry model benchmarks for detection, pose, segmentation, and classification, each covering accuracy, on-device latency, and model size
- Added the iQ-Foundry version to the benchmark environment
- Added flow diagrams to the iqs-launcher guide that show how the image is found and how to prepare the Docker image `.tar`

### Refactor

- Reorganized the model deploy tutorials by task: `tutorials/model-deploy/cv/yolo26/` is now `tutorials/model-deploy/cv/detect/`, covering YOLOv10, YOLOv11, and YOLO26, and the shared flow images moved to `tutorials/model-deploy/cv/fig/`
- Split the iQ-Foundry model benchmark in `benchmarks/iqf-models/` into one page per task, with `benchmarks/iqf-models/README.md` as the index
- Restructured `docs/how-to-use-iqs-launcher.md` around how `iqs-launcher` finds the image, with the Online and Offline Mode sections replaced by one flow for when the platform cannot download the image
- Renamed the `binaries/docker-images/` guide to Docker Image Archives and pointed it to the new launcher guide section
- Removed the in-repo In the News page in favor of the [website](https://iqstudio.innodisk.com/in-the-news.html)

### Fixes

- Fixed the YOLO26 naming and the `varients` typo in the iQ-Foundry Model Selection Guide
- Corrected the IQ-8275 SoC part number and AI performance in the iQS-Streampipe multi-stream benchmark

### Chore

- Removed unreferenced images, the old architecture and roadmap figures, and unused tutorial screenshots, and replaced the logo with the new iQ-Studio logo

## v0.0.13
### Feat

- Added a multi-stream benchmark on the Qualcomm Dragonwing IQ-8275 from 720p to 4K, with a comparison against another platform, power and FPS per watt, and the scripts to reproduce it
- Added the IQ-8275 benchmark procedure, with a ready-to-use `config.json` and an updated `auto_benchmark.sh`
- Added a Camera Adapter Boards page to AVL covering the EB120-1S8F, EB022-2M4F, and EB120-1S4M boards
- Expanded the AVL Embedded Peripheral Modules page with tested Yocto (QLI) and Ubuntu versions, more serial and CAN Bus modules, and a Wi-Fi / Bluetooth table
- Added a how-to for finding and adding missing firmware files
- Linked the APEX-A100 product page in the Q911 Quick Start Guide

### Refactor

- Reorganized `benchmarks/` into `iq-9075/` and `iq-8275/` folders, each split into `model` and `multi-stream`, with a single index table, and renamed `multistream` to `iqs-qvadk-scaling`
- Renamed `tutorials/starting-guides/q911/` to `iq-9075/` so the starting guides and benchmarks share the same platform names
- Split the AVL page into an overview and separate GMSL Camera, MIPI Camera, Camera Adapter Boards, and Embedded Peripheral Modules pages
- Removed the InnoPPE benchmark

### Chore

- Renamed `requirement.txt` to `requirements.txt` in the IQ-9075 iQS-Streampipe benchmark and updated its script
- Updated the `.agents/` guidance by dropping the `$` prompt rule from the formatting skill, removing commit scopes from the commit-log skill, and recording the benchmark layout in `IQS.md`

### Fixes

- Fixed the broken model download link in the IQ-9075 Perception AI Benchmark

## v0.0.12
### Feat

- Added the iQS-QVADK application and an iQS-QVADK SDK guide, covering how to switch between the runnable apps with UVC and GMSL cameras
- Added a GenieX-based iQS-VLM demo with two models (Qwen3-VL-4B and LFM2.5-VL-450M) on the NPU, CPU, GPU and Hybrid backends, plus a chat mode through Open WebUI
- Added a GenieX SDK guide for running your own LLM or VLM on the platform
- Added a Multi-stream Scaling Across Resolutions benchmark on EXEC-Q911, with sample configs and a guide for using your own video
- Added `binaries/docker-images/README.md` explaining where to place the Docker image `.tar` for offline mode
- Added a Supported Versions table to the entry README and the application and SDK guides, mapping BSP v2.5.0 or later to `v0.0.12` or later, BSP earlier than v2.5.0 and Ubuntu image `x09` to `v0.0.10`
- Added the two Ubuntu options (Innodisk-provided image or a self-packaged image) and the `meta-iQ__manifest` reference to the Q911 Image Flashing Guide
- Added a Hands-On Workshops section to the In the News page covering the three workshops held in 2026

### Refactor

- Replaced the OGenie SDK guide with the GenieX guides; iQ-Studio versions earlier than `v0.0.12` keep the earlier OGenie-based demo
- Removed the unused `--ipk` option from `iqs-launcher`; offline mode now uses only the Docker image `.tar`
- Relaxed the `install.sh` BSP check to accept BSP v2.5.0 or later, and pointed earlier BSP versions to `v0.0.10`
- Marked `iQ-ubuntu__manifest` as no longer maintained since v2.5.1 and merged into `meta-iQ__manifest`

### Fixes

- Fixed `iqs-launcher` to give clear errors and a failing exit code for common mistakes
- Corrected broken links in the OTA, YOLO26 and iqf-models pages, and the missing code-block tag in the streampipe benchmark

## v0.0.11
### Feat

- Updated the Streampipe, VLM, and YOLOv10n launch scripts for BSP 2.5.x (QLI 2.0), covering the relocated Wayland socket, DSP fastrpc shell mapping, and running without a TTY
- Added a BSP version check to `install.sh` that requires BSP 2.5.x and points to the Innodisk BSP manifest when the image is missing or unsupported
- Added Supported Versions guidance to the application and SDK tutorials, mapping BSP 2.5.x (QLI 2.0) to the latest release and BSP 2.3.x (QLI 1.8) to tag `v0.0.10` or earlier, with a matching BSP troubleshooting entry in `docs/how-to-use-iqs-launcher.md`
- Added an In the News page collecting media coverage, deployments, and ecosystem case studies, linked from the entry README
- Added a Hands-On Workshops section to the In the News page covering the three workshops held in 2026
- Added an upstream-to-iQ-Studio layer table, a BSP release roadmap, and BSP version numbering to the entry README
- Added a two-terminal reminder to the iQS-VLM guide and the 30-Second Demo, noting that `OGenie` must be running before `iqs-vlm-demo`

### Refactor

- Reordered the entry README for first-time users with a Getting Started section (boot the platform, then install), step-by-step reader paths, and the Core Software Stack & Architecture section moved after the resource tables
- Removed the Ubuntu-specific branches from `install.sh` and the application guides, as the latest release targets the Yocto-based Innodisk BSP

### Fixes

- Corrected the Streampipe disk space requirement from 3 GB to 10 GB

## v0.0.10
### Feat

- Reworked the Q911 Image Flashing Guide into a self-contained procedure covering host setup (`qdl` build and udev rules), EDL mode verification, image integrity check, the flashing command, and troubleshooting
- Added a Flashing from a Windows Host page covering `qdl.exe` setup and the Qualcomm USB Driver (QUD)

### Fixes

- Removed the outdated "Currently not supported" marking from the EXEC-Q911 and APEX-A100 rear-panel figures, as both DisplayPort outputs are supported

## v0.0.9
### Feat

- Added the iQ-Foundry Model Benchmark
- Added the iQ-Foundry Model Selection Guide

### Documentation

- Updated the YOLO26 Model Deploy tutorial for iQ-Foundry v0.0.3

## v0.0.8
### Feat

- Added a Qualcomm OTA Guide under Starting Guides, covering both Capsule and OSTree update flows
- Added landing pages for Starting Guides, Applications, SDKs, and Benchmarks so each category has a clear entry point
- Added `tools/compress_gifs.sh` for scanning and re-encoding oversized GIFs

### Refactor

- Restructured the entry README into three reader paths (run a demo, develop & customize, evaluate the platform) with a 30-Second Demo and category overviews
- Reworked `docs/how-to-use-iqs-launcher.md` (formerly `how-to-install-offline-package-using-iqs-launcher.md`) to cover online and offline modes side by side
- Split the Q911 Quick Start Guide into shared boot-up steps plus per-OS interaction pages for Yocto Linux and Ubuntu
- Simplified the GMSL and MIPI camera AVL pages so the full driver content lives in `iQ-Cam__manifest`
- Reworked the AVL root README to replace static figures with product-linked tables and source-aligned camera and peripheral fields

### Fixes

- Corrected the `iQ-ubuntu__manifest` URL and other broken cross-document links

### Chore

- Re-encoded oversized GIFs with gifski to shrink repository size
- Reorganized contributor guidance under `.agents/skills/` (replacing `IQS_FORMATTING.md` and `IQS_LITERACY.md`)

## v0.0.7
### Feat

- Added Model Deploy as a new iQ-Studio feature
- Updated AVL camera support for 8-channel validation, broader interface coverage, and newer system compatibility
- Added Q911 getting-started and platform guidance
- Added Model Deploy navigation to the entry README
- Update the Q911 HW image

### Fixes

- Fixed documentation paths and internal links
- Refined documentation content, wording, and structure

### Chore
- Remove all "$" for user easy to copy command

## v0.0.6
### Feat

- Added topic title to the entry page for improved navigation
- Added benchmark for perception AI benchmark between QCS9075 and nvidia AGX 
- Added benchmark for multi-stream inference on Jetson AGX and Qualcomm QCS9075
- Update streampipe docker for benchmark testing

### Fixes

- Disabled TTY support for docker run command


## v0.0.5
### Feat
- Support application can run both yocto and ubuntu
- Added a complete flashing image workflow, including step-by-step instructions and updated diagrams
- Introduced a flashing image guide and refined related sections for better onboarding
- Removed BSP version restriction and added custom tag support to improve deployment flexibility
- Updated application runtime to support both Yocto and Ubuntu environments
- Added OS detection to the run script to improve cross-platform behavior
- Enabled automatic installation of required packages on Ubuntu

### Fixes
- Fixed incorrect path in the offline download flow entry page

### Documentation
- Updated README with refined notes and minimum disk usage information
- Improved section titles and descriptions for better readability
- Aligned flashing, offline usage, and installation documentation into a clearer flow

## v0.0.4
### Feat
- Add documentation for OGenie SDK
- Add documentation for GMSL camera
- Add documentation for MIPI camera

## v0.0.3
### Feat
- Add YOLOv10n inference integration
- Add streampipe for multi-stream inference

### Docs
- Update VLM model demo GIF
- Add documentation for streampipe SDK and applications
- Refine phrasing, spacing, and formatting

## v0.0.2
### Doc
- Add some extra descriptions and fix the typos
### Fix
- Fix the metadata.json format

## v0.0.1
### Feat
- Add iQ Studio architecture documentation
- Add Q911 hardware introduction 
- Add VLM / YOLOv10n introduction and usage guide 
- Add iqs-launcher script and usage instructions 
- Add innoPPE benchmark content
