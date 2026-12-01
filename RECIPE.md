# Claude Accounts

A sidebar section titled "Accounts" for switching between several Claude accounts, each in its own profile folder: one row per account with a colored initial and email, the active one highlighted, a **+** to add another, and an optional top-bar badge naming the active account. (`preview.png` is an illustration with sample data.)

![Claude Accounts](preview.png)

## What you see

- Background `chrome`, a 1px top border (`border`), base text 13px.
- Header, 41px (16px left, 10px right, 14px top, 5px bottom padding): "Accounts" at 11.5px medium in `dim`; at the right two 26px buttons, radius 6: **+** and a chevron, 14px icons.
- A scrolling list, 8px side padding, 2px between rows. Rows are 30px, radius 8, 9px gaps: an 18px square (radius 5, 10.5px bold white initial), then the email, or the account name when signed out. Square colors: `#22a99a`, `#e3814f`, `#5b8def`, `#8b7cf6`, `#3fae6a`, `#d9649a`, picked from the account id.
- Row actions are 18px tags, radius 5, 10.5px semibold on `raised`.
- Badge (`props: { "badge": true }`): right aligned, 12px side padding, a bottom border, the same square and the active email at 12px `muted`, or `<name> · not signed in`.

## How it behaves

- Agent status (working, blocked, done, idle) does not change this section.
- The active row has the `selected` background and `foreground` text. Clicking a row makes it active. The tooltip shows the email or "Not signed in".
- Hovering a row swaps the email for the account name and shows **new agent** and **sign out** (signed-in accounts) and **remove** (any account but the main one). **sign in** always shows on signed-out accounts.
- **new agent** opens a tab running `claude` with that profile as `CLAUDE_CONFIG_DIR`. **sign in** runs `claude auth login` first.
- **+** creates the next profile `~/.claude-acctN`, makes it active and opens a tab for sign-in.
- **sign out** and **remove** turn into "confirm?" in `working`; a second click within 4s does it. Remove signs out and forgets the account; the folder stays on disk.
- The chevron shrinks the mod's own layout block to 42px (header only), and restores it. It is hidden when the mod is not a layout block.
- The list refreshes every 4s. Agents already running keep the account they started with.

## Built from

- A personal layout block: `{ "id": "claude-accounts", "type": "block", "size": { "px": 150 }, "min": 42, "content": { "mod": "claude-accounts" } }`. No keys.
- Optional badge, beside the tabs in a 42px row: `{ "id": "active-account", "type": "block", "content": { "mod": "claude-accounts", "props": { "badge": true } }, "size": { "px": 240 }, "window_drag": true }`.
- `mods/claude-accounts/`: `main.js`, `mod.json` (`"place": "none"`), `acct.py`, `common.py`. Uses the shipped plus and chevron icons in `mods/workspace-chrome/`.
- `herdr`: `exec`, `theme`, `appHome`, `checking`, `run`, `props`, `layout`, `shared`, `setShared`. Commands: `tab.new`, `layout.resize`. Shared key: `claude-accounts.size`.
- **Runs programs:** `python3 acct.py` (`list` every 4s; `set-active`, `add`, `remove`, `logout`), `claude auth logout`, and in new tabs `claude` and `claude auth login`. Signing in is done by Claude Code and uses the network; the mod itself makes no requests.
- **Files outside its folder:** reads the account in `~/.claude.json` and `<profile>/.claude.json`; writes `~/.claude/state/herdr-accounts.json`; creates `~/.claude-acctN/` with a `settings.json` whose `statusLine` points to `~/.claude/hooks/herdr-usage-statusline.py` (installed by the Claude Plan Usage mod). It does not read or copy tokens.

## Watch out

- Without Claude Plan Usage installed, a new profile's `statusLine` points to a missing script.
- New profiles start empty: no history, `CLAUDE.md`, MCP servers or skills from the main profile.
- The main profile is the default location, so sign it out with `CLAUDE_CONFIG_DIR` unset. Doing so breaks its already-open agents.
- Row buttons must call `cx.stop_propagation()` so they don't also switch accounts.
- Needs `python3` and the `claude` command. The layout block needs `"min": 42`. Shipped layouts are read-only: clone one first.
- If the folder is renamed, update `MOD` and the `mods/claude-accounts/` paths in `main.js`.

## Done when

- `herdr-app check` passes on `mods/claude-accounts`.
- The main account's row shows its email.
- **+** adds a row and opens a tab that starts the Claude sign-in.
- Clicking a row highlights it, and the badge (if added) follows.
- **sign out** and **remove** do nothing until confirmed.
- The chevron leaves only the header, and a second click restores the height.
