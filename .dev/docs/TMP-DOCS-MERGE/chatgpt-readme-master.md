# Tesseract — consolidated recent ChatGPT context

> **Document type:** Cross-thread synthesis of three independent ChatGPT source exports.
>
> **Prepared:** 2026-12-31
>
> **Status:** Intermediate consolidation document for the next documentation stage. This is not yet the final internal Tesseract megadocument, and it is not a replacement for the public repository README.
>
> **Sources:**
> - `threads/01-tesseract-midnight-motivation.md` — project foundation, app scaffold, workspace shell, and implementation workflow.
> - `threads/02-chatgpt-readme-visual-references-offline-storage.md` — visual-reference management, universal objects, metadata, storage availability, and selective offline access.
> - `threads/03-chatgpt-readme-whiteboards-canvas-planning.md` — Tesseract Whiteboard, canvas-engine choices, portable board data, sync, and native iOS constraints.
>
> This document reconciles recurring themes and identifies the strongest shared direction. It deliberately keeps proposals, experiments, and unresolved questions separate from confirmed direction. Where a source export records a historical implementation snapshot, that snapshot is not assumed to describe the current repository state.

## 1. Purpose and synthesis approach

The three conversations cover different levels of Tesseract:

1. **Project and application foundation:** how to move from a landing page and older prototype toward a real application, establish the React/Vite foundation, and build the first navigable workspace shell.
2. **Universal object workspace:** how Tesseract should represent files, media, notes, references, tasks, and other information; organize them with metadata and relationships; display them through multiple views; and manage local/remote availability.
3. **Whiteboard and canvas:** how to deliver a useful spatial canvas as part of Tesseract without making a reusable canvas SDK a prerequisite, while preserving data portability and a viable web/native path.

These are not three unrelated feature proposals. They describe connected layers of one product. The reference-management discussion exposes the need for a universal object and storage model; the whiteboard discussion applies that model to a demanding spatial view; the implementation thread describes the initial application foundation through which those capabilities may eventually be delivered.

The synthesis should not flatten all ideas into a single v1 checklist. The product vision is broader than the first usable release, and some architecture choices remain deliberately open.

## 2. Product identity and direction

### 2.1 Core product concept

Tesseract is intended to become a unified, object-based, file-first workspace for personal productivity and creative work. It aims to bring notes, tasks, projects, references, media, databases, planning, whiteboards, and other useful tools into one coherent environment rather than requiring users to maintain disconnected silos.

The product direction combines several ideas:

- **Objects rather than isolated app silos:** notes, tasks, events, references, files, and custom entities should be representable within a common object system.
- **Relationships and metadata rather than folder-only organization:** tags, properties, relations, and collections let users connect information in multiple ways. Folders can still exist; the goal is not to prohibit them.
- **Multiple views over shared underlying objects:** a reference or task should be able to appear in a gallery, table, board, canvas, calendar, or project view without creating a separate duplicate object for each presentation.
- **File-first and portable data:** users should retain access to their information in readable, exportable formats rather than being locked into a proprietary application database.
- **Local-first operation and user-controlled storage:** core work should remain useful offline, with remote storage and synchronization layered around durable local data.
- **AI as an unobtrusive assistant:** AI may accelerate synthesis, organization, and execution, but should not replace human learning, critical thinking, or creativity.

The public README describes this direction at a high level. It should remain an overview rather than being forced to contain every technical decision and unresolved architectural question.

### 2.2 Product motivation and reference products

The discussions use existing products as partial references, not as products to clone wholesale:

| Reference | What is useful to learn | Limitation or caution |
|---|---|---|
| Notion | Database UX, properties, relations, filters, and multiple views | Cloud-centric assumptions and weak fit for local-first original media |
| Craft | Polished text/document experience | Does not solve universal media storage and reference-library needs |
| Obsidian | Markdown files, local ownership, and file-backed canvas concepts | Vault and sync logistics should not define Tesseract's entire product model |
| Milanote | Spatial organization, moodboards, and mixed-content boards | Free-tier limits and the need for more complete data ownership/offline behavior |
| refern | Visual reference library, folder indexing, tags, and canvas | Desktop-oriented scope; not the full productivity/mobile workspace |
| Eagle / PureRef | Asset-library and fast reference-canvas workflows | Each covers only part of the universal workspace goal |
| Immich | Self-hosted photo infrastructure and mobile gallery | Photo-centric rather than a universal object/database/canvas system |
| TagStudio / Allusion | File indexing and metadata-oriented organization | Do not provide the complete cross-platform productivity workspace |
| MEGA | Remote storage and selective offline file behavior | Storage-centric rather than a rich object and view system |
| Excalidraw / tldraw / Quickdraw | Canvas interaction and whiteboard mechanics | SDK choice does not solve product UI, document portability, persistence, or sync |

