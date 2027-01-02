# SnapSort

<p align="center">
  <strong>Review Smarter. Select Better. Save Time.</strong>
  <br />
  A local-first desktop application for intelligent photoshoot reviewing and photo culling.
</p>

<p align="center">
  <a href="https://tharindu-akalanka.github.io/SnapSort/"><strong>Live Demo</strong></a> ·
  <a href="https://github.com/Tharindu-akalanka/SnapSort/releases/tag/v0.3.0-rc.3"><strong>Windows Download</strong></a> ·
  <a href="https://github.com/Tharindu-akalanka/SnapSort/blob/main/docs/USER_GUIDE.md"><strong>User Guide</strong></a> ·
  <a href="https://github.com/Tharindu-akalanka/SnapSort/blob/main/docs/CASE_STUDY.md"><strong>Case Study</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge&logo=windows" />
  <img src="https://img.shields.io/badge/Electron-Desktop-47848F?style=for-the-badge&logo=electron" />
  <img src="https://img.shields.io/badge/React-TypeScript-3178C6?style=for-the-badge&logo=typescript" />
  <img src="https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python" />
  <img src="https://img.shields.io/badge/Status-Release%20Candidate-orange?style=for-the-badge" />
</p>

---

## Overview

**SnapSort** is a local-first desktop application designed to simplify the repetitive process of reviewing and selecting photographs after a photoshoot.

Photographers often work with hundreds or thousands of similar images captured within a short period. Comparing these frames manually can be time-consuming and mentally exhausting.

SnapSort helps streamline this process through similar-shot grouping, image-quality hints, quick comparisons, and an organized review workflow.

Instead of automatically deciding which photographs are artistically best, SnapSort assists photographers in identifying potential selections while keeping the final decision entirely in their hands.

**The photographer always makes the final Keep / Reject decision.**

Created by **Tharindu Akalanka** as a university portfolio project.

---

## Try SnapSort

<details>
<summary><strong>Browser Demo</strong></summary>

Explore SnapSort directly in your browser without installing the desktop application.

