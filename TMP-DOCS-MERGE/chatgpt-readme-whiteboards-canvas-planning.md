# Tesseract Whiteboards & Nitrox Canvas — Thread Context Export

> **Source:** ChatGPT conversation focused on Tesseract Whiteboards / Nitrox Canvas planning.
> **Export date:** 2026-12-31
> **Status:** Source export for cross-thread consolidation; not a final product specification.
> **Scope:** This document records the substance of this thread and its decisions, proposals, trade-offs, and open questions. It does not attempt to merge other Tesseract conversations.

## 1. Why this thread exists

The user is planning the whiteboard part of Tesseract and trying to get beyond the limitations of existing whiteboard / infinite-canvas products. The immediate goal is a genuinely usable whiteboard application, not an SDK project for its own sake.

The intended product is **Tesseract Whiteboard**: the whiteboard component of Tesseract, but developed as a standalone app/product first so it can become useful without waiting for the rest of Tesseract's broader productivity systems. It is not intended to be a separate unrelated product.

A longer-term ambition is **Nitrox Canvas**: a reusable canvas engine or SDK that could underpin Tesseract Whiteboard and potentially other Nitrox products. That ambition should inform architecture, but must not become a prerequisite that delays the app.

The user wants a free, polished, synced whiteboard with a strong offline experience, usable on the web and as a native iOS app supporting iOS 16. A browser-only workaround is not the desired iOS outcome.

## 2. Product motivation and reference points

The user has been evaluating whiteboards and canvas tools because current options have meaningful limitations:

- **Milanote** is a strong product/UX reference for spatial organization and moodboard-like work, but its free-tier item limits are frustrating. The desired experience is broadly Milanote-like, not necessarily a feature-for-feature clone.
- **Canva** can feel resource-heavy for this use case.
- **AFFiNE** has been a first-hand reference, but the user has experienced bugs/instability and mobile editing friction.
- **Craft Whiteboards** are not usable in the user's iOS app environment on iOS 16.
- **Obsidian Canvas** is useful as a reference for file-backed canvas documents, but the user does not want vault-sync logistics to become the product's sync model.
- **Miro** has been a reference, but the user has experienced loading/performance issues, including on school hardware.
- **iOS Safari editing** is not an acceptable substitute for a good native mobile experience.

The archive researched in Craft (titled **“Whiteboard / Infinite Canvas”**, updated 2026-11-15) also recorded:
- Canvs.io was deprioritized because continuity/provenance evidence was thin.
- visualOS was interesting as a spatial/local-first UX reference, but was not verified as an embeddable SDK or open-source canvas engine.
- AFFiNE, Miro, Milanote, Obsidian Canvas, and Craft were examined as practical product references, with the limitations above.

These are user experience observations and research notes, not a claim that every product has been comprehensively benchmarked.

### Product direction

The intended experience is an infinite/spatial canvas for brainstorming, sketching, mind mapping, moodboarding, collecting references, and arranging mixed content. The product should support rich content and freeform organization rather than force everything into a rigid diagram/node graph.

The user has emphasized:
- no arbitrary item cap as a core product limitation;
- useful offline editing;
- reliable persistence;
- cross-device access and sync;
- portable, user-owned data;
- a polished mobile experience;
- a product that does not become unusably resource-heavy;
- preserving the user's work and avoiding silent data loss.

Collaboration is not an immediate priority. Nested boards / boards within boards have been considered as a possible feature, but were not finalized as an initial requirement.

## 3. Relationship to Tesseract and Nitrox

Tesseract's broader direction, as visible in the repository README on the `dev` branch at the time of export, describes an object-based, file-first productivity workspace with local/offline data, open formats, and free sync across devices. Its planned whiteboard feature is described as a spatial infinite canvas for brainstorming, sketching, mind maps, moodboards, and freeform thinking. The README also mentions file-saving and possible linked-object support, but labels some of that as tentative.