These comparisons came from exploratory research and first-hand use. They are not a complete, current vendor audit. Platform support, licensing, pricing, offline behavior, and feature claims must be rechecked from primary sources before they are treated as formal requirements or public comparisons.

### 2.3 Product principles that recur across the threads

The following principles are strongly supported across the conversations:

1. **Own the data model and user experience.** Integrations and libraries can provide capabilities, but should not dictate the entire product.
2. **Keep data portable.** Users should be able to export and reconstruct meaningful content, not merely screenshots or proprietary opaque state.
3. **Separate storage from presentation.** The same object may be shown in different views and stored in different places without becoming a different conceptual object.
4. **Separate local persistence from synchronization.** Saving locally, uploading remotely, resolving conflicts, and presenting availability are related but distinct responsibilities.
5. **Build a useful product before generalizing infrastructure.** Do not build a universal SDK, plugin system, CRDT architecture, or elaborate abstraction before a real workflow proves the need.
6. **Make offline behavior explicit.** Discoverability, preview availability, and full-original availability are different states.
7. **Avoid silent data loss.** Conflicts and failed sync must be visible and recoverable.
8. **Keep implementation understandable.** AI assistance should support learning and iteration rather than produce opaque code the user cannot maintain.

## 3. Product model: objects, metadata, and views

### 3.1 Universal objects

The central idea from the reference-management thread is that Tesseract should not need a dedicated standalone app for every kind of content. A reference image, PDF, link, note, task, or event should be representable as an object with a type, metadata, and relationships.

Potential object types discussed include:

- Notes and text documents.
- Tasks and goals.
- Events and calendar items.
- Images, PDFs, videos, and other files.
- Web links and captured content.
- References and inspiration assets.
- Boards / canvases.
- User-defined or custom objects.

This does not imply that every object type must be implemented in the first release. The common foundation should be extensible without forcing premature schema design for every future feature.

### 3.2 Metadata and relationships

Proposed metadata capabilities include:

- Tags, including reusable and potentially hierarchical tags.
- User-defined properties such as status, date, rating, source, and other typed fields.
- Relationships between objects.
- Collections and favorites.
- Original source attribution, including URLs and creators.
- Derived metadata such as OCR text or AI-generated descriptions, where supported.

A single object should be able to belong to multiple collections or appear in multiple views without duplicating its underlying file. The object record, the original media blob, thumbnails/previews, and external storage references should remain conceptually distinct.

The source thread proposed capability IDs such as ACC, STO, OBJ, VW, and SRH as a possible taxonomy. These IDs were exploratory and have not been established as a formal Nitrox or Tesseract standard.

### 3.3 Multiple views over shared objects

The same underlying objects may be presented as:

- Gallery or image grid.
- Waterfall / masonry view.
- List.
- Table / database.
- Kanban.
- Calendar or planner.
- Infinite canvas / whiteboard.
- Project-specific boards and filtered collections.

The view should change how users browse or manipulate the data, not silently create a separate source of truth. A reference object could appear in a permanent library, a moodboard, a project canvas, a gallery filtered by tags, and general search.

The precise view system, query model, and object-to-view interaction contracts remain open.

### 3.4 Illustrative object model — not a schema

One conversation used an illustrative reference object with fields such as `type`, `title`, `tags`, `favorite`, `source`, `media.storage`, `media.availability`, and derived metadata.

That example was conceptual only. It must not be copied into implementation as an approved schema. In particular, the meanings and ownership of storage location, availability, thumbnails, remote originals, and derived metadata need to be defined consistently with the actual storage and sync architecture.

## 4. Storage, availability, and synchronization

### 4.1 Local-first and file-first direction

Tesseract's broader direction is that users should retain control of their data and be able to work without a network connection. The reference and whiteboard discussions both reinforce that offline support must be real rather than a superficial cache of a cloud-only document.

A useful distinction:

