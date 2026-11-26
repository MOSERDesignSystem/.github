# Contributing to the MOSER Design System

Welcome to **MOSER (Modular Open Source Educational Robotics)** 

If this is your first time contributing to an open-source project on GitHub, don't worry—this guide walks through every step.

## Code of Conduct

We are committed to providing a welcoming, supportive environment for learners of all skill levels. By participating in this repository, you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md). Please report any unacceptable behavior to contact@moserdesign.org.

## Ways to Contribute

* **Structural Components:** New beams, brackets, gussets, or structural plates aligned with the MOSER grid.
* **Component Adapters:** Mounts for hobby-grade electronics, sensors, controllers (e.g., Cytron Motion 2350 Pro), TT motors, or batteries.
* **Motion & Drivetrain Parts:** Gears, pulleys, hubs, and couplers compatible with 6mm D-shafts and bearings.
* **Documentation & Bug Fixes:** Clarifying assembly instructions, fixing broken CAD links, or reporting print/fitment issues.

> **Curriculum Note (MOSER-HS-CONTRIBUTE):** If you are submitting a pull request as part of the *MOSER Design System Activities Guide* (`MOSER-HS-CONTRIBUTE`), make sure your part meets all hardware standards below and follows the Conventional Commits format before requesting a review from your instructor or repository maintainers.

## Engineering & CAD Standards

All hardware and 3D model contributions must align with the **MOSER Design System Standard**:

1. **Metric Units Only:** All CAD models, sketches, and technical drawings must be designed in millimeters (`mm`).
2. **Fastener Standard:** Use clearance holes sized for **M4 metric screws** and adhere to the standard MOSER Pattern (supporting orthogonal and 45-degree mounting).
3. **Motion Standard:** All shafts, hubs, and rotary interfaces must use the **6mm D-shaft** profile.
4. **FDM 3D-Printing Optimization:**
   * Design parts to print reliably on standard classroom FDM printers (e.g., PLA or PETG) without excessive support material.
   * Ensure your parts can be oriented in a strong manner.
5. **Required File Formats:** Every new part submission must include:
   * **A CAD File in** `.step` (or `.stp`) so anyone can inspect or remix your part regardless of CAD software.
   * **Preview image:** A clear `.png` screenshot or render of the part.

## Step-by-Step Pull Request Workflow

### 1. Check Existing Issues & Parts
Before starting a design, check the Issues page and existing part directories to make sure someone isn't already building the same adapter or bracket. Look for issues labeled `good first issue` or `help wanted` if you need ideas.

### 2. Fork and Clone the Repository
1. Click the **Fork** button in the top-right corner of this GitHub repository to create your own copy.
2. Clone your fork to your computer (or use GitHub Desktop / GitHub web editor if your school Chromebook restricts local Git):
```bash
git clone [https://github.com/YOUR-USERNAME/REPO-NAME.git](https://github.com/YOUR-USERNAME/REPO-NAME.git)
cd REPO-NAME
```

### 3. Create a New Branch
Never commit directly to `main`. Create a descriptive branch for your change:
```bash
git checkout -b feat/short-description
# Or for a bug/fitment fix:
git checkout -b fix/short-description
```

### 4. Organize Your Files
Follow the target repository's existing folder structure. For hardware repositories, group all files for a new component in a single lowercase, hyphenated folder:
```text
<category-folder>/
└── <part-name>/
    ├── <part-name>.step
    ├── <part-name>.stl
    ├── preview.png
    └── README.md   # Brief notes on print settings (infill, supports, hardware needed)
```

### 5. Commit Using Conventional Commits
All MOSER repositories use [Conventional Commits](https://www.conventionalcommits.org/) so changes are easy to track across projects. Prefix your commit message with a type:
* `feat:` — A new part, adapter, model, or activity (e.g., `feat: add HC-SR04 ultrasonic sensor mount`)
* `fix:` — A dimensional correction, fitment fix, or bug fix (e.g., `fix: widen M4 clearance holes on corner gusset`)
* `docs:` — Updates to READMEs, print guides, or bills of materials (e.g., `docs: add print orientation notes for 6mm hub`)

```bash
git add .
git commit -m "feat: add short description of your change"
git push origin feat/short-description
```

### 6. Open a Pull Request (PR)
1. Go to your fork on GitHub and click **Compare & pull request**.
2. Fill out the PR description:
   * **What does this PR add or fix?** Summarize your change clearly.
   * **Verification:** For hardware, confirm whether you have test-printed the part and verified M4 screw / 6mm D-shaft fitment. For code or docs, confirm you tested or proofread your changes.
   * **Related issue:** Include `Closes #123` if your PR resolves an open issue in that repository.
3. Submit the PR! A maintainer will review your submission and leave feedback if any adjustments are needed.

## Reporting Bugs or Fitment Issues

If an existing MOSER part doesn't fit an M4 screw, binds on a 6mm D-shaft, fails to slice cleanly, or if you spot an error in our code or guides:
1. Open a new **Issue** inside the relevant repository.
2. Include the **filename**, **environment details** (printer/filament/slicer settings for hardware, or OS/board for code), and a **photo or screenshot** of the issue.

## Licensing

By contributing to any repository in the MOSER Design System organization, you agree that your contributions will be licensed under that repository's open-source license—[Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/) for hardware and documentation, or the respective open-source software license specified in code repositories—ensuring all resources remain free and open for schools and students worldwide.