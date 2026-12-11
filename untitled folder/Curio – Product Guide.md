# Curio – Product Guide

> Reference document for what Curio is, how it works, and how people move through it.
> Status: **design / planning phase**. No production code yet. The stack is not confirmed.
> Last updated: 2026-12-11
>
> Prototypes this describes:
> - `Curio – Prototype.html`: the one place to review everything. **Visitor site** screens live here; its **Studio** screens load the live `Curio Studio/` files
> - `Curio Studio/`: the clickable Studio prototype; start at `index.html` or `home.html`
> - `Curio – Screen Designs.html`: static screen designs
> - `Curio Studio – Design Decisions.md`: detail of the 2026-12-10 Studio decisions (theme, menus, editor, share)

---

## 1. What Curio is

Curio is a **creator publishing platform for structured knowledge**. A creator turns what they know (notes, guides, recipes, itineraries, courses) into well-organised **collections** that anyone can read, save, react to and share from one profile link (`curio.app/@handle`).

- **For creators:** one place to write, organise by topic, publish, and see what readers find useful.
- **For readers:** clean, book-like reading with progress tracking, saving, notes and discussion.
- **One account covers both.** Every creator is also a reader. A reader becomes a creator simply by publishing.

### What makes it different
| | Typical blog / link-in-bio | Curio |
|---|---|---|
| Structure | Flat posts | Industry → Collection → Module → Page |
| Reading | Scroll a post | Guided reading with progress, next/previous, contents |
| Profile | List of links | Templated profile grouped by industry |
| Feedback | Likes | Purpose reactions (Helpful, Insightful, Saved me time, Needs clarity) plus threaded discussion at every level |

---

## 2. Core concepts and content model

```
Creator (@handle)
 └─ Bundle (creator's own)  e.g. Interview Prep; each collection also has a fixed Industry for Explore
     └─ Collection           e.g. Java Mastery
         └─ Module           e.g. Java Fundamentals
             └─ Page         e.g. Operators
```

| Term | Meaning |
|---|---|
| **Creator** | A user who publishes. Has a public profile at `curio.app/@handle`. |
| **Industry** | Curio's fixed list of topic areas (Technology, Fitness, Travel, Food, Education…). Every collection has exactly one. It drives **Explore**, search and recommendations, so creators can't invent new ones. |
| **Bundle** | The creator's own section for grouping collections on **their profile and Home**. New creators start with one bundle per industry they picked at onboarding; they can rename, reorder, hide, delete (when empty) and create bundles (e.g. "Interview Prep"). Moving a collection between bundles never changes its industry or its links. |
| **Collection** | The main unit of publishing: a titled, covered set of modules. It can be saved, followed, shared and discussed. |
| **Module** | A chapter inside a collection. |
| **Page** | The actual content, built from blocks (text, code, image, audio, HTML, SVG and more). |
| **Topic tags** | Optional, up to 5 per collection (e.g. *Java*, *Beginner*). Pages inherit them. Used for search and related content. *(planned)* |
| **Visitor / reader** | Anyone reading. Signed-out visitors can read and subscribe by email. Signed-in readers can also save, take notes, react and comment. |

### Who sets tags (decided)
- **The creator sets the Industry** (required, one, from a fixed Curio list of about 12–15) and **topic tags** (optional) when creating a collection.
- **Readers never tag.** They save in one click, and the item arrives already carrying the creator's industry and topics.
- **Readers organise with their own private lists** (e.g. "Interview prep", "Trip ideas").

### Publish states
`Draft` → `Published` (Public or Unlisted) · `Scheduled` · `Edited` (published, with unpublished changes) · `Partly published` (collection with only some modules live).
A page is only reachable when its module and collection are also published. Share warns about this (see §6.6).

---

## 3. The two sides of the product

| | **Visitor site** (`curio.app`) | **Studio** (creator workspace) |
|---|---|---|
| Who | Everyone | Signed-in creators |
| Purpose | Discover, read, save, discuss | Create, organise, publish, customise, measure |
| Navigation | Top bar: Explore · Collections · Bundles · Search (⌘K) · Notifications · avatar | Left sidebar (collapsible) |

---

## 4. Visitor side: screens and features

