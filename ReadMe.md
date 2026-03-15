# GitHub Markdown Live Reader (Nysoh Development Confluence)

This application is a React + TypeScript web app that connects to a GitHub repository and provides a live markdown reading experience with change tracking, file history, and basic GitHub authoring tools.

## What this app does

- Reads markdown files (`.md`) from a GitHub repo/folder URL.
- Renders markdown preview with GitHub-flavored markdown support.
- Shows a collapsible file browser (folder tree + markdown files).
- Tracks revision history and GitHub commit history for the selected file.
- Supports creating new markdown files and folders in GitHub.
- Supports login/logout UI and protects repository controls for authenticated users.

## Core functionality

### 1) GitHub markdown reader

- Accepts GitHub `blob` and `tree` URLs.
- Resolves the active markdown file automatically (`README`, `index`, or first available).
- Loads content through GitHub API with fallback handling for access/rate-limit scenarios.

### 2) Auto-reload with change detection

- Auto-reload polls GitHub commit SHA for the selected file.
- Refresh happens **only if remote content/commit changed**.
- Default behavior:
  - Non-authenticated users: Auto Reload is checked by default.
  - Authenticated users: Auto Reload is unchecked by default.

### 3) Browser / navigation

- Sticky side menu that fits screen height.
- Hierarchical, collapsible browser tree.
- Folder click expands/collapses subfolders/files.
- File click loads selected markdown file.

### 4) Revision and commit history

- Local revision timeline (diff view) is filtered to the selected file only.
- GitHub file commit history supports pagination (5 commits per page).

### 5) Create in GitHub

- Create markdown files directly in repository path.
- Create folders using `.gitkeep` placeholder strategy.
- Includes branch fallback and clearer GitHub error diagnostics.

### 6) Login/logout behavior

- Header login icon toggles login/logout.
- Side nav shows Login/Logout based on current auth state.
- `Repository Controls` block is visible only after successful login.

## Tech stack

- React 19 + TypeScript
- Vite
- Tailwind CSS
- `react-markdown` + `remark-gfm`
- `diff` library for revision diffs


## Typical workflow

1. Open app and provide GitHub URL.
2. Browse and select markdown file from side tree.
3. Review preview + revision history + commit history.
4. (Optional) Login to access repository controls and creation actions.
5. Create files/folders in GitHub and validate via browser/history.
6. Testing