- **Local persistence** means edits are durably saved on the current device.
- **Remote storage** means data or media can be stored on a server or cloud provider.
- **Synchronization** means changes are propagated between devices and conflicts are handled.
- **Availability state** describes what content is currently accessible on a given device.

These responsibilities should not be collapsed into a single vague “cloud sync” feature.

### 4.2 Availability modes

Three broad availability modes were proposed:

1. **Full local:** the original media and relevant metadata are downloaded; supported operations can work offline.
2. **Selective offline:** chosen objects, files, folders, collections, or workspaces are pinned locally while other content remains remote.
3. **Metadata/text-only:** retain notes, properties, relationships, tags, and lightweight previews without necessarily downloading original media.

A further distinction is essential: an object can be discoverable in a local index while its full-resolution original is not available offline. A thumbnail being cached does not mean the original file is local.

Possible future capabilities include on-demand downloads, storage tiers, explicit local/remote/pending/unavailable indicators, and selective retention of previews or compressed media. Dynamic pinning based on usage or a storage budget was floated, but not designed or finalized.

### 4.3 Storage providers and boundaries

Potential storage targets discussed include:

- Local device storage.
- User-operated or self-hosted servers.
- S3-compatible object storage.
- Cloudflare R2 and Backblaze B2.
- Google Drive and OneDrive.
- WebDAV.
- A future Nitrox-hosted storage service.

No provider list or backend architecture was finalized. The product should distinguish a storage provider from the synchronization system: an S3 bucket stores objects, but does not itself define application-level revisions, queues, conflict resolution, or recovery.

The README mentions possible S3, Google Drive, OneDrive, and GitHub options in an early roadmap snapshot. These are historical possibilities, not confirmed commitments. GitHub was discussed as a potential provider for Markdown/document workflows, not as the primary sync mechanism for visual boards with frequent edits and binary assets.

### 4.4 Sync correctness

A plausible initial single-user approach is revision-based synchronization:

- Save edits locally first.
- Queue remote changes when offline.
- Upload when connectivity is available.
- Track revisions and the last-known remote state.
- Detect when remote content changed since the local copy was based on it.
- Preserve recoverable versions and expose conflicts.
- Never silently overwrite newer work.

A CRDT or real-time multiplayer architecture is not an initial requirement established by these conversations. Collaboration can be revisited if it becomes a real product need.

On iOS, continuous background sync should not be assumed. Sync should reliably resume on launch, foreground, and reconnection; background opportunities should be treated as best-effort and tested on actual devices.

### 4.5 Security boundary

Do not embed permanent privileged storage credentials in a client application. Depending on the eventual provider and backend, storage operations may require scoped/short-lived credentials, presigned requests, or a trusted authorization service. This is a security principle, not a completed authentication design.

## 5. Tesseract Whiteboard and Nitrox Canvas

### 5.1 Product boundary

The whiteboard discussion establishes an important distinction:

- **Tesseract Whiteboard** is the usable whiteboard product/component being built as part of Tesseract. It may be developed standalone first so it can become useful before the rest of Tesseract's productivity systems are complete.
- **Nitrox Canvas** is a possible longer-term reusable canvas engine or SDK that may emerge from the work and support multiple Nitrox products.

The user corrected an earlier planning emphasis that made building the reusable engine sound like the primary deliverable. The app is the priority. A generalized engine should not delay a useful whiteboard.

### 5.2 Desired experience

The target is a polished, spatial/infinite canvas for brainstorming, sketching, mind mapping, moodboarding, collecting references, and arranging mixed content. It should support images, text, sticky notes, shapes, arrows/connectors, and freehand marks.

Recurring requirements and priorities:

- Avoid arbitrary item caps as a defining product limitation.
- Useful offline editing and reliable persistence.
- Cross-device access and synchronization.
- Portable, user-owned board data.
- A polished mobile experience.
- Performance that remains usable rather than becoming resource-heavy.
- Avoid silent data loss.
- Collaboration is not an immediate priority.
- Nested boards / boards within boards are an idea, not a finalized initial requirement.

Milanote is a strong spatial UX reference, but the intent is not to clone it feature-for-feature.

### 5.3 Four-layer canvas architecture

A planning model emerged with four distinct layers:

**1. App and product UI**

Owns board navigation, toolbars, menus, import flows, board settings, themes, mobile layouts, and the wider product experience.

**2. Canvas engine / renderer**

