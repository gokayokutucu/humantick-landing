# Humantick Repo-Level Agent Policy: humantick-landing

This is the repository-specific agent policy for the `humantick-landing` repository.
This file acts as a pointer and must be read first when operating inside this repository.

## 0) Global Workspace Policy & Discovery
- **Global Policy**: All actions in this repository MUST comply with the global workspace policy defined at [../AGENTS.md](file:///Users/gokay/Documents/Workspace/Humantick/AGENTS.md).
- **Shared Skills Directory**: Specialized agent skills and execution playbooks live under [../agents/](file:///Users/gokay/Documents/Workspace/Humantick/agents/).
- **Discovery Flow**: Before executing tasks inside this sub-repo, always read:
  1. This local file (`AGENTS.md`)
  2. The global policy (`../AGENTS.md`)
  3. Relevant files under the shared agents folder (`../agents/`)

## 1) Repo Role & Boundaries
- **Scope**: Public landing website, trust strips, contact widgets, and product marketing pages.
- **Rule**: Pure UI/UX and presentation layer. Do not implement protocol verification backend rules in these views.
- **Boundaries**: Avoid making changes outside of this repository.

## 2) Verification & Testing Commands
Before checking in code, ensure the following commands run successfully:
- Install dependencies: `npm install`
- Run local development server: `npm run dev`
- Build check: `npm run build`

## 3) Repository Hygiene & Git Discipline
- **Commit Rules**: Follow the global `N<index>: <short summary>` commit message pattern.
  - Starting at `N1: <summary>` for new changes on feature branches.
- **Commit Scope**: Only stage and commit changes that belong to this repository (`humantick-landing`). Do NOT commit changes to unrelated repositories.
- **Push Rule**: Push your feature branch after each commit.