This thread's whiteboard plan should be consistent with that file-first/data-ownership philosophy. It should not be treated as a replacement for the broader Tesseract product vision or as a complete revision of the README roadmap.

**Important distinction:**
- **Tesseract Whiteboard** = the app/product being built now.
- **Nitrox Canvas** = a possible reusable engine/platform that may emerge from the work later.

The user explicitly corrected earlier planning that made the reusable engine/SDK feel like the primary deliverable. The app is the priority; a reusable engine is a future architectural opportunity.

## 4. Architecture discussed

A useful separation emerged between four layers. This is a planning model, not a final mandated implementation.

### 4.1 App and product UI

Owns the actual user-facing product:
- board library / board navigation;
- toolbars and menus;
- image and file import;
- board settings and themes;
- mobile-specific interactions and layouts;
- product organization and other app-level features.

The user should be able to own and evolve this layer regardless of which canvas library is used.

### 4.2 Canvas engine / renderer

Owns the difficult interactive canvas mechanics:
- rendering and camera/pan/zoom;
- hit testing and selection;
- dragging, resizing, rotation, and transforms;
- drawing, shapes, arrows, and other canvas interactions;
- touch / gesture behavior;
- undo and redo.

A third-party SDK could provide much of this. It does not provide the complete whiteboard product.

### 4.3 Document model and local persistence

Owns the board's meaning and durable data:
- object types and their properties;
- stable object identifiers;
- coordinates, dimensions, ordering, and styles;
- asset references;
- document versioning and migrations;
- local save/load;
- import/export.

A major architectural recommendation from this thread was to keep the **document format independent of the canvas SDK**. This makes it easier to replace or evolve the renderer without making users' documents dependent on a particular library's internal format.

### 4.4 Sync and remote storage

Owns:
- remote storage provider integration;
- upload/download;
- sync queue and retry behavior;
- revision tracking;
- conflict detection and recovery;
- backups / prior versions.

The storage provider and the sync engine are different responsibilities. An S3-compatible bucket is a place to store data; it does not automatically provide application-level synchronization, revision handling, or conflict resolution.

## 5. Canvas SDK vs custom engine

The thread explored whether to build a custom Nitrox Canvas engine or use an existing SDK such as Excalidraw or tldraw.

A key clarification: a **canvas SDK is a reusable toolkit for canvas mechanics**, not a finished app. Choosing an SDK does not mean giving up ownership of the app UI, document model, persistence, or sync architecture.

The recommended direction was a **hybrid**:
- borrow proven canvas mechanics where practical;
- own the product UI and experience;
- own the portable document format;
- own local persistence and the sync/storage boundaries;
- avoid writing a full canvas engine from scratch before the app is useful.

A custom engine remains a possible longer-term Nitrox Canvas direction, but it is not a sensible prerequisite. Canvas mechanics include many interacting details—camera math, hit testing, selection, transforms, undo/redo, pointer/touch behavior, and mobile gestures. AI-assisted implementation can accelerate work, but does not remove the need to test and maintain those systems.

The user prefers building with AI assistance while learning the implementation as the project develops, rather than spending an extended period studying every subsystem before shipping anything. The plan should support that approach with understandable modules, explicit boundaries, and tests rather than opaque generated code.

## 6. SDK and implementation options investigated

These options were discussed as candidates / reference points, not as a final selection.

### 6.1 Quickdraw

Quickdraw (tryquickdraw.com; repository/project referred to as quickdrawjs) surfaced as an interesting first proof-of-concept candidate.

The project's own materials describe:
- MIT licensing;
- React, React Native, and plain JavaScript support;
- pan/zoom, drawing/ink, shapes, arrows, text, sticky notes, images, selection, move/resize/rotate, undo/redo, themes, grids, and PNG export;
- JSON snapshot save/load and diff-based change data that may be useful for sync.

