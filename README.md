<p align="center"><img src="logo.svg" width="120" alt="herdr-claude-accounts logo"></p>

# herdr-claude-accounts

A Herdr.app sidebar mod to **switch between Claude accounts**. Each account is a separate profile folder (`CLAUDE_CONFIG_DIR`).

- One row per account, styled like Herdr's Spaces list: square initial avatar and email; the active account is highlighted. Click a row to make it active.
- The **+** in the header adds an account and starts `claude auth login`.
- Hover a row for **new agent** (opens a Claude agent in that account), **sign out** and **remove**. **sign in** is always visible on accounts that are signed out.
- **sign out** and **remove** ask to confirm. Remove signs the profile out and forgets it; the folder stays on disk. The main profile can't be removed.

The chevron in the header **minimizes** the section to just its title, and expands it back to its previous height. It resizes the mod's own layout block, so the block needs `"min": 42`.

## How it works

The highlighted row is the active account; click another row to switch, or use **+** to add one. Hover a row to see its actions. There is also an optional [top-bar indicator](#active-account-in-the-top-bar-optional).

<p align="center"><img src="preview.png" width="100%" alt="Claude Accounts: example account list with the active one highlighted and row actions"></p>

<p align="center"><sub>Illustration with sample data.</sub></p>

## The Claude mods

Each one works on its own; together they share the account list.

| Repository | What it does |
| --- | --- |
| [herdr-claude-context](https://github.com/gabriel-mend/herdr-claude-context) | Context-window usage per agent, with a compact button |
| [herdr-claude-plan-usage](https://github.com/gabriel-mend/herdr-claude-plan-usage) | Claude 5h / 7d plan rate-limit usage |
| [herdr-claude-accounts](https://github.com/gabriel-mend/herdr-claude-accounts) (this one) | Switch between Claude accounts |

## Easy install (all 3 mods)

Needs Herdr.app, Claude Code, `git` and `python3`. Paste into a terminal; running it again updates the mods.

```sh
(
set -e
MODS="$HOME/.config/herdr-app/mods"
SRC="$HOME/.local/share/herdr-claude-mods"
mkdir -p "$MODS" "$SRC" "$HOME/.claude/hooks"
for m in claude-context claude-plan-usage claude-accounts; do
  if [ -d "$SRC/$m/.git" ]; then git -C "$SRC/$m" pull --ff-only
  else git clone "https://github.com/gabriel-mend/herdr-$m" "$SRC/$m"
  fi
  if [ -e "$MODS/$m" ] && [ ! -e "$MODS/$m/.from-repo" ]; then
    echo "skipped $m: $MODS/$m already exists and was not installed by this script"
  else
    mkdir -p "$MODS/$m"
    cp -R "$SRC/$m/mods/$m/." "$MODS/$m/"
    touch "$MODS/$m/.from-repo"
  fi
done
cp "$SRC/claude-plan-usage/mods/claude-plan-usage/herdr-usage-statusline.py" "$HOME/.claude/hooks/"
python3 - <<'PY'
import json, os
p = os.path.expanduser("~/.claude/settings.json")
s = json.load(open(p)) if os.path.exists(p) else {}
if "statusLine" in s:
    print("statusLine already set: left unchanged (see herdr-claude-plan-usage)")
else:
    s["statusLine"] = {"type": "command", "command": "python3 ~/.claude/hooks/herdr-usage-statusline.py"}
    json.dump(s, open(p, "w"), indent=2)
    print("statusLine added")
PY
)
```

Then add the blocks to a personal layout. Shipped layouts are read-only, so clone one first (`layout.clone`; run `herdr-app commands` for its arguments). Put these inside the sidebar column of your file in `~/.config/herdr-app/layouts/`:

```json
{ "id": "claude-context",    "type": "block", "size": { "weight": 1 }, "min": 42, "content": { "mod": "claude-context" } },
{ "id": "claude-accounts",   "type": "block", "size": { "px": 150 },  "min": 42, "content": { "mod": "claude-accounts" } },
{ "id": "claude-plan-usage", "type": "block", "size": { "px": 96 },   "min": 42, "content": { "mod": "claude-plan-usage" } }
```

Switch to it with `herdr-app do layout.switch --name <your-layout>`. Changing to a layout without these blocks hides the mods.

## Install only this mod

```sh
git clone https://github.com/gabriel-mend/herdr-claude-accounts
mkdir -p ~/.config/herdr-app/mods
cp -R herdr-claude-accounts/mods/claude-accounts ~/.config/herdr-app/mods/
herdr-app check ~/.config/herdr-app/mods/claude-accounts
```

Add it as a block in a personal layout:

```json
{ "id": "claude-accounts", "type": "block", "size": { "px": 150 }, "min": 42, "content": { "mod": "claude-accounts" } }
```

## Active account in the top bar (optional)

The same mod can show the active account (avatar and email) next to the tabs: add a second block with `"props": { "badge": true }`. In your personal layout, replace the `tabs` block with a row that holds both (keep your own `tabs` settings and move its `size` to the row):

```json
{ "id": "topbar", "type": "row", "size": { "px": 42 }, "resizable": false, "children": [
  { "id": "tabs", "type": "block", "content": { "mod": "tabs" }, "size": { "weight": 1 }, "window_drag": true },
  { "id": "active-account", "type": "block", "content": { "mod": "claude-accounts", "props": { "badge": true } }, "size": { "px": 240 }, "window_drag": true }
] }
```

It shows the account selected in this mod; agents already running keep the account they started with.

## Notes

- Profiles are stored in `~/.claude/state/herdr-accounts.json`; [herdr-claude-context](https://github.com/gabriel-mend/herdr-claude-context) and [herdr-claude-plan-usage](https://github.com/gabriel-mend/herdr-claude-plan-usage) read it.
- New profiles start empty (no history, `CLAUDE.md`, MCP servers or skills of the main profile) and get the plan-usage `statusLine` automatically.
- Agents started in a plain terminal use the main profile. Signing out of the main account breaks its already-open agents.

## Tests

No dependencies to install: Python 3 (`unittest`) and Node 20.6+ (`node --test`). From the repository folder:

```sh
python3 -m unittest discover -s tests
node --test tests/mod.test.mjs
```

The Node tests load `main.js` with fake Herdr modules (`tests/stubs.mjs`) and check what is shown and what each click does. They don't test how it looks; for that, run `herdr-app check` and look at the app. The account tests use a temporary `HOME` and a fake `claude`, so your real accounts are never touched.

## Author

<a href="https://www.linkedin.com/in/gabriel-mendonca-pereira/"><img src="https://github.com/gabriel-mend.png?size=200" width="100" alt="Gabriel Mendonça Pereira on LinkedIn"></a>

**[Gabriel Mendonça Pereira](https://www.linkedin.com/in/gabriel-mendonca-pereira/)**

## License

[MIT](LICENSE) © 2026 [Gabriel Mendonça Pereira](https://github.com/gabriel-mend) · [LinkedIn](https://www.linkedin.com/in/gabriel-mendonca-pereira/)
