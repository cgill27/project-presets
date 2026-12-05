# project-presets

A [Herdr](https://herdr.dev) app mod: a project picker where each project is a local git checkout with its own settings. Press `ctrl-alt-p` (`cmd-alt-p`, ⌘⌥P, on macOS; `cmd-p` is already herdr's own space picker there), fuzzy-search, Enter. Per project you choose whether to open the checkout or a fresh worktree (always, ask for a branch name, or never), the branch-name template, whether to fetch first, which agent to start with which arguments and first prompt, setup commands and extra tabs.

You don't have to enter your projects by hand: point the picker at the folder you keep your repositories in and every git checkout under it is listed, ready to open. A repository can also carry its own settings in `.herdr/project-presets.json`, so everyone who clones it opens it the same way.

![A tour of project-presets: pick a project, name the branch, and get a new worktree with the agent running; then scan a folder so every checkout is listed, and review a repo's own preset file before using it](docs/tour.gif)

## Getting your projects in

There are four ways, and they mix freely. Each is described in full under [Screens](#screens).

| You want | Do this |
|---|---|
| Every repository you have, at once | Press **alt+f** (**⌘F**), or click **Scan…**, and add the folder that holds them, such as `~/code`. Every git checkout under it (up to 3 folders down) appears under **Found in your folders** and opens with your Template's settings. Nothing is written until you save one. See [Scanning a folder for projects](#scanning-a-folder-for-projects). |
| A repository that sets itself up | Commit a `.herdr/project-presets.json` to it: agent, first prompt, setup commands, extra tabs, layout, worktree and git settings. **Write repo preset** in the editor makes the file from a project you already have. Anyone who scans or adds that repo is shown what the file sets and can use it. See [A preset file in the repository](#a-preset-file-in-the-repository). |
| One project with its own settings | **Add project** (**alt+n**), **Browse…** to the folder, save. If the folder has a preset file, the editor starts filled in from it. Set the **Template** first and every new project starts from it. See [Adding and editing a project](#adding-and-editing-a-project). |
| The list you had on another machine | **Import / export…** (**alt+x**): export there, import here. See [Importing and exporting your config](#importing-and-exporting-your-config). |

The quickest start on a new machine: open the picker, edit the **Template** once (your agent, layout and worktree mode), then scan your code folder. Every project you have is now one Enter away.

## Screens

Every view of the popup. The projects shown are demo data.

### Project list

Type to filter; the match is fuzzy and covers the name, the group and the folder name. Open spaces come first, then pinned projects (★), then recent ones. Each row ends with what Enter will do: `worktree` (always a new one), `worktree?` (asks for a branch name) or `checkout` (opens the folder itself). Scroll with the wheel or the arrow keys.

A project whose checkout is already open as a space is not opened twice: Enter on it (when it opens the checkout) and Shift+Enter switch to that space. To get one more space on the same checkout, press **Ctrl+Enter** (**⌘Enter** on macOS) or click **New space** in the detail card, which shows when a space is open. The new space is named after the project with a number (`myproject 2`). The fetch, the fast-forward and the setup commands are skipped for it, since the open space is using the checkout.

![Project list](docs/screenshots/01-project-list.png)

| Search by name (`apgw`) | Search by group (`pers`) |
|---|---|
| ![Search by name](docs/screenshots/02-search-name.png) | ![Search by group](docs/screenshots/03-search-group.png) |

### Removing a project

Delete asks once, then removes the project from the list. Its folder and worktrees stay.

![Delete confirmation](docs/screenshots/04-delete-confirm.png)

### Opening a project

A project in `ask` mode asks for a name and shows the branch it will create before you press Enter. While it works the popup lists each step, then closes.

| Branch name | Starting |
|---|---|
| ![Branch name](docs/screenshots/05-branch-name.png) | ![Starting](docs/screenshots/06-starting.png) |

When it finishes you land in a new space on the new worktree, with the agent already running and your prompt sent. The space is named after the project and branch, and the sidebar nests it under the repository.

![The result: a new space on cgill27/2026-10-30-add-search-page with Claude Code running and the first prompt answered](docs/screenshots/15-result.png)

### Sections and the detail card

The list is split into **Open now**, **Pinned** and **Everything else** (no headers while you search, or when only one group has projects). Each row starts with an avatar drawn like herdr's sidebar draws a space: a tile in the space's own color with the project's initial (an outline for a project with no open space). Then come the agent icon and, when git details are on, its branch, a `N changed` chip when files are modified, and `N wt` for linked worktrees. The git details run git in every project each time the picker opens; turn them off with `"gitInfo": false` next to `projects` in `~/.config/herdr-app/data/project-presets.json` (the card then also drops its Branch, Changes and Worktrees rows). An open space gets a status stripe on the left edge, and the marker pulses while its agent is working. Typing highlights the letters that matched, and the search box counts matches (`3 of 12`).

**The toolbar** under the search box holds the buttons: Add project, then Duplicate, Worktrees, Edit and Delete for the highlighted project (it says "acts on <name>"), and at the right Scan…, Import / export…, the Launcher button and Show/Hide details. Each has a key, listed in the line at the bottom. **Settings** and a **×** that closes the picker sit in the heading, beside Esc; every other screen has the × too.

**The detail card** sits beside the list: agent, branch, changes, worktrees, when you last opened the project, and the layout choices as small pictures of their panes (click one, or press **ctrl+alt+L**). It says what Enter will do ("Enter asks for a branch name and opens agent + terminal below") and holds the Open, Checkout and (for a project with an open space) New space buttons. Hide it with **ctrl+alt+I** (**⌘⌥I** on macOS) or the Hide details button, if it is too large or not wanted; the choice is remembered. Without it the layout choice sits under the list as text chips and the buttons sit under the list. The popup is 1060 px wide; narrow `overlay.width` in `mod.json` if you never use the card.

**If the picker is slow or the app's CPU jumps when you open it, update herdr-core.** Older versions of herdr-core burned a full CPU core while this popup (and any popup like it) was open; the herdr-core release notes mention the fix. If you can't update, hide the card and set `"gitInfo": false`.

| The card, with a layout picked for this launch | The card hidden |
|---|---|
| ![The detail card with a layout picked for this launch](docs/screenshots/18-layout-picked.png) | ![The list with the detail card hidden](docs/screenshots/17-details-hidden.png) |

### Pane layouts

A project can open its space with more than the agent: a terminal below it, a file manager beside it, a log tail. Click a layout's card under **Startup → Pane layout** in the project's editor (each card shows a small picture of its panes), or press **ctrl+alt+L** (**⌘⌥L** on macOS) in the list or the branch-name step to pick one for this launch: it steps through none (the agent alone) and then every layout. A selector under the projects shows them all with the one this launch will use lit, and it briefly turns bold with an accent ring after each change.

Two layouts ship: `agent-terminal` (a shell below the agent) and `agent-side-terminal` (a shell to its right). Add your own, or replace one of those, with a `layouts` list in `~/.config/herdr-app/data/project-presets.json`, next to `projects`:

```json
{
  "layouts": [
    {
      "name": "coding",
      "label": "Agent, files and a terminal",
      "panes": [
        { "type": "agent" },
        { "name": "files", "type": "command", "command": "yazi .", "direction": "right" },
        { "name": "term", "type": "shell", "direction": "down", "from": "agent" }
      ]
    }
  ],
  "projects": []
}
```

The first pane is always the agent. Every other pane needs a `direction` (`right` or `down`) and splits the previous pane, or the pane named in `from`. `type` is `shell` (your shell), `command` (runs `command`) or `agent`. All panes start in the project's folder, or the new worktree. Herdr splits evenly; sizes can't be set. A bad layout is reported before anything is created, and if a split fails the space still opens with the panes made so far. Saving a project from the editor keeps your `layouts`.

### Keeping the sidebar tidy

Herdr nests a worktree's space under its repository's own space, but only while the repo's space is open. Two settings in a project's **Worktree** section control how that looks:

- **Open the repo's space first:** when you open a worktree and the project's main checkout isn't open as a space, the mod opens it first (a plain shell, no agent). The new worktree space then nests under it, so each project is one row with its worktrees beneath it. Off by default.
- **Space name:** a template for the worktree space's name. The default `{name} · {branch}` gives `Docs Site · cgill27/2026-10-30-add-search-page`; once nested, `{slug}` (just `add-search-page`) or `{branch}` is shorter and easier to read. You can use `{name}`, `{branch}`, `{slug}`, `{user}`, `{date}` and `{repo}`.

![A worktree space nested under its repo's space, named by its slug](docs/screenshots/16-nested-worktree.png)

### Adding and editing a project

Settings are split into four sections.

| Project | Worktree |
|---|---|
| ![Editor, project](docs/screenshots/07-editor-project.png) | ![Editor, worktree](docs/screenshots/08-editor-worktree.png) |
| **Git** | **Startup** |
| ![Editor, git](docs/screenshots/09-editor-git.png) | ![Editor, startup](docs/screenshots/10-editor-startup.png) |

**Add project** opens the same editor with empty fields; Browse… picks the folder.

![Add project](docs/screenshots/11-add-project.png)

### The template, and duplicating a project

The last row of the list is a **Template**: a project with no folder and some starting settings (Claude Code, the agent + terminal-below layout, ask for a branch name). It is a starting point, not something you open.

![The Template row selected: its card and Use template](docs/screenshots/19-template.png)

- **Make your defaults once.** Select the Template and press **alt+e** (**⌘E**), set the agent, layout, worktree and git settings you want your projects to share, and save. A saved template has no folder, so saving never asks for one.
- **Change the Template later, and apply it to your projects.** When you save the Template after changing an agent, layout, worktree or git setting, and you have other projects, the editor asks: **Apply to all N projects**, **Only the template**, or **Keep editing**. Applying writes just the settings you changed (listed in the question), so each project keeps its own name, folder, group, pin and every other setting. Changing only the Template's name or group asks nothing.
- **Make a project from it.** Select the Template and press **Enter** (or click Use template). The editor opens on a new project with the template's settings; give it a name and a folder (Browse…) and save. The Template stays for the next one. Once you have saved the template, **Add project** (**alt+n**) starts from its settings too. The save button there reads **Add project** and needs a folder. If you meant to change the Template itself, click **Save to template**: your changes are saved to the Template and no project is added.

  ![New project from the template: Add project needs a folder, Save to template changes the template](docs/screenshots/28-new-from-template.png)

- **Duplicate any project** with **alt+u** (**⌘U**) or the Duplicate button. The editor opens on a copy named `<name> copy` (then `copy 2`, …) with the same folder and settings, not pinned; change what differs and save. It is the quick way to open one repository with another agent, layout or worktree mode.
![Duplicating a project: the editor opens on a copy](docs/screenshots/20-duplicate.png)

- **Remove the template** with Delete if you don't want the row; it stays gone. To bring it back, delete `"hideTemplate"` from `~/.config/herdr-app/data/project-presets.json`.

### Settings: text size

**Settings** (**alt+s**, **⌘S**; the button is in the heading of the project list) holds what you would otherwise set by hand:

- **Text size**, from 80% to 150% in steps of 10 (**A−**, **A+**, **Reset**; or hold alt, ⌘ on a Mac, and press `-`, `=` or `0`). Text, rows, buttons, boxes, icons and the detail card's width all follow, so the picker can be made compact on a small laptop screen or larger on a big one. It is kept for next time, on this machine. Herdr's own zoom scales the whole app, the picker included; this changes only the picker.
- **Detail card** shown or hidden (the same as ctrl+alt+I).
- **Git details** on or off (the same as `"gitInfo"` in `project-presets.json`).

![Settings: text size, detail card and git details](docs/screenshots/26-settings.png)

The popup's own width is decided by herdr when it opens, so it is not in Settings: it is `overlay.width` in the mod's `mod.json` (1060 px). A value up to 1 is a share of the window, so `0.9` follows any screen.

### Scanning a folder for projects

You don't have to add projects one by one. **Scan…** (**alt+f**, **⌘F**) opens the Scan folders screen, which takes the folder you keep your repositories in, such as `~/code`, and from then on every git checkout under it (up to 3 folders down) is in the picker under **Found in your folders**.

- **A found project opens straight away** with your Template's settings: Enter, and you get the worktree, the agent and the layout the Template says. The base branch is asked of git (the remote's default branch), so a repo on `master` works without setting anything.
- **Nothing is written for it.** Found projects are not in your data file. **Save as project…** (**alt+e**) opens the editor on one so you can give it settings of its own; saved, it moves up to your own projects.
- **Hide** (**alt+d**, twice) drops one from the list without touching the folder. "Show N hidden again" on the Scan folders screen brings them back.
- Hidden folders, `node_modules`, linked worktrees and submodules are skipped, and a checkout inside another checkout is not listed. The scan is kept for 30 seconds between openings; **Scan again** asks at once. Set `"depth"` (1 to 6) in `"scan"` in `project-presets.json` to look deeper or shallower. Scan folders are not part of an export.

| Scan folders | Found projects in the list |
|---|---|
| ![Scan folders: one folder added, twelve checkouts found](docs/screenshots/23-scan-folders.png) | ![The list with a Found in your folders section; one row has a repo preset to review](docs/screenshots/24-found-projects.png) |

### A preset file in the repository

A repository can carry its own settings in **`.herdr/project-presets.json`**, so everyone who clones it opens it the same way without filling in the editor:

```json
{
  "name": "Docs Site",
  "worktree": { "mode": "ask", "branchTemplate": "{user}/{date}-{slug}" },
  "git": { "base": "develop" },
  "startup": {
    "agent": "claude",
    "setup": ["npm ci"],
    "tabs": ["npm run dev"],
    "layout": "coding"
  },
  "layouts": [
    { "name": "coding", "label": "Agent and a terminal", "panes": [{ "type": "agent" }, { "type": "shell", "direction": "down" }] }
  ]
}
```

Every key is optional and means what it does in a project: `name`, `group`, `worktree` (`mode`, `branchTemplate`, `root`, `spaceName`, `repoSpace`), `git` (`fetch`, `remote`, `base`, `fastForward`), `startup` (`agent`, `args`, `prompt`, `promptMode`, `setup`, `tabs`, `layout`) and `layouts`. What the file leaves out comes from your Template.

- **Making one:** open a project in the editor and click **Write repo preset**. It writes that project's shared settings (and the layout it names, if it is one of yours) to the repo; commit the file. Your folder, pin, worktree folder and space name are left out.
- **Using one, in a found project:** the row says `repo preset: review`. Enter shows everything the file sets, with the commands that would run on your machine highlighted, and three buttons: **Use these settings** (**alt+t**), **Ignore the file**, **Back**. Nothing runs before you answer, and Enter alone never answers. Your answer is remembered for that exact file; if the file changes you are asked again.
- **Using one, when adding a project:** **Browse…** to a folder that has the file fills the editor from it. Read the Startup section, change what you like, and save. A saved project keeps its own settings from then on and does not follow later changes to the file.
- A file that isn't valid is reported on the row and the card, and the project opens with your Template's settings.

| Reviewing a repo's preset file | Writing one from a project |
|---|---|
| ![The review screen: every setting the file makes, with the commands that would run highlighted](docs/screenshots/25-repo-preset-review.png) | ![The editor after Write repo preset: the file was written to the repo](docs/screenshots/27-write-repo-preset.png) |

### Importing and exporting your config

![Import and export config](docs/screenshots/21-import-export.png)

**Import / export…** (**alt+x**, **⌘X**) opens a screen with a file box (default `~/Downloads/project-presets-config-<date>-<time>.json`, so each export gets its own file; Browse… picks the folder) and three buttons:

- **Export** writes your whole project list, your layouts and your settings to that file. Paths under your home folder are saved as `~`, so the exported file works on a machine with a different user name. If the file already exists, Export asks you to click again before it replaces it.
- **Import: merge** adds the projects in the file that you don't have (same name and folder) and any layouts with new names. Yours are never changed or removed.
- **Import: replace** makes your list exactly the exported file. It asks you to click again, and first saves your current file as `project-presets.json.bak` next to it.

After an import the screen lists any project whose folder doesn't exist on this machine; go back (**alt+b**, **⌘⌥B** on a Mac) and press **alt+e** on it to point it at the right folder. To move to a new machine: Export on the old one, copy the file across, Import on the new one (merge is enough if it's empty).

### Cleaning up worktrees

Worktrees lists a project's linked worktrees with whether each is merged into the base branch, has uncommitted changes, or is open in a space. Tick the ones to remove, or Tick merged for every merged, clean one. Removing asks once more. Worktrees with uncommitted changes are never removed, and a branch is deleted only when it is merged.

| List | Merged ticked | Confirm |
|---|---|---|
| ![Worktrees](docs/screenshots/12-worktrees.png) | ![Ticked](docs/screenshots/13-worktrees-ticked.png) | ![Confirm](docs/screenshots/14-worktrees-confirm.png) |

## Requirements

- **Herdr:** `herdr-app` and `herdr-core` (`hc`) installed and running. Built and tested with `herdr-app 0.1.12` and `hc 0.1.17`. With an `hc` older than 0.1.16 the picker can use a full CPU core (see Troubleshooting).
- **git** 2.7 or newer, since worktrees are used (tested with 2.56). Each project must be a local git checkout.
- **The agents you use**, on your `PATH`: the picker starts them by command (`claude`, `codex`, `opencode`, `hermes`, `pi`, or any other you set), and `hc` types prompts into them. A project whose agent command is missing opens a space but the agent does not start. Setup commands and extra tabs run in your shell, so anything they call must be installed too.

## Install

Copy `mods/project-presets/` to `~/.config/herdr-app/mods/` and merge `keys.json` into `~/.config/herdr-app/keys.json`. It binds `ctrl-alt-p` for Linux and Windows and `cmd-alt-p` for macOS (`cmd-p` is herdr's built-in space picker); change either to any key you like, since the key lives in your own `keys.json`, not in the mod. Inside the picker the shortcuts (add, edit, worktrees, delete) take alt, ctrl or cmd, and every one has a button too. Or ask your agent to install it from this repo; `RECIPE.md` describes the whole mod.

**The clickable Projects button (optional).** The key combo always works. For a button as well:

1. Copy `mods/project-presets-launcher/` to `~/.config/herdr-app/mods/` (next to `project-presets`).
2. Open the picker and click **Launcher: add to layout** in the toolbar. herdr's own layouts can't be changed by a mod, so this makes a copy of the layout you are using (`<name>-launcher`), adds the button to it and switches to the copy. Your original layout is not touched. If step 1 was skipped, the picker says so and changes nothing. It works on macOS, Linux and Windows.
3. From then on the same toolbar button reads **Launcher: sidebar** and cycles the place (below).

To do step 2 by hand, or to put the blocks in a layout of your own, add three small blocks to a layout of your own (clone a shipped one first: `herdr-app do layout.clone '{"name":"main","as":"main-launcher"}'`). Each block is `{ "id": "pp-launch-<slot>", "type": "block", "size": { "px": N }, "content": { "mod": "project-presets-launcher", "props": { "slot": "<slot>" } } }`:

| slot | id | px | where it goes |
|---|---|---|---|
| `sidebar` | `pp-launch-sidebar` | 36 | at the foot of the Spaces section: wrap `spaces` in a column (`spaces` weight 1, then this block). Or put it in the sidebar column just above `sidebar-footer` for the bottom of the sidebar |
| `status` | `pp-launch-status` | 96 | beside the status block: wrap `status` in a row (`status` weight 1, then this block) |
| `tabs` | `pp-launch-tabs` | 36 | beside the tabs block: wrap `tabs` in a row (`tabs` weight 1, then this block) |

Only one shows. Choose it with the **Launcher: sidebar / status bar / tab bar / off** button in the picker's toolbar (it cycles); the choice is kept and the other two hide their blocks. The default is the sidebar, at the foot of the Spaces section. If the toolbar button says **Launcher: add to layout**, the layout you are using has no launcher blocks yet; click it (step 2).

![The Projects button at the foot of the Spaces section in the sidebar](docs/screenshots/22-launcher-button.png)

Projects live in `~/.config/herdr-app/data/project-presets.json`; add them with the Add project button.

## Updating

Herdr doesn't update community mods for you, so how you update depends on how you installed. Your projects live in `~/.config/herdr-app/data/project-presets.json`, outside the mod folder, so an update never touches them.

**Installed as a symlink to a clone (easiest).** Install it this way once:

```sh
git clone https://github.com/cgill27/project-presets.git ~/code/project-presets
ln -s ~/code/project-presets/mods/project-presets ~/.config/herdr-app/mods/project-presets
ln -s ~/code/project-presets/mods/project-presets-launcher ~/.config/herdr-app/mods/project-presets-launcher   # only if you use the Projects button
```

Then update with a pull. Herdr reloads a mod as soon as its files change, so there is nothing to restart:

```sh
git -C ~/code/project-presets pull --ff-only
```

A pull follows `main`, which has the newest changes. To stay on a release instead, check out its tag; the [releases page](https://github.com/cgill27/project-presets/releases) lists them with their notes:

```sh
git -C ~/code/project-presets fetch --tags
git -C ~/code/project-presets checkout v1.1.3
```

To move to a later release, run the same two lines with its tag. To follow `main` again, run `git -C ~/code/project-presets checkout main` and then the pull above.

**Installed by copying the folder.** Get the new version (a clone you have pulled, or the zip from the [latest release](https://github.com/cgill27/project-presets/releases/latest)) and replace the installed folder, keeping the `.d.ts` files herdr generates there:

```sh
rsync -a --delete --exclude='*.d.ts' ~/code/project-presets/mods/project-presets/ ~/.config/herdr-app/mods/project-presets/
# only if you use the Projects button, update its mod too:
rsync -a --delete --exclude='*.d.ts' ~/code/project-presets/mods/project-presets-launcher/ ~/.config/herdr-app/mods/project-presets-launcher/
```

**Check the release notes.** The key bindings in `keys.json` are merged into your own `~/.config/herdr-app/keys.json`, so an update never changes them. When a release changes a key, the notes say so; edit your file by hand.

## Troubleshooting

Only errors are logged by default. Debug logging is **off** unless you turn it on.

**Esc closes the whole popup instead of going back.** Herdr closes a popup on Esc itself and never passes the key to the mod, so the picker can't use it to go back. Use **alt+b** (**⌘⌥B** on a Mac, since herdr uses ⌘B itself) to go back one screen (from the editor, Worktrees, Import / export…), or click Back / Cancel. Esc still closes the picker, and so does the × beside the key hints at the top right of every screen.

**The shortcut does nothing right after launching herdr-app with no space open.** The window has no pane to hold the keyboard yet, so herdr doesn't see the key. Click once in the window (the "No space open." area), then press the shortcut; once you've had a space open it keeps working. This is herdr-app, not the mod: the shortcut is handled by herdr before the mod runs. Running `herdr-app do mod.open '{"name":"project-presets"}'` from a terminal is another way to open the picker.

**The picker is slow to open, keys lag, or `herdr-app` uses a lot of CPU while it is open, and you may see "This view could not be re-rendered … interrupted".** This is an old herdr-core bug, not the mod: with an older core, `herdr-app` used a full CPU core whenever a popup like this one was open, and herdr cut slow draws off. It is fixed in a later herdr-core (see its release notes). Update it (`hc update`, or your package manager if herdr was installed with one) and restart herdr-app. On herdr-core `hc 0.1.16` with `herdr-app 0.1.11` the picker used about 10% CPU while open, against about 99% before the update. If you cannot update, hide the detail card (ctrl+alt+I, ⌘⌥I on macOS) and set `"gitInfo": false` next to `projects` in `project-presets.json`.

**Where the log is:** `~/.config/herdr-app/data/project-presets.log` (the last 64 KB are kept). Errors also appear in the popup.

**Turn debug logging on** to capture a problem:

1. Create the flag file:

   ```sh
   touch ~/.config/herdr-app/data/project-presets.debug
   ```

2. Close and reopen the picker (`ctrl-alt-p`). The flag is read each time the picker opens, so no restart is needed.
3. Reproduce the problem. With debug on, the log records every key, click, git command (with exit code and the first line of any error), and the steps of sending a prompt to an agent.
4. Attach the relevant lines of the log to your issue. Remove private paths or names you don't want to share first.

**Turn it off again:**

```sh
rm ~/.config/herdr-app/data/project-presets.debug
```

To start a fresh log before reproducing, empty it with `: > ~/.config/herdr-app/data/project-presets.log`.

## Development

`node --test test/` runs the tests (helpers, git, config, log and the picker's view, folder scanning and repo preset files, against real temporary git repos and stand-ins for `herdr` and gpui; how things look still needs a check by eye); `herdr-app check mods/project-presets` checks the mod. The `.d.ts` files in the mod folder are copied from `~/.config/herdr-app/` and not committed.

See [CONTRIBUTING.md](CONTRIBUTING.md) to contribute.

Setup commands and extra tabs run shell commands from your config, so read a shared config before using it. A repo's `.herdr/project-presets.json` is never used until you have seen what it sets and said to use it.
