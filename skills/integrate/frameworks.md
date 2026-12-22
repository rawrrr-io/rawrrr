# Where the snippet goes

`rawrrr-cli start --apply` puts the snippet in by itself where the place is certain; this file is for the
rest. `rawrrr-cli project snippet <id>` prints two lines: the **stub** (`<script>window.Rawrrr=…</script>`) and the
**script tag** (`<script src="https://rawrrr.io/rawrrr.js" data-project="prj_…" crossorigin="anonymous" defer></script>`).

- Put both in the `<head>` of the one shell or base layout that **every** page uses, the stub first
  and before the app's own scripts, so early `Rawrrr.log()` calls are queued.
- Paste them verbatim. Where the template language needs it (JSX, config objects), carry the exact
  stub code over as a string and keep every attribute of the script tag.
- Exactly once per page. Search the built output (`grep -c rawrrr.js dist/index.html` or similar)
  to confirm.
- `data-app-version`: wire it to the build's version where the stack can template it (examples
  below). Skip it when there is no version.

Below, `STUB` is the stub's JavaScript (the text between `<script>` and `</script>`), and `PRJ` and
`SRC` are the project id and the script URL.

## Apps

| Stack | File | How |
|---|---|---|
| Vite (React, Preact, Vue, Svelte, Solid, vanilla) | `index.html` | Paste into `<head>`. Version: `data-app-version="%VITE_APP_VERSION%"`, with `VITE_APP_VERSION` set from `package.json` in `vite.config` (`process.env.VITE_APP_VERSION ??= pkg.version`) |
| Create React App | `public/index.html` | Paste into `<head>`. Version: `%REACT_APP_VERSION%` |
| Angular | `src/index.html` | Paste into `<head>` |
| Next.js App Router | `app/layout.tsx` | In `<head>`: `<script dangerouslySetInnerHTML={{ __html: STUB }} />` and `<script src={SRC} data-project="PRJ" data-app-version={process.env.NEXT_PUBLIC_APP_VERSION} defer />`. Add a `<head>` element to the layout if it has none |
| Next.js Pages Router | `pages/_document.tsx` | The same two elements inside `<Head>` |
| Remix / React Router 7 | `app/root.tsx` | The same two elements in `<head>`, before `<Scripts />` |
| Nuxt | `nuxt.config.ts` | `app.head.script: [{ innerHTML: STUB }, { src: SRC, "data-project": "PRJ", defer: true }]` |
| SvelteKit | `src/app.html` | Paste into `<head>` before `%sveltekit.head%`. Version: `data-app-version="%sveltekit.env.PUBLIC_APP_VERSION%"` |
| Astro | the base layout (`src/layouts/*.astro`) | In `<head>`, as `<script is:inline>STUB</script>` and `<script is:inline src="SRC" data-project="PRJ" defer></script>`. Without `is:inline` Astro bundles and moves them |
| Gatsby | `gatsby-ssr.js` | `onRenderBody({ setHeadComponents })` with the same two elements |
| Eleventy | the base layout in `_includes/` | Paste into `<head>` |
| Plain HTML, several pages | every page, or the shared header include | Paste into each `<head>`; prefer one include if the site has one |
| Server-rendered (Rails, Django, Laravel, Express views, Go templates) | the base layout template | Paste into `<head>`; version from the app's version constant |

## Static sites and books

| Generator | File | How |
|---|---|---|
| mdBook | `theme/head.hbs` | Create it with the two lines; mdBook inserts it into every page's `<head>` |
| Hugo | `layouts/partials/` hook of the theme (`extend_head.html`, `custom_head.html`, `head/custom.html`; see the theme's docs), else copy the theme's `baseof.html` to `layouts/_default/` | Paste into the hook. Version: `{{ site.Params.version }}` if set |
| Jekyll | `_includes/head_custom.html` (just-the-docs), `_includes/custom-head.html` (minima), else `_layouts/default.html` | Paste. On GitHub Pages, version: `data-app-version="{{ site.github.build_revision | slice: 0, 7 }}"` |
| MkDocs (Material) | `overrides/main.html` with `custom_dir: overrides` in `mkdocs.yml` | `{% extends "base.html" %}{% block extrahead %}…the two lines…{% endblock %}` |
| Docusaurus | `docusaurus.config.js` | A tiny inline plugin: `plugins: [() => ({ name: "rawrrr", injectHtmlTags: () => ({ headTags: ["<script>STUB</script>", '<script src="SRC" data-project="PRJ" defer></script>'] }) })]` |
| VitePress | `.vitepress/config` | `head: [["script", {}, STUB], ["script", { src: SRC, "data-project": "PRJ", defer: "" }]]` |

**GitHub Pages project sites** live under `https://<owner>.github.io/<repo>/`. The project's site is
that origin with the path prefix `/<repo>/`. Several books on one origin are separate sites with
their own prefixes; each book can be its own rawrrr project, or one project lists them all.
A custom domain (`CNAME` file) is an origin without a prefix.

## Content-Security-Policy

Look for a CSP in `<meta http-equiv="Content-Security-Policy">`, `_headers` (Netlify, Cloudflare
Pages), `vercel.json`, `netlify.toml`, server middleware (`helmet`), `next.config` headers, or the
web server config. No CSP: nothing to do. With one, add, using the origin of the script URL:

| Directive | Add | Why |
|---|---|---|
| `script-src` | `https://rawrrr.io` and the stub's hash `'sha256-…'` (or the page's nonce on both tags) | the widget bundle and the inline stub |
| `connect-src` | `https://rawrrr.io` | the widget API |
| `img-src` | `https://rawrrr.io blob: data:` | screenshots and ticket images |
| `style-src` | `'unsafe-inline'` if it is missing | the widget styles its Shadow DOM inline; without it the widget renders unstyled. **Ask** before loosening this |

