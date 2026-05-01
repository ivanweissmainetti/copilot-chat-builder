# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-page React tool for Mainetti employees to select role-based prompt templates and copy them into Microsoft Copilot Chat. There is no build system, package manager, or test framework — the entire application is one file.

## Repository Structure

The repository contains a single file: `index.html`, which exports a React component (`PromptBuilder`) written in JSX. Despite the `.html` extension, the file is a JSX module (it uses `import { useState } from "react"` and `export default`). It is intended to be used in an external React environment (e.g. a host app, CodeSandbox, or similar tool that handles JSX transpilation).

## Architecture

All application logic and data live in `index.html`:

- **`ROLES`** — array of role objects (`id`, `label`, `icon`) shown as Step 1 buttons
- **`TASKS`** — object keyed by role `id`, each containing an array of task objects (`id`, `label`, `prompt`). Selecting a task reveals its `prompt` string in Step 3.
- **`RULES`** — array of `{ type: "do" | "dont", text }` objects rendered in the "Data rules" tab
- **`PromptBuilder`** — the sole component; manages three state values: `selectedRole`, `selectedTask`, `copied`, and `activeTab`

The UI has two tabs: **Prompt builder** (3-step flow: role → task → copy prompt) and **Data rules** (static DO/DON'T list plus Copilot access instructions).

## Key Conventions

- **All styling is inline** (`style={{ ... }}`). There are no CSS files, CSS modules, or utility classes.
- **All data is static constants** at the top of the file. Adding or editing prompts means editing `TASKS`; adding roles means editing both `ROLES` and adding a corresponding key in `TASKS`.
- **No external dependencies** beyond React itself. Do not introduce libraries without confirming the host environment supports them.
- Prompt text uses `[brackets]` as placeholder markers that users are instructed to replace before sending to Copilot.

## Development

There is no local dev server configured in this repository. To preview changes, load the component in an external React environment that supports JSX (e.g. paste into CodeSandbox, StackBlitz, or a Vite-based React project as a component file).

If a build system is added in future, the file should be renamed to `index.jsx` or `App.jsx` to reflect its true content type.
