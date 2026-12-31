# Tesseract thread export — visual references, offline media, and universal object workspace

> Source export of one ChatGPT conversation. This is not the consolidated Tesseract specification or a final product requirements document.
>
> **Primary topic:** art-reference organization and offline access on iOS, and how those needs expose broader Tesseract product requirements.
>
> **Relevant dates in the conversation:** 2026-10-10, 2026-10-25, 2026-10-27, 2026-12-28, and 2026-12-30. The final export request was made 2026-12-31.
>
> **Repository destination:** `nitroxhq/tesseract`, branch `dev`, under `TMP-DOCS-MERGE/`.

## 1. Scope and how this thread developed

This thread began as a practical attempt to establish a reliable offline art-reference collection on an iPhone with limited storage. It developed into a discussion of reference-management applications, then into a broader articulation of Tesseract's intended product model: universal objects, metadata, multiple views, and configurable local/remote availability.

The thread contains two connected but distinct subjects:

1. **Immediate reference/storage problem:** keep a useful selection of art references accessible offline on C3PO-III (an iPhone 8 Plus running iOS 16), while retaining a larger archive on R2-D2 and eventually Nebulon.
2. **Long-term Tesseract direction:** build a cross-platform, object-based workspace that can organize files and other information through common metadata and relationships, present them through different views, and support selective offline access and synchronization.

The second subject explains why the first is difficult to solve with existing apps: most products cover one or two parts of the desired workflow rather than the entire combination.

This export preserves proposals as proposals. It does not convert every brainstormed capability into a confirmed v1 requirement.

## 2. Initial problem: offline art references on iOS

### 2.1 Device and storage arrangement

The intended three-device arrangement discussed was:

| Device | Intended role | Notes |
|---|---|---|
| **Nebulon** | Canonical/master archive | Eventually host the complete reference archive, including older material currently held in cloud storage. Consolidating/migrating all of that was explicitly not an immediate priority. |
| **R2-D2** | Working collection | Hold a useful local subset and serve as a practical computer-side collection. |
| **C3PO-III** | Curated offline collection | Hold a relatively small selection of the most useful references, initially estimated at roughly 50–200 images. iPhone storage is the tightest constraint. |

The desired relationship is not three identical copies. The idea is one larger source collection with smaller, intentional subsets on the devices that need them.

The user wants to be able to draw away from an internet connection and still have art references available. This is an art-specific concern: design references are often used on a laptop or desktop, while drawing can happen on the phone or wherever the user has an opportunity to draw.

### 2.2 Original iOS storage options considered

Three approaches were compared:

- **Apple Photos album:** convenient full-screen image browsing, swiping, zooming, and albums. The concern is that Photos is not a separate file archive, and iCloud Photos with Optimize iPhone Storage may leave originals remote rather than fully downloaded.
- **Files → On My iPhone:** genuinely local files, with folders and filenames, and a cleaner separation from the camera roll. The trade-off is a more file-oriented browsing experience rather than a dedicated visual reference library.
- **Nextcloud:** attractive because it could connect the phone to self-hosted storage. However, the user had experienced unreliable iOS Files-provider behavior, including unavailable-resource errors. The discussion distinguished the Nextcloud app's own offline functionality from the Apple Files integration; they should not be treated as identical.

The initial recommendation was to use a local Photos album for the most convenient browsing, or a local Files folder if separation and file organization mattered more. Nextcloud was considered more appropriate as a transfer/staging layer than as the only offline viewing mechanism until its reliability was tested on the actual device.

### 2.3 Practical interim workflow discussed

A later Perplexity response in the uploaded source proposed:

1. Back up originals independently before mass deletion.
2. Select useful references before deleting less useful items.
3. Export unmodified originals from Photos to a local Files folder if a separate file-level copy is wanted.
4. Keep a curated selection in Photos for fast browsing, ensuring originals are actually local if offline full-resolution access is required.
5. Test in Airplane Mode, including opening, zooming, and swiping through images.
6. Avoid keeping duplicate copies in both Photos and Files by default, because that consumes additional phone storage.
7. Use Nextcloud as a transfer mechanism and verify local copies before deleting source photos.

The suggested folder example was:

```text
On My iPhone/
└── Art Refs/
    ├── Anatomy/
    ├── Poses/
    ├── Environments/
    └── Color-Palettes/
```