`rawrrr-cli start` prints the entries with the hash filled in. By hand (the exact text between the tags, no
newline):

```sh
printf '%s' 'STUB' | openssl dgst -sha256 -binary | openssl base64   # → 'sha256-<this>'
```

Recompute it whenever the stub changes. Update every place the policy is defined (dev server,
production headers), then reload the page and confirm the console shows no CSP violations.

## Sign-in (`Rawrrr.setUser`)

Put the call where the app already learns about sign-in and sign-out; an auth state listener covers
both, plus a session restored on page load. Always the app's stable, opaque user id as a string,
never an email or name. Guard it so the app works without rawrrr:
`window.Rawrrr?.setUser?.(…)`. Server-side code (route handlers, middleware, server components)
can't call it: it belongs in client code or in the page template.

| Auth | Where | Call |
|---|---|---|
| Firebase Auth | `onAuthStateChanged(auth, (u) => …)` | `window.Rawrrr?.setUser?.(u ? { id: u.uid } : null)` |
| Supabase | `supabase.auth.onAuthStateChange((_e, s) => …)` | `window.Rawrrr?.setUser?.(s?.user ? { id: s.user.id } : null)` |
| Auth.js / NextAuth | a small client component under `SessionProvider`, `useEffect` on `useSession()` | `status === "authenticated" ? { id: String(session.user.id) } : null` (skip while `status === "loading"`); needs the id in the session callback |
| Clerk | client component, `useEffect` on `useUser()` | `isSignedIn ? { id: user.id } : null` (after `isLoaded`) |
| Auth0 SPA / React | after `isAuthenticated` changes | `{ id: user.sub }` / `null` |
| Own API (`/api/me`, a store) | where the store sets and clears the user | `{ id: String(me.id) }` after load or login, `null` after logout |
| Vue / Pinia, Svelte stores | a `watch` / `subscribe` on the user in the store | the same |
| Server-rendered templates (Rails, Django, Laravel, PHP, Go) | the base layout, after the snippet | `<script>window.Rawrrr?.setUser?.({ id: "{{ user.id }}" })</script>` inside the signed-in branch, `…setUser?.(null)` in the signed-out branch; escape the id with the template's own escaping |

One call per moment. If the app already calls it (`project find` shows `calls.setUser`), leave it.

## Language (`Rawrrr.setLanguage`)

Only for app language `auto` when the switcher doesn't keep `<html lang>` current ([menu.md](menu.md), "Languages"). If
it already sets `<html lang>` (or you can make it do so in one line the app wants anyway), no call is
needed: the widget watches `<html lang>` live. Guarded, client-side only:

| Library | Where | Call |
|---|---|---|
| i18next / react-i18next | once after `init`, and `i18n.on("languageChanged", …)` | `window.Rawrrr?.setLanguage?.(lng)` |
| react-intl / FormatJS | where the `locale` passed to `IntlProvider` changes (an effect on it) | `window.Rawrrr?.setLanguage?.(locale)` |
| next-intl, Next.js i18n routing | usually sets `<html lang={locale}>` in the root layout: then nothing; else an effect on `useLocale()` in a client component | `window.Rawrrr?.setLanguage?.(locale)` |
| vue-i18n | `watch(() => i18n.global.locale.value, …, { immediate: true })` | `window.Rawrrr?.setLanguage?.(l)` |
| svelte-i18n | `locale.subscribe((l) => …)` | `window.Rawrrr?.setLanguage?.(l ?? null)` |
| Rails I18n, Django, server-rendered | set `<html lang="<%= I18n.locale %>">` / `{{ LANGUAGE_CODE }}` in the base layout instead | none |

Pass a BCP 47 code (`de`, `pt-BR`; `pt_BR` is accepted); anything else is ignored. `null` hands back
to `<html lang>`. If the app already calls it (`calls.setLanguage`), leave it.
