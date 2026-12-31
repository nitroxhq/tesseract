<p align="center">
<img src="assets/readme/tesseract%20heading%20cropped%20-%205.3.2026%20b.png" alt="Tesseract — Your Productivity Supertool" width="100%">
</p>

<p align="center">
<strong>Unify your entire digital brain into one interface.</strong><br>
An object-based, file-first workspace for notes, tasks, calendar, habits, content capture, time tracking, and knowledge management.
</p>

<p align="center">
<a href="https://tally.so/r/2EOxYM"><img src="https://img.shields.io/badge/Waitlist-Join%20Now-7928CA?style=flat-square&logo=tally" alt="Join Waitlist"></a>
<a href="https://discord.gg/P8pTEhAwD4"><img src="https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord"></a>
<a href="https://github.com/nitroxhq/tesseract"><img src="https://img.shields.io/badge/Status-In%20Active%20Development-A161EA?style=flat-square" alt="Status"></a>
<a href="https://nitroxhq.github.io/"><img src="https://img.shields.io/badge/Built%20By-Nitrox-0B73EE?style=flat-square" alt="Nitrox"></a>
</p>


## overview

**tesseract** is your all-in-one productivity supertool.

designed for students, creatives, and professionals, Tesseract eliminates the fragmentation of modern productivity software by unifying your notes, tasks, calendar, time tracking, flashcards, databases, and whiteboards into a single, cohesive experience.

instead of forcing your thoughts into isolated silos or rigid folder trees, Tesseract is built on an **object-based** and **file-first** architecture:

* **object- and tag-based organization:** connect notes, tasks, projects, and ideas through meaningful relationships rather than rigid folder hierarchies - even though folder organization is an option.
* **file-first architecture:** your data is yours, offline or online. stored locally in open formats with no proprietary vendor lock-in - WITH free sync across devices.
* **zero-friction ai and integrations:** an unobtrusive assistant designed to accelerate learning, organization, and execution without getting in the way OR replacing real human brain usage / critical thinking or creativity.


furthermore, Tesseract support is planned for all major platfroms, including web, desktop, (macOS, Windows, Linux), and mobile (iOS and Android).


## features

### current plan

part 0.1

* cloud-only syncable markdown files in basic markdown editor with sidebar for all files + folders
  * ***cloud sync*** via (mainly?) **s3** or **gdrive/onedrive** or *maybe* **github**
  * pulling, editing, and pushing markdown files to/from the cloud vendor
  * ***markdown editor***
  * ***sidebar*** that displays files and folders from vloud vendor


part 0.2

* ***desktop app*** that makes the files local + offline first (like obsidian)
  * desktop app prob with **tauri** or smth


part 0.3

* TASK EXTRACTION from notes + task ui/ux AND markdown metadata support x formatting??
  * TASK EXTRACTION from notes
  * full task app ui/ux
  * markdown metadata support + formatting (obsidian, capacities, tana)


part 0.4

* file-frist WHITEBOARD EDITOR that *maybe* can use objects like obsidian
  * WHITEBOARD EDITOR that SAVES TO FILES
  * MAYBE linked object support like obsidian and excallidraw???

part 0.4b

* write backend for stuff in java manually to learn how it works as java incetiviatzation???? maybe idk


part 0.5 - MVP part 1???

* mobile app with feature parity AND daily notes
  * expo.dev ios sideloadable build
  * ALL features from desktop
  * daily notes that are HIGHLY RESURFACEABLE with calendar menu
    * (that will be fleshed out into full calendar ux later lol)


part 0.6

* content capture like rd x pinterest??? and refern??? and tagging system flesh out? mb?


part 0.7

* databases as backend for pinterst-style boards and flashcards and normal databases?
  * just workign databses


part 0.8

* flashcards + graph view??? + calendar + planner


part 0.9

* PROJECTS and modes and views and basic ui cusotmization??


part 1.0?

* time tracking like rize + toggl?!?!?
* MVP FR!??!


part 1.1

* ai???


FUTURE idk

* integration to support editing github docs directly - so all documentaiton is BOTH on github and editable in one’s tesseract workspace
* nitrox monetezation thru cloud storage - ill prob just start with buying enterprise-grade pcs and getting enterprise internet plan or smth (like jvscholz ig lol)


### all planned

instead of paying for and context-switching between a dozen subpar tools, Tesseract brings your entire productivity stack into one cohesive, local-first interface.

| Feature | Description | Replaces & Consolidates |
|:---|:---|:---|
| **Object-Based Organization** | connect ideas, notes, and tasks through real relationships with optional folders. | Capacities, Anytype, Roam Research, Logseq, Obsidian |
| **Notes** | Rich text and Markdown editor crafted for structuring thoughts effortlessly. | Notion, Obsidian, Bear, Craft, Apple Notes, Evernote |
| **Todos, Goals & Habits** | Track daily routines, recurring habits, and long-term milestones in one unified view. | Todoist, Things 3, TickTick, Streaks, Habitica |
| **Content Capture** | Universal capture for web clips, inspiration, and articles before they disappear. | Raindrop.io, Cosmos, Fabric, Readwise Reader, Pocket, Pinterest, mymind |
| **Calendar & Planning** | Plan your days, visualize time, and align deadlines directly with tasks and projects. | Sunsama, Akiflow, Morgen, Notion Calendar (Cron), Fantastical, Daybridge, Motion |
| **Time Tracking** | Integrated focus timers and hour monitoring to understand where your time goes. | Toggl Track, Rize, Clockify, Forest, Timely |
| **Whiteboards** | Spatial infinite canvas to brainstorm, sketch, mind map, moodboard, and think out loud. | Miro, Milanote, FigJam, Pinterest, Freeform, Whimsical |
| **Flashcards** | Built-in spaced repetition system (SRS) for retention that sticks. | Anki, Quizlet, RemNote, Brainscape |
| **Databases** | Structured, customizable data views with powerful filtering and zero complexity. | Notion Databases, Airtable, Coda, Baserow |
| **AI Assistant** | Context-aware AI that accelerates output, synthesis, and organization without clutter. | Notion AI, Mem.ai, ChatGPT Plus / Claude subscriptions |


## technical stack

tesseract will use the tech stack most other flagship nitrox tools will use:

* **styling**
  * **shadcn/ui** as base ui framework to customize into the [nitrox](https://nitrox.vercel.app) design system
  * **tailwindcss** to customize base shadcn/ui
* **architecture**
  * **react** as js ui because expo requires it
  * **nextjs** as js framework bc uhh best job-usability + largest community
  * **???** as database - idk man


## installation + usage

info coming soon as i work on it lol

## further info

### tesseract tab manager

a cross-browser companion extension built to eliminate tab overload/ocd and externalize the executive function of tab management.
<!-- *(could replace OneTab, Workona, Toby, and Tabli)*. -->
More information coming soon on the [website](https://tesseract-nitrox.vercel.app/tab-manager).



### links

nitrox is making tech human again. making software (and later hardware) that gives you time rather than steal it.
join our community and get access to beta builds of tesseract using the links below.

* **tesseract waitlist:** [tally.so/r/2EOxYM](https://tally.so/r/2EOxYM)
* **discord:** [discord.gg/P8pTEhAwD4](https://discord.gg/P8pTEhAwD4)
* **more info on nitrox:** [nitroxhq.github.io](https://nitroxhq.github.io/)
* **github:** [github.com/nitroxhq](https://github.com/nitroxhq)


