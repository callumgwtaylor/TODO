# Work Tracker — Product Brief & Build Specification

**Version 1.0 — 24 March 2026**

---

## 1. The Problem

The user works across four distinct professional roles simultaneously, managing 20–50 active tasks and projects at any time. The current system is a combination of Todoist (which gets written to but never checked) and email (used as a passive reminder system by relying on replies to prompt next actions). Both approaches fail in predictable ways.

### Core pain points

**Tasks vanish after completion.** Existing to-do apps treat tasks as binary: open or closed. Once ticked off, they disappear. There is no record of what happened, no prompt to decide what comes next, and no way to trace the history of a multi-step piece of work.

**Multi-step work has no natural home.** Many tasks are not single actions but evolving chains: email someone for approval, wait for reply, arrange training, collect data, analyse, write up. Current tools force a choice between treating each step as a separate task (losing the thread) or treating the whole thing as one task with a checklist (losing the history and current status).

**Waiting-for items fall through the cracks.** When work is handed off to someone else (emailed a request, submitted a form, asked for approval), there is no reliable mechanism to track how long the wait has been or to surface items that need chasing. The current email-based system only works if the other party replies — if they don't, the task silently dies.

**No single view of everything.** Work is spread across mental memory, a notebook, Todoist, and email. There is no single place to see the complete picture of where every active item stands, grouped by role.

---

## 2. What Exists and Why It Doesn't Fit

Extensive research was conducted across 16+ tools. Summary:

| Tool Category | Examples | Why it doesn't fit |
|---|---|---|
| Simple to-do apps | Todoist, Things, Google Tasks | Binary done/not-done. No status history, no waiting-for tracking, no next-step prompting. |
| Kanban boards | Trello, Notion boards | Cards move across shared columns. Good for team visibility but wrong mental model — the user thinks in categories with items that each carry their own status, not cards in lanes. |
| Project management | Asana, Monday, ClickUp | Do track status history in activity logs, but it's buried. Primary UI is team-oriented boards/lists. Massive overhead for personal use. Dependencies require paid plans. |
| GTD apps | Nirvana, Amazing Marvin | Sequential projects show only the next action, but steps must be pre-defined. No dynamic "what's next?" decision point. Weak mobile apps and notifications. |
| CRM / pipeline tools | Pipedrive, HubSpot | Closest conceptual match (items moving through stages with history). But designed for sales deals, not mixed personal task management. Wrong domain. |

**Conclusion:** No off-the-shelf tool provides a clean, low-friction interface for personal status-tracking task management with history. A lightweight custom build is the recommended approach.

---

## 3. The Proposed Solution

A lightweight web application called **Work Tracker** — a personal task journal that tracks status history. The core concept: tasks are grouped by role/category, each task carries its own timeline of status updates, and the primary interaction is answering "what's next?" when you complete a step.

### Mental model

Think of it as a to-do list crossed with a git log. Each item has a current status (the latest entry) and a visible history of how it got there. The interface reads like the user's notebook: categories as sections, items within each, and a clear sense of where everything stands at a glance.

### Key concepts

- **Roles/Categories:** The top-level organiser. The user has four roles (e.g. Core, Research, End-of-Life, MD). Each is a collapsible section. Items belong to one category.
- **Items:** A task or project. Can be a quick standalone job or a long-running multi-step project. No distinction needed in the system — every item is treated the same way.
- **Status:** The current state of an item, written in the user's own words. Free text, not a dropdown. Examples: "Email Amanda for approval," "Waiting for HR to process," "Write Chapter 2," "Done."
- **History/Timeline:** Every status update is logged with a timestamp. The full chain is visible when you expand an item. This is the "git log" — you can see what led to the current state.
- **Days in state:** An automatic counter showing how long the item has been at its current status. Colour-coded: green (under 7 days), amber (7–14 days), red (over 14 days). This is the primary mechanism for surfacing stale or forgotten items.

---

## 4. User Interface Design

### Primary view: the list

The main screen is a vertical scrollable list, divided into category sections. Each section shows a header with the category name, a count of active items, and a count of items in a waiting state. Sections are collapsible.

