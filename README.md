# Playground

A collection of experimental sub-projects and creative coding experiments.

## Directory Structure

```
Playground/
├── README.md                          # This file
├── projects/                          # All sub-projects live here
│   ├── feixing-pixel-effect/          # Pixel scatter effect
│   │   ├── README.md                  # Sub-project description
│   │   └── ...                        # Source files
│   ├── quiz-studio/                   # Quiz studio landing page
│   │   ├── README.md
│   │   └── ...                        # Source files
│   ├── abti/                          # Agent Behavior Type Indicator
│   │   ├── README.md
│   │   └── ...                        # Source files
│   └── ...
└── .gitignore
```

## Rules

### Naming

- Sub-project directory names use `kebab-case`: `my-cool-experiment`
- Keep names short, descriptive, and self-explanatory

### Structure

- Each sub-project **must** live under `projects/<project-name>/`
- Each sub-project **must** contain its own `README.md` with:
  - **What it does** — one-paragraph summary
  - **How to run** — open a file, run a command, etc.
  - **Tech stack** — languages, libraries, frameworks used
  - **Preview** — screenshot or GIF (optional but recommended)
- Sub-projects are fully self-contained — no cross-dependencies between them
- Shared utilities, if any, go in a top-level `shared/` directory

### Self-Containment

- Each sub-project should run independently without needing sibling projects
- Prefer single-file or minimal-file setups for simple experiments
- Include all assets (images, fonts, data) within the sub-project directory
- If a sub-project grows large enough to become a standalone repo, move it out

### Commit Convention

- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/):
  - `feat: add <project-name>` — when adding a new sub-project
  - `feat(<project-name>): <change>` — changes scoped to a sub-project
  - `fix(<project-name>): <change>` — bug fixes within a sub-project
  - `docs: <change>` — README or documentation updates

## Current Projects

| Project | Description | Stack |
|---------|-------------|-------|
| [feixing-pixel-effect](./projects/feixing-pixel-effect/) | Pixel scatter & follow effect for "feixing" text | Canvas, Vanilla JS |
| [quiz-studio](./projects/quiz-studio/) | Card-style quiz studio landing page with scroll animations | HTML, CSS, Vanilla JS |
| [abti](./projects/abti/) | Agent Behavior Type Indicator — 极简人格分型体系 | Tailwind CSS, Vanilla JS |
