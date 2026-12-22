# Instrument: what to log and how

The widget already records clicks, field edits (never values), navigation, scrolling, resizes,
console errors and failed or slow requests. What it can't know is **what the user meant**. Your
`Rawrrr.log()` events supply that, in the app's own words, so that a report reads like this:

```
−41s     story    Opened piece "Clair de lune" {bars: 48}
−30s     story    Started playback {tempo: 72}
−22s     click    "Next page" ×3 over 4s
−9s      story    Export to PDF started {pages: 6}
−4s      network  POST /api/export → 500 (1.2 s)
−4s      story    Export failed: server error
```

## API

```js
window.Rawrrr?.log("Opened settings");                       // message ≤ 160 chars
window.Rawrrr?.log("Export failed", { reason: "too large", pages: 120 }); // ≤ 8 keys; string|number|boolean|null; strings ≤ 80 chars
window.Rawrrr?.setContext({ screen: "editor", doc: "Untitled 3", plan: "free" }); // replaces the whole context
```

- The snippet's stub queues calls until the widget loads, so `log()` works from the first line of
  app code. `?.` keeps the app working when the snippet is absent (tests, SSR, blocked scripts).
- `data-rawrrr="Play piece"` on an element names its clicks: `click "Play piece"`. Use it on icon
  buttons and controls whose visible text is missing, ambiguous or changes ("▶", "…", "OK").
- `Rawrrr.timeline()` returns the current Last moments text, exactly as the AI will see it.

## What to log

| Moment | Good | Bad |
|---|---|---|
| Screen or route change | `Opened settings`, `Opened piece "Clair de lune"` | `/settings`, `route change`, `navigate` |
| Dialog, menu, panel, tab | `Opened share dialog`, `Closed share dialog`, `Switched to "Chords" tab` | `modal=true`, `setOpen(false)` |
| Action start and end | `Export to PDF started {pages: 6}` then `Export to PDF done` | `click export`, `exportPdf()` |
| Failure | `Save failed: offline`, `Upload failed: file too large {mb: 42}` | `Error`, `catch block`, a stack trace |
| Shown to the user | `Search found nothing`, `Validation: email missing`, `Showing empty library` | nothing at all |
| Retries, slow, offline | `Retrying save (2/3)`, `Went offline`, `Back online`, `Still loading library after 10s` | a log per retry tick |
| Sign-in and plan | `Signed in`, `Signed out`, `Upgrade dialog shown` | `Signed in as anna@x.com` |

Who is signed in is not a log event: it goes through `Rawrrr.setUser({ id })` / `setUser(null)`, once,
in the auth code ([menu.md](menu.md), "Who sees the tiger"). A `Signed in` / `Signed out` story event next to it is fine.
Likewise the page's language is not a log event or context: a switcher that doesn't set `<html lang>`
calls `Rawrrr.setLanguage(code)` ([menu.md](menu.md), "Languages"); a `Switched language` story event next to it is fine.

State that holds for a while (current document, mode, plan, chapter, feature flags) goes into
`setContext()`, not into every message. `setContext` replaces the context, so pass the whole object.

## Rules

- **Intent, not mechanics:** what the user did or saw, in words a support person understands.
- **One event per user action.** Start + end for actions that take time or can fail; one event for
  instant ones. Don't log a click the widget already records unless the event adds meaning.
- **Stable phrasing** so repeats collapse: put variable parts in `data`, not in the message.
  Good: `log("Turned page", { page: 12 })` ×7 collapses to one line. Bad: `` log(`Turned to page ${p}`) ``
  makes seven different lines. Titles the user chose may go in the message when they name the screen
  (`Opened piece "Clair de lune"`), but keep them short.
- **Privacy:** never typed text, search queries, emails, names, phone numbers, addresses, tokens,
  keys, or IDs that identify a person. Content titles, counts, sizes, modes and error codes are fine.
  When in doubt, log the kind (`{ query: "non-empty" }`), not the value.
- **No hot paths:** never in render functions, effects that run every render, timers, animation
  frames, scroll, mouse-move, resize or input handlers.