Within each section, items are displayed as cards showing: the item title, the current status (with a visual indicator if it's a waiting/blocked state), and the days-in-state counter. This collapsed view shows enough to scan everything in under 30 seconds.

### Expanded view: item detail

Clicking an item expands it in place (not a separate page) to reveal the full timeline of status updates, displayed vertically with the most recent at the bottom. Completed steps show a green tick. The current step is highlighted. Each entry shows the status text and the date it was set.

Below the timeline is the key interaction: a **"What's next for this?"** button. Clicking it opens a text input where the user types the next status in their own words. Pressing Enter or clicking Update adds it to the timeline and it becomes the new current status. There is also a "Mark Done" button for closing items out entirely.

### Filtering and focus

Filter tabs at the top allow viewing all categories or a single category. An additional filter for "Waiting" shows only items whose current status contains waiting/await-type language. A filter for "Stale" shows items with a days-in-state count over 14.

### Adding new items

A prominent "Add task" input at the top or within each category section. Minimal fields required: title and category. The initial status defaults to the title itself or can be customised. Low friction is critical — adding a new item should take under 10 seconds.

---

## 5. Feature Requirements

### Must have (v1.0)

1. **Categories/roles:** Create, rename, reorder, colour-code. Minimum four, no maximum.
2. **Items:** Create with title + category. Edit title. Delete (with confirmation).
3. **Status updates:** Free-text status entry. Appended to timeline with automatic date stamp.
4. **Timeline/history:** Full status history visible on each item. Chronological, oldest first.
5. **Days-in-state counter:** Automatic, calculated from the date of the most recent status update. Colour-coded thresholds (green/amber/red).
6. **Done state:** Marking an item as done moves it to a completed state. Done items remain visible (greyed out) for a period before archiving or can be toggled on/off.
7. **Filtering:** By category. By waiting state. By stale (over a configurable number of days).
8. **Persistent storage:** Data must survive browser sessions. Options include browser-based storage with export, or a lightweight cloud backend.
9. **Cross-platform access:** Must work in desktop browser (primary) and mobile browser (secondary, for quick checks). Responsive design, not a native app.
10. **Data export:** Ability to export all data as JSON or CSV for backup.

### Should have (v1.1)

1. Reminders/notifications: Optional daily digest email or browser notification summarising stale items and items needing attention.
2. Search: Full-text search across item titles and status history.
3. Projects as a grouping within categories: Ability to optionally group items under a named project within a category, for related work that shares context but has distinct tasks.
4. Linked items: Ability to link one item to another (e.g. "this was created from that") to maintain chains across items.
5. Archive view: Browse completed/archived items with their full history.
6. Quick-add from anywhere: Keyboard shortcut or always-visible input to dump a new task quickly.

### Could have (v2.0)

1. Recurring tasks: Items that reset to a starting status on a schedule.
2. Email integration: Forward an email to add a task, or BCC to set a follow-up.
3. Analytics: Simple dashboard showing items completed per week, average time in state, items by category.
4. Collaboration: Share read-only view of a category with someone else.
5. Templates: Pre-defined status chains for common project types (e.g. research project: approval → ethics → data collection → analysis → write-up).

---

## 6. Technical Considerations

### Architecture options

The application should be as simple as possible to build, deploy, and maintain. Two viable approaches:

**Option A: Static site with cloud storage (recommended for v1.0)**
A React or plain HTML/JS single-page application hosted on a static platform (Vercel, Netlify, GitHub Pages). Data stored in a lightweight cloud database such as Supabase (PostgreSQL), Firebase, or even a simple JSON file in cloud storage. Authentication via a single-user password or OAuth. This gives cross-device access with minimal infrastructure.

**Option B: Local-first with sync**
A progressive web app (PWA) using IndexedDB for local storage with optional cloud sync. Works offline, syncs when connected. More complex to build but more resilient. Consider for v1.1 if offline access proves important.

### Data model

The data model is straightforward:

- **Category:** id, name, colour, sortOrder
- **Item:** id, categoryId, title, createdAt, isArchived
- **StatusEntry:** id, itemId, statusText, createdAt

The current status of an item is simply the most recent StatusEntry. Days-in-state is calculated from that entry's createdAt relative to now.

### Status detection heuristics

To provide visual indicators for waiting/blocked items without requiring the user to use a specific format, the system should detect certain keywords in the status text:

- Waiting indicators: "wait," "awaiting," "await," "pending," "sent to," "submitted"
- Active indicators: "do," "write," "draft," "review," "call," "email," "chase"
- Done indicators: "done," "complete," "finished," "closed"

This is a convenience, not a requirement. The user can always override by simply writing whatever they want.

### Responsive design

**Desktop (primary):** Full-width list view, comfortable for managing 20–50 items. Category sections side by side are not needed — a single-column scrollable layout matches how the user thinks (like their notebook).

**Mobile (secondary):** Same layout scales down. Touch-friendly expand/collapse. "What's next?" input works on mobile keyboard. No features should be desktop-only.

---

## 7. Design Principles

**1. Low friction above all else.** If adding a task takes more than 10 seconds, or updating a status takes more than two taps/clicks, the system will be abandoned just like Todoist was. Every interaction should be minimal.

**2. Nothing disappears.** Completed items grey out but remain visible until deliberately archived. Status history is permanent. The user should never wonder "what happened to that thing?"

**3. The board shouts at you.** Stale items (high days-in-state counts) must be visually prominent. The system should make it uncomfortable to ignore forgotten work. Red counters, prominent waiting counts in headers, a stale items filter — these are the replacement for the daily reminder the user needs.

**4. Free text, not dropdowns.** Status updates are written in the user's own words. No predefined stages, no mandatory fields beyond the status text. The system adapts to the user, not the other way around.

**5. One view for everything.** A single scrollable page shows the complete picture. No navigating between boards, projects, or pages to understand the full workload. Categories section the content but everything is visible together.

---

## 8. Reference Mockup

The following React component is the approved interactive mockup. It contains the user's real category structure, sample items with multi-step histories, working expand/collapse, the "What's next?" interaction, days-in-state counters, and category filtering. **This should be used as the primary visual and interaction reference for the build.**

```jsx
import { useState } from "react";

const initialData = {
  categories: [
    {
      id: "core",
      name: "Core",
      color: "#2563EB",
      items: [
        {
          id: "will-ticket",
          title: "Will Ticket",
          history: [
            { status: "Do Will Ticket", date: "11 Mar", daysInState: 3 },
            { status: "Done", date: "14 Mar", daysInState: 10 },
          ],
          currentIndex: 1,
        },
        {
          id: "cat-ticket",
          title: "Cat Ticket",
          history: [
            { status: "Do Cat Ticket", date: "20 Mar", daysInState: 4 },
          ],
          currentIndex: 0,
        },
      ],
    },
    {
      id: "research",
      name: "Research",
      color: "#7C3AED",
      items: [
        {
          id: "vis",
          title: "VIS Study",
          history: [
            { status: "Email Amanda for approval", date: "5 Mar", daysInState: 4 },
            { status: "Wait Amanda — paperwork", date: "9 Mar", daysInState: 15 },
          ],
          currentIndex: 1,
        },
        {
          id: "intro",
          title: "INTRO Study",
          history: [
            { status: "Draft protocol", date: "1 Mar", daysInState: 7 },
            { status: "Submit to Amanda", date: "8 Mar", daysInState: 2 },
            { status: "Wait Amanda — paperwork", date: "10 Mar", daysInState: 14 },
          ],
          currentIndex: 2,
        },
        {
          id: "traits",
          title: "TRAITS Study",
          history: [
            { status: "Apply for funding", date: "1 Feb", daysInState: 20 },
            { status: "Money — await Fiona email", date: "21 Feb", daysInState: 31 },
          ],
          currentIndex: 1,
        },
      ],
    },
    {
      id: "eol",
      name: "End-of-Life",
      color: "#DC2626",
      items: [
        {
          id: "pcp",
          title: "Personal Care Plan",
          history: [
            { status: "Draft care plan document", date: "1 Mar", daysInState: 5 },
            { status: "Submitted — await government", date: "6 Mar", daysInState: 18 },
          ],
          currentIndex: 1,
        },
        {
          id: "symptom",
          title: "Symptom Management",
          history: [
            { status: "Design pilot", date: "10 Feb", daysInState: 14 },
            { status: "Run pilot", date: "24 Feb", daysInState: 10 },
            { status: "Await pilot review", date: "6 Mar", daysInState: 18 },
          ],
          currentIndex: 2,
        },
      ],
    },
    {
      id: "md",
      name: "MD",
      color: "#059669",
      items: [
        {
          id: "reading",
          title: "Reading",
          history: [
            { status: "Reading — due June", date: "1 Mar", daysInState: 23 },
          ],
          currentIndex: 0,
        },
        {
          id: "chapters",
          title: "Thesis Writing",
          history: [
            { status: "Write Chapter 1", date: "1 Feb", daysInState: 30 },
            { status: "Finish Chapter 1 — review", date: "3 Mar", daysInState: 14 },
            { status: "Do Chapter 2", date: "17 Mar", daysInState: 7 },
          ],
          currentIndex: 2,
        },
      ],
    },
  ],
};

function DaysChip({ days, isWaiting }) {
  const urgent = days > 14;
  const warning = days > 7 && days <= 14;
  const bg = urgent ? "#FEE2E2" : warning ? "#FEF3C7" : "#F0FDF4";
  const color = urgent ? "#DC2626" : warning ? "#D97706" : "#16A34A";
  const border = urgent ? "#FECACA" : warning ? "#FDE68A" : "#BBF7D0";

  return (
    <span
      style={{
        fontSize: 11,
        fontWeight: 600,
        padding: "2px 8px",
        borderRadius: 10,
        background: bg,
        color: color,
        border: `1px solid ${border}`,
        whiteSpace: "nowrap",
      }}
    >
      {days}d {isWaiting ? "waiting" : "in state"}
    </span>
  );
}

function StatusDot({ isComplete, isCurrent, color }) {
  if (isComplete) {
    return (
      <div
        style={{
          width: 14,
          height: 14,
          borderRadius: "50%",
          background: "#10B981",
          display: "flex",
          alignItems: "center",
          justifyContent: "center",
          flexShrink: 0,
        }}
      >
        <svg width="8" height="8" viewBox="0 0 12 12" fill="none">
          <path d="M2 6L5 9L10 3" stroke="#fff" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" />
        </svg>
      </div>
    );
  }
  if (isCurrent) {
    return (
      <div
        style={{
          width: 14,
          height: 14,
          borderRadius: "50%",
          background: "#fff",
          border: `3px solid ${color}`,
          flexShrink: 0,
          boxShadow: `0 0 0 3px ${color}22`,
        }}
      />
    );
  }
  return (
    <div
      style={{
        width: 14,
        height: 14,
        borderRadius: "50%",
        background: "#E5E7EB",
        flexShrink: 0,
      }}
    />
  );
}

function TimelineItem({ entry, index, total, isCurrent, color }) {
  const isComplete = index < total - 1 || (index === total - 1 && entry.status.toLowerCase().includes("done"));
  const isWaiting =
    entry.status.toLowerCase().includes("wait") ||
    entry.status.toLowerCase().includes("await");

  return (
    <div style={{ display: "flex", gap: 12, position: "relative" }}>
      <div style={{ display: "flex", flexDirection: "column", alignItems: "center", width: 14 }}>
        <StatusDot isComplete={isComplete && !isCurrent} isCurrent={isCurrent} color={color} />
        {index < total - 1 && (
          <div
            style={{
              width: 2,
              flex: 1,
              minHeight: 16,
              background: isComplete ? "#10B981" : "#E5E7EB",
            }}
          />
        )}
      </div>
      <div style={{ flex: 1, paddingBottom: index < total - 1 ? 12 : 0 }}>
        <div style={{ display: "flex", alignItems: "center", gap: 8, flexWrap: "wrap" }}>
          <span
            style={{
              fontSize: 13,
              fontWeight: isCurrent ? 600 : 400,
              color: isCurrent ? "#111" : "#888",
              textDecoration: isComplete && !isCurrent ? "line-through" : "none",
            }}
          >
            {entry.status}
          </span>
          {isCurrent && <DaysChip days={entry.daysInState} isWaiting={isWaiting} />}
        </div>
        <div style={{ fontSize: 11, color: "#aaa", marginTop: 1 }}>{entry.date}</div>
      </div>
    </div>
  );
}

function TaskItem({ item, catColor, onUpdate }) {
  const [expanded, setExpanded] = useState(false);
  const [updating, setUpdating] = useState(false);
  const [newStatus, setNewStatus] = useState("");

  const current = item.history[item.currentIndex];
  const isDone = current.status.toLowerCase() === "done";
  const isWaiting =
    current.status.toLowerCase().includes("wait") ||
    current.status.toLowerCase().includes("await");

  const handleSubmit = () => {
    if (newStatus.trim()) {
      onUpdate(item.id, newStatus.trim());
      setNewStatus("");
      setUpdating(false);
    }
  };

  return (
    <div
      style={{
        background: "#fff",
        borderRadius: 10,
        border: "1px solid #E5E7EB",
        marginBottom: 8,
        overflow: "hidden",
        opacity: isDone ? 0.55 : 1,
        transition: "all 0.15s",
      }}
    >
      <div
        onClick={() => setExpanded(!expanded)}
        style={{
          padding: "12px 16px",
          cursor: "pointer",
          display: "flex",
          alignItems: "center",
          gap: 12,
        }}
        onMouseEnter={(e) => (e.currentTarget.style.background = "#FAFAFA")}
        onMouseLeave={(e) => (e.currentTarget.style.background = "#fff")}
      >
        <div
          style={{
            width: 4,
            height: 36,
            borderRadius: 2,
            background: isDone ? "#10B981" : isWaiting ? "#F59E0B" : catColor,
            flexShrink: 0,
          }}
        />
        <div style={{ flex: 1, minWidth: 0 }}>
          <div style={{ fontSize: 14, fontWeight: 600, color: "#111" }}>{item.title}</div>
          <div
            style={{
              fontSize: 12,
              color: isDone ? "#10B981" : isWaiting ? "#D97706" : "#555",
              fontWeight: 500,
              marginTop: 2,
              display: "flex",
              alignItems: "center",
              gap: 6,
              flexWrap: "wrap",
            }}
          >
            {isWaiting && <span>⏳</span>}
            {isDone && <span>✅</span>}
            {!isDone && !isWaiting && <span style={{ color: catColor }}>●</span>}
            <span>{current.status}</span>
          </div>
        </div>
        <div style={{ display: "flex", alignItems: "center", gap: 8, flexShrink: 0 }}>
          {!isDone && <DaysChip days={current.daysInState} isWaiting={isWaiting} />}
          <span
            style={{
              fontSize: 11,
              color: "#bbb",
              fontWeight: 500,
            }}
          >
            {item.history.length} step{item.history.length > 1 ? "s" : ""}
          </span>
          <svg
            width="16"
            height="16"
            viewBox="0 0 16 16"
            fill="none"
            style={{
              transform: expanded ? "rotate(180deg)" : "rotate(0deg)",
              transition: "transform 0.15s",
            }}
          >
            <path d="M4 6L8 10L12 6" stroke="#bbb" strokeWidth="2" strokeLinecap="round" />
          </svg>
        </div>
      </div>

      {expanded && (
        <div style={{ padding: "4px 16px 16px 32px", borderTop: "1px solid #F3F4F6" }}>
          <div style={{ fontSize: 11, fontWeight: 600, color: "#999", textTransform: "uppercase", letterSpacing: 0.5, marginBottom: 10, marginTop: 8 }}>
            History
          </div>
          {item.history.map((entry, i) => (
            <TimelineItem
              key={i}
              entry={entry}
              index={i}
              total={item.history.length}
              isCurrent={i === item.currentIndex}
              color={catColor}
            />
          ))}

          {!isDone && (
            <div style={{ marginTop: 14 }}>
              {!updating ? (
                <button
                  onClick={(e) => {
                    e.stopPropagation();
                    setUpdating(true);
                  }}
                  style={{
                    padding: "8px 16px",
                    borderRadius: 8,
                    border: `1.5px dashed ${catColor}44`,
                    background: `${catColor}08`,
                    color: catColor,
                    fontSize: 13,
                    fontWeight: 600,
                    cursor: "pointer",
                    width: "100%",
                    textAlign: "left",
                    transition: "all 0.15s",
                  }}
                >
                  + What's next for this?
                </button>
              ) : (
                <div
                  onClick={(e) => e.stopPropagation()}
                  style={{
                    background: "#F9FAFB",
                    borderRadius: 8,
                    padding: 12,
                    border: `1.5px solid ${catColor}33`,
                  }}
                >
                  <div style={{ fontSize: 12, fontWeight: 600, color: "#555", marginBottom: 8 }}>
                    What's the next step?
                  </div>
                  <input
                    type="text"
                    value={newStatus}
                    onChange={(e) => setNewStatus(e.target.value)}
                    onKeyDown={(e) => e.key === "Enter" && handleSubmit()}
                    placeholder='e.g. "Wait for Amanda to reply" or "Write discussion section" or "Done"'
                    autoFocus
                    style={{
                      width: "100%",
                      padding: "8px 12px",
                      borderRadius: 6,
                      border: "1.5px solid #D1D5DB",
                      fontSize: 13,
                      outline: "none",
                      boxSizing: "border-box",
                      fontFamily: "inherit",
                    }}
                  />
                  <div style={{ display: "flex", gap: 6, marginTop: 8 }}>
                    <button
                      onClick={handleSubmit}
                      style={{
                        padding: "6px 16px",
                        borderRadius: 6,
                        border: "none",
                        background: catColor,
                        color: "#fff",
                        fontSize: 12,
                        fontWeight: 600,
                        cursor: "pointer",
                      }}
                    >
                      Update
                    </button>
                    <button
                      onClick={() => {
                        setUpdating(false);
                        setNewStatus("");
                      }}
                      style={{
                        padding: "6px 16px",
                        borderRadius: 6,
                        border: "1px solid #D1D5DB",
                        background: "#fff",
                        color: "#666",
                        fontSize: 12,
                        fontWeight: 600,
                        cursor: "pointer",
                      }}
                    >
                      Cancel
                    </button>
                    <button
                      onClick={() => {
                        onUpdate(item.id, "Done");
                        setUpdating(false);
                        setNewStatus("");
                      }}
                      style={{
                        padding: "6px 16px",
                        borderRadius: 6,
                        border: "1px solid #D1FAE5",
                        background: "#ECFDF5",
                        color: "#059669",
                        fontSize: 12,
                        fontWeight: 600,
                        cursor: "pointer",
                        marginLeft: "auto",
                      }}
                    >
                      ✓ Mark Done
                    </button>
                  </div>
                </div>
              )}
            </div>
          )}
        </div>
      )}
    </div>
  );
}

function CategorySection({ category, onUpdate }) {
  const [collapsed, setCollapsed] = useState(false);
  const activeCount = category.items.filter(
    (i) => !i.history[i.currentIndex].status.toLowerCase().includes("done")
  ).length;
  const waitingCount = category.items.filter((i) => {
    const s = i.history[i.currentIndex].status.toLowerCase();
    return s.includes("wait") || s.includes("await");
  }).length;

  return (
    <div style={{ marginBottom: 20 }}>
      <div
        onClick={() => setCollapsed(!collapsed)}
        style={{
          display: "flex",
          alignItems: "center",
          gap: 10,
          padding: "8px 0",
          cursor: "pointer",
          borderBottom: `2px solid ${category.color}`,
          marginBottom: 10,
        }}
      >
        <div
          style={{
            width: 10,
            height: 10,
            borderRadius: 3,
            background: category.color,
          }}
        />
        <span style={{ fontSize: 15, fontWeight: 700, color: "#111", textTransform: "uppercase", letterSpacing: 0.8 }}>
          {category.name}
        </span>
        <span style={{ fontSize: 12, color: "#999", fontWeight: 500 }}>
          {activeCount} active{waitingCount > 0 ? ` · ${waitingCount} waiting` : ""}
        </span>
        <svg
          width="14"
          height="14"
          viewBox="0 0 16 16"
          fill="none"
          style={{
            marginLeft: "auto",
            transform: collapsed ? "rotate(-90deg)" : "rotate(0deg)",
            transition: "transform 0.15s",
          }}
        >
          <path d="M4 6L8 10L12 6" stroke="#ccc" strokeWidth="2" strokeLinecap="round" />
        </svg>
      </div>
      {!collapsed &&
        category.items.map((item) => (
          <TaskItem key={item.id} item={item} catColor={category.color} onUpdate={(itemId, status) => onUpdate(category.id, itemId, status)} />
        ))}
    </div>
  );
}

export default function WorkTracker() {
  const [data, setData] = useState(initialData);
  const [filter, setFilter] = useState("all");

  const handleUpdate = (catId, itemId, newStatus) => {
    setData((prev) => ({
      ...prev,
      categories: prev.categories.map((cat) => {
        if (cat.id !== catId) return cat;
        return {
          ...cat,
          items: cat.items.map((item) => {
            if (item.id !== itemId) return item;
            const today = new Date().toLocaleDateString("en-GB", { day: "numeric", month: "short" });
            const updated = {
              ...item,
              history: [
                ...item.history,
                { status: newStatus, date: today, daysInState: 0 },
              ],
            };
            updated.currentIndex = updated.history.length - 1;
            return updated;
          }),
        };
      }),
    }));
  };

  const allItems = data.categories.flatMap((c) => c.items);
  const totalActive = allItems.filter(
    (i) => !i.history[i.currentIndex].status.toLowerCase().includes("done")
  ).length;
  const totalWaiting = allItems.filter((i) => {
    const s = i.history[i.currentIndex].status.toLowerCase();
    return s.includes("wait") || s.includes("await");
  }).length;
  const totalOverdue = allItems.filter(
    (i) => i.history[i.currentIndex].daysInState > 14 && !i.history[i.currentIndex].status.toLowerCase().includes("done")
  ).length;

  return (
    <div
      style={{
        fontFamily: '-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, sans-serif',
        background: "#F3F4F6",
        minHeight: "100vh",
      }}
    >
      <div
        style={{
          background: "#fff",
          borderBottom: "1px solid #E5E7EB",
          padding: "16px 24px",
          position: "sticky",
          top: 0,
          zIndex: 10,
        }}
      >
        <div style={{ maxWidth: 720, margin: "0 auto" }}>
          <div style={{ fontSize: 20, fontWeight: 700, color: "#111" }}>My Work</div>
          <div
            style={{
              display: "flex",
              gap: 16,
              marginTop: 10,
              fontSize: 12,
              color: "#666",
            }}
          >
            <span>
              <strong style={{ color: "#111", fontSize: 18 }}>{totalActive}</strong> active
            </span>
            <span>
              <strong style={{ color: "#D97706", fontSize: 18 }}>{totalWaiting}</strong> waiting
            </span>
            {totalOverdue > 0 && (
              <span>
                <strong style={{ color: "#DC2626", fontSize: 18 }}>{totalOverdue}</strong> stale (14d+)
              </span>
            )}
          </div>
          <div style={{ display: "flex", gap: 4, marginTop: 12 }}>
            {["all", ...data.categories.map((c) => c.id)].map((f) => {
              const cat = data.categories.find((c) => c.id === f);
              return (
                <button
                  key={f}
                  onClick={() => setFilter(f)}
                  style={{
                    padding: "5px 14px",
                    borderRadius: 6,
                    border: "1px solid",
                    borderColor: filter === f ? (cat ? cat.color : "#111") : "#E5E7EB",
                    background: filter === f ? (cat ? `${cat.color}11` : "#F9FAFB") : "#fff",
                    color: filter === f ? (cat ? cat.color : "#111") : "#888",
                    fontSize: 12,
                    fontWeight: 600,
                    cursor: "pointer",
                    textTransform: "capitalize",
                    transition: "all 0.1s",
                  }}
                >
                  {f === "all" ? "All" : cat?.name}
                </button>
              );
            })}
          </div>
        </div>
      </div>

      <div style={{ maxWidth: 720, margin: "0 auto", padding: "20px 24px" }}>
        {data.categories
          .filter((c) => filter === "all" || c.id === filter)
          .map((cat) => (
            <CategorySection key={cat.id} category={cat} onUpdate={handleUpdate} />
          ))}

        <div
          style={{
            marginTop: 24,
            padding: 20,
            background: "#fff",
            borderRadius: 10,
            border: "1px dashed #D1D5DB",
            textAlign: "center",
          }}
        >
          <div style={{ fontSize: 13, color: "#999" }}>
            Click any task → expand it → see its full history → hit "What's next?" to move it forward
          </div>
        </div>
      </div>
    </div>
  );
}
```

---

*End of brief. This document provides the complete specification for building Work Tracker v1.0. The embedded mockup code above is the approved visual and interaction reference.*