Important caveats:
- The project appeared young (around the 0.1.x stage in the research discussed, with an initial release in August 2026).
- Feature and performance claims are largely from the project/vendor itself and should be verified in a real prototype.
- The React Native integration was described as a WebView component with a typed bridge. This could make Expo integration possible, but WebView performance and interaction quality on older iPhones must be tested rather than assumed.
- Pressure input / palm rejection claims should be verified on actual supported hardware and may not map cleanly to the user's iPhone 8 Plus.

Quickdraw was recommended as the **first serious spike**, not as an already-approved dependency.

### 6.2 Excalidraw

Excalidraw was considered a mature, well-known open-source canvas / whiteboard baseline:
- MIT-licensed;
- useful drawing and canvas mechanics;
- substantial maturity and ecosystem compared with a very new SDK.

Potential mismatches:
- its hand-drawn visual language is opinionated and may not match the desired Milanote-like product;
- deep UI customization may take work;
- it is React-oriented and is not an official drop-in React Native canvas for the desired native iOS app.

It was recommended as a **maturity baseline** for comparison, not necessarily the chosen foundation.

### 6.3 tldraw

tldraw was recognized as a powerful React canvas SDK with extensibility and custom shapes/tools.

The main concern was licensing: the research in this thread indicated that the current SDK licensing model is not simply MIT/open-source for unrestricted production use, and may involve trial/hobby/noncommercial terms or a commercial license. This is a meaningful concern for a FOSS/indie Nitrox project. Exact current terms must be checked directly before any decision.

### 6.4 React Flow / Svelte Flow

These are useful node-based editors and diagramming libraries, but their graph/node interaction model is not a natural match for a freeform image-heavy moodboard / spatial canvas. They were not leading candidates.

### 6.5 Lower-level canvas libraries

Konva, Fabric.js, PixiJS, Paper.js, and perfect-freehand were mentioned as lower-level building blocks rather than complete whiteboard SDKs.

They may be useful if a custom engine is eventually justified, but using them means implementing more of the product's canvas interaction system. perfect-freehand, for example, addresses ink rendering rather than the full set of selection, transforms, camera, touch, persistence, and undo concerns.

### Research references retained from the thread

The following web references were used in the earlier research and may be useful for the documentation thread to revisit:
- Quickdraw official site: `turn464601search0`
- Quickdraw GitHub: `turn464601search3`
- Quickdraw repository README: `turn464601search5`
- Quickdraw releases: `turn464601search9`
- Quickdraw vendor comparison page: `turn464601search7`
- Quickdraw vendor alternatives article: `turn464601search2`
- Quickdraw React Native documentation: `turn464601search11`
- Independent/community summary noting the project's young/experimental status: `turn464601search10`
- Excalidraw / whiteboard ecosystem reference: `turn464601search1`
- Additional discussion of Excalidraw limitations: `turn464601search4`

These are conversation reference IDs, not permanent repository citations. The consolidation thread should recover current URLs and re-check current releases, licensing, and platform support before turning any claims into formal documentation.

## 7. Portable board format

A central recommendation was to define a **renderer-independent, versioned board document format**.

The proposed direction was a portable `.tesseract-board` file, potentially an archive containing:
- structured board/document data (for example JSON);
- embedded or bundled assets such as images;
- metadata and format version information.

The document model should represent meaningful objects, not merely a screenshot. Examples discussed include:
- images;
- text;
- sticky notes;
- shapes;
- arrows / connectors;
- freehand strokes.

Each object should have a stable ID and the data required to reconstruct it, such as position, dimensions, style, and ordering. The eventual schema may need to include groups, richer styling, stroke data, metadata, and other renderer-independent details.

Expected capabilities:
- export a complete editable board;
- import it and reconstruct the board;
- export a PNG for simple viewing/sharing;
- optionally expose raw JSON and original assets for debugging / portability;
- support schema versioning and migrations.

This format was a proposed architecture direction, not a completed schema. No exact JSON schema or final extension/container layout was settled in this thread.

## 8. Local-first storage and user-managed sync

