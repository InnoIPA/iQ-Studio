---
name: iq-studio-docs
description: "Use for iQ-Studio documentation quality and Markdown structure: official product names, capitalization, status wording, typos, punctuation, image paths, heading strategy, code block labels, notes and warnings, relative links, README section names, and audit-tool verification. Use when editing or reviewing README files, tutorials, benchmarks, AVL docs, SDK docs, model-deploy docs, docs/ pages, changelogs, or documentation tables."
---

# iQ-Studio Docs

## Purpose

Use this skill to keep iQ-Studio documentation consistent, professional, and audit-friendly in both language and Markdown structure.

Expected output: Markdown that uses the right names and wording, follows repository structure rules, has valid relative links, and passes the audit tools.

## Nomenclature

Use these names and capitalization. Qualcomm and third-party names follow the vendor's published name; Innodisk names follow the repository.

- Qualcomm:
  - `IQ-9075`, `IQ-8275` are the Dragonwing platforms. Write `Qualcomm Dragonwing IQ-9075` on first mention in a page, then `IQ-9075`. The chipsets are `QCS9075` and `QCS8275`; use them only in spec tables.
  - `Qualcomm AI Hub`, `Qualcomm Linux`, `Hexagon NPU`, `QNN`, `QAIRT`
- NVIDIA: `NVIDIA Jetson AGX Orin`, `NVIDIA Jetson Orin NX`. After the first mention in a page, `Jetson AGX Orin` and `Jetson Orin NX` are fine. Memory size stays attached in product names, such as `NVIDIA Jetson Orin NX 16GB`.
- Innodisk platforms: `EXMP-Q911`, `EXEC-Q911`
- Innodisk software: `iQ-Studio`, `iQ-Foundry`, `iqs-launcher`, `iQS-Streampipe`, `iQS-VLM`, `iQS-QVADK`, `iQS-YOLOv10n`, `InnoPPE`
- Runtimes and tools: `LiteRT`, `ONNX Runtime`, `TensorRT`, `GenieX`, `Open WebUI`, `Docker`, `Ubuntu`, `Yocto Linux`. `TFLite` and `LiteRT` are not interchangeable: write whichever the content actually uses, and do not rename one to the other.
- Legacy name: `OGenie` appears only when describing iQ-Studio versions earlier than `v0.0.12`.
- Interfaces and terms: `UVC Camera`, `MIPI CSI-2`, `GMSL`, `ADB`, `NPU`, `SoC`, `BSP`, `QLI`
- Avoid informal or incorrect variants such as `qcom`, `AGX ORIN`, `NVIDIA AGX Orin`, `EXMC-Q911`, `nvidia agx thin`, `Hexagon HTP` in prose, or inconsistent product casing.
- Do not invent new product names or abbreviations.

## Copyright Header

Start every documentation `.md` file with this comment, using the year 2026 for new files:

```text
<!--
 Copyright (c) 2026 Innodisk Corp.

 This software is released under the MIT License.
 https://opensource.org/licenses/MIT
-->
```

Do not add it to skill files, which must start with frontmatter, or to `AGENTS.md` and `CLAUDE.md`.

## Grammar

- Use status wording as states, not verbs:
  - Correct: `Supported`, `Not supported`, `Coming soon`
  - Incorrect: `Support`, `Not support`, `Comming soon`
- Keep icon labels consistently capitalized after symbols such as checkmarks or crosses.
- Ensure exactly one space follows periods, semicolons, and colons unless the punctuation ends the line.
- Add a space before an opening parenthesis when it follows a word.
- Remove duplicate punctuation such as `videos..`.
- Prefer direct, object-oriented wording:
  - Better: "You will see it on the screen."
  - Avoid: "You will see in the screen."
- Avoid sentence fragments. When a sentence starts with a condition, include a clear result in the same sentence or the next independent clause.

## Writing Principles

- Write for a user who has the board and wants to run the demo. Address them as `you`; do not use `we`.
- Write each step as an imperative sentence with one action:
  - Better: "Connect the EXMP-Q911 target to the host with a USB-C cable."
  - Avoid: "Please make sure that the cable is connected and then check the host."
- Do not use `please` in instructions. Use `Please refer to` only when the sentence is a plain pointer.
- Say why before the command when the purpose is not obvious, then show the command, then show or describe the expected result.
- Put prerequisites (versions, hardware, accounts) before the steps that need them, not inside the steps.
- Expand an abbreviation the first time it appears on a page, unless it is listed in Nomenclature. For example, write `QVADK (Qualcomm Vision AI Demo Kit)` the first time on a page; `BSP` and `QLI` need no expansion.

