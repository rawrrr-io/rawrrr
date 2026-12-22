# After the tiger: the choices

Each part stands alone; read only the one the user picked. `<id>` is the project, `<server>` is the
rawrrr server from `start` (normally `https://rawrrr.io`). The rules in [SKILL.md](SKILL.md) apply.

## Who sees the tiger

**Ask** (header "Audience"), recommended first: **Signed-in users only** (Recommended when the app has
its own sign-in: fewer strangers, and a stable identity for the spam protection), **Everyone**
(Recommended when it has none), **Only your team** (rawrrr members, through a member link).

For signed-in users, **add the code first, switch after**, or the tiger disappears for everybody,
the developer included:

1. Find the one place where the app learns who is signed in and the one where it forgets them (an auth
   listener is best: it also covers a restored session). Examples: [frameworks.md](frameworks.md), "Sign-in".

   ```js
   window.Rawrrr?.setUser?.(user ? { id: String(user.id), name: user.displayName, email: user.email } : null);
   ```

   - `id` is the app's own stable, opaque id. Never an email, name or phone number. Only a hash leaves
     the page.
   - Pass `name`, `email` and `login` when the app shows them anywhere. They are never sent: the widget
     only removes them from what it records.
   - Mark account menus and profile pages with `data-private`: clicks there are recorded without text
     and screenshots black them out.
   - One call per moment, no duplicates. Server-rendered: in the base layout, in the signed-in and
     signed-out branches.
2. `rawrrr-cli project set <id> --audience signed-in` (or `everyone`, `members`). No deploy needed.
3. Sign in to the app and check: `rawrrr-cli project check <id> --wait-for widget:<address>`.

## Languages

- **A switcher that keeps `<html lang>` current:** nothing to do; the widget follows it live.
- **A switcher that doesn't:** one guarded call where the language changes and once at start:
  `window.Rawrrr?.setLanguage?.(locale)`. Examples: [frameworks.md](frameworks.md), "Language".
- **No switcher:** a fixed language, the one the interface is written in (not a boilerplate `<html lang>`):
  `rawrrr-cli project update <id> --app-language <code>`.
- **The team writes in another language than the app:** `--ticket-language <code>`, and **ask** about
  the AI translator: **Turn it on (Recommended)**: reports arrive in the team's language with the
  original below, and replies show in the reporter's language, marked as AI translations; it runs on
  the project's Anthropic key and its daily budget. Or **Keep one language**. Then `--translator on|off`.

## AI key

**Ask** how to add it, and go on whatever the answer: **In the dashboard (Recommended)**: paste it at
`<server>/app/p/<id>?tab=key`; **From my secret manager**: the user runs, in their terminal or with `!`,
`op read "op://<vault>/<item>/credential" | rawrrr-cli key set <id>` (prints only the last four
characters). Never look at the key. `rawrrr-cli project check <id>` (item `key`) says whether one is set.

## Board

`rawrrr-cli board list <id> --json` lists the boards that could serve the project, what linking adds and
a recommendation. **Ask** (header "Board"), at most 4 options, with the lanes as `preview`: **Use
"<board>"** (at most two; rawrrr renames and removes nothing), **Create a new board**, **No board**
(labels carry the status). Recommend the board the repo already uses. Then `board link <id> <url>` or
`board create <id> [--title "…"]`.

- No `gh`: don't install it; the dashboard (`<server>/app/p/<id>`) can link a board later.
- An error that says `gh auth refresh -s project`: ask the user to run `! gh auth refresh -s project`.
- The bot can't reach the board (personal accounts often): **ask**: **No board for now**
  (Recommended) or **A new board in the organisation**.

## Put it live

1. Ship the change the way this project does it.
2. The live address must be among the project's: `rawrrr-cli project update <id> --add-site https://…[/prefix/]`
   (`--site` would replace the whole list). `https://myapp-*.vercel.app` covers preview deploys. GitHub Pages
   project sites are `https://<owner>.github.io/<repo>/`.
3. `rawrrr-cli project check <id> --wait-for widget:https://… --open`. If nothing comes, it says why.
4. Optional: `data-app-version` on the script tag ([frameworks.md](frameworks.md)), so reports name the version.
5. A public repo can have a private one behind "Send privately instead": `project update <id>
   --fallback-repo owner/name`. Code in another repo than the issues: `--code-repo owner/name`.

## AI loop

Off by default. Run `/rawrrr:loop-setup` (or read `../loop-setup/SKILL.md` when the plugin was installed
in this session); it asks how the loop wakes up.

## Environment

For the local runner: a fixed setup (tools, dependencies, services, checks) in which it builds, tests and
previews fixes for this project. Only when `rawrrr-cli runner --help` succeeds; follow what it prints.

## Gaps from `project find`

| Gap | Fix |
|---|---|
| `sign-in`, `server-mismatch` | Run `signIn` from the output, then `project find` again |
| `membership` | Another workspace's project: ask for an invite at `<server>/app`. Never a second project |
| `project`, `snippet`, `stub`, `widget-hidden` | `rawrrr-cli start --json` handles them |
| `stub-outdated` | Replace the stub line with the one from `rawrrr-cli project snippet <id>`; the script tag stays. Recompute the CSP hash if the app pins one |
| `set-user`, `set-user-signout` | "Who sees the tiger", point 1 |
| `instrumentation` | [instrument.md](instrument.md) |
| `no-ping` | "Put it live", point 3 |
| `board`, `key` | Offers only, never a reason to call it unfinished |

A snippet of another project or server than expected: **ask** before replacing its `data-project` and
`src` in place. Never add a second copy.