- **Normal code:** put calls where the action already happens (the handler, the store action, the
  router hook, the `catch`), not in a separate tracking layer or a wrapper around every component.
- Errors: log the short reason you would show the user. The widget already captures the console
  error and the failed request.

## The typed helper (TypeScript projects)

Add one small file where the project keeps utilities (e.g. `src/lib/rawrrr.ts`) and call it from
app code. In JavaScript projects use `window.Rawrrr?.log(…)` directly, or the same file without
types.

```ts
// rawrrr feedback widget: descriptive events for the "Last moments" timeline of a report.
// Safe without the widget (tests, SSR, blocked scripts): every call is a no-op then.
export type RawrrrData = Record<string, string | number | boolean | null>;

interface RawrrrApi {
  log(message: string, data?: RawrrrData): void;
  setContext(context: Record<string, unknown>): void;
  // Optional: a snippet from before these existed doesn't have them until the widget has loaded.
  setUser?(user: { id: string; name?: string | null; email?: string | null; login?: string | null } | null): void;
  setLanguage?(code: string | null): void;
  open?(): void;
  timeline?(): string;
}

declare global {
  interface Window {
    Rawrrr?: RawrrrApi;
  }
}

export function rawrrrLog(message: string, data?: RawrrrData): void {
  try {
    if (typeof window !== "undefined") window.Rawrrr?.log(message, data);
  } catch {
    /* feedback must never break the app */
  }
}

export function rawrrrContext(context: Record<string, unknown>): void {
  try {
    if (typeof window !== "undefined") window.Rawrrr?.setContext(context);
  } catch {
    /* ignore */
  }
}
```

If the project has no module for globals, `declare global` needs the file to be a module (it is:
it has exports). In a project without TypeScript, skip the types.

## Where the calls go

- **React / Preact:** route changes in one `useEffect` keyed on the location in the layout or router
  (`useLocation()` in React Router, `usePathname()` in Next App Router); map the path to a screen
  name there. Actions in their event handlers and in the `try/catch` of the async call. Dialogs in
  the `onOpenChange`/open handler, not in the dialog's render. Stores (Redux, Zustand, signals): in
  the action, not the selector.
- **Next.js:** a client component in the root layout watches `usePathname()`; server components
  can't log, so log in the client component that triggers the action. Pages Router: `router.events`
  `routeChangeComplete` in `_app`.
- **Vue / Nuxt:** `` router.afterEach((to) => rawrrrLog(`Opened ${to.meta.title ?? String(to.name)}`)) ``
  (give each route a `meta.title`); actions in methods and Pinia actions.
- **Svelte / SvelteKit:** `afterNavigate` in the root `+layout.svelte`; actions in handlers and form
  `enhance` callbacks (`result.type === "failure"` → log the failure). Guard with `browser` from
  `$app/environment` when the code also runs on the server.
- **Astro:** a `<script>` in the base layout; with view transitions, listen to `astro:page-load`.
  Islands log like their framework.
- **Plain HTML / vanilla JS:** call `window.Rawrrr?.log` in the existing handlers; add
  `data-rawrrr` names in the markup.
- **Static sites and books (mdBook, Hugo, Jekyll, MkDocs, Docusaurus):** page views, scrolling and
  text selection are already recorded, and the widget reads the nearest heading on content sites.
  Log only the site's own interactive features: search opened and whether it found something (never
  the query), theme or font changed, sidebar toggled, language switched, a playground or audio player
  started and failed. Put the script in the theme's custom JS file or the base template.

## Self-check (before you call it done)

Run the app, click through every main screen and the main actions, trigger one failure (e.g. go
offline, submit an invalid form), then read `Rawrrr.timeline()`:

- Could a stranger tell what the user was doing in the last minute, without the code?
- Does each screen change and each meaningful action show up once, with its outcome?
- Do repeats collapse into `×N` lines instead of filling the list?
- Is there no typed text, email, name, token or person-identifying ID anywhere?
- Is nothing logged in a loop (dozens of identical lines without any user action)?

Fix what fails and read it again.