The suggested first batch was around 30–100 known-useful references, with the earlier broader estimate being 50–200. These were suggestions, not a finalized quota or mandatory collection size.

**Important unresolved point:** the conversation did not establish whether the user currently uses iCloud Photos, whether Optimize iPhone Storage is enabled, or the exact free-space/storage state on C3PO-III. Those details matter before recommending a specific mass-deletion procedure.

## 3. Reference-management research and products

### 3.1 Research material supplied by the user

The user supplied an exported Grok thread dated 2026-12-28. It summarized common creative-reference workflows as:

- Keep broad top-level folders and avoid deep folder trees.
- Use tags for finer classification and allow one asset to belong to multiple categories without duplicating the file.
- Separate the permanent searchable library from temporary project-specific boards.
- Deduplicate exact and near-duplicate images.
- Maintain a curated offline subset for drawing away from a network.
- Treat the camera roll as temporary capture rather than the permanent archive.

The Grok export listed these tools:

- **Eagle:** mature desktop asset library with folders, tags, previews, browser capture, and color search; limited as a universal mobile solution.
- **PureRef:** lightweight floating reference canvas, not a full searchable library.
- **refern:** desktop reference library plus canvas, indexing existing folders and offering tags and local search/AI capabilities.
- **Hive:** Apple-focused visual reference library with tags, Smart Folders, offline/local library functionality, Share Sheet capture, and canvas features; the supplied research stated iOS 18+ requirements, which makes it unsuitable for C3PO-III on iOS 16.
- **ArtDeck:** Apple-oriented reference boards and study tools.
- **Allusion:** folder-indexing, open-source image library.
- **TagStudio:** open-source file organizer with metadata/tags and Boolean search.
- **BeeRef:** lightweight desktop reference canvas.
- **Milanote:** visual planning and collaborative boards.
- **VizRef/DarkRef:** iPad-oriented reference tools.

The Grok response also recommended a broad-folder/tag system and a distinction between the archive and the working board. These are research observations, not independently verified findings in this export.

The user also supplied a Perplexity conversation dated 2026-10-25/27. It agreed with the idea of a small, truly local iPhone collection and a larger archive elsewhere. It emphasized that files visible in a cloud-backed app are not necessarily downloaded, especially with iCloud Photos optimization or third-party Files providers.

### 3.2 Product comparison discussed in the December 30 conversation

The user observed that refern's landing page had evolved toward a more general workspace with basic notes and whiteboards, but (as understood at the time) did not provide the full database/task/productivity scope envisioned for Tesseract or mobile support.

The user's supplied Google AI Mode summary compared Hive and refern:

| Product | Position described in supplied research | Main limitation relative to user's goals |
|---|---|---|
| Hive | Native Apple visual reference library; local folders, iCloud, tags, Smart Folders, canvas, Share Sheet capture | Apple-only direction and OS requirement; does not replace Tesseract's general object/productivity scope |
| refern | Desktop-first local visual library and canvas; indexes folders; tagging, OCR/AI search, imports | No suitable iPhone app for C3PO-III; not a general productivity workspace |
| Eagle | Desktop digital asset manager | Not a universal cross-platform/offline object workspace |
| PureRef | Floating canvas | Not a permanent searchable metadata library |
| Allusion | Folder-indexing image library | Does not cover mobile, universal objects, and full productivity features |
| TagStudio | File metadata/tagging | Does not provide the full reference canvas/productivity/mobile experience |
| BeeRef | Reference canvas | Not a full library/database |
| Milanote | Visual boards and collaboration | Does not meet the full local-first/self-hosting requirements |
| Raindrop.io | Bookmark/reference collections and views | Primarily web/bookmark organization rather than universal local media and object management |
| Craft | Text-first notes and documents | Does not solve the full media-reference library and selective original-file storage problem |
| Cosmos | Visual inspiration and collections | Does not provide the complete self-hosted object/storage model |
| Immich | Self-hosted photo library and image search | Photo-centric; not a universal database, canvas, or productivity system |
| PhotoPrism | Self-hosted photo management | Photo-centric rather than a universal object workspace |

