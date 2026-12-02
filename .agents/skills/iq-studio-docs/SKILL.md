---
name: iq-studio-docs
description: "Use for iQ-Studio documentation quality and Markdown structure: official product names, capitalization, status wording, typos, punctuation, image paths, heading strategy, code block labels, notes and warnings, relative links, README section names, and audit-tool verification. Use when editing or reviewing README files, tutorials, benchmarks, AVL docs, SDK docs, model-deploy docs, docs/ pages, changelogs, or documentation tables."
---

# iQ-Studio Docs

## Purpose

Use this skill to keep iQ-Studio documentation consistent, professional, and audit-friendly in both language and Markdown structure.

Expected output: Markdown that uses the right names and wording, follows repository structure rules, has valid relative links, and passes the audit tools.

## Nomenclature

- Use official product names and capitalization:
  - `NVIDIA AGX Orin`
  - `Qualcomm Dragonwing QCS9075`
  - `EXMP-Q911`
  - `Jetson AGX Orin`
  - `Hexagon HTP`
  - `UVC Camera`
  - `MIPI CSI-2`
  - `iQ-Studio`
  - `iqs-launcher`
  - `OGenie`
  - `GenieX`
  - `InnoPPE`
  - `Yocto Linux`
- Avoid informal or incorrect variants such as `qcom`, `AGX ORIN`, `nvidia agx thin`, or inconsistent product casing.
- Do not invent new product names or abbreviations.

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

## Visual Resources

- Store PNG, JPG, and GIF files in a `fig/` or `img/` directory beside the corresponding README.
- Use standard Markdown image syntax when possible: `![alt text](./fig/image.png)`.
- Use HTML image tags only when centering or width control is needed: `<div align="center"><img src="./fig/image.png" width="80%"></div>`.
- Set `width` only. Do not set `height` as well, because it can distort the image.
- Do not store images in the repo root or tutorial parent directories.

## Heading Strategy

- Use exactly one `#` heading per page, the page title.
- Root `README.md` and `tutorials/applications/` must use these as `##` headings:
  - `## How to Deploy`
  - `## How to Use`
- `sdks/`, `avl/`, and `benchmarks/` may use contextual headings such as `## Testing Method` when the content requires it.
- Do not skip heading levels. Keep progression logical: `#`, then `##`, then `###`.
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

- Use only three callouts, each as a Markdown quote with a space after `>` and no bold:
  - `> Note: This config is not default.`
  - `> Warning: ...`
  - `> 💡 Tip: ...`
- Do not use `Notice:` or `Important:`; use `Note:` or `Warning:` instead.
- Do not write `>Note:`, `> **Note:**`, or `> **Note**`.
- Use relative links for local project files.
- Do not use `file:///`, absolute drive paths, or absolute local paths in documentation links.
- Use the target file basename as link text unless more context is needed.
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