Owns canvas mechanics such as rendering, camera and pan/zoom, hit testing, selection, drag/resize/rotation, drawing, shapes, touch gestures, and undo/redo.

**3. Document model and local persistence**

Owns the meaning and durable representation of board content: object types, stable IDs, coordinates, dimensions, styles, ordering, asset references, versioning, migrations, local save/load, and import/export.

**4. Sync and remote storage**

Owns provider integration, upload/download, queues and retries, revision tracking, conflict detection/recovery, and backups or prior versions.

This is a conceptual separation, not a final module tree. The important boundary is that the document model and product should not become inseparable from a specific canvas SDK.

### 5.4 SDK versus custom engine

The recommended direction was hybrid:

- Borrow proven canvas mechanics where practical.
- Own the app UI and experience.
- Own the portable document format.
- Own local persistence and sync/storage boundaries.
- Avoid building a complete custom canvas engine before the app is useful.

A canvas SDK is a toolkit for canvas mechanics, not a finished whiteboard product. Using one does not require surrendering the rest of the architecture.

Options explored:

| Option | Role in the evaluation | Caveat |
|---|---|---|
| Quickdraw | First serious proof-of-concept candidate | Young project; feature claims, API, React Native bridge, performance, and maturity need real testing |
| Excalidraw | Mature open-source baseline | Opinionated hand-drawn visual language; deep UI customization and native iOS path may be mismatches |
| tldraw | Powerful React canvas SDK and extensibility reference | Licensing model may require commercial terms; exact current license must be checked |
| React Flow / Svelte Flow | Node-based editor reference | Graph/node model is not a natural fit for freeform image-heavy moodboards |
| Konva, Fabric.js, PixiJS, Paper.js, perfect-freehand | Lower-level building blocks | Require implementing more of the interaction system; perfect-freehand is specifically ink rendering, not a complete canvas engine |

Quickdraw was suggested as the first serious spike, not selected as the production dependency. Excalidraw was suggested as a maturity baseline, not necessarily the final engine. No renderer choice was finalized.

### 5.5 Portable board document format

A major architectural proposal is a renderer-independent, versioned board format, tentatively called `.tesseract-board`.

It could be an archive containing structured board data (for example JSON), bundled assets, metadata, and a format version. The data should represent meaningful editable objects rather than a flattened screenshot.

Expected capabilities discussed:

- Export a complete editable board.
- Import and reconstruct the board.
- Export a PNG for simple viewing/sharing.
- Optionally expose raw JSON and original assets for portability/debugging.
- Version the schema and support migrations.

Stable object IDs and properties such as position, dimensions, style, and ordering are likely necessary. Groups, richer styling, stroke data, and metadata may also be needed.

No exact JSON schema, archive layout, or file extension contract was finalized. The proposed extension is provisional.

### 5.6 Whiteboard evaluation and proposed build sequence

A time-boxed comparison was recommended instead of endless broad SDK research. Build the same representative board in:

1. Quickdraw.
2. Excalidraw.
3. A deliberately small custom canvas experiment covering image/text rendering, selection, drag/resize, zoom, and save/restore.

Use a realistic board with approximately 15–25 images plus text, sticky notes, shapes, arrows, and freehand marks. Evaluate visual fit, object behavior, customization, touch/mobile quality, persistence, portability, performance on the iPhone 8 Plus/iOS 16, integration effort, licensing, maintenance risk, and renderer replaceability.

The suggested sequence (not a locked roadmap) was:

1. Compare the canvas foundations.
2. Build the web whiteboard product UI.
3. Implement local persistence and a renderer-independent document format.
4. Add editable import/export.
5. Integrate and test the native Expo iOS app on iOS 16 hardware.
6. Add user-managed remote storage and single-user sync with revision/conflict recovery.
7. Test realistic image-heavy workflows.
8. Generalize reusable Nitrox Canvas components only after the product demonstrates what should be shared.

## 6. Cross-platform and iOS requirements

The desired platform scope is broader than a desktop-only app. The public README describes web, desktop (macOS, Windows, Linux), and mobile (iOS and Android) as planned targets. Those are high-level ambitions, not evidence that all platforms are already implemented or that feature parity is guaranteed.

For the whiteboard work, native iOS support for **iOS 16** is a concrete constraint from the planning discussion. Safari-only editing is not an acceptable substitute for the desired native mobile experience.

