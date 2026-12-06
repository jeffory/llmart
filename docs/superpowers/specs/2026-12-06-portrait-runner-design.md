# Portrait runner — design

**Date:** 2026-12-06
**Status:** Approved

## Why

To keep up with how many models are being released. A portrait is quick to start, but each
one needs the same setup by hand:

1. Open Xuan and make a 1080×1920 canvas.
2. Open OpenCode in a fresh folder, and check that no skills or instructions will influence
   the model.
3. Find the model in OpenCode and set it.
4. Run, then save the PNG and `.xuan`, copy the closing message into the thoughts file and
   add the `gallery.json` entry.

A couple a day is fine like this. Keeping up with releases isn't.

## What success looks like

- Before bed, list the models to paint. In the morning each one has its PNG, `.xuan` and
  thoughts in `images/` and its `gallery.json` entry. Review with `git status` and
  `npm run dev`, then commit what you want, as today.
- Each model gets the text of `prompt.md` with its name filled in, Xuan's painting tools,
  and one blank, untitled 1080×1920 canvas, with nothing else influencing it.
- The everyday Xuan and OpenCode keep working normally during a run.

## Goals

- A queue of models painted one after another, unattended.
- A guaranteed clean room for each model (see Anti-goals).
- The steps after the painting done by the runner: export, save, thoughts, `gallery.json`.

## Non-goals