The user wants data ownership and storage control to be consistent with Tesseract's wider file-first philosophy. Sync should not require the user to surrender their board data to a proprietary whiteboard vendor.

Potential remote storage targets discussed:
- S3-compatible object storage;
- Cloudflare R2;
- Backblaze B2;
- user-operated storage / a Nitrox service;
- WebDAV as a possible option.

The exact provider list and product model were not finalized. The user has also explored broader user-managed storage approaches elsewhere in Tesseract, but this thread did not settle the wider Nitrox account/backend design.

### Local-first behavior

The proposed behavior:
1. Edits save locally immediately.
2. The app remains usable offline.
3. A sync queue uploads changes when connectivity is available.
4. Other devices download and apply remote changes.
5. The app retries failed sync work and communicates sync state.

Possible platform storage:
- Web: IndexedDB and local asset storage.
- Native iOS: persistent local database/filesystem, with platform-specific adapters.

The goal is not simply to cache a cloud document. Each device should have a durable local working copy.

### Sync correctness

For an initial single-user system, a simpler revision-based model may be sufficient:
- track document revisions / versions;
- detect when remote state changed since a device last synced;
- preserve recoverable versions;
- handle conflicts explicitly;
- never silently overwrite one device's newer work.

A CRDT or real-time multiplayer architecture was not recommended as an initial requirement. Collaboration can be revisited if it becomes a concrete product need.

Git was not considered the primary sync mechanism for visual boards because binary assets and frequent visual edits make it awkward as the user-facing sync layer.

### Security consideration

Do not embed permanent, privileged bucket credentials in a client app. Depending on the service architecture, use scoped/short-lived credentials, presigned requests, or a trusted backend to authorize storage operations.

This was a security principle, not a final auth/backend design.

## 9. Web and native iOS strategy

The desired mobile target is a **native iOS app supporting iOS 16**, not merely a Safari web app.

Expo / React Native with cloud builds (such as EAS) was considered a plausible route that avoids requiring the user to own or use a Mac for every build step. However, actual compatibility depends on:
- the selected Expo SDK's minimum supported iOS version;
- native module requirements of the canvas SDK;
- the integration method (including whether it uses a WebView);
- build and distribution constraints.

The app must be tested on actual iOS 16 hardware. The user's available test device is an iPhone 8 Plus running iOS 16, so performance and interaction on that older device matter.

Specific risks to test:
- canvas pan/zoom and gesture quality;
- memory use on image-heavy boards;
- keyboard and text editing;
- importing photos/files;
- app suspension/resume;
- reliable local persistence;
- offline behavior;
- sync resumption on launch, foreground, or reconnection.

Background sync on iOS should not be assumed to behave like a continuously running desktop process. The product should sync on app launch/foreground and when connectivity returns, with background opportunities treated as best-effort.

The Quickdraw React Native WebView bridge is a possible route, but its real-world performance and native-feeling interaction must be tested early.

## 10. Recommended evaluation process

Rather than continuing broad SDK research indefinitely, the thread recommended a time-boxed, comparable proof-of-concept evaluation.

Build the same representative board in three approaches:

1. **Quickdraw** — first serious spike.
2. **Excalidraw** — maturity / open-source baseline.
3. **Tiny custom canvas** — deliberately limited experiment covering only basic image/text rendering, selection, drag/resize, zoom, and save/restore.

Use a realistic board with roughly 15–25 images plus text, sticky notes, shapes, arrows, and freehand marks. Evaluate:
- visual fit for the intended product;
- object behavior and customization;
- touch/mobile quality;
- persistence and document portability;
- performance on the iPhone 8 Plus / iOS 16;
- ease of integrating the engine without surrendering app ownership;
- licensing and maintenance risk;
- how difficult it would be to replace the renderer later.

Choose based on actual product experience and engineering fit, not marketing claims, stars, or bundle-size claims alone.

## 11. Proposed build sequence

The sequence below was a recommendation, not a locked roadmap:

1. Choose a canvas foundation after the small proof-of-concept comparison.
2. Build the web version of Tesseract Whiteboard with the actual app UI.
3. Implement local persistence and the renderer-independent board document format.
4. Add complete editable import/export.
5. Integrate and test the native Expo iOS app on iOS 16 hardware.
6. Add user-managed remote storage and single-user sync with revision/conflict recovery.
7. Test against real Milanote-like workflows and image-heavy boards.
8. Extract or generalize reusable Nitrox Canvas pieces only when the implementation has proven what should be shared.

This avoids making a generalized SDK abstraction before there is a working product to learn from.

## 12. Confirmed direction vs open proposals

### Strongly established in this thread

- The immediate product is Tesseract Whiteboard.
- It is part of Tesseract, while being developed standalone first so it can be useful independently of the rest of Tesseract.
- The usable whiteboard app is the priority; Nitrox Canvas as a reusable SDK/engine is a longer-term possibility.
- The desired experience is a free, polished, spatial/infinite canvas with rich mixed content.
- Offline use and cross-device sync are important.
- User-managed storage and data portability matter.
- Native iOS 16 support is a real requirement/constraint, not a Safari-only fallback.
- The canvas/document model should not be unnecessarily coupled to one SDK.
- Avoid building a full custom engine as a prerequisite to delivering the app.
- The user wants to build with AI assistance while understanding and maintaining the resulting code as they go.

### Proposed / not finalized

- Quickdraw as the chosen canvas SDK.
- Excalidraw as the final fallback.
- Any custom canvas engine implementation.
- The exact `.tesseract-board` archive structure and schema.
- Exact remote storage providers and whether a Nitrox-hosted backend is offered.
- Exact sync protocol and conflict UI.
- Whether WebDAV is supported.
- Nested boards and their priority.
- Collaboration / multiplayer.
- Exact Expo SDK, native dependencies, and distribution method.
- The eventual boundary and packaging of Nitrox Canvas as a separate SDK.

## 13. Status and continuation notes

### Completed in this thread

- Clarified the relationship between Tesseract Whiteboard and Nitrox Canvas.
- Corrected the planning emphasis from “build a reusable engine first” to “build a useful whiteboard app first.”
- Established a four-layer architecture for product UI, canvas engine, document/local data, and sync/storage.
- Identified renderer-independent document portability as an important architectural boundary.
- Discussed local-first storage and a simple single-user sync model before multiplayer.
- Shortlisted Quickdraw, Excalidraw, tldraw, graph editors, and lower-level canvas libraries.
- Recommended a small, comparable proof-of-concept evaluation rather than more open-ended research.
- Identified iOS 16 / older-device testing as an early technical risk.

### Still to do

- Revisit the Craft research archive “Whiteboard / Infinite Canvas” for its complete original notes and source links.
- Re-check current Quickdraw maturity, API, release activity, license, and React Native/WebView behavior.
- Verify current Excalidraw and tldraw licensing/platform details from primary sources.
- Build and compare the three proof-of-concept boards.
- Decide the first renderer and define the first usable product scope.
- Specify the document schema and archive format.
- Design the local persistence and user-managed sync model in more detail.
- Validate Expo/iOS 16 compatibility and test on the actual device.
- Decide how this work should relate to the broader Tesseract app and its current repository architecture.

### What the consolidation thread should reconcile

- Compare this export against the other two thread exports and the older fall-semester Tesseract documentation.
- Reconcile this whiteboard-specific direction with the current repository README and the broader Tesseract product architecture.
- Preserve the distinction between current app priorities and future Nitrox Canvas ambitions.
- Treat all SDK choices, schema details, storage providers, and roadmap sequencing as proposals unless another source contains a later explicit decision.
- Do not interpret the current README's older “part 0.4” whiteboard wording as a complete or current implementation plan; it is a high-level roadmap snapshot.

---

*End of thread-specific source export.*