## Numbers

- Put a space between a number and its unit: `30 FPS`, `10 GB`, `20 MB`. Keep the memory size attached when it is part of a product name, such as `Jetson Orin NX 16GB`.
- State AI performance in `TOPS`, for example `100 TOPS`. Precision and conditions such as `(INT8, dense)` are welcome when known, but are not required.
- For benchmark numbers, state what was measured and on which platform, so the number is not read out of context.

## Visual Resources

- Store PNG, JPG, and GIF files in a `fig/` or `img/` directory beside the corresponding README.
- Use standard Markdown image syntax when possible: `![alt text](./fig/image.png)`.
- Use HTML image tags only when centering or width control is needed: `<div align="center"><img src="./fig/image.png" width="80%"></div>`.
- Set `width` only. Do not set `height` as well, because it can distort the image.
- Do not store images in the repo root or tutorial parent directories.
- Write alt text that describes what the image shows, not its file name:
  - Better: `![iQ-Foundry segmentation model accuracy and inference latency comparison](./fig/map_latency_barchart.png)`
  - Avoid: `![output.png](./fig/output.png)`
- Do not use `<br />` to add vertical space around images or text. Use blank lines.

## Page Types

When creating or restructuring a page, read `references/page-types.md` for the standard sections of each page type.

## Heading Strategy

- Use exactly one `#` heading per page, the page title.
- Root `README.md` and `tutorials/applications/` must use these as `##` headings:
  - `## How to Deploy`
  - `## How to Use`
- `sdks/`, `avl/`, and `benchmarks/` may use contextual headings such as `## Testing Method` when the content requires it.
- Do not skip heading levels. Keep progression logical: `#`, then `##`, then `###`.
- Write headings as short noun or verb phrases in Title Case, not as questions or full sentences:
  - Better: `What You Need`, `How to Start`
  - Avoid: `What do you need?`, `How to modify the content displayed, please refer to the config.json file`
- Number steps as `Step 1. Connect Device`: `Step`, a number, a period, then a Title Case phrase.
- Every core README should include `Core Software Stack & Architecture` when it is part of the core project presentation layer.
- `Explore Documentation & Resources` is the central hub section for the root README resource table.

## Code Blocks

- Add a language label to every fenced code block:
  - Terminal commands: `bash`
  - Python code: `python`
  - JSON configuration: `json`
  - Plain output: `text`
- In `bash` blocks, write commands without a `$` prompt prefix.
- Avoid nested fenced code blocks in examples when a prose explanation is clearer and easier for audit tools to parse.

## Notes And Links

- Use only three callouts plus `Reference`, each as a Markdown quote with a space after `>`. The three callouts use no bold:
  - `> Note: This config is not default.`
  - `> Warning: ...`
  - `> 💡 Tip: ...`
- Do not use `Notice:` or `Important:`; use `Note:` or `Warning:` instead.
- Use `> **Reference**: ...` to point to an external source document, such as Qualcomm documentation. It is the only callout that keeps a bold label.
- Do not write `>Note:`, `> **Note:**`, or `> **Note**`.
- Use relative links for local project files.
- Do not use `file:///`, absolute drive paths, or absolute local paths in documentation links.
- Use the target file basename as link text unless more context is needed.
- Make link text say where the link goes. Do not use `here`, `page`, or `this page`; write `iqs-streampipe SDK guide` instead of `visit this page`.
- After moving files, update all relative links from the file's new location.

## Verification

Run these from the repository root after documentation changes:

```bash
python3 tools/audit_content.py
python3 tools/get_headings.py
```

The audit does not check that relative links point to existing files, that headings skip levels, or wording. Check those by hand, then:

1. Search for common typos: `Comming`, `mutil`, and table-cell `Support`.
2. Verify brand and product capitalization for NVIDIA, Qualcomm, Innodisk, iQ-Studio, and related product names.
3. Check punctuation spacing and redundant punctuation.
4. Read changed prose once for natural, professional flow.

Use `python3 tools/fix_bash_tags.py` only when an in-place code-fence rewrite is intended.

## Gotchas

- Do not rewrite technical meaning just to make prose smoother.
- Do not normalize command names, package names, paths, or code identifiers as prose.
- Do not use the auto-fix tool as a substitute for reviewing command labels.
- Do not change presentation-layer headings in root `README.md` or `tutorials/applications/` unless the project standard changes.
- Do not add images without checking their relative paths from the Markdown file that references them.