| Screen | What it does |
|---|---|
| **Explore (home)** | Discovery feed of collections across industries. Calls to action: Get Curio free, Browse collections. |
| **Explore and search results** | Search collections and pages, filter by industry. |
| **Creator profile (visitor view)** | Cover, avatar, name, headline, bio, location, website, stats, followers, interests, socials, then collections laid out by the creator's chosen template. Actions: Follow, Subscribe, Share. Tabs: Collections · About · Saved (own profile only) · Activity. |
| **Profile (owner view)** | The same profile, plus Edit Profile, + Create Collection, Share Profile. |
| **Collection page** | Title, description, stats (modules, pages, views, reading time). Start reading, Save, Share. Tabs: **Contents** (modules and pages with read ticks and progress) · **Discussion** · **About**. |
| **Reading view** | Distraction-free page with a contents sidebar and module progress (e.g. 3 of 42 pages), next/previous, Mark complete. Side panel: **Your notes** (private), **Save page**, Share. |
| **Reactions and comments** | At the end of every page: Helpful · Insightful · Saved me time · Needs clarity. Reactions are anonymous to other readers; the creator sees counts. Threaded comments sorted Top or Newest; the creator can pin and reply; comments can be held for approval or reported. |
| **Collection discussion** | Browse discussion for the whole collection, a module, or a single page. |
| **Visitor library** | The reader's own space: Continue reading · Saved collections · Saved pages · Notes · Following. (Same content as Studio → Saved.) |
| **Subscribe by email** | No account needed. Choose everything or specific collections, instant or weekly digest. One-click unsubscribe. |
| **Share and link previews** | Share a collection, module or page. Copy link, WhatsApp, LinkedIn, X, Email. Customise the preview title, description and image, or auto-generate it. |
| **Sign up and onboarding** | 1) Choose a handle → 2) Pick industries (each becomes a bundle on the profile) → 3) Choose a profile template → 4) Start your first collection. |

### Save, notes and progress (decided)
- **One verb: "Save".** "Bookmark" is not used anywhere, to avoid confusion with browser bookmarks.
  - On a collection: **Save**. On a page: **Save page**.
- Everything is stored on the **Curio account** (not in the browser), so it works on any device.
- **In-progress reading is tracked automatically.** There's no need to save "where I left off".
- **Notes** are private and attached to a page. They show in the reading side panel when the reader returns, and in Library/Saved → Notes.
  - If the creator edits the page: the note is kept and labelled *"Page changed since your note"*.
  - If the creator deletes it: the note is kept, can't be clicked, and is labelled *"Page removed by creator"*.
  - Whole-page notes only for now. Highlight plus note is a possible later upgrade.

---

## 5. Studio: creator workspace

### 5.1 Navigation (decided)
Left sidebar on every Studio page:
```
curio                         [«]
Home
Engagement
Profile design
Analytics
Saved
Saved
Import
Settings
──────────────
My collections
[Search collections]
[+ New collection]
■ ▾ Java Mastery
    ▾ Java Fundamentals      ● ⋯
        Introduction to Java ● ⋯
        Data Types           ● ⋯
        + Add page
    ▸ OOP                    ● ⋯
    + Add module
■ ▸ System Design
...
```
- **Same sidebar on every Studio screen (decided 2026-12-10):** Import is in the main links, and My collections is the **expandable tree** (collection → module → page) from the start, not a flat list. Arrows expand/collapse; clicking a name opens it in the workspace. Width 260px.
- **Collapsible:** the « button (or Ctrl/Cmd + \\) collapses it to a **56px icon rail**. The » button opens it again. It only opens or closes from these buttons, and the state is remembered across pages.
- **Collapsed rail:** page icons, then one **Collections** icon that opens a pop-out panel with the same My collections design (search, + New collection, list).
- "Library" was renamed to **My collections** so it isn't confused with the reader's saved items.

### 5.2 Home
- Greeting, quick actions (+ New page, + New collection), summary stats (Collections, Pages, Drafts, Views in the last 30 days).
- Tabs, all filterable by industry (All · Technology · Fitness · Travel · Food):
  - **Collections:** grouped by industry, with status (Published / Partly published / Draft).
  - **Pages:** searchable table (Page, Collection, Status, Updated, Views) with status filter (All / Published / Drafts / Unpublished edits).
  - **Drafts:** cards with a progress bar and what's missing (e.g. "Add a short summary"), Continue editing, Publish (when ready), Delete.
- Right column: **Continue reading** (from Saved) · **Continue editing** · **Needs your attention** (pending comments, "Needs clarity" pages, unpublished drafts).