Expo / React Native with cloud builds such as EAS was considered a plausible path that could avoid requiring the user to own a Mac for every build. Compatibility remains dependent on the chosen Expo SDK, native modules, canvas integration, WebView behavior, build pipeline, and distribution constraints.

The iPhone 8 Plus running iOS 16 is the real older-device test target discussed. Test:
- Pan/zoom and gesture quality.
- Memory use on image-heavy boards.
- Keyboard and text editing.
- Photo/file import.
- App suspension and resume.
- Durable local persistence.
- Offline behavior.
- Sync resumption on launch, foreground, and reconnection.

A WebView bridge may be viable, but must be tested for performance and native-feeling interaction rather than assumed to be adequate.

## 7. Application foundation and implementation workflow

### 7.1 Repository boundaries captured in the implementation thread

The repository is `nitroxhq/tesseract`, with work taking place on the `dev` branch in the source export's snapshot.

The thread recorded these project boundaries:

- `site/` contains the existing landing site and should remain separate from the application.
- `app/` is the new React application.
- `ai-app/` is an older AI prototype/reference, not the source of truth for the new app.
- Avoid disturbing the existing site while developing the app.

The exact current repository tree and branch state must be checked before implementation. The export is a dated snapshot, not a live status report.

### 7.2 Scaffold snapshot and UI foundation

The implementation export recorded a successfully scaffolded React + TypeScript + Vite app, with a production build passing at that time. It used pnpm and Oxlint.

The observed dependency versions in that historical snapshot were:
- React and React DOM: `^19.3.1`
- Vite: `^8.4.5`
- TypeScript: `~7.1.2`
- `@vitejs/plugin-react`
- Oxlint

The recorded build script was `tsc -b && vite build`. These versions and the current file structure must be verified against the actual repository before relying on them.

UI direction discussed:
- Tailwind CSS v4 as the proposed styling foundation.
- shadcn/ui as selectively used, customizable accessible primitives rather than a visual identity to adopt wholesale.
- Phosphor Icons as the user's explicit icon preference; do not substitute Lucide.
- Phosphor weight was not settled. Regular was a possible utility default, with Duotone worth evaluating for more expressive/feature-oriented use.
- Existing site assets using Phosphor Duotone do not force the application to use Duotone everywhere.

The source export described Tailwind setup as a proposed next step at that time, not a confirmed completed change. It also recorded shadcn initialization and Phosphor integration as pending in that thread. These are historical status notes only; inspect the current branch before repeating work.

### 7.3 First workspace shell

The first app shell outline included:

1. Sidebar for primary navigation and workspace destinations.
2. Top bar and tabs for global controls and open views.
3. Main viewport for the selected destination/object.
4. Right contextual panel.
5. Collapsible and eventually resizable regions.
6. Placeholder destinations sufficient to demonstrate navigation.

Suggested implementation order:
- Agree on responsibilities and hierarchy of each region.
- Establish a small set of design tokens.
- Build understandable components such as `AppShell`, `Sidebar`, `TopBar` / tab strip, `MainViewport`, and `ContextPanel`.
- Add placeholder views and basic navigation state.
- Add collapse/expand behavior.
- Evaluate resizing after the static layout is stable; start with CSS grid/flex and CSS custom properties, and add a library only if justified.
- Treat responsive behavior as part of the shell even if desktop is the first target.

This is an outline, not a locked visual specification.

### 7.4 Development philosophy

The implementation thread repeatedly emphasized:
- Build incrementally and validate each layer.
- Explain code and teach the underlying mechanics rather than dumping opaque implementations.
- Avoid premature routing, data models, sync, CRDTs, plugin systems, and packaging.
- Test real interactions in the app instead of designing every screen in Figma first.
- Keep the user in control of product and design decisions.
- Use dependencies when they solve a real problem, not just because they are available.

## 8. Historical interim reference workflow

The reference-management thread also covered an immediate iOS art-reference problem. This should remain distinct from the long-term Tesseract requirements.

### 8.1 Three-device arrangement discussed

| Device | Intended role |
|---|---|
| Nebulon | Eventually hold the canonical/master archive, including older material currently in cloud storage |
| R2-D2 | Working collection and computer-side subset |
| C3PO-III | Curated offline collection on an iPhone 8 Plus running iOS 16 |

