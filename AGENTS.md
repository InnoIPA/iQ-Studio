# iQ-Studio Agent Guide

## Skills

Apply the matching skill in `.agents/skills/` instead of restating its rules:

- `iq-studio-docs`: any Markdown change, covering naming, wording, headings, image paths, notes, links, code blocks, and audit checks
- `iq-studio-commit-log`: commit messages (`type: subject`, no scope, bullet body)
- `iq-studio-pr`: pull request title, body, and base branch
- `iq-studio-changelog`: release notes anchored to git tags

For launcher-only changes, load `iq-studio-docs` only when docs are touched.

## Repository layout

Follow the existing structure when adding content:

- `tutorials/`: all guides
  - `starting-guides/`: boot and flashing guides, under the SoC folder (`iq-9075/`, `iq-8275/`); folder names match `benchmarks/`
  - `avl/`: Approved Vendor List validations
  - `applications/`: vertical scenario demos
  - `model-deploy/`: model conversion, optimization, validation, and run workflows
  - `sdks/`: advanced developer usage
- `benchmarks/<platform>/<category>/<report>/README.md`
  - `<platform>` is `iq-9075` or `iq-8275`; `<category>` is `model` or `multi-stream`
  - Name `<report>` after the application or tool under test, without repeating platform or category
  - Exception: a tool-centric report such as `benchmarks/iqf-models/` sits directly under `benchmarks/`, and its index row still states the platform
  - `benchmarks/README.md` is the only index; add a row (Platform, Category, Topic, Workload) instead of creating category READMEs
- `docs/`: core documentation, figures, `changelog.md`, offline package guides
- `mod/`: Python backend of `iqs-launcher` (`autotag`, `run`, `utils`)
- Root scripts: `iqs-launcher.sh` (entry point), `launcher.py` (main logic), `install.sh` (setup)

Every new application or benchmark must be categorized, linked in the root `README.md` under **Explore Documentation & Resources**, and have its own `README.md`.

## Technical rules

- Do not break existing offline or online demos. Keep `iqs-launcher` and `mod/` backward compatible, and keep commands as simple as `./install.sh` and `iqs-launcher --autotag ...`.
- Python (`launcher.py`, `mod/*.py`):
  - Handle edge cases such as missing BSP versions, missing offline image files, or no internet with clear `logging` messages, not raw `print()`.
  - Keep single responsibilities: `mod/autotag.py` tags and loads images, `mod/run.py` runs scripts.
  - Do not add heavy dependencies to the core launcher; offline installation must stay lightweight.
- Shell (`install.sh`, `iqs-launcher.sh`):
  - Use `set -e`.
  - Derive absolute paths from the script root, for example `ROOT="$(dirname "$(readlink -f "$0")")"`; never rely on `pwd`.
  - Run Python scripts inside `iqs-venv`.
- Markdown: for major platform updates, add a mapping table such as Linux Kernel vs Yocto vs QLI when relevant.

## Workflow

1. Identify the task type, then search `mod/` or `tutorials/` for the closest existing pattern. Do not invent a new structure when one exists.
2. Check whether the change affects offline workflows or specific BSP versions. For `mod/` changes, consider how they affect `launcher.py` and existing applications.
3. For documentation, verify relative paths to images and other Markdown files from the file's location, then run `python3 tools/audit_content.py`.
4. Check whether the root `README.md` needs an update, such as a new row in its resource table.
5. If you found a new pattern or a friction point that this guide missed, update this file.

## When stuck

Stop after 3 failed attempts or when a hardware dependency blocks progress. State what failed and ask the user for guidance on hardware or environment issues you cannot test.