**[Launch SnapSort Browser Demo](https://tharindu-akalanka.github.io/SnapSort/)**

Features available in the browser demo:

- Explore the sample photoshoot.
- Import JPEG, PNG, and WebP images.
- Compare similar frames.
- Mark photographs as Keep or Reject.
- Export a selection report.

**Limitations:**

- Imported images remain in the browser tab's memory.
- Uses lightweight browser heuristics.
- Does not use the desktop Python analysis models.
- RAW processing, face/eye analysis, and Lightroom integration are desktop-only features.

See the [Browser Demo Documentation](https://github.com/Tharindu-akalanka/SnapSort/blob/main/web-demo/README.md).

</details>

<details>
<summary><strong>Windows Desktop Application</strong></summary>

<badge color="success">Latest published release: v0.3.0-rc.3</badge>

**[Download SnapSort for Windows](https://github.com/Tharindu-akalanka/SnapSort/releases/tag/v0.3.0-rc.3)**

The current release candidate includes the analysis engine and model assets.

Please note that this release does not yet include the newer workspace UI, project deletion, or selected-photo Lightroom fixes available on the current `main` branch.

Read the [release notes and checksum](https://github.com/Tharindu-akalanka/SnapSort/blob/main/docs/releases/0.3.0-rc.3.md) before installation.

</details>

---

## How It Works

SnapSort follows a simple four-stage workflow:

<p align="center">
  <strong>IMPORT → CULL → REVIEW → EXPORT</strong>
</p>

### 1. Import

Import photographs from a photoshoot into a local project.

- JPEG and HEIC support.
- Supported camera RAW previews.
- Original photographs remain untouched.
- Local project-based organization.

### 2. Cull

Let SnapSort assist with repetitive image comparisons.

- Similar-shot grouping.
- Focus and sharpness hints.
- Exposure analysis.
- Face and eye-related hints.
- Bounded aesthetic contribution.
- Candidate suggestions.
- Requested shortlist counts.

### 3. Review

Review and refine the suggested selections.

- Keep / Reject decisions.
- Linked image comparison.
- Quick preview.
- Keyboard-based reviewing.
- Ratings and review progress.
- Manual group corrections.
- Undo support.

### 4. Export

Export the final selection for your photography workflow.

- XMP metadata export.
- Lightroom Classic plug-in handoff.
- Selected-photo integration.
- Local project management.

---

## Key Features

### Intelligent Photo Culling

SnapSort combines image-quality analysis and similar-frame grouping to reduce repetitive manual comparison.

It considers:

- Focus and sharpness.
- Exposure characteristics.
- Face and eye hints.
- Similarity between captured frames.
- A bounded aesthetic contribution.

These signals provide assistance, not guaranteed artistic judgments.

### Similar-Shot Grouping

Identify photographs that contain similar visual content and review them together.

This makes it easier to compare multiple frames from the same moment and identify preferred photographs.

### Photographer-Controlled Selection

SnapSort does not replace the photographer's creative judgment.

Every final selection remains under photographer control through explicit Keep / Reject decisions.

### Local-First Data Management

SnapSort is designed around local processing and local project storage.

- Original photographs are not modified.
- Review decisions and ratings are stored locally.
- Review progress is preserved.
- Manual group corrections are saved.
- Existing originals and sidecars are preserved during project removal.

### Lightroom Classic Integration

SnapSort supports an export workflow designed to connect photo selection with Adobe Lightroom Classic.

- XMP metadata export.
- Lightroom Classic plug-in handoff.
- Selected-photo transfer.

Real Lightroom catalog compatibility and broader integration verification remain ongoing development areas.

---

## Technology Stack

| Component | Technology |
|---|---|
| Desktop Framework | Electron |
| Frontend | React |
| Programming Language | TypeScript |
| Image Analysis Engine | Python 3.13 |
| Local Persistence | SQLite |
| Image Processing | Python-based analysis pipeline |
| Integration | Lightroom Classic Plug-in |
| Testing | Python, Renderer, Transfer Protocol & Lua SDK Tests |
| CI/CD | GitHub Actions |

---

## Repository Structure

```text
SnapSort/
│
├── frontend/
│   └── React / TypeScript desktop renderer
│
├── desktop/
│   ├── Electron application
│   ├── Lightroom plug-in
│   ├── Packaging
│   └── Integration checks
│
├── local-engine/
│   ├── Python image analysis
│   ├── Similar-shot grouping
│   ├── Image-quality analysis
│   └── SQLite persistence
│
├── web-demo/
│   ├── Browser demo
│   ├── Sample assets
│   └── Browser tests
│
├── docs/
│   ├── USER_GUIDE.md
│   ├── CASE_STUDY.md
│   ├── HISTORY.md
│   └── Technical documentation
│
├── CONTRIBUTING.md
├── SECURITY.md
└── README.md
```

---

## Getting Started

### Prerequisites

Make sure you have installed:

- Windows
- Node.js
- Python 3.13
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Tharindu-akalanka/SnapSort.git

cd SnapSort
```

### 2. Create a Python Virtual Environment

```powershell
python -m venv .venv
```

### 3. Install Python Dependencies

```powershell
.\.venv\Scripts\python.exe -m pip install -r local-engine/requirements.txt
```

### 4. Install Frontend Dependencies

```bash
npm --prefix frontend ci
```

### 5. Install Desktop Dependencies

```bash
npm --prefix desktop ci
```

### 6. Set Up the Analysis Model

```powershell
.\.venv\Scripts\python.exe local-engine/setup_model.py
```

Model setup downloads the licensed model assets. Once configured, photo processing runs locally.

### 7. Configure the Python Engine

```powershell
$env:LENSFLOW_PYTHON = (Resolve-Path .\.venv\Scripts\python.exe).Path

$env:Path = "$(Resolve-Path .\.venv\Scripts);$env:Path"
```

### 8. Build and Run

```bash
npm --prefix desktop run build:ui

npm --prefix desktop start
```

For additional configuration, model setup, storage locations, and packaging instructions, see the [Maintainer Handbook](https://github.com/Tharindu-akalanka/SnapSort/blob/main/docs/MAINTAINER_HANDBOOK.md).

---

## Browser Demo Development

The browser demo is a standalone implementation and does not require npm dependencies to install.

Requirements:

- Node.js 22 for building and testing.
- Python 3 for serving the demo locally.

See the [Browser Demo README](https://github.com/Tharindu-akalanka/SnapSort/blob/main/web-demo/README.md) for the local preview commands.

---

## Testing & Validation

The most recent desktop changes passed the following validation checks:

| Validation | Result |
|---|---:|
| Python Regression Tests | 72 passed |
| Renderer Lint / Build | Passed |
| Transfer Protocol Tests | 5 passed |
| Lua SDK Contract Tests | 8 passed |
| Disposable-Engine Desktop Workflow | Passed |
| Frozen-Engine Integration | Rebuilt and validated |

These results demonstrate successful checks within the tested scope.

They do not establish universal photo-selection accuracy or full Adobe Lightroom compatibility.

### Continuous Integration

- [Desktop CI Workflow](https://github.com/Tharindu-akalanka/SnapSort/actions/workflows/snapsort.yml)
- [Browser Demo CI Workflow](https://github.com/Tharindu-akalanka/SnapSort/actions/workflows/browser-demo.yml)

For detailed validation results and remaining limitations, see [Project Deletion & Lightroom Selection](https://github.com/Tharindu-akalanka/SnapSort/blob/main/docs/PROJECT_DELETE_AND_LIGHTROOM_SELECTION.md).

---

## Current Development Status

SnapSort is actively evolving.

### Implemented

- Local-first desktop application foundation.
- Python image-analysis engine.
- Similar-shot grouping.
- Image-quality hints.
- Keep / Reject review workflow.
- Keyboard-based review.
- Local SQLite persistence.
- Ratings and review progress.
- Manual group corrections.
- XMP metadata export.
- Lightroom Classic plug-in handoff.
- Standalone browser demo.
- Automated regression and integration tests.

### Ongoing Improvements

- Newer desktop workspace experience.
- Project deletion and library management.
- Selected-photo Lightroom integration fixes.
- Real Lightroom catalog qualification.
- Photographer-labelled selection accuracy evaluation.
- Broader desktop and integration verification.

---

## Project Documentation

| Document | Description |
|---|---|
| [User Guide](https://github.com/Tharindu-akalanka/SnapSort/blob/main/docs/USER_GUIDE.md) | How to use SnapSort |
| [Case Study](https://github.com/Tharindu-akalanka/SnapSort/blob/main/docs/CASE_STUDY.md) | Project background and development |
| [Maintainer Handbook](https://github.com/Tharindu-akalanka/SnapSort/blob/main/docs/MAINTAINER_HANDBOOK.md) | Development and packaging |
| [Project History](https://github.com/Tharindu-akalanka/SnapSort/blob/main/docs/HISTORY.md) | Project evolution |
| [Browser Demo](https://github.com/Tharindu-akalanka/SnapSort/blob/main/web-demo/README.md) | Browser demo documentation |
| [Release Notes](https://github.com/Tharindu-akalanka/SnapSort/blob/main/docs/releases/0.3.0-rc.3.md) | Current release details |
| [Contributing](https://github.com/Tharindu-akalanka/SnapSort/blob/main/CONTRIBUTING.md) | Contribution guidelines |
| [Security](https://github.com/Tharindu-akalanka/SnapSort/blob/main/SECURITY.md) | Vulnerability reporting |

---

## Important Notes

- Original photographs are never intentionally modified by the review workflow.
- SnapSort's analysis suggestions are not guarantees of photographic quality.
- The browser demo and desktop application have different capabilities.
- Desktop model assets are separate from the browser demo.
- Real Lightroom compatibility and selection accuracy require further validation.
- Original photos, local libraries, secrets, model weights, and generated binaries should not be committed to the source repository.

---

## Author

<p align="center">
  <strong>Tharindu Akalanka</strong>
  <br />
  University Portfolio Project
  <br /><br />
  <a href="https://github.com/Tharindu-akalanka">GitHub Profile</a>
</p>

<p align="center">
  <strong>SnapSort</strong>
  <br />
  Less repetitive reviewing. More time for creativity.
</p>

---

<p align="center">
  ⭐ If you find SnapSort interesting, consider exploring the project and its development.
</p>
