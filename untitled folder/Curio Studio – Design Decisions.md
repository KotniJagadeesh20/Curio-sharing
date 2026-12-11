# Curio Studio design decisions

2026-12-10

## Summary

The Curio Studio prototype now has a dark theme, a grey accent, the collection tree on every screen and a working editor and publish flow in Workspace. These were review decisions made on 10 Dec 2026. Everything is still a clickable HTML prototype in the `Curio Studio` folder, not app code: the stack is not confirmed yet.

## Visual: dark theme and grey accent

Curio is monochrome: a neutral grey accent in both themes, with a Notion-style charcoal dark theme. Collection colors and status colors stay in color.

| Token | Light | Dark |
| --- | --- | --- |
| Page background | #FAFAFF | #191919 |
| Cards, sidebar, panels | #FFFFFF | #202020 |
| Borders | #E6E4F5 | #2F2F2F |
| Main text | #14122B | #E6E6E6 |
| Secondary text | #5E5B7A | #9B9B9B |
| Accent (primary buttons, active tabs) | #3F3F46 | #3F3F46 |
| Accent text and hover | #27272A | #EDEDED |
| Selected row tint | #F1F1F3 | #2C2C2C |

- The accent went purple #5B3DF5, then indigo #3E63DD, then grey. The purple read as neon on dark backgrounds.
- A **Dark / Light** switch sits in the top bar of every Studio screen (Shift+D). The choice carries across screens.
- Status colors are unchanged: green #12B886 for published, orange #F5A623 for draft, red #C0392B for delete.

## Navigation

The Studio sidebar is the same on every screen: main links, then **My collections** as an expandable tree of collections, modules and pages.

- **Sidebar links:** Home, Engagement, Profile design, Analytics, Saved, Import, Settings. Import was missing before.
- **Collection tree everywhere:** the tree that used to appear only in Workspace (layout B) shows from the start on all screens. Arrows expand and collapse; clicking a name opens it in Workspace.
- **Sidebar width:** 260px on every screen, so page names fit on one line.
- **Workspace layout:** B (tree inside the sidebar) is the chosen layout. A, C and D stay only as comparison screens.

## Workspace

Workspace is where creators build, edit and publish, without leaving the sidebar.

### The ⋯ menus

Each level has its own menu, and it only offers actions that make sense for the item's current state.

| Level | Actions |
| --- | --- |
| Collection | Add module, Rename, Change cover and icon, Move to bundle, Duplicate, Share, Publish or Unpublish, Delete |
| Module | Add page (N), Add page from template, Rename (F2), Duplicate (D), Move to collection, Share, Publish or Unpublish, Delete |
| Page | Open in editor, Rename, Duplicate, Move to module, Share, Version history, Publish or Unpublish, Delete |

- Publish shows only when there are drafts, with a count ("1 draft will go live"). Unpublish shows only when something is live.
- Publish, Unpublish and Delete ask for confirmation. Delete says how many pages go with it and can be undone with ⌘Z.
- Duplicates start as drafts. Rename happens inline in the tree.

### Block editor

Pages are made of blocks, added from the **Insert** panel, by typing "/", or with Markdown shortcuts (`#`, `-`, `1.`, `[]`, `>`, ```` ``` ````).

- **Text:** text, three heading sizes, bulleted, numbered and to-do lists, toggle, quote, callout, divider.
- **Media:** image, gallery, video (including YouTube), audio, file or PDF.
- **Code and embeds:** code block with language and Copy, HTML and SVG with a sandboxed preview, embed link, equation, diagram.
- **Layout:** columns, table, tabs, button, contents (built from the page's headings).
- Selecting text shows a toolbar: Turn into, bold, italic, underline, strikethrough, code, link, highlight.
- Blocks are moved by dragging the ⋮⋮ handle; its menu also has Duplicate, Move up, Move down and Delete.

### Status and modules

- The status tag and the Publish panel always match the open page: Draft, Published, or "Published · module is a draft".
- **Publish page / Unpublish** in the Publish panel changes the page's status directly.
- **+ Add module** adds a draft module with its own "+ Add page" row, ready to name.

## Publish and share

Share always checks whether visitors can actually open the link before handing it out. It opens from the **Share** button in the editor or **Share…** in any ⋯ menu.

| State | When | Main action | Other action |
| --- | --- | --- | --- |
| Draft | The item itself is not published | Publish it, then show the link | Private preview link, valid 7 days |
| Needs parent | The page is live but its module is a draft | Publish the module too (its draft pages stay drafts) | Share anyway, visitors see "not found" |
| Live | Everything above it is published | Copy the link | WhatsApp, LinkedIn, X, Email |

### Publish view

**Publish ▾** in the editor opens the Publish and share view inside Workspace, keeping the sidebar. **← Back** returns to the editor as it was.

### Preview image

The image people see when a link is pasted can be set separately for a collection, a module and a page.

- **Collection** defaults to the auto-generated card: title, category and creator on a gradient.
- **Modules and pages** default to "Same as" their parent, so one setting covers a whole collection.
- Other choices: the collection cover with no text, or an uploaded image at 1200 × 630. Smaller or differently shaped uploads get a warning.
- The auto-generated card has Gradient, Light and Dark styles, plus switches for creator, category tag and page count (reading time on pages). The title on the card can be shortened.
- A live preview shows the link as it would look in WhatsApp, LinkedIn and X.

## Open questions and next steps

- [ ] Should the Curio logo, the Java Mastery cover and the "Edited" and "Partly published" tags get color back, or stay grey?
- [ ] Does publishing a module also publish its draft pages, or only make the module visible? The prototype does the second.
- [ ] Make the Style and Page tabs in Workspace work (page slug, summary, topics, comments on or off).
- [ ] Open Version history inside Workspace, and make Restore change the page.
- [ ] Add sample modules and pages to the collections other than Java Mastery.
- [ ] Bring `Curio – Prototype.html` up to date, or retire it in favour of the Curio Studio screens.
- [ ] Archive workspace layouts A, C and D, which no longer match B.

## Future features (for later implementation)

Curio stays a publishing platform. A general to-do list or personal planner is out of scope; planning is added only where it serves publishing or readers. Order: finish the core above, then creator planning, then reader features. Full detail is in `Curio – Product Guide.md` §10.

| For | Feature | What it is |
| --- | --- | --- |
| Creators | Content planner | Calendar and board of ideas, drafts and scheduled pages per collection |
| Creators | Ideas inbox | Quick notes that become a draft page in one click |
| Creators | Series goals | Progress toward a collection's target page count, shown on Studio Home |
| Readers | Checklists and progress | Readers tick off pages and steps and see how far they are |
| Readers | Quizzes and exercises | Short checks at the end of a module |
| Readers | Study planner | Readers pick a pace and get reminders to come back |
