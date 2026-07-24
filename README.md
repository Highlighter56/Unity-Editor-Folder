# Unity-Tools

This repo is a small copyable Unity editor toolkit. You can clone it, copy the editor file into a project, or keep it as a local reference folder and pull over only the parts you need.

## What it contains

### Dev Tools

This adds a `Dev Tools` menu to the Unity editor with two commands:

- `Force Save Project` saves all open scenes, saves project assets, refreshes the Asset Database, and logs a summary.
- `Restart Editor` runs the same save routine, then relaunches the current Unity project on Windows before closing the current editor instance.

### Layouts

The `Layouts/` folder stores exported Unity editor layouts such as `Highlighted.wlt`. Layouts are separate from editor scripts, so they should be treated as reusable exports rather than code you drop into every project automatically.

## Recommended workflow

The easiest setup is to copy the editor script into a project’s `Editor` folder and keep the layouts here as exports you import when you want them. If you prefer, you can also clone this repo locally and copy over only the files you need.

## Shortcuts

- `Force Save Project`:&emsp;`Ctrl+Shift+Alt+G`
- `Restart Editor`:&emsp;&emsp;&emsp; `Ctrl+Shift+Alt+R`
