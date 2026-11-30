# Herdr

Herdr is a desktop workspace for terminals and coding agents. This repository is an unofficial personal fork of [herdrdev/herdr-app](https://github.com/herdrdev/herdr-app), maintained by `xuhuanhello`. The fork adds its own release packages and uses the existing terminal protocol and data layout. Its matching [herdr-core fork](https://github.com/xuhuanhello/herdr-core) provides Core builds.

## Install from this fork

Open [this fork's GitHub Releases](https://github.com/xuhuanhello/herdr-app/releases) for Apple Silicon and Windows x64 downloads. Each release includes `SHA256SUMS` so you can check the downloaded file.

- **Apple Silicon.** Open `Herdr.dmg` and drag `Herdr.app` to Applications. The macOS tarball is the app updater's package.
- **Windows x64.** Extract the Windows archive and open `herdr-app/herdr-app.exe`. Keep the folder together so the updater can identify it.

When setup asks for Core, select **Install it for me** or use the [Core fork installation instructions](https://github.com/xuhuanhello/herdr-core#install-from-this-fork). On macOS the standard SSH entry is `~/.local/bin/herdr-core`.

For other platforms, see [Build from source](#build-from-source) or the [upstream installation guide](https://github.com/herdrdev/herdr-app#install) for Herdr's own builds.

## Upgrade an existing installation

1. Quit the desktop app. The Core process continues running its terminals.
2. On the first switch to a Developer ID release, update Core with the fork installer so the new release can verify its own signing identity.
3. On macOS, open the fork's `Herdr.dmg` and replace `Herdr.app` in the same Applications folder. Open the app and confirm your existing spaces and sessions appear. The app reads `~/.config/herdr-app` by default, or the existing `HERDR_APP_HOME` if you set one.

The first switch from a temporary signature to Developer ID can require granting macOS permissions again. Later Core updates use `hc update` as usual.

## Find your work

A **space** holds work on one machine, usually in one repo. Each space has **tabs**. Split a tab into **panes** to put terminals or mod panels beside each other.

An unnamed space follows its first terminal's folder. Name a space or tab when you want a label that stays.
New tabs start in the focused terminal's folder.

The agents sidebar brings agents from your spaces into one list, including workers started by another agent.
Agents that report status show as:

- **Working:** still busy.
- **Blocked:** waiting for you.
- **Done:** finished while you were looking elsewhere.
- **Idle:** not working, or a finished agent you have looked at.

Click an agent to see it. A worker without a pane opens in **peek**, over your tab. Keep it as a tab if you want it beside your other work.
Ctrl-click a live terminal address in terminal text to peek at it; use Cmd-click on macOS.
An address such as `t7` means a terminal on the same machine as the terminal showing it. `vps/t7` names one on another machine.

The window arranges terminals. The core runs them.
Closing the window leaves them running; closing a pane or tab ends its terminals.
After a reboot or core crash, kept panes come back in their last folders.
A program that tells the terminal how to resume it ([OSC 7577](https://www.superlogical.com/rex/docs/build/program-resume), pi does) starts again there; other panes get a fresh shell.

## Work on another machine

Add an SSH machine from Settings → Machines or the sidebar's Add machine action.
Pick a host from your SSH config or type how SSH reaches it.
Spaces on that machine run their terminals there, not on your computer.

Each machine keeps its spaces, tabs and splits in its core. Connected screens share that structure and the live terminals, but keep their own focus and zoom.
Remote work keeps running when your local window closes or your laptop sleeps, as long as the remote machine and core stay up.

## Make it yours

Open the command palette to find an action by name, or open Settings to change fonts, colors, sounds and other preferences.
Settings > Look also adjusts terminal line height, cell width and scroll speed. All default to 100%; layouts can override them with `terminal_line_height` (0.8–2), `terminal_cell_width` (0.8–2) and `terminal_scroll_speed` (0.1–5).
The built-in layouts include Herdr, Terminals and Herdr 98.
A **layout** arranges the window. **Mods** are small JavaScript programs that draw its panels, menus and dialogs.

Duplicate a shipped layout or mod before changing its structure or code. Herdr updates the shipped copies on start and keeps your personal copies.
Save a personal layout, mod or key file and the window reloads it.
A broken edit keeps the last good version and reports the error.

Ctrl+Shift+P shows every command and its key (Cmd+Shift+P on macOS). Change any key in `keys.json`; see [the keys section](defaults/AGENTS.md#keys-keysjson) of the mod guide for the format, including JSON objects for named, typed command arguments.

On macOS, Cmd+A selects the terminal's whole screen and scrollback, ready for Cmd+C.
In vim and other alternate-screen apps, it selects only that screen.
Linux and Windows keep Ctrl+A for the shell; bind `terminal.select_all` in `keys.json` if desired.

[Layouts and mods](docs/mods.md) · [Commands](docs/commands.md)

## Updates and privacy

Packaged builds from this fork check [App Releases](https://github.com/xuhuanhello/herdr-app/releases) and [Core Releases](https://github.com/xuhuanhello/herdr-core/releases) separately. The updater checks the archive hash, then applies the app update on restart. Core runs independently, so restarting the window leaves your terminals running.
Settings → Updates shows available versions. The updater offers releases with a higher Cargo version. To migrate from an older package whose version carried a fork suffix, download and install the replacement packages once.

Fork packages use source-build behavior for upstream reporting. Local source builds use the update sources configured at build time. Mods run as trusted code. Read [the security model](docs/security.md) before installing someone else's mod.

## For agents

```sh
herdr-app --skill
```

This prints the agent guide for driving the window. The herdr-core skill points agents here.
Use herdr-core for running and coordinating programs; use the app to change what you see.

```sh
herdr-app ls
herdr-app status
herdr-app commands
```

The first two inspect the open window. The command list also works without one.
See the [command reference](docs/commands.md) for arguments.

## Build from source

For bugs, mod API requests and code contributions, see [Contributing](CONTRIBUTING.md).

Clone this repo with its submodules. Use Rust 1.95.0 and Zig 0.16.0, the versions used in [CI](.github/workflows/ci.yml).
Linux needs the development packages listed in that workflow.

```sh
git clone --recurse-submodules https://github.com/xuhuanhello/herdr-app.git
cd herdr-app
just build
just test
just install
```

Install [just](https://github.com/casey/just) to use these recipes.
The platform installer builds a release and adds the app to your desktop.
On Linux it links to this checkout, so keep the checkout in place.
Quit and reopen Herdr to use the new build.

Documentation checks also need [Bun](https://bun.sh): `just docs-check` checks generated pages and CLI examples; `just docs-generate` refreshes the reference pages.

To compare drawing changes on Windows, Linux or macOS, run the same fixed workloads against each build:

```sh
python scripts/bench.py --bin <app executable> --set spinners --seconds 20
```

The runner requires `hc` on PATH and uses the Python executable running the script. It prints a unique artifact folder with the run settings, counters and results, then stops its private app, terminals and core. Every set uses Python fixture programs; the default set’s TUI workload replaces historical `btop` measurements. `--only spinners` measures just the quiet native spinner scenario. `--set titles` runs eight agents whose titles spin after a prefix (`π ⠹ task`) on the main layout. Keep the window visible and the display awake, and compare the same window activity and display settings; inactive windows may draw at a lower rate. Windows records visibility, foreground activity and display Hz at each measurement boundary; other platforms mark these observations unavailable. Visibility does not establish occlusion. Draws are window render calls. Render-to-paint elapsed time stops before scene finalization, backend drawing, uploads and presentation; it is separate from OS process CPU time. Neither measures physical presentation or the FPS HUD’s derived MAX FPS.

`python scripts/bench_compare.py ghostty --root <artifact folder>` reuses a run’s fake agent for the macOS comparison. Benchmark checks: `python -m unittest discover -s scripts -p test_bench.py`.

## Releases and attribution

The fork's `master` workflow builds the Windows and Mac archives and verifies their assets before publishing to GitHub. See [the Mac signing checklist](https://github.com/xuhuanhello/herdr-core/blob/master/distribution/macos-signing.md) for the signing environment and the first-install checks.

This fork is based on [herdrdev/herdr-app](https://github.com/herdrdev/herdr-app) and the work of its contributors. Its changes include release sources and packaging. See [Apache 2.0](LICENSE) and [third-party notices](THIRD-PARTY-NOTICES), which are included in the release archives.
