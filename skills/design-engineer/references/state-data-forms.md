# State, Data Fetching & Forms

Covers Parts IX–XI. Read when deciding where state lives, fetching/mutating data, or building forms.

## Contents
- [State management](#state-management)
- [Data fetching](#data-fetching)
- [Forms](#forms)

---

## State management

**Decision tree — pick the lowest-power option that works:**

1. **Can it be derived?** → Don't store it. Compute from existing state/props.
2. **Server data?** → **TanStack Query** (client) or Server Components + Server Actions (server-first). Server state is not client state; don't put fetched data in `useState`.
3. **Should it survive refresh / be shareable / bookmarkable?** → **URL state** (`searchParams`, `nuqs`). Filters, tabs, pagination, selected item — these belong in the URL.
4. **Needed across a few components in one subtree?** → lift to a common parent, or **Context** (only for low-frequency values).
5. **Global, client-only, fast-changing app state?** → **Zustand.** Keep stores small and sliced.
6. **Needs to persist locally?** → **Cookies** (if server needs it) or **Local Storage** (client-only prefs). Never store sensitive data client-side.
7. **A mutation?** → **Server Action** + optimistic update, then revalidate the cache.

**Rules of thumb**
- Most "state" is either server state (→ Query) or URL state. Reach for Zustand/Context far less than instinct suggests.
- Never mirror server data into a client store — it desyncs. Query owns the cache; components read from it.
- One store per domain concern, not one god-store.

---

## Data fetching

- **Query organization:** colocate query definitions with the feature. Centralize query keys in a typed factory to avoid key drift and enable targeted invalidation.
- **Optimistic updates** for mutations where the outcome is predictable (toggles, adds, edits). Update the cache immediately, roll back on error. Essential for anything trading/crypto where latency is visible.
- **Pagination & infinite queries:** use TanStack Query's `useInfiniteQuery` for feeds; keep cursor logic in the query layer, not the component.
- **Streaming:** stream server-rendered data with Suspense boundaries so the shell paints instantly.
- **Parallel fetching:** kick off independent requests together (`Promise.all` on the server, parallel Suspense on the client). Never waterfall requests that don't depend on each other.
- **Prefetching:** prefetch on intent (hover/focus of a link) and on the server for known-next data. Makes navigation feel instant.
- **Error recovery & retry:** sensible retry with backoff for transient failures; do NOT retry on 4xx. Surface a recoverable error state with a manual retry.
- **Caching:** define staleTime/gcTime intentionally per query based on how fresh the data must be. Real-time price data ≠ user profile data.

---

## Forms

- **React Hook Form + Zod** as the default stack. RHF for state/perf (uncontrolled inputs, minimal re-renders), Zod for the schema.
- **One schema, both sides.** The Zod schema validates on the client AND on the server (Server Action). Never trust client validation alone.
- **Async validation** (e.g. "is this handle taken") debounced, with clear pending/valid/invalid states on the field.
- **Server validation** is authoritative. Map server field errors back onto the form.
- **Optimistic submit** where safe: reflect success immediately, reconcile on server response, roll back + surface error on failure.
- **File uploads:** show progress, validate type/size client-side before upload, handle partial failure. Never block the whole form on one upload.
- **Multi-step forms:** keep step state in the URL or a dedicated store so refresh/back works; validate per step but submit the whole validated payload.
- **Autosave** for long forms — debounced, with a visible "saving/saved" indicator. Don't lose user work.
- **Error handling:** inline field errors next to the field, a summary for submit-level failures, and never a silent failure. Focus the first errored field on submit.
