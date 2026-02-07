# Claude Code Prompt: Interactive UXR Playbook Site

## Project Overview

Build a single-page interactive web application that presents a UXR (User Experience Research) playbook as a reading and annotation tool. The content is a detailed research playbook for a B2B fintech startup in the senior care space. The app must allow the user to read by section, highlight text, leave notes on highlights, and manage a personal task list tied to the content.

## Content Source

The full playbook content is provided in `content/playbook.md`. Parse this file at build time and render each `## Section` as a navigable section. Preserve all subsections (`###`), lists, tables, and block quotes exactly as authored. Do not truncate, summarize, or omit any content.

## Tech Stack

- **Framework:** Next.js 14+ (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS v4
- **State:** React state (useState/useReducer). Persist highlights, notes, and tasks to localStorage so they survive page refresh.
- **No backend.** Everything runs client-side.
- **No external dependencies** beyond Next.js, React, and Tailwind unless explicitly listed below.
- **Allowed additions:** `framer-motion` for transitions, `lucide-react` for icons.

## Design Requirements

### Visual Direction

- Dark mode by default with a deep navy/slate palette (slate-900 base, slate-800 cards, slate-700 borders).
- Accent color: indigo-500 for interactive elements, highlights, and active states.
- Highlight color: yellow-200 at 15% opacity for highlighted text passages.
- Typography: Use the system font stack. Body text at 15px/1.75 line-height for comfortable long-form reading. Section titles at 22px bold. Subsection titles at 17px semibold. All text slate-200 for body, white for headings, slate-400 for secondary/meta text.
- Maximum content width of 680px centered in the reading area. No content should feel cramped or stretch edge-to-edge.
- Generous whitespace between blocks (24px between paragraphs, 40px between subsections).
- Tables should be styled with alternating row backgrounds, rounded corners, and subtle borders. No default browser table styling.
- Subtle transitions on all interactive elements (150ms ease).
- No emojis in the UI chrome. Clean and professional.

### Layout (Desktop)

```
┌─────────────────────────────────────────────────────┐
│  [Sidebar 280px]  │  [Main Content Area]            │
│                   │                                  │
│  Brand header     │  Section title + breadcrumb      │
│  Section nav      │  Content (scrollable)            │
│  ───────────────  │                                  │
│  Highlights btn   │  ──────────────────              │
│  Tasks btn        │  Prev / Page N of M / Next       │
└─────────────────────────────────────────────────────┘
```

- **Sidebar (280px fixed):**
  - Top: Brand block with "Sunbound" label (indigo-500, uppercase, 11px, letter-spacing 1.2px), playbook title below in white 16px bold, date subtitle in slate-400.
  - Middle: Scrollable section list. Each item shows section number (indigo-500, monospace) and title. Active section has a 3px left indigo border and white text on slate-700 background. Inactive items are slate-400 and lighten on hover.
  - Bottom: Two buttons side by side for "Highlights (N)" and "Tasks (N)". Active panel gets indigo-500 background. Tasks button shows a red badge with pending count when > 0.

- **Main area:**
  - Top bar (56px): Current section title (20px bold white) on the left. On the right, a subtle indicator showing highlight count for the current section. Below the title, a hint line in slate-400: "Select text to highlight, add notes, or create tasks".
  - Content area: Scrollable, scroll resets to top on section change. Content rendered from markdown with proper semantic HTML (h2, h3, p, ul, ol, table, blockquote).
  - Bottom bar (48px): Previous / "N of M" / Next navigation. Previous and Next are slate-700 buttons with slate-400 text. Disabled state at 30% opacity.

### Layout (Mobile, below 768px)

- Sidebar collapses to a slide-out drawer triggered by a hamburger icon at top-left.
- Bottom bar becomes sticky.
- Highlight popup becomes a bottom sheet instead of a floating popover.

## Core Features

### 1. Section Navigation

- Clicking a sidebar item loads that section's content and scrolls the content area to top.
- Previous/Next buttons cycle through sections sequentially.
- Active section is visually indicated in sidebar at all times.
- Navigating to Highlights or Tasks panels deselects the active section visually.

### 2. Text Highlighting

- User selects text within the content area.
- On mouseup (desktop) or touchend (mobile), if a non-empty selection exists within the content area, show a floating annotation popup near the selection.
- **Popup contains:**
  - A preview of the selected text (truncated to 120 chars with ellipsis).
  - A text input for an optional note.
  - A text input for an optional task (placeholder: "Create a task from this").
  - A "Save" button (indigo-500) and a "Cancel" button (slate-700).
  - Pressing Enter in the task field triggers Save.
- On Save:
  - A highlight object is created: `{ id, text, note?, sectionId, sectionTitle, createdAt }`.
  - If a task was entered, a task object is also created: `{ id, text, done: false, source: highlightText.slice(0,60), createdAt }`.
  - Both are persisted to localStorage.
  - The selection is cleared.
- **Rendering highlights inline:** After saving, highlighted passages should be visually marked in the content. Wrap matched text in a `<mark>` element with the yellow highlight background. If the exact string appears multiple times, only highlight the first unmatched occurrence. Clicking a rendered highlight opens a small tooltip showing the note (if any).
- Popup dismisses on click outside.

### 3. Highlights Panel

- Accessed via the "Highlights" sidebar button.
- Shows all highlights across all sections, grouped by section.
- Each highlight card shows:
  - Section name as a clickable link (navigates to that section).
  - The highlighted text in a styled quote block (yellow-200/12% background, 3px left yellow border).
  - The note (if any) in italic slate-400.
  - Timestamp in slate-500, 10px.
  - A delete button (small x icon in slate-400).
- Empty state: centered icon + "No highlights yet" message.

### 4. Tasks Panel

- Accessed via the "Tasks" sidebar button.
- Top: An input field + "Add" button for creating tasks manually (not tied to a highlight).
- Below: Task list split into "Active" and "Completed" groups.
- Each task card:
  - Checkbox (indigo-500 border, filled with checkmark when done).
  - Task text. Completed tasks get line-through and 50% opacity.
  - Source reference if created from a highlight: `From: "first 60 chars..."` in slate-500.
  - Delete button.
- Clicking a checkbox toggles done/undone.
- Completed section has a subtle "Completed" divider label.
- Empty state: centered icon + "No tasks yet" message.
- Pending task count is always visible in the sidebar badge.

### 5. Persistence

- All highlights and tasks persist in localStorage under keys `uxr_highlights` and `uxr_tasks`.
- On mount, load from localStorage. Handle gracefully if data is malformed (reset to empty array).
- No cloud sync, no auth.

## Content Rendering Rules

- Parse the markdown file and split on `## ` headings for top-level sections.
- Within each section, render:
  - `### ` as subsection headings (h3, 17px semibold white, 32px top margin).
  - `**text**` as bold spans.
  - `- ` lines as unordered list items with indigo bullet markers.
  - `1. ` lines as ordered list items with indigo number markers.
  - Lines starting with `> ` as blockquotes (indigo-500/8% background, 3px left indigo border, italic).
  - `| table | rows |` as styled tables with the design specs above.
  - Paragraphs separated by blank lines as `<p>` elements.
  - Inline `code` with slate-700 background and slate-200 text, rounded, slight padding.
- Do NOT use a markdown rendering library. Write a custom lightweight parser that handles the above cases. This ensures full control over styling and highlight injection.

## File Structure

```
/app
  layout.tsx        -- Root layout with metadata, font, Tailwind
  page.tsx          -- Main page component
/components
  Sidebar.tsx       -- Navigation sidebar with section list, highlight/task buttons
  ContentView.tsx   -- Section content renderer with highlight detection
  HighlightPopup.tsx -- Floating annotation popup
  HighlightsPanel.tsx -- All highlights view
  TasksPanel.tsx    -- Task management view
  BottomNav.tsx     -- Previous / page indicator / Next
/lib
  content.ts        -- Parses playbook.md into section objects at build time
  types.ts          -- TypeScript interfaces for Section, Highlight, Task
  storage.ts        -- localStorage read/write helpers with error handling
/content
  playbook.md       -- The full playbook markdown (provided separately)
/public
  (empty)
```

## Quality Checklist

- [ ] All 11 sections render completely with no missing content.
- [ ] Text selection triggers highlight popup reliably on desktop and mobile.
- [ ] Saved highlights render as inline marks in the content.
- [ ] Clicking an inline highlight shows its note.
- [ ] Tasks can be created from highlights and manually.
- [ ] Tasks toggle between active and completed.
- [ ] All data persists across page refresh via localStorage.
- [ ] Mobile layout is usable with drawer nav and bottom sheet popup.
- [ ] Tables render cleanly with styled rows and no horizontal overflow.
- [ ] No hydration mismatches (localStorage reads happen in useEffect, not during SSR).
- [ ] Transitions are smooth on all interactive elements.
- [ ] Keyboard accessible: Tab through sidebar, Enter to save, Escape to dismiss popups.
- [ ] Lighthouse accessibility score > 90.
- [ ] Zero TypeScript errors. Zero console warnings.
