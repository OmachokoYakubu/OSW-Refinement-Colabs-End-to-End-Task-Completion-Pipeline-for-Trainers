# OSW-Refinement-Colabs: End-to-End Task Completion Pipeline for Trainers

A comprehensive system for creating refined, production-quality Jupyter notebooks that document task completion workflows in a Virtual Machine (Ubuntu) environment. This project combines visual UI documentation with automation commands (PyAutoGUI) to produce accurate, reproducible task workflows.

---

## Table of Contents

1. [Overview](#overview)
2. [Project Structure](#project-structure)
3. [Core Concepts](#core-concepts)
4. [Document Structure](#document-structure)
5. [Refinement Pipeline](#refinement-pipeline)
6. [Technical Setup](#technical-setup)
7. [PyAutoGUI Reference](#pyautogui-reference)
8. [Task Inventory](#task-inventory)
9. [Getting Started](#getting-started)
10. [Best Practices](#best-practices)

---

## Overview

### Purpose

This project provides a standardized pipeline for trainers to:
- **Document** complex UI workflows step-by-step
- **Capture** visual states at consistent 1920x1080 resolution
- **Automate** actions using PyAutoGUI commands
- **Refine** tasks through an iterative two-pass process
- **Maintain** reproducible, accurate task documentation

### Key Features

- ✅ Standardized GCP Cloud Workstation environment
- ✅ Strict Instruction → Step → Observation → Thought → Action format
- ✅ Dual-file system (Jupyter `.ipynb` + Markdown `.md`)
- ✅ Screenshot integration for visual reference
- ✅ PyAutoGUI automation code for task execution
- ✅ Reference project templates for consistency

---

## Project Structure

```
OSW-Refinement-Colabs/
├── README.md                              # This file
├── OSW-Refinement-Colabs.txt             # Main setup & pipeline documentation
├── Refinement Reference Project/          # Template reference notebooks
│   ├── task_3.ipynb                       # Example: GIMP text insertion
│   └── task_81.ipynb                      # Example: Reference task
├── scripts/
│   ├── move_downloads_to_tasks.sh         # Automation: organize files
│   └── README.md                          # Script usage documentation
│
└── Task {number}/                         # 10 active task folders
    ├── task_{number}.ipynb                # Main task notebook
    ├── task_{number}.md                   # Markdown version
    ├── task_{number}.txt                  # Task description
    └── Screenshots/                       # UI capture collection
```

### Current Tasks

| Task ID | Files | Status | Domain |
|---------|-------|--------|--------|
| 66 | ipynb, md, txt, screenshots | ✅ Active | GIMP print settings |
| 73 | ipynb, md, txt, screenshots | ✅ Active | UI automation |
| 74 | ipynb, md, txt, screenshots | ✅ Active | UI automation |
| 76 | ipynb, txt, screenshots | ✅ Active | Video-related |
| 88 | txt, screenshots | ⏳ Partial | Task description |
| 90 | ipynb, md, txt, screenshots | ✅ Active | UI automation |
| 98 | md, txt, screenshots, metadata | ✅ Active | Video task |
| 969 | ipynb, md, txt, screenshots | ✅ Active | UI automation |
| 972 | ipynb, md, txt, screenshots | ✅ Active | UI automation |
| 982 | ipynb, md, txt, screenshots | ✅ Active | UI automation |

---

## Core Concepts

### What is a Task?

A **task** is a discrete unit of work performed within a GCP Cloud Workstation (Ubuntu VM) to complete a specific objective. Each task is documented in the format described below.

### Instruction

The task objective stated in natural language by the user.

**Example:**
> "I want to print this picture in GIMP. Please help me set it to print in portrait orientation, make 7 copies, set the width of the picture to 65mm, and choose A3 paper for printing."

### Step-by-Step Workflow

Each task is broken down into numbered steps (Step 1, Step 2, ...) that build toward completing the instruction. Each step includes four components:

1. **Observation** – Visual state description + screenshot
2. **Thought** – Reasoning about the current state and next action
3. **Action** – PyAutoGUI command that executes the step
4. **Result Screenshot** – Shows outcome of the action

---

## Document Structure

### Notebook Format (`.ipynb`)

Jupyter notebooks follow this hierarchical structure:

```
# Task {number}

## Instruction
[Overall goal statement]

## Step 1
### Observation
[UI state description with screenshot]

### Thought
[Reasoning and logic for next action]

### Action
[PyAutoGUI command]

## Step 2
[Same structure as Step 1]
...
```

### Markdown Format (`.md`)

Identical content and structure as `.ipynb` for easy viewing, editing, and version control.

### Observation Section Details

Each observation includes:
- **Window title and application name** (e.g., GIMP, VS Code)
- **Menu bar options** and their current state
- **Active tools or selections**
- **UI elements** with coordinates (when relevant)
- **File information** (name, size, dimensions)
- **Panels and their content** (layers, colors, properties)
- **Status bar information** (current position, zoom level)

### Thought Section Details

The thought section:
- Explains the **current state** resulting from the previous action
- **Analyzes the next logical step** toward the goal
- **Justifies the chosen action** (why this approach)
- **Predicts the expected result** of the upcoming action
- **Notes any deviations** from the original plan

### Action Section Details

Actions use PyAutoGUI syntax:
- **Coordinate-based**: `pyautogui.click(x, y)`
- **Text input**: `pyautogui.write("text")`
- **Keyboard**: `pyautogui.press("enter")`, `pyautogui.hotkey("ctrl", "c")`
- **Precise and minimal** – only commands necessary for the action

---

## Refinement Pipeline

The project uses a **two-pass iterative workflow** to ensure accuracy and completeness.

### Pass 1: Execution & Verification

**Trainer performs all steps in the VM**

1. Read the **Instruction** section
2. Plan the workflow mentally
3. **Execute all steps** in the VM application
4. Verify steps are **logically sound** and **complete the task**
5. Confirm the **final result** matches the objective

**Outcome:** Validated step sequence (not yet documented)

### Pass 2: Documentation

**Trainer repeats steps 1-by-1, documenting each**

For each step:

1. **Perform the action** in the VM (using the PyAutoGUI command or manually)
2. **Capture screenshot** immediately after the action
3. **Update Observation** section to match the new UI state
4. **Review/update Thought** if the action or context deviates from the original plan
5. **Verify Action** code is correct and precise
6. **Insert the screenshot** between Step N and Step N+1

**Outcome:** Complete, accurate, documented task workflow

### Key Rules

- ✅ **Screenshots must be 1920x1080 resolution** (GCP workstation standard)
- ✅ **Observations must match screenshots exactly** (visual verification)
- ✅ **Actions must be precise** (coordinates, exact key sequences)
- ✅ **Thoughts must justify each action** (reason before executing)
- ✅ **If steps are wrong**, update Thought and Observation to reflect corrections
- ❌ **Never skip documentation** – every action must be justified and captured

---

## Technical Setup

### GCP Cloud Workstation

The project uses GCP Cloud Workstations to provide a standardized environment.

#### Initial Setup (One-Time)

1. **Create Workstation**
   - GCP Project: `turing-delivery-apac-dev`
   - Naming: `workstation-<account-id>` (e.g., `workstation-johnsmith`)
   - Configuration: `config-osw-workstation`
   - **Environment Variable** (Critical):
     ```
     Name: CHROME_REMOTE_DESKTOP_DEFAULT_DESKTOP_SIZES
     Value: 1920x1080
     ```

2. **Start Workstation**
   - Click "Start" button
   - Wait for status to change to "Running" (1-2 minutes)

#### Remote Access Methods

##### Option 1: Chrome Remote Desktop (Recommended)

Full desktop control, required for Activity Monitor.

**Setup:**
1. Go to [Chrome Remote Desktop](https://remotedesktop.google.com/access)
2. Click "Begin" → "Next" → "Authorize"
3. Copy the Debian Linux command
4. Paste into VS Code terminal: `Ctrl + Shift + V`
5. Enter a 6-digit PIN
6. Verify connection on remote devices list

**Display Configuration:**
- Open Chrome Remote Desktop control panel (right edge)
- Click menu icon (three dots)
- **Disable** both "High DPI mode" and "Resize to fit"
- This ensures accurate coordinate capture

**Connect:**
- Click workstation entry
- Enter PIN
- Click blue arrow
- Full Ubuntu desktop access

##### Option 2: VS Code IDE (Streaming)

Browser-based VS Code access, no local installation needed.

**Setup:**
1. Click "Launch" button in GCP workstation console
2. VS Code IDE opens in browser
3. Install **Browser Lite** extension
4. Configure extension:
   - Open Extension Settings
   - Set "Full path to the executable": `/usr/bin/google-chrome`

#### Important Notes

- ✅ Workstation persists between sessions
- ✅ Connection auto-resumes when workstation restarts
- ✅ No reconfiguration needed after initial setup
- ✅ Only re-enter PIN when reconnecting

### Activity Monitor Application

Used for recording UI interactions and annotations.

**Installation:**

1. Download `.deb` file:
   ```
   https://storage.googleapis.com/video-annotation-tool-develop/activity-monitor-app/activity-monitor.deb
   ```

2. **Via GUI:**
   - Open File Manager
   - Navigate to Downloads
   - Right-click `.deb` file
   - Select "Open With Software Install" or "GDebi Package Installer"
   - Click "Install"
   - Enter password if prompted

3. **Via Terminal:**
   ```bash
   sudo dpkg -i /home/user/Downloads/activity-monitor.deb
   # If dependency errors:
   sudo apt-get install -f
   # Verify:
   which activity-monitor
   ```

---

## PyAutoGUI Reference

### Mouse Controls

```python
# Movement
pyautogui.moveTo(x, y, duration=1)        # Move to absolute position
pyautogui.moveRel(dx, dy, duration=1)     # Move relative
pyautogui.position()                      # Get current coordinates
pyautogui.size()                          # Get screen resolution

# Clicking
pyautogui.click(x, y)                     # Left click at coordinates
pyautogui.doubleClick(x, y)               # Double left click
pyautogui.rightClick(x, y)                # Right click
pyautogui.middleClick(x, y)               # Middle click
pyautogui.tripleClick(x, y)               # Triple click

# Press & Release
pyautogui.mouseDown(x, y, button='left')  # Hold down button
pyautogui.mouseUp(x, y, button='left')    # Release button

# Dragging
pyautogui.dragTo(x, y, duration=1)        # Drag to absolute coords
pyautogui.dragRel(dx, dy, duration=1)     # Drag relative
```

### Keyboard Controls

```python
# Typing
pyautogui.write("Hello World", interval=0.1)   # Type with delay
pyautogui.typewrite("Hello")                   # Type (alias)

# Single Key Press
pyautogui.press("enter")                       # Single key
pyautogui.press(["left", "backspace", "enter"]) # Multiple keys in sequence

# Hold & Release
pyautogui.keyDown("shift")                     # Hold key
pyautogui.keyUp("shift")                       # Release key

# Key Combinations
pyautogui.hotkey("ctrl", "c")                  # Copy
pyautogui.hotkey("ctrl", "shift", "esc")      # Multi-key combo

# Arrow Keys
pyautogui.press("up")                          # Up arrow
pyautogui.press("down")                        # Down arrow
pyautogui.press("left")                        # Left arrow
pyautogui.press("right")                       # Right arrow

# Navigation
pyautogui.press("tab")                         # Tab
pyautogui.press("esc")                         # Escape
pyautogui.press("home")                        # Home
pyautogui.press("end")                         # End
pyautogui.press("pageup")                      # Page Up
pyautogui.press("pagedown")                    # Page Down

# Editing
pyautogui.press("backspace")                   # Backspace
pyautogui.press("delete")                      # Delete
pyautogui.press("insert")                      # Insert
pyautogui.press("space")                       # Spacebar
pyautogui.press("enter")                       # Enter/Return

# Function Keys
pyautogui.press("f1")                          # F1
pyautogui.press("f5")                          # Refresh
pyautogui.press("f12")                         # Dev tools (browser)

# Modifier Keys
pyautogui.press("shift")                       # Shift
pyautogui.press("ctrl")                        # Control
pyautogui.press("alt")                         # Alt
pyautogui.press("win")                         # Windows key
pyautogui.press("command")                     # Command (macOS)

# Lock Keys
pyautogui.press("capslock")                    # Caps Lock
pyautogui.press("numlock")                     # Num Lock
pyautogui.press("scrolllock")                  # Scroll Lock
```

---

## Task Inventory

### Task 66: GIMP Print Setup

**Objective:** Print image in GIMP with:
- Portrait orientation
- 7 copies
- 65mm width
- A3 paper

**Files:**
- `task_66.ipynb` (Jupyter notebook)
- `task_66.md` (Markdown version)
- `task_66.txt` (Description)
- `Screenshots/` (UI captures)

**Status:** ✅ Complete

---

### Task 73: UI Automation

**Files:**
- `task_73.ipynb`
- `task_73.md`
- `task_73.txt`
- `Screenshots/`

**Status:** ✅ Complete

---

### Task 74: UI Automation

**Files:**
- `task_74.ipynb`
- `task_74.md`
- `task_74.txt`
- `Screenshots/`

**Status:** ✅ Complete

---

### Task 76: Video-Related Task

**Files:**
- `task_76 (1).ipynb` (16MB – video notebook)
- `task_76.txt`
- `Screenshots/`

**Status:** ✅ Complete

---

### Task 88: Partial Task

**Files:**
- `task_88.txt` (Description only)
- `Screenshots/`

**Status:** ⏳ Incomplete – needs ipynb/md

---

### Task 90: UI Automation

**Files:**
- `task_90.ipynb`
- `task_90.md`
- `task_90.txt`
- `Screenshots/`

**Status:** ✅ Complete

---

### Task 98: Video Annotation Task

**Files:**
- `task_98.md`
- `task_98.txt`
- `Screenshots/`
- `task-13735-baded8bc-7149-499b-85b6-739eb4003b93/` (metadata)
  - `metadata.json`
  - `preview.html`
  - `screenshots/`

**Status:** ✅ Complete

---

### Task 969: UI Automation

**Files:**
- `task_969.ipynb`
- `task_969.md`
- `task_969.txt`
- `Screenshots/`

**Status:** ✅ Complete

---

### Task 972: UI Automation

**Files:**
- `task_972.ipynb`
- `task_972.md`
- `task_972.txt`
- `Screenshots/`

**Status:** ✅ Complete

---

### Task 982: UI Automation

**Files:**
- `task_982.ipynb`
- `task_982.md`
- `task_982.txt`
- `Screenshots/`

**Status:** ✅ Complete

---

## Reference Projects

### Refinement Reference Project

Contains template notebooks demonstrating the expected format and detail level.

**Notebooks:**
- `task_3.ipynb` – GIMP text insertion (detailed example)
- `task_81.ipynb` – Reference task example

Use these as templates when creating new tasks.

---

## Getting Started

### For New Trainers

1. **Review documentation:**
   - Read `OSW-Refinement-Colabs.txt` (main pipeline doc)
   - Study `Refinement Reference Project/task_3.ipynb` (format example)
   - Review 1-2 completed tasks (e.g., Task 66, Task 90)

2. **Set up GCP workstation:**
   - Create workstation in turing-delivery-apac-dev project
   - Configure Chrome Remote Desktop
   - Test display settings (disable High DPI mode)

3. **Understand the two-pass workflow:**
   - **Pass 1:** Execute all steps (verify logic)
   - **Pass 2:** Document each step (capture, observe, think, action)

4. **Start with a simple task:**
   - Choose a task with clear, sequential steps
   - Follow the Observation → Thought → Action pattern
   - Use PyAutoGUI for automation code
   - Capture 1920x1080 screenshots

### For File Organization

Use the automation script to organize downloaded files:

```bash
cd scripts/
./move_downloads_to_tasks.sh              # Dry-run (shows planned moves)
./move_downloads_to_tasks.sh --apply      # Actually move files
```

---

## Best Practices

### Documentation

- ✅ **Be specific** – Observations should match screenshots exactly
- ✅ **Include coordinates** – Note x,y positions in observations
- ✅ **Explain reasoning** – Thought section should justify each action
- ✅ **Use present tense** – "I can see..." not "I saw..."
- ✅ **List all visible elements** – Menus, buttons, panels, status bars
- ✅ **Note anomalies** – If something unexpected happens, update Thought

### Automation

- ✅ **Test commands** – Verify PyAutoGUI code actually performs the action
- ✅ **Use delays** – Add `duration=1` for slower operations
- ✅ **Check coordinates** – Use `pyautogui.position()` to verify x,y values
- ✅ **Be precise** – Single command per action (no compound operations)
- ✅ **Document hesitations** – If unsure about next step, say so in Thought

### Screenshots

- ✅ **Consistent resolution** – All 1920x1080 (GCP workstation standard)
- ✅ **Clear state** – Show the result after each action
- ✅ **Minimal windows** – Close unnecessary overlays
- ✅ **Full context** – Include entire relevant UI area
- ✅ **Numbered sequence** – Makes it easy to verify progression

### Project Maintenance

- ✅ **Use the scripts** – `move_downloads_to_tasks.sh` for file organization
- ✅ **Consistent naming** – `task_N.{ipynb,md,txt}` format
- ✅ **Separate concerns** – Keep `.ipynb` and `.md` synchronized
- ✅ **Organize by task** – Each task in its own folder
- ✅ **Archive screenshots** – Keep in `Screenshots/` subfolder

---

## File Organization Automation

### Script: `scripts/move_downloads_to_tasks.sh`

Automates moving `.md` and `.ipynb` files from Downloads to matching Task folders.

**Usage:**

```bash
# Dry-run (shows what would be moved)
./move_downloads_to_tasks.sh

# Actually move files
./move_downloads_to_tasks.sh --apply

# Custom paths
./move_downloads_to_tasks.sh --root "/path/to/project" --downloads "/path/to/Downloads" --apply
```

**Logic:**
- Extracts first numeric sequence from filename (e.g., `task_66.md` → Task 66)
- Moves file to matching `Task N/` folder
- Skips files with no task number
- Warns if destination folder doesn't exist

---

## Project Statistics

| Metric | Count |
|--------|-------|
| Active Task Folders | 10 |
| Complete Tasks (ipynb + md) | 8 |
| Partial Tasks (txt only) | 1 |
| Total Notebooks | 9 |
| Total Markdown Files | 8 |
| Total Task Descriptions | 10 |
| Screenshot Collections | 10 |
| Reference Notebooks | 2 |

---

## Troubleshooting

### Chrome Remote Desktop Connection Issues

- **Workstation shows "Offline"** – Restart from GCP console; connection auto-resumes
- **PIN not accepted** – Workstation may have restarted; reconnect and re-enter PIN
- **Coordinates seem off** – Verify "High DPI mode" is disabled in display settings

### GCP Workstation Issues

- **Resolution not 1920x1080** – Check environment variable `CHROME_REMOTE_DESKTOP_DEFAULT_DESKTOP_SIZES`
- **VS Code IDE won't start** – Try Chrome Remote Desktop instead
- **Activity Monitor crashes** – Reinstall `.deb` package

### PyAutoGUI Issues

- **Clicks not registering** – Verify coordinates with `pyautogui.position()`
- **Text input garbled** – Use `interval=0.1` in `pyautogui.write()`
- **Can't find element** – Screenshot and note exact coordinates in the observation

### Notebook Issues

- **Can't open `.ipynb`** – Ensure Jupyter is installed; open in VS Code
- **Images not displaying** – Check screenshot paths are relative and images exist
- **Markdown not rendering** – Validate markdown syntax in `.md` file

---

## Contributing

To add a new task:

1. Create a new folder: `Task {number}/`
2. Create notebook: `Task {number}/task_{number}.ipynb`
3. Create markdown version: `Task {number}/task_{number}.md`
4. Create description: `Task {number}/task_{number}.txt`
5. Create screenshots folder: `Task {number}/Screenshots/`
6. Follow the Observation → Thought → Action pattern
7. Ensure all screenshots are 1920x1080 resolution
8. Test all PyAutoGUI commands

---

## License & Attribution

This project is part of the OSW (OSWorld) initiative for UI automation training and dataset creation.

**Developed for:** Trainer onboarding and task documentation
**Environment:** GCP Cloud Workstations (Ubuntu 22.04)
**Automation Tool:** PyAutoGUI
**Documentation Format:** Jupyter Notebook + Markdown

---

## Support & Questions

For questions or issues:
1. Review the main `OSW-Refinement-Colabs.txt` documentation
2. Study completed tasks in `Task {number}/` folders
3. Refer to `Refinement Reference Project/` templates
4. Check PyAutoGUI reference in this README

---

**Last Updated:** December 14, 2025  
**Project Status:** Active  
**Ready for:** Trainer onboarding and task completion workflows