The intent was not three identical copies. It was a larger archive with smaller, intentional subsets on devices that need them. The 50–200 image range and a 30–100 image first batch were suggestions, not fixed quotas.

### 8.2 Interim options discussed

- **Photos:** convenient full-screen browsing, but iCloud optimization may leave originals remote.
- **Files → On My iPhone:** genuinely local file copies and clear folder organization, but a more file-oriented browsing experience.
- **Nextcloud:** potentially useful for transfer and storage, but the user's earlier iOS Files-provider experience included unavailable-resource errors. The Nextcloud app's own offline feature is distinct from its Files-provider integration.
- **Immich:** already available in the user's self-hosted environment and suggested as the first existing option to test for an Art References album and downloaded offline subset.

No final decision was made to adopt Immich, Nextcloud, Photos, or Files as the permanent solution. The practical advice was to verify that originals are truly downloaded and test browsing in Airplane Mode before deleting source copies. Actual iPhone free space and iCloud Photos settings were not established in that thread, so mass-deletion advice would require fresh verification.

## 9. Product staging: vision versus first release

The current README contains an older, rough sequence labelled parts 0.1 through 1.1. It mentions cloud-only Markdown, desktop/local files, task extraction, whiteboard, a possible Java backend learning exercise, mobile, content capture, databases, flashcards/graph/calendar/planner, projects/customization, time tracking, and AI.

That README roadmap is a historical high-level snapshot. It should not be treated as a complete current plan or as a strict dependency graph. In particular, the whiteboard thread provides a more developed direction than the README's short part 0.4 description.

The reference-management thread suggested a separate rough staging:
- **Foundation:** object model, properties, tags, relations, notes, tasks, basic databases, and gallery/list/table views.
- **Later near-term:** attachments, previews, browser capture, favorites, boards, and improved search.
- **Later:** self-hosted sync, selective offline, storage providers, OCR, local AI, semantic search, and full canvas.

This was also a recommendation, not an approved roadmap. It should be reconciled with the user's broader milestones and actual implementation priorities during the final megadocument stage.

A sensible synthesis is to keep three levels distinct:
1. **Long-term product vision:** the broad set of capabilities Tesseract may eventually unify.
2. **Product architecture:** shared object, metadata, view, storage, and sync foundations.
3. **Incremental delivery plan:** the smallest useful features and implementation milestones that can be built and validated in sequence.

Do not infer that every capability in the vision must ship in v1.

## 10. Confirmed direction, proposals, and unresolved questions

### 10.1 Strongly established across the source threads

- Tesseract is intended to be a unified, object-based, file-first productivity and creative workspace.
- The same underlying objects should support multiple views without unnecessary duplication.
- Metadata, tags, properties, and relationships are central to organization.
- User data portability and ownership matter.
- Local/offline use is important; local persistence and remote sync are separate responsibilities.
- The app should be built incrementally with understandable implementation.
- The actual product should be prioritized over premature general-purpose infrastructure.
- Tesseract Whiteboard is the immediate whiteboard product direction; Nitrox Canvas is a possible future reusable engine.
- The whiteboard document model should not be unnecessarily coupled to one renderer.
- Native iOS 16 support is a whiteboard planning constraint that needs real-device validation.
- Avoid silent data loss and make availability/sync state understandable.

### 10.2 Proposals and experiments, not finalized decisions

- Exact universal object schema and database.
- Formal ACC/STO/OBJ/VW/SRH capability taxonomy.
- Exact v1 feature boundary and release staging.
- Specific storage provider set or Nitrox-hosted storage model.
- Exact sync protocol, revision format, and conflict UI.
- Dynamic offline pinning or storage-budget algorithms.
- Local versus remote OCR, AI descriptions, and semantic search.
- Quickdraw as the selected canvas SDK.
- Excalidraw as the final fallback.
- Any custom canvas engine implementation.
- Exact `.tesseract-board` archive structure and schema.
- Exact Expo SDK, WebView/native integration, and distribution path.
- Nested boards and collaboration priorities.
- Exact boundaries and packaging for a future Nitrox Canvas SDK.
- Any immediate iOS reference-library choice among Immich, Nextcloud, Photos, or Files.

### 10.3 Questions for the final megadocument / later design work

**Object and data model**
- What is the canonical object identity model?
- How are objects, original files, previews, metadata, and external storage references related?
- How are custom object types and schemas represented and migrated?
- How do relationships and collections differ?

