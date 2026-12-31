# Tesseract — ChatGPT thread notes

> Working context compiled from one ChatGPT thread on 2026-12-30. This is an intermediate source document for merging with notes from two other threads, not the final internal product specification. Preserve uncertainty and distinguish decisions from proposals.

## 1. Purpose and scope

This thread mainly covered two kinds of work:


1. **Product planning and project organization** — separating Tesseract's product direction from implementation work, and establishing a practical first implementation roadmap.
2. **Technical implementation** — beginning the React application foundation inside the existing repository, validating the scaffold, and preparing to add the styling/UI stack.

The immediate goal is to get a real, working Tesseract application underway rather than continuing to iterate only on the landing page or an older prototype.

## 2. Product / project planning

### 2.1 Repository and project boundaries

* Repository: [nitroxhq/tesseract](https://github.com/nitroxhq/tesseract).
* Work is happening on the `dev` branch, which tracks `origin/dev`.
* The existing landing page belongs in `site/`; it should remain separate from the application.
* The new React application belongs in `app/`.
* `ai-app/` is an older AI prototype and should be treated as a reference/archive, not as the source of truth for the new application.
* Avoid disturbing the existing site while establishing the app.
* The user wants one durable, authoritative internal documentation source eventually, rather than maintaining parallel documentation in Craft and the repository. The intended future document will be written and curated by the user from context gathered across three ChatGPT threads. This file is only one input to that consolidation.

### 2.2 First implementation roadmap captured in this thread

The user supplied the following roadmap excerpt. It may be part of a larger roadmap from the earlier branched conversation; only Milestones 0 and 1 were present in the context pasted into this thread. Do not assume this is the complete roadmap.

#### Milestone 0 — Project foundation

* Move the existing landing page into `site/`.
* Scaffold React + TypeScript + Vite in `app/`.
* Configure Tailwind.
* Add shadcn/ui and Phosphor icons.
* Ensure the app runs locally and builds successfully.

**Deliverable:** a clean, working development environment.

#### Milestone 1 — Workspace shell

* Sidebar.
* Top bar and tabs.
* Main viewport.
* Right contextual panel.
* Resizable/collapsible panels.
* Placeholder destinations.

**Deliverable:** a navigable Tesseract environment.

### 2.3 Implementation philosophy and constraints

* Build incrementally and validate each layer.
* Keep the implementation understandable: ChatGPT should teach and explain rather than dump a complete app implementation.
* Avoid premature architecture and unnecessary dependencies.
* Do not overbuild routing, data models, sync, CRDTs, plugins, or platform packaging before the first usable shell exists.
* Prefer testing interaction and layout in the actual app over designing every screen in Figma first.
* Keep the user in control of product and design decisions; AI is a tutor/collaborator, not a substitute for the user's work.

## 3. Technical implementation

### 3.1 Scaffold status

The user successfully scaffolded the app and pushed the result to the `dev` branch. The production build command also completed successfully.

The app is using **pnpm**, so continue using pnpm rather than mixing package managers.

Observed `app/package.json` state on `dev` at the time of inspection:

* React: `^19.3.1`
* React DOM: `^19.3.1`
* Vite: `^8.4.5`
* TypeScript: `~7.1.2`
* React Vite plugin: `@vitejs/plugin-react`
* Linter: Oxlint (`oxlint`)
* Scripts: `dev`, `build`, `lint`, `preview`

The user selected Oxlint during scaffolding. This was accepted; there is no need to switch to ESLint just for this project.

The build script is:

```json
"build": "tsc -b && vite build"
```

This checks TypeScript project builds before producing the Vite production bundle.

### 3.2 Current app structure observed

At the time of the GitHub inspection, the relevant files included:

```text
app/
├── public/
├── src/
│   ├── assets/
│   ├── App.tsx
│   ├── App.css
│   ├── index.css
│   └── main.tsx
├── index.html
├── package.json
├── pnpm-lock.yaml
├── tsconfig*.json
├── vite.config.ts
└── oxlint.json
```

The exact tree may have changed since this snapshot.

Important starter-file roles:

* `src/main.tsx`: React entry point. It imports global CSS, imports `App`, and mounts the app using `createRoot` inside `StrictMode`.
* `src/App.tsx`: starter React component. It currently contains Vite/React demo UI and a small counter using `useState`.
* `src/App.css`: styles for the starter component.
* `src/index.css`: global starter theme and layout rules. It defines colors, typography, dark-mode behavior, and a centered max-width `#root`.
* `index.html`: HTML shell with the `#root` mount element and module script for `/src/main.tsx`.
* `vite.config.ts`: Vite configuration with the React plugin and a Vite DevTools configuration.

The starter UI and CSS are temporary scaffolding, not Tesseract's intended design. In particular, the current global CSS imposes starter page layout/theme assumptions that should not dictate the eventual workspace.

### 3.3 Tailwind setup — proposed next step, not confirmed complete

The next suggested step was to add Tailwind CSS v4 using its Vite plugin:

```bash
pnpm add tailwindcss @tailwindcss/vite
```

Then update `app/vite.config.ts` to retain the existing React plugin and DevTools configuration while adding Tailwind:

```ts
import tailwindcss from '@tailwindcss/vite'
import react from '@vitejs/plugin-react'
import { defineConfig } from 'vite'

export default defineConfig({
  devtools: {
    apply: 'serve',
  },
  plugins: [react(), tailwindcss()],
})
```

Then replace the contents of `src/index.css` with:

```css
@import "tailwindcss";
```

This was recommended as the basic Tailwind v4 Vite integration. **At the end of this thread, these changes had been suggested but the user had not yet confirmed applying them.** Verify the branch before assuming Tailwind is installed/configured.

The proposed validation was to temporarily add a Tailwind utility class to a heading in `App.tsx`, confirm it renders, then run:

```bash
pnpm build
```

Do not delete `App.css` or rewrite the starter component until the user is ready to move from scaffold validation into the workspace shell.

### 3.4 UI stack decisions / direction

* **Tailwind CSS v4** — proposed styling foundation.
* **shadcn/ui** — planned for accessible, customizable UI primitives; use selectively rather than letting its defaults define Tesseract's visual identity.
* **Phosphor Icons** — user's explicit icon preference. Do not use Lucide for this project.
* Phosphor weight choice is not fully settled. A reasonable starting point discussed was Regular for utility icons, then evaluate Duotone for more expressive/feature-oriented use once the interface exists. The existing site already uses a local Phosphor Duotone SVG sprite in some places, but that does not force the app to use Duotone everywhere.
* shadcn initialization and Phosphor integration are the next planned UI-foundation tasks after Tailwind is working. Verify current shadcn CLI support/configuration when implementing; do not rely on stale CLI assumptions.

## 4. Workspace shell — Milestone 1 implementation outline

The initial shell should establish the spatial structure before implementing real product features:


1. **Sidebar** — primary navigation / workspace destinations.
2. **Top bar and tabs** — global controls and open-view navigation.
3. **Main viewport** — central content area where the selected destination/object is displayed.
4. **Right contextual panel** — contextual tools or information associated with the current view.
5. **Panel behavior** — collapsible and eventually resizable regions.
6. **Placeholder destinations** — enough navigation to demonstrate that the shell works.

Suggested teaching/implementation sequence:

* First agree on the responsibility and rough hierarchy of each region.
* Establish a small set of CSS variables/design tokens (surfaces, text, borders, accent, typography, spacing).
* Build a simple React component tree, e.g. `AppShell`, `Sidebar`, `TopBar` / tab strip, `MainViewport`, and `ContextPanel`.
* Add placeholder views and basic navigation state.
* Add collapse/expand behavior.
* Only after the static layout is stable, evaluate how to implement pane resizing. Start with CSS grid/flex and CSS custom properties; introduce a library only if interaction/accessibility needs justify it.
* Treat responsive behavior as part of the shell, even if the first target is a wide desktop workspace.

This is an implementation outline, not a locked visual specification. Detailed layout, interaction, and design decisions remain open for the user's input.

## 5. Current status at the end of this thread

| Area | Status |
|----|----|
| Work branch | `dev`, tracking `origin/dev` |
| React + TypeScript + Vite scaffold | Complete and pushed |
| Package manager | pnpm |
| Linter | Oxlint selected |
| Production build | Passed |
| Existing `site/` separation | Preserved |
| Tailwind v4 | Next suggested task; completion unconfirmed |
| shadcn/ui | Not yet initialized in this thread |
| Phosphor React package/config | Not yet installed/configured in this thread |
| Workspace shell | Not yet implemented |
| Full roadmap beyond Milestone 1 | Not present in this thread's available context |

## 6. Immediate continuation checklist

When resuming this implementation thread:


1. Check the current `dev` branch state rather than assuming this snapshot is still current.
2. Confirm whether the Tailwind install, Vite plugin, and CSS import have been applied.
3. Validate Tailwind and run `pnpm build`.
4. Initialize shadcn/ui with the current Vite setup, including the TypeScript import alias where required.
5. Configure Phosphor icons (not Lucide); verify current supported setup.
6. Begin Milestone 1 by discussing the shell layout and component responsibilities before writing substantial UI code.

## 7. Open items for cross-thread merge

* Recover and merge the full Milestones 0–5 roadmap from the other thread(s); this file only contains the Milestones 0 and 1 excerpt supplied here.
* Reconcile the broader Tesseract product model, UX principles, object types, navigation, and local-first architecture from the other planning threads.
* Separate settled decisions from explorations and unresolved questions in the eventual internal megadocument.
* Keep this file as a source note until the user has manually reviewed and consolidated the three thread documents. Do not treat it as a replacement for the public-facing repository README.