### 5.3 Collection workspace and editor (layout B, decided)
- Opening a collection keeps you **inside the Studio**. Its modules and pages expand **in the sidebar under My collections** (no separate tree column).
- Centre: block editor with a breadcrumb (Industry / Collection / Module / **Page**), save state, **Share**, Preview, **Publish ▾**.
- Right panel tabs: **Insert** (blocks) · **Style** · **Page** · **Publish** (status, Public/Unlisted, schedule, checklist, where it lives, link, history). The Publish panel always matches the open page, and its Publish page / Unpublish button changes the status directly.
- **Block editor:** blocks come from the Insert panel (click or drag), by typing "/", or with Markdown shortcuts (`#`, `-`, `1.`, `[]`, `>`, ```` ``` ````). Blocks: text, headings, lists, to-do, toggle, quote, callout, divider · image, gallery, video, audio, file · code, HTML and SVG (sandboxed preview), embed, equation, diagram · columns, table, tabs, button, contents. Selecting text shows a formatting toolbar; blocks move by dragging the ⋮⋮ handle.
- **⋯ menus** on every collection, module and page row (Add, Rename inline, Duplicate, Move, Share…, Publish/Unpublish, Delete with undo). Publish/Unpublish only appear when they apply. **+ Add module** adds a draft module ready to name.
- **Publish ▾** opens the Publish and share view inside the workspace (sidebar kept; ← Back returns to the editor).
- **Style tab:** font (Sans / Serif / Mono), text size, line spacing, page width, accent color (title bar, links, quotes, callouts, to-dos, buttons), code theme. "Apply to the whole collection" shares one style across its pages.
- **Page tab:** icon, title, cover (gradients or upload), link slug (follows the title until edited), **summary** (160 characters; completes the checklist), topics (up to 5), link preview, toggles for table of contents, reading time, comments and reactions, Move to module, and Duplicate / Export as Markdown / Version history / Delete.
- Alternatives explored and kept only for comparison: `workspace-a.html` (icon rail), `workspace-c.html` (full sidebar + tree), `workspace-d.html` (separate screen + breadcrumb).

### 5.3a Look and feel (decided 2026-12-10)
- **Monochrome:** neutral grey accent (#3F3F46) for buttons, tabs and selection in both themes. Collection colors and status colors (green published, orange draft, red delete) stay in color.
- **Dark theme:** Notion-style charcoal greys (page #191919, surfaces #202020, borders #2F2F2F, text #E6E6E6). Toggle in the top bar or Shift+D; the choice carries across screens.

### 5.4 Create a collection
Title, description, cover, **Industry (required)**, **topic tags (optional, up to 5)** *(fields planned)*, default visibility, comments/reactions defaults.

### 5.5 Engagement
- **Comments inbox:** All · Needs reply · Pending · Reported · Hidden. Reply, Pin, Hide, Delete, Block user, Keep.
- **Reactions:** counts per collection/module/page. "Needs clarity" highlights pages to improve.

### 5.6 Profile design
Layout: **live preview in the centre**, a right panel with three tabs:
- **Profile info:** photo, cover, name, headline, bio, location, website, socials, interests. Updates the preview live.
- **Templates:** Classic grid · Industry sections · Showcase · Minimal list · Magazine · **Industry tabs** (category nav bar, one industry at a time).
- **Customize:**
  - Accent color (5 options) · Card style (Rounded / Square / Flat) · Cover (Photo / Gradient / None)
  - Interests and socials placement: **Side card** or **Under bio**
  - Show on profile toggles: Stats row, Followers, About, Social links, Interests, Collection links
  - **Section order:** drag, or ↑/↓, to reorder industries
- Apply template / View profile.

### 5.7 Analytics
Filters by collection and date range. Views, Reads, New followers, Avg read time (with change). Views over time. Traffic sources (Direct, WhatsApp, LinkedIn, Search, Explore). Top collections with Views, Reads and **Completion %**.

### 5.8 Saved (creator as reader)
Everything the creator saved from **other** creators, without leaving the Studio. It's the same data as the visitor Library.
- **My lists:** ★ All saved · custom lists · + New list. Add or remove items via ⋯ → *Add to list*.
- Tabs: **Collections · Pages · In progress · Following · Notes** (live counts).
- **Industry filter chips** plus **Group by** (None / Industry / Creator) plus search.
- Each item shows its industry tag, creator (@handle) and saved date or progress. Clicking opens it **on that creator's profile**.

### 5.9 Settings
Account (name, email), **Profile URL / handle** (changing it redirects old links), notifications, defaults for new collections (allow comments, reactions, email followers on publish), privacy, export content, delete account. Later: Billing, Custom domain (e.g. `jagadeesh.dev`).

### 5.10 Import
Bring existing content from **Notion or Markdown** in as **drafts**. Nothing is published until the creator says so.

### 5.11 Version history
Every page keeps versions, so a creator can compare, restore, or unpublish. It opens **inside the workspace** (sidebar kept) from the page ⋯ menu, the Page tab, or "View version history" in the Publish panel.
- Version list: Current draft, autosaves and each published version (the live one is tagged).
- **Changes since this version:** word-level comparison with the current draft (removed in red, added in green, with word counts), or **This version only**.
- **Restore this version** replaces the draft only; the current draft is first kept as "Before restoring …". The live page changes only when the creator publishes again.
- **Copy as new page** creates a new draft page in the same module from that version.

---

## 6. Key user flows

### 6.1 New user → first published collection
```
Explore → "Get Curio free" → Sign up (Google / GitHub / email)
→ Onboarding: handle → industries → template → first collection
→ Studio workspace: add modules and pages → Publish → Share link
```

### 6.2 Visitor discovers and reads
```
Shared link / Explore / Search → Creator profile or Collection page
→ Start reading → Reading view (progress tracked)
→ React / Comment / Save page / Take a note → Next page … → Mark complete
```
Signed-out visitors who try to save, comment or take notes are prompted to sign in or create an account.

### 6.3 Save and come back
```
Collection page → Save          (or Reading view → Save page)
→ Library / Studio → Saved   (filter by industry, group, add to a list)
→ Continue reading card on Studio Home → resumes at the next page
```

### 6.4 Creator publishes and shares
```
Studio Home / My collections → open collection (tree in sidebar)
→ edit page → Publish tab checklist → Publish (now / schedule; Public / Unlisted)
→ Share: copy link / WhatsApp / LinkedIn / X with a custom preview card
→ Followers and email subscribers are notified (if enabled)
```

### 6.5 Engagement loop
```
Readers react / comment → Studio Home "Needs your attention"
→ Engagement inbox: approve, reply, pin, hide
→ "Needs clarity" pages → edit → republish (version saved)
→ Analytics: check completion and traffic sources
```

### 6.6 Sharing something that isn't live
The Share button always checks whether visitors can open the link:
- **Draft collection:** offer *Publish collection* or a **private preview link** (valid 7 days, can be turned off).
- **Published page inside a draft module:** warn, and offer *Publish the module too*.
- **Live:** normal share options.

Share opens as a popover from the editor's **Share** button or **Share…** in any ⋯ menu, and picks the right state for the item.

**Preview image (decided 2026-12-10):** set per collection, module and page. Collections default to the auto-generated card; modules and pages default to **"Same as" their parent**. Options: auto-generated card (Gradient / Light / Dark, toggles for creator, category tag, page count or reading time, shorter title), the cover image, or an upload at 1200 × 630 (with size warnings). A live preview shows the link in WhatsApp, LinkedIn and X.

### 6.7 Customise the profile
```
Studio → Profile design → Templates (pick) → Customize (accent, cards, cover,
toggles, section order) → watch the live preview → Apply template → View profile
```

---

## 7. Decisions log

| Date | Decision |
|---|---|
| 2026-12-08 | Design/planning only, no app code. A clickable HTML prototype is allowed for reviewing flows. |
| 2026-12-09 | Saved items from other creators live in a **Saved** page inside the Studio (and at `curio.app/library` for non-creators). Not a link out of the Studio. |
| 2026-12-09 | Studio "Library" renamed to **My collections**. |
| 2026-12-09 | Use **"Save"** only. "Bookmark" removed everywhere. |
| 2026-12-09 | Notes: private, per page, kept when the page changes or is removed, with a label. |
| 2026-12-09 | Collection workspace uses **layout B**: the tree inside the Studio sidebar. |
| 2026-12-09 | Sidebar collapses to an icon rail on every Studio page. Collapsed collections use **one icon plus a pop-out panel** (option 1). |
| 2026-12-09 | Profile design: preview in the centre, Profile info / Templates / Customize tabs on the right. |
| 2026-12-09 | Tags: **the creator sets Industry (required) and topic tags (optional)**. Readers use private **lists** instead of tags. |
| 2026-12-10 | **Dark theme** added (neutral charcoal greys, like Notion). Toggle in the top bar. |
| 2026-12-10 | Brand accent changed from purple #5B3DF5 to **neutral grey #3F3F46**; the design is monochrome. |
| 2026-12-10 | **Import** added to the Studio sidebar; the **collection tree** shows in the sidebar on every Studio screen. |
| 2026-12-10 | ⋯ menus redesigned per level, showing only actions that apply; Delete has undo. |
| 2026-12-10 | Workspace page is a **block editor** (Insert panel, "/" menu, Markdown shortcuts, drag to reorder). |
| 2026-12-10 | **Share** popover with three states (Draft / Needs parent / Live); Publish view opens inside the workspace. |
| 2026-12-10 | Preview images set per level; modules and pages inherit from their parent by default. |
| 2026-12-10 | **Industry and bundle are separate.** Industry is Curio's fixed list, used by Explore; bundles are the creator's own sections on their profile and Home, defaulting to their industries. Set in New collection, changed via ⋯ → Move to bundle, managed in Home → Manage bundles. |
| 2026-12-10 | `Curio Studio/` is the single source for Studio screens; `Curio – Prototype.html` keeps the visitor site and loads Studio screens from it. |
| 2026-12-10 | **No general to-do list or planner app.** Planning features only where they serve publishing or readers (see §10). |
| 2026-12-11 | **AI features proposed** (§10.3): creator writing and structuring help, reader Q&A grounded in the collection, auto quizzes. Creator approves everything AI writes. Rules still to confirm. |
| 2026-12-11 | Visitor site: **Save shows a toast with "Add to list"** instead of leaving the page; **avatar menu** (My profile · Saved · Studio · Settings · Log out); profile template groups by **bundles**; library gets a **My lists** tab. |
| 2026-12-11 | AI entry points: **AI chat** item in the Studio sidebar (full chat screen) and a **✦ button in the bottom-right corner of every page** (page-aware panel for building, editing and reviewing). |

## 8. Open questions

1. Is the industry list **fixed by Curio** (recommended, about 12–15) or extendable by creators?
2. Highlights plus notes, or whole-page notes only?
3. Should the avatar menu (My profile · Saved · Settings · Log out) appear in the Studio as well?
4. Comments: moderation defaults (approve all first-time commenters?).
5. Monetisation: paid collections, tips, subscriptions? (Billing is marked "later".)
6. Custom domains: timeline and pricing.
7. Tech stack (not yet confirmed).
8. Should the Curio logo, the Java Mastery cover and the "Edited" / "Partly published" tags get color back, or stay grey?
9. Does publishing a module also publish its draft pages, or only make the module visible? (The prototype does the second.)

## 9. Not built in the prototype yet
- Industry and topic-tag fields on the New collection form.
- Avatar menu in the **Studio** (the visitor site has it since 2026-12-11).
- Workspace layouts A, C, D are frozen as of 2026-12-09 and carry an "Old comparison layout" banner; they don't get new features.
- Changes made in the prototype (lists, deleted drafts, toggles, page edits) reset on reload; there is no real data.
- Visitor profile screen 14 now groups by **creator bundles** (each section shows its industry). Screens 2 and 12 have a Bundles tab but no bundle sections yet.
- Profile design doesn't have the Manage bundles panel yet (it's on Home).

## 10. Future features (for later implementation)

Decided 2026-12-10: Curio stays a **publishing platform**, not a general productivity app. A general to-do list or personal planner is **out of scope** (Notion, Todoist and calendars already do it, and it blurs what Curio is). Planning features are added only when they serve publishing (creators) or learning (readers).

Suggested order: finish the core (§8, §9) → creator planning → reader features.

### 10.1 For creators: planning that leads to publishing
| Feature | What it is | Why it fits |
|---|---|---|
| **Content planner** | A calendar and board of ideas, drafts and scheduled pages per collection | Creators plan what to publish next; uses the existing Schedule field. |
| **Ideas inbox** | Quick notes ("write about Spring Security") that become a draft page in one click | Captures ideas inside Curio; every idea leads to a page. |
| **Series goals** | e.g. "Java Mastery: 30 of 42 pages done", with progress on Studio Home | Motivation; ties to existing collections. |

### 10.2 For readers: the features that set Curio apart
| Feature | What it is | Why it fits |
|---|---|---|
| **Reader checklists and progress** | Readers tick off pages and steps; "Java Mastery · 12 of 42 done" | Builds on reading progress and the to-do block. |
| **Quizzes and exercises** | Short checks at the end of a module | Turns collections into lightweight courses. |
| **Study planner** | Readers choose a pace ("2 pages a day") and get reminders | The one planner worth building: it brings readers back. |

### 10.3 AI features (proposed 2026-12-11)
AI is used only where it helps creators publish or helps readers learn, the same rule as the rest of §10.

**How creators reach AI (decided 2026-12-11)**
- **AI chat in the Studio sidebar.** A full chat screen like ChatGPT or Claude, with a chat history list. Type **@** to point it at a collection, module or page. Use it to plan new collections, review existing ones, write drafts and make quizzes. Results show as suggestion cards (e.g. "Create as drafts"), never as direct changes.
- **✦ button in the bottom-right corner of every page.** A small AI icon fixed in the bottom-right corner of the workspace opens a side panel that knows the open page. A scope switch covers **This page / Module / Collection**. Quick actions: Review, Improve writing, Add example, Suggest next page, Draft quiz, Suggest title/summary/tags. Review results point to the exact block, with Apply or Dismiss.
- **✦ on each block** (on hover) for small edits: Improve, Shorten, Explain simpler, Add example.

**For creators (Studio)**
| Feature | What it is | Where it lives |
|---|---|---|
| **Outline from a topic** | Creator types a topic and gets suggested modules and page titles as **draft** pages | New collection (§5.4), Ideas inbox |
| **Import → structure** | Pasted notes or a long document get split into modules and pages built from Curio blocks | Import (§5.10) |
| **Writing help** | Improve, Shorten, Add an example, Explain simpler on a selected block | Editor block ⋯ menu and "/" menu (§5.3) |
| **Auto tags and summary** | Suggests industry, up to 5 topic tags, description and SEO text, which the creator confirms | New collection form, Settings |
| **Gap finder** | Uses "Needs clarity" reactions and comments to suggest pages to rewrite | Engagement (§5.5), Analytics (§5.7) |
| **Idea → draft** | Turns a one-line idea into a first draft page | Ideas inbox (§10.1) |

**For readers (visitor side)**
| Feature | What it is |
|---|---|
| **Ask this collection** | Chat that answers only from the collection's content and links the pages it used |
| **Auto quizzes** | End-of-module checks generated from the pages and approved by the creator before going live (powers §10.2 Quizzes) |
| **Page recap / Explain simpler** | A short summary of a page, or a simpler version of a selected paragraph |
| **Smart study plan** | Suggests what to read next from the reader's progress (feeds the §10.2 Study planner) |

**Visitor side in the prototype (2026-12-11):** a ✦ button in the bottom-right corner of the collection page (17), discussion (33), reading page (18) and comments (26) opens **Ask Java Mastery** with three tabs:
- **Ask:** example questions, answers that link to their source pages, and a "this collection doesn't cover that" reply.
- **Recap this page:** a short recap, with an **Explain simpler** button.
- **Quiz me:** 3 questions approved by the creator, with feedback and a score that counts towards reading progress.

**Proposed rules (to confirm)**
1. **The creator stays the author.** AI writes only drafts and suggestions, and nothing is published without the creator's approval.
2. **Grounded answers.** Reader answers come only from the collection and cite its pages. If the answer isn't in the collection, the assistant says so.
3. **Opt-in per collection.** A setting turns AI Q&A, recaps and quizzes on or off for each collection (default to be decided).
4. **Labelled.** AI-suggested text is marked until the creator accepts or edits it. Reader answers say "AI answer from this collection".
5. **Usage limits.** AI costs money per use, so free use is limited and more comes with a paid plan (ties to §8.5).

**In the Studio prototype:** **AI chat** is in every Studio sidebar and top nav and opens `Curio Studio/ai-chat.html`. The editor (`workspace.html`) has the ✦ button in the bottom-right corner. **Earlier standalone mock:** `Curio Studio/ai-features.html`. Click **AI chat** in the sidebar for the chat, or **Operators** for the page with the ✦ button (try *Review this page*). Reader-side mocks (Ask this collection, quiz, AI settings) still need to be redrawn in this layout.

**Suggested order:** auto tags/summary and writing help → outline from a topic and import → structure (faster flow 6.1) → Ask this collection and auto quizzes.

**Open questions:** Is AI Q&A on or off by default for new collections? Can readers on the free plan use Ask this collection? Which AI provider (part of the stack decision, §8.7)?