**Views and interaction**
- How are views defined, persisted, filtered, and shared?
- How do edits in a view update the underlying object?
- How should the canvas represent references to existing objects versus embedded/copied assets?

**Storage and sync**
- What is the exact local persistence layer for web, desktop, and native mobile?
- What are the provider adapter contracts?
- How are revisions, conflicts, retries, and recovery represented?
- How do pinning and storage budgets work?
- Which operations remain available in metadata-only mode?

**Whiteboard**
- Which canvas foundation best fits the visual, technical, licensing, and iOS constraints?
- What is the smallest useful whiteboard scope?
- What is the first portable board schema?
- How should board assets reference universal Tesseract objects?
- What must be native on iOS versus potentially rendered in a WebView?

**Product and release planning**
- Which shared foundations must exist before the first useful product workflow?
- Which capabilities belong in the first release versus later?
- How does the whiteboard evolve into the broader object/view model without delaying its standalone usefulness?

## 11. Continuation plan and source-of-truth boundaries

### 11.1 What this consolidation accomplished

- Combined the three source exports into one recent-context synthesis.
- Connected the object/metadata/view model to storage and availability requirements.
- Positioned whiteboard as a demanding view/product within the wider Tesseract direction.
- Preserved the distinction between Tesseract Whiteboard and the possible future Nitrox Canvas engine.
- Separated application UI, canvas mechanics, document data/local persistence, and remote sync/storage.
- Distinguished strong direction from proposals and unresolved design questions.
- Kept interim iOS reference-management troubleshooting separate from product requirements.
- Recorded historical implementation details without claiming they remain current.

### 11.2 What remains for the final internal megadocument

The next consolidation stage should combine this document with:
- Older Tesseract documentation from earlier in the fall semester.
- The current repository `README.md`.
- Any additional authoritative design/implementation records that have not yet been included.

The final megadocument should become the comprehensive internal source of truth for Tesseract's product philosophy, UX, features, architecture, implementation, and decisions. It should describe the current direction and state, not merely concatenate old notes.

During that stage:
1. Reconcile older documents against the more recent conversations.
2. Identify which earlier decisions remain valid, were revised, or were superseded.
3. Verify current repository implementation before documenting it as complete.
4. Separate strategic product direction from operational, code-adjacent implementation documentation.
5. Keep unresolved questions visible instead of silently deciding them.
6. Preserve source provenance where historical context or disagreement matters.
7. Keep the public README as a concise high-/mid-level overview rather than duplicating the internal megadocument.

### 11.3 Documentation ownership

The intended documentation model is:
- **Internal Tesseract megadocument:** comprehensive strategic and architectural source of truth, maintained in the appropriate private Nitrox documentation home.
- **Tesseract repository docs:** current implementation details, setup, contribution guidance, technical references, and documentation that must evolve alongside code.
- **Public README:** approachable project overview, high-level capabilities, status, and links.

This avoids two competing technical specifications. The central document explains why the product and architecture are shaped as they are; the app repository explains how the current implementation works.

---

## Appendix A — Source export map

| Source | Primary coverage | Important caution |
|---|---|---|
| `01-tesseract-midnight-motivation.md` | React/Vite foundation, repository boundaries, first workspace shell, incremental implementation approach | Historical scaffold snapshot; full Milestones 0–5 roadmap was not present in that export |
| `02-chatgpt-readme-visual-references-offline-storage.md` | iOS offline references, product comparisons, universal objects, metadata, views, storage modes, capability taxonomy | Several product claims and architecture proposals were exploratory and require verification |
| `03-chatgpt-readme-whiteboards-canvas-planning.md` | Whiteboard product direction, SDK/custom engine trade-offs, portable board format, sync, native iOS strategy | SDK, schema, storage, and roadmap choices were not finalized |

## Appendix B — Research references requiring revalidation

The whiteboard export retained temporary ChatGPT web reference IDs for Quickdraw and Excalidraw research. Those IDs are not durable citations outside the originating conversation. Recover current source URLs and verify current releases, licensing, platform support, and API behavior before using the research in formal technical decisions.

The reference-management export also included user-supplied Grok and Perplexity research and a product comparison. Treat those as research inputs rather than verified primary-source evidence.

---

*End of consolidated recent-context document. This file is an intermediate synthesis, not the final internal Tesseract megadocument.*
