# 🖼️ Art Appreciation Notes (React + Supabase SPA)

A single-page app for recording impressions of artworks (title, artist, year, rating, notes).
It supports full CRUD (Create / Read / Update / Delete), with smooth transitions between pages.

- Live demo: https://reactsupabase.vercel.app
- GitHub: https://github.com/KANGSIK-SEO/reactsupabase

## Tech Stack

| Area | Technology |
|---|---|
| UI | React 19 |
| Build tool | Vite |
| Routing | React Router 7 |
| Backend (DB) | Supabase (PostgreSQL) |
| Hosting | Vercel |

## Getting Started

```bash
npm install            # 1. Install dependencies
cp .env.example .env   # 2. Create env file (Windows: copy .env.example .env)
#   → Paste your Supabase URL and anon key into .env
npm run dev            # 3. Start dev server → http://localhost:5173
```

> If `.env` is left empty, the app runs in **demo mode** (data is stored only in your browser), so you can try it without Supabase.

### Supabase Setup (one time)
1. Create a new project at https://supabase.com
2. Paste all of `supabase/schema.sql` into the **SQL Editor** and click **Run**
3. Copy the `Project URL` and `anon public` key into `.env` from **Project Settings → API**

### Deployment (Vercel)
1. Import this GitHub repository at https://vercel.com
2. Add both variables under **Environment Variables**: `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`
3. Deploy → put the resulting URL in "Live demo" above
   (`vercel.json` rewrites all paths to `index.html`, so deep links like `/notes/3` do not 404)

## Routes (7)

| Path | Page | Purpose |
|---|---|---|
| `/` | HomePage | Intro + 3 latest notes |
| `/notes` | NotesPage | All notes + search |
| `/notes/new` | NewNotePage | Create |
| `/notes/:id` | NoteDetailPage | Read + Delete |
| `/notes/:id/edit` | EditNotePage | Update |
| `/about` | AboutPage | About the service and stack |
| `*` | NotFoundPage | Unknown path → 404 |

## Project Structure

```
src/
├─ api/          Data access (Supabase / demo mode)
├─ hooks/        Custom hooks (useNotes, useNote, useDocumentTitle)
├─ components/   14 reusable components
├─ pages/        7 route pages
├─ App.jsx       Maps paths to pages
└─ main.jsx      Entry point
supabase/schema.sql   Table creation SQL
```

### Reusable Components (14)
`Layout`, `NavBar`, `DemoBanner`, `Button`, `LoadingState`, `ErrorState`, `EmptyState`,
`AsyncBoundary`, `StarRating`, `SearchBar`, `NoteCard`, `NoteList`, `FormField`, `NoteForm`

### Custom Hooks (3)
- `useNotes()` → List of notes with loading, error and reload
- `useNote(id)` → One note, refetched when `id` changes
- `useDocumentTitle(title)` → Sets the browser tab title

---

## Design Notes

### 1. How components were split
- *Anything repeated across screens became a shared component.*: `Button`, `LoadingState`, `ErrorState`, `EmptyState`
- *One job per component*: `NoteCard` shows one note, `NoteList` lays out many.
- *Create and Edit share one `NoteForm`*; only the save logic differs, passed in via the `onSubmit` prop.
- *Pages fetch data and assemble; components only render.*

### 2. props vs state, and where state lives
- **state** = *Values a component owns and changes; changing them triggers a re-render.*
- **props** = *Values passed from parent to child; read-only for the child.*

| State | Location | Reason |
|---|---|---|
| Notes / loading / error (notes, loading, error) | `useNotes` hook (called from the page) | Needed only by that page |
| Search query `query` | `NotesPage` | Both `SearchBar` and `NoteList` need it, so it is lifted to their common parent |
| Form values / errors / submitting (values, errors, submitting) | inside `NoteForm` | Not needed outside the form |

- **Data down**: `NotesPage` passes `value={query}` to `SearchBar`
- **Events up**: `SearchBar` calls `onChange(text)`, which runs the parent's `setQuery`

### 3. When useEffect runs
- `useNotes`: Depends on a stable `load`, so it fetches **once**, when the page first mounts.
- `useNote(id)`: `load` depends on `[id]`, so it refetches **whenever the URL id changes**.
- In short, useEffect is where the component syncs with the outside world (the DB) **after** rendering.

### 4. Loading, success, error and empty states
Every screen goes through one `AsyncBoundary` in the same order:
```
loading    → <LoadingState/>   spinner
error      → <ErrorState/>     message + retry button
empty      → <EmptyState/>     hint + action button
otherwise  → the real content
```
In forms, the `submitting` state switches the button to "Saving..." and disables it to prevent double submits.

### 5. End-to-end flow of "Create a note"
1. **Routing**: `/notes/new` → `App.jsx` renders `NewNotePage`
2. **Component**: `NewNotePage` renders `NoteForm`
3. **Event**: typing calls `onChange` → `setValues` (state update)
4. **Rendering**: The input re-renders; on submit, if `validate()` fails, the `errors` state shows red messages
5. **Async**: If valid, `submitting=true` disables the button and `notesApi.create()` saves to Supabase (HTTP **POST**)
6. **Routing**: On success, `navigate('/notes/<newId>')`; the detail page's `useNote` fetches and shows the note