- Running models side by side, or on the cluster. The runner should stay portable enough
  to move into a dash arena pod later: binaries and paths come from options, not
  hard-coded laptop paths. (Xuan's headless mode already runs in containers.)
- Harnesses other than OpenCode, and Claude models (the user's decision). In OpenCode,
  Claude models go through the meridian plugin, which adds Claude Code's own system prompt
  and hides Xuan's tools behind a search tool, so they can't have a clean room there. They
  stay manual for now; Claude Code can be added as a second harness later.
- Choosing which models to run, or judging the results.
- Committing or pushing.

## Anti-goals (a failure even if everything "works")

- **Anything influencing the model beyond the prompt and Xuan:** global `AGENTS.md`,
  skills, `~/.claude` files, other MCP servers, plugins that add text to what the model
  sees, other open documents in Xuan, or file and folder names that hint at the task.
  Past manual runs didn't fully meet this: a fresh folder still loaded the global
  OpenCode config, with its ten MCP servers, plugins and skills.
- **Changing the prompt.** The model gets `prompt.md` with `{{model}}` replaced, and
  nothing added before or after it. There's one turn: the model is never nudged or
  answered, as in manual runs. The FAQ calls the thoughts "unprompted". Retrying a failed
  run from a fresh canvas is a new run, not a nudge.
- **Saving a piece under the wrong model's name.** dash found that OpenCode 1.x silently
  ran its default model when given an unknown `--model`. The runner must confirm the model
  that actually answered matches the one asked for, and save nothing if it doesn't.
- **Overwriting an existing piece.**

## Approaches considered

**Where it runs**
1. **One after another, on this laptop** (chosen by the user). Smallest to build.
2. **Side by side, on the cluster through dash's arena.** Faster batches and the laptop
   stays free, but the arena adds its own text to prompts and gives its pods the
   Playwright MCP server. Both break the clean room unless dash changes. Left for later.

**How the canvas gets made**
1. **A `new_document` tool in Xuan's MCP** (chosen; Claude's call, user's go-ahead). It
   makes exactly what Xuan's New dialog makes: an untitled document with the default
   "Layer 1". 25 of the 46 existing `.xuan` files still have that layer, and all 46 are
   1080×1920.
2. **Launching Xuan with a blank template file.** No Xuan change, but the model would start
   on a document with a file name and a saved path, which manual runs never had.

**How Xuan runs unattended**
1. **`xuan --headless`** (chosen; Claude's call). On Xuan's `develop` branch (commit
   `aa32868`, not yet in a release; the installed 0.5.0 doesn't have it). No window,
   display or GPU; the MCP plugin is granted in memory for that run only, and the settings
   file is never written. Edits take Xuan's CPU paths, which Xuan's own golden tests keep
   within a few colour levels of the GPU's, so pieces look the same as windowed ones.
2. **The windowed app on a hidden display** (Xvfb or cage) with a copied grant. More moving
   parts, and Xvfb isn't installed. Only kept for `--show`, to watch a run.

## Part 1 — Xuan: a `new_document` tool

Repo `jeffory/xuan`, branched from `develop` (`~/Projects/xuan-124` is an old, merged
branch; don't build on it).

- A new host request, `document/new`, with `width` and `height`. It creates a document
  the same way the New dialog's Create button does (same default layer, background and
  title; the app already has a `new_document()` used by the New action), makes it the
  current tab, and returns its `id`. It refuses with "The editor is busy" in the same cases
  as `document/activate` (`src/app/plugins.rs`). It needs the `document = "edit"`
  permission and counts as an edit for the session's permission prompt (auto mode and
  headless skip it).
- A new MCP tool, `new_document`, in `plugins/mcp-server/src/tools.rs`, mapped to it.
- Tests next to the `document/activate` tests (`src/app/tests/plugins.rs`), and the tool
  added to the tables in `docs/AGENTS-GUIDE.md` and `docs/MCP.md`.
- It ships in the next Xuan release, along with `--headless`. Until then the runner uses a
  `develop` build (`--xuan <path>`).

## Part 2 — llmart: the runner

`npm run paint`, in `scripts/paint.mjs` with its logic in `scripts/lib/`. Node 22 like the
rest of the repo, with unit tests in `test/` using `node:test`.

### Input

One model from flags, or a queue file:

```sh
npm run paint -- --model opencode-go/glm-5.3 --name "GLM 5.3 Prime" --creator Z.ai
npm run paint -- --queue paint-queue.json
```

```json
[
  { "model": "opencode-go/glm-5.3", "name": "GLM 5.3 Prime", "creator": "Z.ai" },
  { "model": "refuseless/kimi-k3.1-pro", "name": "Kimi K3.1 Pro", "creator": "Moonshot AI" },
  { "model": "openrouter/some/model#high", "name": "Cat Jam", "stealth": true }
]
```

- `model`: an OpenCode model ID, optionally with `#variant`.
- `name`: the piece's name. It fills `{{model}}` in the prompt and names the files
  (`<name> - Self-Portrait.png`). Required.
- `creator`, `stealth`: optional, copied into `gallery.json`.

### What the model can use

Claude's calls, so each model sees the same thing on every run:

- **Xuan's tools as the Xuan build offers them, minus:**
  - `new_document` — the runner makes the canvas;
  - opening, saving and exporting files — the runner saves the piece, so headless Xuan's
    `--allow-files` never lets the model read or write files through Xuan;
  - the plugin-action tools (listing and running other plugins' actions, and their jobs) —
    no other plugins run, and their descriptions mention generating images with a cloud
    service, which would pull a model away from painting.
  The rest stays, including tools newer than 0.5.0 (pixel sampling, histogram,
  adjustments). Xuan's tool set has grown between pieces before (vector paths and brush
  dynamics arrived in October), so a fixed historical set isn't a goal.
- **OpenCode's own tools, fenced in** (the user's decision). The shell, reading and writing
  files, and subagents stay, as in manual runs: some models compute shapes with scripts.
  But the model can't read or write outside its own working folder, so it can't see other
  portraits, and web fetch and search are off. OpenCode's permission for paths outside the
  project is set to deny. That may not cover paths inside shell commands (`cat ~/…`), so
  spike 2 checks how far it reaches. If it doesn't cover the shell, OpenCode runs inside a
  bubblewrap sandbox (`bwrap`, already installed with Flatpak) that exposes only the
  working folder, OpenCode's own files and the network.
- **No other MCP servers, skills, agents, commands or `AGENTS.md`.**

### For each model, in order

1. **Check:** refuse Anthropic models (`anthropic/…`, or any model routed through
   meridian), and skip the entry if `images/<name> - Self-Portrait.png` already exists.
   Both are reported, and the queue carries on.
2. **Make a run folder** in a temp directory, holding:
   - an empty Xuan config folder, so headless Xuan loads no other plugins and no settings
     from the everyday Xuan;
   - an OpenCode config folder whose `opencode.json` has the `provider` definitions copied
     from `~/.config/opencode/opencode.json` (they hold no keys; keys are in
     `~/.local/share/opencode/auth.json`, which is left where it is), Xuan's MCP server as
     the only MCP server, and the tool settings above. The only plugin is
     `kimi-empty-fix.js` from `~/.config/opencode/plugins/`: it patches empty messages so
     Kimi models don't fail, and adds nothing the model sees;
   - an empty working folder with a neutral name, for OpenCode to run in.
3. **Start Xuan:** `xuan --headless --allow-files --mcp-port 0`, with `XDG_CONFIG_HOME`
   pointing at its config folder, and read the address and token it writes there. With
   `--show`, the windowed app runs instead so the painting can be watched.
4. **Make the canvas** as an MCP client: `new_document` 1080×1920. Keep its document ID.
5. **Run the model:** `opencode run --standalone --archived --auto --format json --model
   <model> "<prompt>"` in the working folder, with `XDG_CONFIG_HOME` pointing at the
   OpenCode config folder and `OPENCODE_DISABLE_CLAUDE_CODE=1`. A time limit, 60 minutes
   by default (`--timeout`).
6. **Confirm the model** from OpenCode's output. If a different model answered, the entry
   fails and nothing is saved.
7. **Save the piece** through MCP, on the runner's document: `export_document` PNG to
   `images/<name> - Self-Portrait.png` and `save_document` to
   `images/<name> - Self-Portrait.xuan`.
8. **Thoughts:** the text of the model's last message goes into
   `images/<name> - Self-Portrait.txt`. If it's empty, no file.
9. **`gallery.json`:** add `{ "creator": … }` and/or `"stealth": true` for the piece when
   given, keeping the file's one-entry-per-line layout.
10. **Clean up:** stop Xuan and OpenCode. Keep the run folder (OpenCode's JSON output, Xuan's
    log, and the canvas saved there) when the entry didn't finish, or with `--keep`.

### When a run ends badly

Claude's calls. Only two outcomes write to `images/` and `gallery.json`:

| Outcome | Writes to `images/` | Notes |
|---|---|---|
| **Done**: the model finished its turn normally | yes | |
| **Timed out** while painting | yes | Marked in the report, so it can be deleted or rerun. |
| **Provider error or rate limit before any edit to the canvas** | no | Retried once from a fresh canvas after a pause (`--retries`, default 1). |
| **Provider error, crash or error exit after edits** | no | The partial canvas is saved in the run folder for a look. |
| **Finished without touching the canvas** | no | |
| **Wrong model answered** | no | |
| **Ctrl-C** | no | Stops the current model, cleans up and ends the queue. |

Because only finished pieces reach `images/`, a failed model is simply rerun next time.

### Report

At the end, one line per model: done, timed out, failed (and why) or skipped, how long it
took, and which files were written.

## Risks to check first (spikes)

1. **A full painting in headless Xuan** from a `develop` build: a model paints through MCP
   at a usable speed on the CPU paths, and `export_document` and `save_document` write
   the files.
2. **OpenCode's clean room.** With the settings in step 5: no global `AGENTS.md`, skills,
   plugins or `~/.claude` files reach the model; auth works for each provider in use; only
   Xuan's MCP server is loaded, with the hidden tools gone; `--auto` lets Xuan's tools run
   without asking; the JSON output names the model that answered and contains the final
   message; an unknown model is caught. And the fence: the model can't read
   `~/Projects/llmart/images` through OpenCode's file tools or through the shell. If the
   shell gets through, add the bubblewrap sandbox and check again.

## Left to the builder

- The MCP client library for Node, or plain HTTP.
- How long to wait for Xuan to come up, and the retry pause.
- The exact shape of OpenCode's JSON output, and how to tell "before any edit to the
  canvas" from it or from Xuan's document state.