The December 30 assistant response called refern the closest desktop visual-reference comparison, Hive the closest mobile reference experience (but incompatible with the user's iOS 16 device), Immich the most immediately useful existing self-hosted photo infrastructure, and TagStudio an interesting metadata/file-indexing architecture reference.

**Verification caveat:** the feature table and product claims in the December 30 answer were a high-level comparison, not a complete current audit of each vendor's documentation. Claims about platform support, offline behavior, mobile tags, OCR/AI, and exact feature availability should be rechecked before becoming source-of-truth requirements or public comparisons. In particular, server-side AI/search does not imply that the same search works offline on a phone.

### 3.3 Immich and Nextcloud as interim options

The user already runs Immich on Nebulon. The assistant suggested testing Immich first because the server and photo infrastructure already exist, then Nextcloud's own app-level offline feature second.

Potential Immich interim workflow:

1. Create a dedicated Art References album.
2. Populate it from the existing archive.
3. Download a selected subset to C3PO-III.
4. Test browsing with network access disabled.

Limitations raised:
- Server-side semantic/CLIP search, OCR, and object recognition should not be assumed to work offline on the iPhone.
- Mobile tag management was described as limited in the cited feature matrix.
- A downloaded image collection is not the same as a full offline searchable Tesseract-like database.

Potential Nextcloud workflow:
- Use the Nextcloud app's own offline feature, rather than relying solely on the Apple Files provider.
- Test actual downloads and airplane-mode access on the installed app/iOS version.
- Treat it as file delivery/storage rather than a rich reference manager.

No final decision was made to adopt either tool. The immediate recommendation was to test Immich first, not to migrate the entire archive or build a replacement app.

## 4. Broader Tesseract product direction surfaced by this problem

### 4.1 The central observation

The user does not primarily want a dedicated art-reference application. They want the reference-management capabilities to emerge from Tesseract's general object/database system.

The intended result is that a reference image is an object with metadata and relationships, not a special asset that must be imported into separate tools for different uses.

The same object could appear in:
- A permanent reference library.
- A Pinterest-style collection or board.
- A project-specific canvas.
- A gallery filtered by tags or properties.
- A table/database view.
- A search result.
- A related project or note.

The object should not be duplicated just because it appears in multiple views.

### 4.2 Four conceptual layers proposed

The assistant proposed describing the desired system as four connected layers:

1. **Universal object storage:** images, PDFs, links, videos, documents, text, and other objects; preserve original files where appropriate.
2. **Metadata and relationships:** tags, properties, object types, collections, favorites, relationships, OCR, AI descriptions, and searchable metadata.
3. **Views and workspaces:** gallery, waterfall/masonry, list, table, infinite canvas, Pinterest-style boards, calendar, kanban, and other presentations of the same objects.
4. **Availability and synchronization:** web, desktop, mobile, browser access, local storage, remote storage, selective offline availability, synchronization, and conflict handling.

This is a conceptual model proposed in the conversation, not a finalized technical architecture.

### 4.3 Product references and what to learn from them

| Product | Reference value for Tesseract | Limitation relative to the proposed direction |
|---|---|---|
| Notion | Database UX, properties, relations, filters, multiple views | Cloud-centric; weak fit for local-first original media and selective offline files |
| Craft | Text-first workspace, polished documents, local/text-centric workflows | Not a complete media asset library and universal file-storage system |
| MEGA | Selective offline folders/files and cloud-to-device storage behavior | Storage-first; lacks rich object metadata and reference organization |
| refern | Visual reference library, folder indexing, tags, canvas, local search | Desktop visual-reference scope, not general-purpose productivity/mobile |
| Immich | Self-hosted photo infrastructure, mobile gallery, image search | Photo-centric; not a universal object database or board system |
| TagStudio | Non-destructive file indexing, hierarchical tags, metadata | No complete cross-platform workspace, mobile, or canvas |
| Raindrop.io | Bookmark collections, tagging, visual/waterfall browsing | Bookmark-centric rather than general-purpose media/object management |
| Cosmos | Visual discovery and inspiration collections | Not the full local-first/self-hosted universal storage model |
| PureRef | Fast spatial reference board | Not a permanent searchable object library |

The user specifically values Notion's database UX, Craft's ability to work with text without retaining every original file, and MEGA's selective offline file behavior. Those three examples expose separate requirements that should not be conflated.

## 5. Proposed Nitrox core product principles and capability taxonomy

The December 30 response drafted a possible internal methodology titled **“Nitrox — Core Product Principles & Capabilities.”** This was suggested as a reusable product-principles document for Nitrox, potentially relevant to Tesseract and future products. It was not formally adopted as an organization-wide standard.

The following requirements were proposed, not all confirmed for v1.

### A. Universal access

| ID | Proposed capability | Description |
|---|---|---|
| ACC-01 | Cross-platform | Web, desktop, mobile, and browser integration |
| ACC-02 | Consistent experience | Same underlying data/capabilities across platforms, adapted to each interface |
| ACC-03 | Browser access | Access workspace without installing a native app |
| ACC-04 | Device independence | No mandatory dependence on one manufacturer's ecosystem |
| ACC-05 | Self-hosting | Users can run their own backend and storage infrastructure |

### B. Storage and availability

| ID | Proposed capability | Description |
|---|---|---|
| STO-01 | Local-first | Core operations should work without internet |
| STO-02 | Selective offline | Pin individual files, folders, collections, or workspaces |
| STO-03 | Automatic synchronization | Changes propagate between authorized devices |
| STO-04 | On-demand downloads | Remote files do not consume local storage until requested |
| STO-05 | Storage tiers | Local device, remote server, cloud storage, external drives |
| STO-06 | Text-only mode | Store/sync text and metadata without retaining original media |
| STO-07 | Selective media | Keep thumbnails, previews, or compressed versions without necessarily downloading originals |
| STO-08 | Sync visibility | Show local, remote, pending, or unavailable status |
| STO-09 | Conflict management | Resolve concurrent edits without silently losing changes |
| STO-10 | Portable data | Export files, metadata, and relationships |

Three distinct availability modes were explicitly highlighted:

1. **Full local:** original media and metadata downloaded; supported operations work offline.
2. **Selectively available:** selected objects pinned locally while the rest remains remote.
3. **Metadata/text-only:** retain notes, properties, relationships, tags, and lightweight previews without necessarily retaining original files.

A further distinction was made between an object being discoverable in a local index and its full-resolution original being available offline. These are separate states.

### C. Universal object system

| ID | Proposed capability | Description |
|---|---|---|
| OBJ-01 | Unified objects | Notes, tasks, events, references, files, and other entities share a common foundation |
| OBJ-02 | Extensible schemas | Object types have their own properties and fields |
| OBJ-03 | Relationships | Objects can reference and relate to other objects |
| OBJ-04 | Universal tags | Tags can apply across object types |
| OBJ-05 | Hierarchical tags | Nested categories, aliases, reusable taxonomies |
| OBJ-06 | Multiple collections | One object can appear in multiple collections without duplicating the underlying file |
| OBJ-07 | Custom properties | User-defined fields such as dates, statuses, ratings, and relations |
| OBJ-08 | Source attribution | Preserve original URLs, creators, and import sources |

### D. Universal views

| ID | Proposed capability | Description |
|---|---|---|
| VW-01 | Gallery | Image/media-focused grids |
| VW-02 | Waterfall | Masonry-style visual browsing |
| VW-03 | List | Compact item browsing |
| VW-04 | Table | Notion-style property/database interface |
| VW-05 | Canvas | Infinite spatial arrangement of objects |
| VW-06 | Kanban | Status-based task and collection views |
| VW-07 | Calendar | Time-oriented event and task views |
| VW-08 | Filters | Dynamic filtering using properties and tags |
| VW-09 | Saved views | Persist custom combinations of filters and layouts |

The defining idea: views operate on the same underlying objects rather than making separate copies.

### E. Search and intelligence

| ID | Proposed capability | Description |
|---|---|---|
| SRH-01 | Full-text search | Search notes, descriptions, and indexed documents |
| SRH-02 | Metadata search | Search properties, tags, filenames, and relationships |
| SRH-03 | OCR | Find text embedded in images and documents |
| SRH-04 | Object recognition | Find images by depicted subjects and objects |
| SRH-05 | Semantic search | Search by meaning rather than exact keywords |
| SRH-06 | Offline search | Search locally available content without a server connection |
| SRH-07 | Local processing | Allow AI/OCR processing on-device or on self-hosted infrastructure |
| SRH-08 | Manual control | Users can review, correct, and remove generated metadata |

Important distinction: offline search should work over the local index even if the original image is remote. The interface should distinguish between finding an object and opening its full-resolution original.

### F. Extensibility and integrations

Proposed capabilities:
- APIs and MCP support.
- Browser extensions and share-sheet capture.
- Import/export from existing applications.
- External storage providers.
- Plugin architecture.
- Automation and scripting.
- Open, documented data formats.

A product principle was also proposed: **AI should be optional infrastructure, not a prerequisite for using the product.** Manual organization should remain fully usable; local models and external AI services should enhance the system without becoming mandatory.

## 6. Conceptual architecture example

The assistant suggested separating the object database from media storage:

```text
Tesseract
│
├── Object Database
│   ├── Notes
│   ├── Tasks
│   ├── References
│   ├── Events
│   └── Custom Objects
│
├── Metadata
│   ├── Tags
│   ├── Properties
│   ├── Relationships
│   ├── OCR
│   └── AI-generated metadata
│
├── View Engine
│   ├── Gallery
│   ├── Waterfall
│   ├── List / Table
│   ├── Kanban
│   └── Canvas
│
├── Storage Engine
│   ├── Local device
│   ├── Self-hosted server
│   ├── Cloud providers
│   └── External storage
│
└── Availability / Sync Engine
    ├── Full local
    ├── Selective offline
    ├── On-demand
    └── Text / metadata only
```

An illustrative reference object was also used:

```json
{
  "type": "reference",
  "title": "Dramatic lighting study",
  "tags": ["lighting", "portrait", "warm"],
  "favorite": true,
  "source": "https://example.com",
  "media": {
    "storage": "nebulon",
    "availability": "pinned",
    "thumbnail": "local"
  },
  "metadata": {
    "ocr": [],
    "description": "Portrait with dramatic side lighting"
  }
}
```

This JSON was illustrative only. It is not a confirmed Tesseract schema. Fields such as `storage`, `availability`, and `thumbnail` would need to be reconciled with the actual storage/sync design.

The intended behavior: the same reference object can appear in the permanent library, a Pinterest-style board, a project canvas, a filtered gallery, and general search without duplicating the underlying object.

## 7. Suggested release staging discussed

The assistant explicitly warned that the full capability list is a product vision, not a sensible first-release checklist. It proposed this rough staging:

| Stage | Suggested priorities |
|---|---|
| v1 foundation | Objects, properties, tags, relations, notes, tasks, basic databases, gallery/list/table views |
| v1.x | File attachments, media previews, browser capture, favorites, boards, improved search |
| Later | Self-hosted sync, selective offline, storage providers, OCR, local AI, semantic search, full canvas |

The proposed ordering was to prioritize the object model and storage abstraction before sophisticated AI features, to avoid creating an impressive image-search engine that does not integrate cleanly with the rest of Tesseract.

This staging was a recommendation in the conversation, not a committed roadmap or replacement for the repository's existing version plan.

## 8. Emotional/workflow context relevant to product philosophy

The user described an OCD-related fear around being offline without art references, connected to a broader fear of not having enough tasks, activities, or opportunities available and not using available opportunities as well as possible.

The assistant distinguished:
- the practical need for offline access to useful references; and
- the broader pressure to preserve every possible option and make maximal use of it.

The technical system should solve the practical access problem without requiring an exhaustive archive or perfect completeness. The conversation did not attempt to diagnose or resolve the broader OCD concern.

The user also described anxiety about using AI as a tutor/research assistant too much, potentially reducing Hack Club/Hackatime-recognized coding hours or creating further pressure to compensate by increasing tracked hours. They wanted to balance building Tesseract, getting meaningful Hack Club hours, learning Blender for a TSA-related task with Rohan, and other urgent school-break tasks.

This context was explicitly described as connected to the product-planning discussion but the user asked to keep the current thread focused on reference management and Tesseract. The assistant's response included the reminder that research/product thinking can be useful development work even when a particular tracker does not count it. This is contextual background, not a Tesseract feature requirement.

## 9. Confirmed points, proposals, and unresolved questions

### 9.1 Strongly established direction in this thread

- The user wants reference management to be part of Tesseract's general object/database system, rather than a disconnected standalone reference app.
- The same underlying objects should support multiple views, including gallery, waterfall, list/table, and Pinterest-style boards/canvases.
- The system should support robust tags/metadata and favorites.
- Cross-platform access and selective offline availability are central goals.
- The user wants self-hosting to be an option.
- Original media storage and text/metadata-only storage should be distinguishable.
- Offline access and offline search are separate requirements.
- Existing products provide useful partial references but none discussed was identified as a complete match.

### 9.2 Proposals that were not finalized

- Use Immich as the immediate iPhone offline reference solution.
- Use Nextcloud as a staging/transfer layer.
- Use Photos or Files for the interim local iPhone collection.
- A particular 50–200-image target or 30–100-image first batch.
- The ACC/STO/OBJ/VW/SRH requirement IDs as a formal Nitrox standard.
- The exact four-layer architecture.
- The proposed v1/v1.x/later staging.
- The illustrative JSON object schema.
- Any specific database, sync protocol, media-storage backend, or local AI implementation.

### 9.3 Unresolved technical/product questions

- How should Tesseract represent the distinction between object metadata, media blobs, thumbnails, and external storage references?
- What does selective offline mean at the object, file, folder, collection, and workspace levels?
- How should pinning, eviction, storage budgets, and automatic selection work? The user floated an idea of dynamically retaining the most-used or recently-used references under a storage budget (for example, around 200 MB), but this was not designed or finalized.
- How should favorites/stars/bookmarks interact with selective offline status? A favorite may be a candidate for offline pinning, but the two concepts should not automatically be identical.
- Which metadata/search capabilities can work offline, and which require server-side processing?
- Can OCR and object detection be run locally, remotely on Nebulon, or both?
- How should generated AI metadata be reviewed and corrected?
- What should sync conflict resolution look like for object metadata and media files?
- How should external storage providers (S3, Google Drive, OneDrive, etc.) fit into the storage abstraction?
- How should browser capture and iOS Share Sheet capture create objects without forcing media duplication?
- How should Tesseract support text-only/metadata-only storage without breaking links to remote originals?
- Which features belong in v1 versus later releases?
- What current app/version behavior does C3PO-III's iOS 16 environment actually support?

## 10. Status and continuation

### Completed in this thread

- Identified the three-device archive/working/offline arrangement.
- Compared Photos, local Files, and Nextcloud as interim iOS storage options.
- Reviewed user-supplied Grok and Perplexity research about creative-reference workflows.
- Discussed refern, Hive, Eagle, PureRef, Allusion, TagStudio, BeeRef, ArtDeck, Immich, PhotoPrism, Notion, Craft, Raindrop, Cosmos, Obsidian, Milanote, and MEGA as partial references.
- Identified Immich as the first existing self-hosted option worth testing for immediate offline image access, without committing to it.
- Articulated a proposed universal object/view/storage/availability model for Tesseract.
- Drafted a proposed Nitrox capability taxonomy covering access, storage, objects, views, search/intelligence, and integrations.
- Suggested rough feature staging while explicitly distinguishing the product vision from a v1 checklist.

### Still to do

- Test Immich downloads and offline browsing on C3PO-III, or test Nextcloud's own offline functionality.
- Establish the actual iPhone storage constraints and current iCloud Photos settings before any mass deletion.
- Verify the current feature claims for candidate products before relying on the comparison.
- Reconcile the proposed universal object and storage architecture with Tesseract's existing repository design and technical decisions.
- Decide which capability principles should become formal Nitrox-wide principles versus Tesseract-specific requirements.
- Reconcile the proposed release staging with the current README and other Tesseract planning threads.

### What the documentation thread should recover or reconcile

1. Treat this export as the source for the **visual-reference, media-object, selective-offline, and storage-availability** discussion.
2. Compare the proposed object/view/storage architecture with the other two thread exports; do not assume this thread's proposals override decisions elsewhere.
3. Preserve the distinction between the general product vision and the immediate v1 implementation scope.
4. Reconcile the proposed capability taxonomy with existing Tesseract terminology and architecture.
5. Keep the interim iOS/Immich/Nextcloud troubleshooting separate from long-term product requirements.
6. Preserve unresolved questions and contradictory/uncertain product claims rather than silently converting them into facts.

---

**End of thread export.**
