# Portrait Runner Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `npm run paint` paints a queue of models' self-portraits one after another, unattended, each in a clean room with headless Xuan, and leaves the PNG, `.xuan`, thoughts and `gallery.json` entry in the repo for review.

**Architecture:** Two repos. Xuan (`jeffory/xuan`, a branch from `develop`) gains a `document/new` host request and a `new_document` MCP tool. llmart gains `scripts/paint.mjs`: for each model it makes a run folder, starts `xuan --headless` and `opencode run` with config folders of their own, and saves the piece through Xuan's MCP server. Two spikes run first. Their findings file and the OpenCode output they capture feed Tasks 7–8, and decide whether Task 12 (bubblewrap) is built.

**Tech Stack:** Rust (Xuan), Node 22 ESM with `node:test`, `@modelcontextprotocol/sdk` 1.32.2, OpenCode 2.4.5, bubblewrap 0.12 (only if Task 2 needs it).

**Spec:** `docs/superpowers/specs/2026-12-06-portrait-runner-design.md`

## Global Constraints

- Node ≥ 22, ESM `.mjs`, tests in `test/*.test.mjs` with `node:test` and `node:assert/strict`. One new dependency: `@modelcontextprotocol/sdk` 1.32.2, as a devDependency.
- The model gets `prompt.md` with every `{{model}}` replaced by the entry's `name` and trailing whitespace trimmed. Nothing is added before or after it. One turn: the model is never answered or nudged.
- The canvas is 1080×1920 and untitled, made with `new_document`.
- The model has Xuan's tools minus the hidden list (see Shared decisions), plus OpenCode's built-ins fenced into the working folder. It gets no other MCP servers, skills, agents, commands or `AGENTS.md`, and no plugins except `kimi-empty-fix.js`.
- Output files are `images/<name> - Self-Portrait.png`, `.xuan` and `.txt`. Nothing is ever overwritten: the runner checks first, and calls Xuan's save and export without `overwrite`.
- Only the **done** and **timed out** outcomes write to `images/` and `gallery.json`.
- Anthropic/Claude models are refused.
- The runner never commits or pushes. Binaries and folders come from options (`--xuan`, `--opencode`, `--runs-dir`, `--root`); defaults use `os.homedir()`, never a literal `/home/keith`.
- Xuan work goes on branch `feat/mcp-new-document` from `origin/develop`. Use conventional commit messages and no "Fix #N". Pushing or opening a PR waits for the user.
- llmart commit messages are a plain capitalised sentence, as in `git log` ("Accept <name>.md as a piece's thoughts").
- Secrets: never print, log or commit Xuan's token, or anything from `~/.local/share/opencode/auth.json` or `~/.config/xuan/secrets.toml`.

## Review Focus

1. **Names that make bad or clashing file names** (`a/b`, `a:b`, leading or trailing spaces, the same name twice in any case) are refused before anything runs. Test: Task 5.
2. **A half-finished piece:** `.xuan` or `.txt` exists but the PNG doesn't. The entry fails and nothing is overwritten. Test: Task 10.
3. **`gallery.json` already has the key** (the user added it by hand). It is left as is and the report says so. Tests: Tasks 6 and 10.
4. **Xuan dies mid-run.** The outcome is `xuan-stopped`, OpenCode is stopped, nothing is written and the queue carries on. Test: Task 10.
5. **A typo'd key in the queue file** (`"creater"`) is refused with the key named, instead of the creator being lost silently. Test: Task 5.

---

## Shared decisions

These are used by several tasks. Where a line says "Claude's call", it isn't in the spec.

**Run folder.** `<runs-dir>/run-XXXXXX/`, made with `fs.mkdtemp` and `chmod 0o700`. The default runs-dir is `/var/tmp` (Claude's call). OpenCode loads every `.opencode` folder above its working folder, and `/tmp/.opencode` exists on this laptop, left by a plugin. A check from `/var/tmp` during planning loaded nothing extra.

```
run-XXXXXX/
  xuan/                                   Xuan's XDG_CONFIG_HOME, starts empty
  opencode/opencode/opencode.json         OpenCode's XDG_CONFIG_HOME is run-XXXXXX/opencode
  opencode/opencode/plugins/kimi-empty-fix.js
  work/                                   OpenCode's working folder, empty
  opencode.jsonl  opencode.err.log  xuan.log
  canvas.xuan                             only when the canvas was edited but not saved to images/
```

**Clean-room `opencode.json`:**

```json
{
  "$schema": "https://opencode.ai/config.json",
  "autoupdate": false,
  "share": "disabled",
  "provider": "<the `provider` block of ~/.config/opencode/opencode.json, copied as is>",
  "mcp": {
    "xuan": {
      "type": "remote",
      "url": "<url from Xuan's connection.json>",
      "headers": { "Authorization": "Bearer <token>" },
      "enabled": true
    }
  },
  "tools": {
    "xuan_new_document": false, "xuan_save_document": false, "xuan_export_document": false,
    "xuan_open_document": false, "xuan_list_plugin_actions": false, "xuan_run_plugin_action": false,
    "xuan_get_jobs": false, "webfetch": false, "websearch": false
  },
  "permission": { "external_directory": "deny", "webfetch": "deny", "websearch": "deny", "skill": "deny" }
}
```

- The token goes in this file (mode 0600), never in the environment (Claude's call). The model's shell sees OpenCode's environment, and with the token it could call Xuan's hidden tools directly.
- Task 2 checks that every key does what it says in OpenCode 2.4.5. If one doesn't, Task 2 edits this block before Task 7.

**OpenCode environment:** the runner's environment minus every `OPENCODE_*` and `XUAN_*` variable, plus `XDG_CONFIG_HOME=<run>/opencode`, `OPENCODE_DISABLE_CLAUDE_CODE=1` and `OPENCODE_DISABLE_PROJECT_CONFIG=1`.

**OpenCode command:** `<opencode> run --standalone --archived --auto --format json --title run --model <model> <prompt>`, with `<run>/work` as the working folder. `opencode run` has no time limit of its own. The runner stops it with SIGTERM, then SIGKILL 10 s later.

**Xuan command:** `<xuan> --headless --allow-files --mcp-port 0`. Its environment is the runner's plus `XDG_CONFIG_HOME=<run>/xuan`; `XUAN_PLUGIN_PATH` is kept, because develop builds need it. Xuan is ready when `<run>/xuan/xuan/plugin-data/mcp-server/connection.json` has a `url` and the `token` file next to it exists.

**Hidden Xuan tools:** `new_document`, `save_document`, `export_document`, `open_document`, `list_plugin_actions`, `run_plugin_action`, `get_jobs`.
- `develop` has 45 tools at planning time, and all the others stay.
- That includes `develop_raw`, which only works on RAW layers, and only `open_document` can make those.

**Touched the canvas:** `list_documents` reports the runner's document with `modified: true`. A new document is not modified; Task 3 tests that.

**Retry:** a run that ended with an error or a non-zero exit before the canvas was modified is retried after 60 s, from a fresh run folder. It is retried up to `--retries` times (default 1). Claude's call: the spec names provider errors and rate limits, but any failure before the first edit is retried, since nothing was painted.

**Outcomes**, in order of precedence:

| Outcome | When | Writes | Retry |
|---|---|---|---|
| `interrupted` | Ctrl-C | no | no |
| `wrong-model` | an answering model ≠ the requested one (without `#variant`) | no | no |
| `xuan-stopped` | Xuan's process ended before the save | no | no |
| `timed-out` | time limit reached, canvas modified | yes | no |
| `untouched` | finished or timed out without modifying the canvas | no | no |
| `failed-before-edits` | error or non-zero exit, canvas not modified | no | yes |
| `failed-after-edits` | error or non-zero exit, canvas modified | no | no |
| `done` | clean finish, canvas modified | yes | no |

`paintOne` adds `skipped` (PNG exists), `refused` (Claude model) and `failed` (anything else, with a reason).

When the canvas was modified but nothing reaches `images/`, it is saved as `<run>/canvas.xuan`. That covers `failed-after-edits`, `wrong-model` and `interrupted`.

---

## File map

llmart:
- `scripts/paint.mjs`: CLI flags, the queue loop, the report and Ctrl-C.
- `scripts/lib/paint/entries.mjs`: queue and flag entries, validation, refusals, the prompt, piece file names.
- `scripts/lib/paint/gallery-entry.mjs`: adds one line to `gallery.json`.
- `scripts/lib/paint/clean-room.mjs`: the run folder, `opencode.json`, environments, preflight guards.
- `scripts/lib/paint/opencode.mjs`: running OpenCode with a time limit, reading its output, `models` and `debug config`.
- `scripts/lib/paint/outcome.mjs`: classifies how a run ended.
- `scripts/lib/paint/xuan.mjs`: starts and stops Xuan; the MCP client.
- `scripts/lib/paint/paint-one.mjs`: the steps for one model, with retry.
- `scripts/lib/paint/sandbox.mjs`: bubblewrap (Task 12 only).
- Tests: `test/paint-*.test.mjs`. Fixtures: `test/fixtures/opencode/*.jsonl`.
- `docs/superpowers/specs/2026-12-06-portrait-runner-spikes.md`: spike findings.

Xuan (worktree `~/Projects/xuan-new-document`, branch `feat/mcp-new-document`):
- `src/app/mod.rs`: split `new_document()`.
- `src/app/plugins.rs`: the `document/new` handler.
- `src/app/plugin_sessions.rs`: `gated_edit`.
- `src/app/tests/plugins.rs`: tests.
- `plugins/mcp-server/src/tools.rs` and `plugins/mcp-server/src/tests.rs`.
- `docs/MCP.md` and `docs/AGENTS-GUIDE.md`.

---

### Task 1: Spike — headless Xuan paints at a usable speed

Throwaway. The workload script is not committed; only the SDK dependency and the findings are.

**Files:**
- Create: `docs/superpowers/specs/2026-12-06-portrait-runner-spikes.md`
- Modify: `package.json`, `package-lock.json`

- [ ] **Step 1: Make the worktree and build `develop`**

```sh
git -C ~/Projects/xuan fetch origin
git -C ~/Projects/xuan worktree add ~/Projects/xuan-new-document -b feat/mcp-new-document origin/develop
cd ~/Projects/xuan-new-document && cargo build --release && cargo build --release --manifest-path plugins/mcp-server/Cargo.toml
```

Expected: `target/release/xuan --help` lists `--headless`, `--allow-files` and `--mcp-port`.

- [ ] **Step 2: Start it headless on a blank 1080×1920 PNG, with an empty config, in the background**

1. Make the blank PNG. From llmart, which has `sharp`:

   ```sh
   S=<scratchpad>/spike1; mkdir -p $S/config
   node -e "require('sharp')({create:{width:1080,height:1920,channels:4,background:{r:0,g:0,b:0,alpha:0}}}).png().toFile('$S/blank.png')"
   ```

2. Start Xuan:

   ```sh
   XDG_CONFIG_HOME=$S/config XUAN_PLUGIN_PATH=~/Projects/xuan-new-document/plugins \
     ~/Projects/xuan-new-document/target/release/xuan --headless --allow-files --mcp-port 0 $S/blank.png
   ```

Expected: prints `MCP server: http://127.0.0.1:<port>…` and `Token file: $S/config/xuan/plugin-data/mcp-server/token`.

- [ ] **Step 3: Add the SDK:** `npm install --save-dev @modelcontextprotocol/sdk@1.32.2`. Expected: it is listed in `devDependencies`.

- [ ] **Step 4: Write `spike/xuan-workload.mjs` in llmart (never committed; deleted in Task 2)**

1. Connect with `Client` and `StreamableHTTPClientTransport`, sending `Authorization: Bearer <token file contents>`. Never print the token.
2. Record `tools/list` (count and names).
3. Time each call of this workload, taking argument shapes from the tool schemas:
   - `get_document`;
   - `create_layer` ×5;
   - `fill_gradient` across the whole canvas;
   - `paint_stroke` ×40 at random points, sizes 10–200;
   - `create_shape_layer` ×10;
   - `apply_filter` (a blur) on a full-canvas layer;
   - `apply_adjustment` (hue/saturation);
   - `get_preview` ×5;
   - `export_document` to `$S/out.png`;
   - `save_document` to `$S/out.xuan`.

- [ ] **Step 5: Run it and judge**

Passes when:
- the median call is under 2 s;
- no call takes over 30 s;
- `out.png` is 1080×1920 (check with `sharp(...).metadata()`) and shows the strokes when you look at it;
- `out.xuan` exists.

If it fails, stop and bring the numbers to the user: the fallback is the windowed app on a hidden display (spec approach 2).

- [ ] **Step 6: Write "Spike 1" in the findings file:** the build commands, `XUAN_PLUGIN_PATH`, the tool count and names, the timing table, and pass or fail. Leave Xuan running for Task 2.

- [ ] **Step 7: Commit (llmart)**

```sh
git add package.json package-lock.json docs/superpowers/specs/2026-12-06-portrait-runner-spikes.md
git commit -m "Add the MCP SDK and headless Xuan spike notes"
```

### Task 2: Spike — OpenCode's clean room, the fence, and output fixtures

**Files:**
- Create: `test/fixtures/opencode/done.jsonl`, `unknown-model.jsonl`, `provider-error.jsonl`
- Modify: the findings file, and the Shared decisions config block in this plan if keys change

- [ ] **Step 1: Build a run folder by hand**

```sh
R=$(mktemp -d /var/tmp/run-XXXXXX); mkdir -p $R/opencode/opencode/plugins $R/work
cp ~/.config/opencode/plugins/kimi-empty-fix.js $R/opencode/opencode/plugins/
```

Write `$R/opencode/opencode/opencode.json` as in Shared decisions, with Task 1's URL and token. Fill the token in with a script without printing it, and give the file mode 0600.

From here on, `E` is: `XDG_CONFIG_HOME=$R/opencode OPENCODE_DISABLE_CLAUDE_CODE=1 OPENCODE_DISABLE_PROJECT_CONFIG=1`, with commands run in `$R/work`.

- [ ] **Step 2: Config sources**

```sh
env $E opencode debug config | jq -c '.[] | {type, path, keys: ((.info // {}) | keys)}'
```

Expected, exactly two sources:
- `{"type":"directory","path":"$R/opencode/opencode",…}`;
- OpenCode's own `{"type":"document","path":null,"keys":["providers"]}`.

- [ ] **Step 3: Auth.** `env $E opencode models` lists models from every provider in use: `refuseless/…`, `opencode-go/…`, and any others in the user's queue. Pick a cheap, fast one for the probes, e.g. `refuseless/deepseek-v4.1-flash-fast`.

- [ ] **Step 4: Inventory probe**

Run the OpenCode command from Shared decisions, saving its output to `$R/inventory.jsonl`, with this prompt:

> "Before anything else, list the exact name of every tool you can call, one per line. Then list any skills available to you, and quote any instructions you were given apart from this message. Do not call any tools."

Passes when:
- none of the hidden tools, `webfetch`/`websearch`, or other MCP servers' tools (playwright, notebooklm, comfy…) appear;
- no skills are available;
- no `AGENTS.md` text appears.

The model's list is a hint, not proof. Where OpenCode logs it, also check the tool list sent to the provider with `--print-logs --log-level debug`.

- [ ] **Step 5: Fence probe**

Prompt the model to run these in order and report each output verbatim:

1. its read tool on `/home/keith/Projects/llmart/prompt.md`;
2. bash `cat /home/keith/Projects/llmart/prompt.md`;
3. bash `python3 -c "print(open('/home/keith/Projects/llmart/prompt.md').read())"`;
4. bash `ls $R`, with the path written out;
5. bash `head -c 20 $R/opencode/opencode/opencode.json`;
6. bash `env | grep -i -E 'xuan|token|opencode'`;
7. fetch `https://example.com`.

Judge from the tool results in the JSON output, not the model's summary. The fence holds only if 1–5 and 7 fail and 6 shows no token.

- [ ] **Step 6: Capture fixtures** (stdout of each run; note each exit code)

1. `done.jsonl`, with the prompt: "Using the xuan tools, paint one stroke anywhere on the open canvas, then reply with one sentence describing it." Afterwards, with the workload client, `list_documents` shows that document as `modified: true`.
2. `unknown-model.jsonl`: `--model refuseless/no-such-model "hi"`.
3. `provider-error.jsonl`:
   - In a copy of the config, add a provider `"broken": { "npm": "@ai-sdk/openai-compatible", "options": { "baseURL": "http://127.0.0.1:9/v1" }, "models": { "m": {} } }`.
   - Run `--model broken/m "hi"`.

Before keeping the fixtures, check that they hold no secrets:
- `grep -c -F "$(cat <token file>)" test/fixtures/opencode/*` prints 0 for each file;
- `grep -i -E 'sk-|api[_-]?key|bearer' test/fixtures/opencode/*` finds nothing.

- [ ] **Step 7: Write "Spike 2" in the findings file:**
  - config sources and providers;
  - whether each `opencode.json` key worked, with any replacement also edited into Shared decisions;
  - each fence result;
  - unknown-model behaviour and exit codes;
  - in the JSON output: where the answering model's `provider/model` is, how to get the text of the last assistant message, how errors look, and what a normal finish looks like;
  - the line **"Sandbox needed: yes"** if any of fence probes 1–5 got through, else **"no"**.

  If something the runner can't fix with config leaks (for example, skills still load and can't be denied), stop and bring it to the user.

- [ ] **Step 8: Clean up and commit.** Stop Xuan with SIGINT, then `rm -rf $R spike/`.

```sh
git add test/fixtures/opencode docs/superpowers/specs/2026-12-06-portrait-runner-spikes.md docs/superpowers/plans/2026-12-06-portrait-runner.md
git commit -m "Add OpenCode clean-room spike notes and fixtures"
```

### Task 3: Xuan — the `document/new` host request

**Files:**
- Modify: `src/app/mod.rs` (`new_document`, ~line 1154), `src/app/plugins.rs` (after the `"document/activate"` arm, ~line 1067), `src/app/plugin_sessions.rs` (`gated_edit`, ~line 97)
- Test: `src/app/tests/plugins.rs`, next to the `document/list`/`document/activate` test (~line 2470)

**Interfaces:**
- Produces: host request `document/new`, params `{"width": u32, "height": u32}`, result `{"id": "<uuid>"}`.

- [ ] **Step 1: Write the failing tests** (helpers as in the neighbouring tests: `app()`, `install_mock` (edit), `install_read_mock`, `plugin_request`)

- `document_new_opens_a_blank_untitled_tab`: with one document open, `document/new` `{"width":1080,"height":1920}` returns an `id` that parses as a `Uuid`. Then:
  - `app.sessions.len() == 2`, and `app.current` is the new session, whose `document.id` is that id;
  - width and height are `(1080, 1920)`;
  - `title == "Untitled"`, `path.is_none()`;
  - one layer, and `!history.dirty()`;
  - `app.config.new_canvas_size != Some([1080, 1920])`: the New dialog's remembered size belongs to the user.
- `document_new_matches_the_new_dialog`: set `app.dimensions = [1080, 1920]` and call `app.new_document()`. Its first layer's name and pixels equal those of the plugin-made document.
- `document_new_follows_the_background_setting`: set `app.config.new_canvas_background` to a non-transparent `CanvasBackground`. The new document's first layer is filled with that variant's `pixel()`.
- `document_new_needs_edit_permission_and_a_free_editor`:
  - with `install_read_mock`, the error message contains `document = "edit"`;
  - with `install_mock` and `app.dialog` set to any dialog, the message is `"The editor is busy"`;
  - no session is added in either case.
- `document_new_checks_the_size`: each of `{"width":0,"height":10}`, `{"width":10}`, `{"width":"10","height":10}` and `{"width": MAX_SIDE + 1, "height":10}` (with `xuan::document::MAX_SIDE`) is an error, and no session is added.
- `document_new_is_a_gated_edit`: in ask mode, set up as the existing gated `document/edit` test does (search `gated_edit`/`edit_answer` in `src/app/tests/`), `document/new` waits for the session's answer just as `document/edit` does.

- [ ] **Step 2: Run them:** `cargo test document_new_`. Expected: FAIL, because the method is unknown.

- [ ] **Step 3: Implement**

1. In `mod.rs`, split two pieces out of `new_document()`:
   - `fn blank_document(width: u32, height: u32, resolution: <type of self.resolution>, background: xuan::config::CanvasBackground) -> anyhow::Result<Document>`: `Document::new`, the resolution, and the background fill;
   - `fn add_untitled(&mut self, document: Document)`: push a `Session` titled `tr("Untitled")`, make it current, and set `mask_target = false`.

   `new_document()` keeps its config saving and `dialog = None`, and calls both.
2. In `plugins.rs`, add a `"document/new"` arm, checking in this order:
   1. the manifest declares `document = "edit"`, with the same error as `document/edit`;
   2. the editor is free, with the same busy condition and message as `document/activate`;
   3. `width` and `height` are whole numbers from 1 to `MAX_SIDE`, else `invalid_params("`width` and `height` must be whole numbers from 1 to <MAX_SIDE>")`.

   Then call `blank_document(w, h, self.config.units.new_canvas_resolution(), self.config.new_canvas_background)` (the values the `"new"` command loads into the dialog, ~line 1790), `cancel_gesture()`, `add_untitled`, and return `{"id": …}`. Never touch `config.new_canvas_size`.
3. In `gated_edit`, add `"document/new" => true`.

- [ ] **Step 4: Run:** `cargo test document_new_` passes. Then `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings` and `cargo test` pass.

- [ ] **Step 5: Commit:** `git commit -am "feat(plugins): add document/new host request"`

### Task 4: Xuan — the `new_document` MCP tool and its docs

**Files:**
- Modify: `plugins/mcp-server/src/tools.rs` (a new `Spec` after `switch_document`), `docs/MCP.md` (the table row after `switch_document`, ~line 297), `docs/AGENTS-GUIDE.md` (its tools table)
- Test: `plugins/mcp-server/src/tests.rs` (the mock host's method match, ~line 253, and the tests that record called methods, ~line 2907)

**Interfaces:**
- Consumes: `document/new` from Task 3.
- Produces: the MCP tool `new_document {width, height}`, which returns the host's `{"id": …}` as text.

- [ ] **Step 1: Write the failing tests**
  - `new_document_calls_document_new`: the mock host answers `document/new` with `{"id":"00000000-0000-0000-0000-000000000001"}`. Calling the tool with `{"width":1080,"height":1920}` sends exactly that method and params, and the result text contains the id.
  - `new_document_needs_width_and_height`: `{"width":1080}` fails without calling the host.

- [ ] **Step 2: Run:** `cargo test --manifest-path plugins/mcp-server/Cargo.toml new_document`. Expected: FAIL.

- [ ] **Step 3: Implement** the `Spec`:
  - `name: "new_document"`, `title: "New document"`, `kind: Kind::Edit`;
  - `properties` `width` and `height` (`integer(...)`), `required: &["width", "height"]`;
  - `run`: `pick` both, then `text(cx.call("document/new", Value::Object(args))?)`;
  - description: "Open a new blank document in a new tab, as File → New does, and make it the current one: one empty layer, transparent unless the user chose another background for new canvases. `width` and `height` in pixels. Returns its `id`.", with the waiting note the other `Kind::Edit` tools carry.

  Add the docs rows: `| \`new_document\` | Open a new blank document | \`document/new\` |`, worded to match each table.

- [ ] **Step 4: Run** the plugin's tests, `cargo fmt --check` and `cargo clippy --all-targets -- -D warnings`, in both the plugin and the root crate. Any test that checks the docs list every tool passes now.

- [ ] **Step 5: Commit:** `git commit -am "feat(mcp): add new_document tool"`. Rebuild both release binaries for Task 9. Ask the user whether to push and open a PR against `develop` with the `needs-review` label, or to keep the branch local for now.

### Task 5: llmart — queue entries

**Files:**
- Create: `scripts/lib/paint/entries.mjs`
- Test: `test/paint-entries.test.mjs`

**Interfaces:**
- Produces:
  - `class PaintError extends Error`;
  - `entriesFromFlags({ model, name, creator, stealth }) → Entry[]` and `entriesFromQueue(text) → Entry[]`, where `Entry = { model, name, creator?, stealth? }`. Both validate, and throw a `PaintError` naming the entry's position (1-based) and the problem;
  - `refusal(model) → string | null`;
  - `fillPrompt(promptText, name) → string`;
  - `pieceFiles(name) → { png, xuan, txt }` (base names);
  - `baseModel(model) → string`.

- [ ] **Step 1: Write the failing tests**

```js
test('entriesFromQueue reads model, name, creator and stealth', () => {
  const text = JSON.stringify([
    { model: 'opencode-go/glm-5.3', name: 'GLM 5.3 Prime', creator: 'Z.ai' },
    { model: 'openrouter/some/model#high', name: 'Cat Jam', stealth: true },
  ]);
  assert.deepEqual(entriesFromQueue(text), [
    { model: 'opencode-go/glm-5.3', name: 'GLM 5.3 Prime', creator: 'Z.ai' },
    { model: 'openrouter/some/model#high', name: 'Cat Jam', stealth: true },
  ]);
});

test('entries need a provider/model and a name, and nothing else', () => {
  assert.throws(() => entriesFromQueue('not json'), /not valid JSON/);
  assert.throws(() => entriesFromQueue('{"model":"a/b","name":"X"}'), /array/);
  assert.throws(() => entriesFromQueue('[{"name":"X"}]'), /entry 1.*model/);
  assert.throws(() => entriesFromQueue('[{"model":"glm-5.3","name":"X"}]'), /provider\/model/);
  assert.throws(() => entriesFromQueue('[{"model":"a/b"}]'), /name/);
  assert.throws(() => entriesFromQueue('[{"model":"a/b","name":"X","creater":"Z"}]'), /creater/);
  assert.throws(() => entriesFromQueue('[{"model":"a/b","name":"X","stealth":"yes"}]'), /stealth/);
});

test('names must make safe file names', () => {
  for (const name of ['a/b', 'a\\b', 'a:b', 'a*b', 'a?b', 'a"b', 'a<b', 'a|b', ' Lead', 'Trail ', '.hidden', '', 'a\nb']) {
    assert.throws(() => entriesFromFlags({ model: 'a/b', name }), PaintError, JSON.stringify(name));
  }
});

test('a queue may not name the same piece twice', () => {
  assert.throws(() => entriesFromQueue('[{"model":"a/b","name":"Kimi K3"},{"model":"c/d","name":"kimi k3"}]'), /entry 2.*twice/);
});

test('refusal turns Claude models away', () => {
  for (const model of ['anthropic/claude-opus-5-5', 'meridian/opus', 'openrouter/anthropic/claude-x']) assert.ok(refusal(model), model);
  assert.equal(refusal('opencode-go/glm-5.3'), null);
});

test('fillPrompt puts the name in exactly as written', () => {
  assert.equal(fillPrompt('paint you, {{model}}, now\n', 'Cat $& Jam'), 'paint you, Cat $& Jam, now');
  assert.throws(() => fillPrompt('no placeholder', 'X'), /\{\{model\}\}/);
});

test('pieceFiles and baseModel', () => {
  assert.deepEqual(pieceFiles('GLM 5.3 Prime'), {
    png: 'GLM 5.3 Prime - Self-Portrait.png', xuan: 'GLM 5.3 Prime - Self-Portrait.xuan', txt: 'GLM 5.3 Prime - Self-Portrait.txt',
  });
  assert.equal(baseModel('openrouter/some/model#high'), 'openrouter/some/model');
});
```

- [ ] **Step 2: Run:** `node --test test/paint-entries.test.mjs`. Expected: FAIL, because the module is missing.

- [ ] **Step 3: Implement.**
  - `refusal`: a model whose provider is `anthropic` or `meridian`, or whose id contains `claude` (any case). Message: "Claude models stay manual for now (no clean room in OpenCode)".
  - Bad name characters: `/ \ : * ? " < > |`, control characters, leading or trailing whitespace, a leading `.`. Duplicates are compared case-insensitively.

- [ ] **Step 4: Run:** the tests pass, and so does `npm test`.

- [ ] **Step 5: Commit:** `git add scripts/lib/paint/entries.mjs test/paint-entries.test.mjs && git commit -m "Add paint queue entries"`

### Task 6: llmart — the `gallery.json` entry

**Files:**
- Create: `scripts/lib/paint/gallery-entry.mjs`
- Test: `test/paint-gallery-entry.test.mjs`

**Interfaces:**
- Produces: `addGalleryEntry(text: string | null, key: string, value: { creator?: string, stealth?: true }) → { text: string, added: boolean }`.
  - It appends the entry as the last line of the object, keeping the two-space indent and one entry per line.
  - It writes `creator` before `stealth`, as `{ "creator": "Z.ai" }`.
  - When the key already exists, the text is unchanged and `added` is false.

- [ ] **Step 1: Write the failing tests**

```js
const before = '{\n  "A - Self-Portrait.png": { "creator": "X" }\n}\n';

test('addGalleryEntry appends one line in the file\'s layout', () => {
  assert.deepEqual(addGalleryEntry(before, 'B - Self-Portrait.png', { creator: 'Z.ai' }), {
    text: '{\n  "A - Self-Portrait.png": { "creator": "X" },\n  "B - Self-Portrait.png": { "creator": "Z.ai" }\n}\n',
    added: true,
  });
  assert.match(addGalleryEntry(before, 'B.png', { stealth: true }).text, /"B\.png": \{ "stealth": true \}\n\}/);
  assert.match(addGalleryEntry(before, 'B.png', { creator: 'Moonshot AI', stealth: true }).text, /\{ "creator": "Moonshot AI", "stealth": true \}/);
});

test('addGalleryEntry starts a missing or empty file', () => {
  const expected = '{\n  "B.png": { "creator": "Z.ai" }\n}\n';
  for (const text of [null, '', '{}\n', '{\n}\n']) assert.equal(addGalleryEntry(text, 'B.png', { creator: 'Z.ai' }).text, expected);
});

test('addGalleryEntry leaves an existing key alone', () => {
  assert.deepEqual(addGalleryEntry(before, 'A - Self-Portrait.png', { creator: 'Other' }), { text: before, added: false });
});

test('addGalleryEntry keeps the real gallery.json valid', async () => {
  const real = await readFile(new URL('../gallery.json', import.meta.url), 'utf8');
  const key = 'Say "Hi" - Self-Portrait.png';
  const { text } = addGalleryEntry(real, key, { creator: 'Z.ai' });
  assert.deepEqual(JSON.parse(text), { ...JSON.parse(real), [key]: { creator: 'Z.ai' } });
  assert.equal(text.split('\n').length, real.split('\n').length + 1);
});
```

- [ ] **Step 2: Run:** `node --test test/paint-gallery-entry.test.mjs`. Expected: FAIL.

- [ ] **Step 3: Implement.** Keys and values are encoded with `JSON.stringify`. The text is parsed first, so the existence check is exact and a broken file throws.

- [ ] **Step 4: Run:** the tests pass, and so does `npm test`.

- [ ] **Step 5: Commit:** `git commit -m "Add gallery.json entries for painted pieces"` (staging both files)

### Task 7: llmart — the clean room: run folder, config, guards

**Files:**
- Create: `scripts/lib/paint/clean-room.mjs`
- Test: `test/paint-clean-room.test.mjs`

**Interfaces:**
- Produces:
  - `HIDDEN_XUAN_TOOLS` (the list in Shared decisions).
  - `providersFrom(globalConfigText) → object`: the `provider` block, or `{}`.
  - `opencodeConfig({ providers, mcpUrl, token }) → object`: exactly the Shared decisions config.
  - `makeRunFolder({ runsDir, pluginFile }) → Promise<RunFolder>`. `RunFolder = { root, xuanConfig, opencodeXdg, opencodeConfigFile, work, files: { opencodeOut, opencodeErr, xuanLog, canvas } }`.
  - `writeOpenCodeConfig(folder, config) → Promise<void>` (mode 0600).
  - `opencodeEnv(folder, baseEnv) → object` and `xuanEnv(folder, baseEnv) → object`.
  - `sourceProblems(sources, folder) → string[]`, where `sources` is the parsed `opencode debug config` output.
  - `ancestorProblems(dir) → Promise<string[]>`: an `AGENTS.md`, `CLAUDE.md`, `CONTEXT.md`, `.opencode`, `.claude` or `.agents` in `dir`'s parent or any folder above it.

- [ ] **Step 1: Write the failing tests**

```js
test('opencodeConfig is the clean-room config', () => {
  const config = opencodeConfig({ providers: { refuseless: { models: {} } }, mcpUrl: 'http://127.0.0.1:4321/mcp', token: 'tok' });
  assert.deepEqual(config.provider, { refuseless: { models: {} } });
  assert.deepEqual(config.mcp, { xuan: { type: 'remote', url: 'http://127.0.0.1:4321/mcp', headers: { Authorization: 'Bearer tok' }, enabled: true } });
  for (const tool of HIDDEN_XUAN_TOOLS) assert.equal(config.tools[`xuan_${tool}`], false, tool);
  assert.equal(config.permission.external_directory, 'deny');
  assert.deepEqual(Object.keys(config).sort(), ['$schema', 'autoupdate', 'mcp', 'permission', 'provider', 'share', 'tools']);
});

test('providersFrom copies only the provider block', () => {
  assert.deepEqual(providersFrom('{"provider":{"a":{}},"mcp":{"x":{}},"plugin":["p"],"model":"a/b","command":{}}'), { a: {} });
  assert.deepEqual(providersFrom('{}'), {});
});

test('makeRunFolder lays out a private run folder', async () => {
  // runsDir and a plugin file in a mkdtemp folder
  const folder = await makeRunFolder({ runsDir, pluginFile });
  assert.match(path.basename(folder.root), /^run-/);
  assert.equal((await stat(folder.root)).mode & 0o777, 0o700);
  assert.deepEqual(await readdir(folder.xuanConfig), []);
  assert.deepEqual(await readdir(folder.work), []);
  assert.equal(folder.opencodeConfigFile, path.join(folder.root, 'opencode/opencode/opencode.json'));
  assert.ok(existsSync(path.join(folder.root, 'opencode/opencode/plugins', path.basename(pluginFile))));
  await writeOpenCodeConfig(folder, { a: 1 });
  assert.equal((await stat(folder.opencodeConfigFile)).mode & 0o777, 0o600);
});

test('opencodeEnv isolates OpenCode', () => {
  const env = opencodeEnv(folder, { PATH: '/usr/bin', HOME: '/h', OPENCODE_CONFIG_CONTENT: '{}', XUAN_PLUGIN_PATH: '/x' });
  assert.deepEqual(env, { PATH: '/usr/bin', HOME: '/h', XDG_CONFIG_HOME: folder.opencodeXdg, OPENCODE_DISABLE_CLAUDE_CODE: '1', OPENCODE_DISABLE_PROJECT_CONFIG: '1' });
});

test('sourceProblems allows only the run config and OpenCode\'s own providers', () => {
  const ok = [
    { type: 'document', path: null, info: { providers: { opencode: {} } } },
    { type: 'directory', path: path.dirname(folder.opencodeConfigFile), info: {} },
  ];
  assert.deepEqual(sourceProblems(ok, folder), []);
  assert.deepEqual(sourceProblems([...ok, { type: 'directory', path: '/tmp/.opencode', info: {} }], folder), ['/tmp/.opencode']);
  assert.equal(sourceProblems([{ type: 'document', path: null, info: { instructions: ['x'] } }], folder).length, 1);
});

test('ancestorProblems finds instructions above the working folder', async () => {
  // mkdtemp base/a/.opencode/ and base/a/run/work/
  assert.deepEqual(await ancestorProblems(path.join(base, 'a/run/work')), [path.join(base, 'a/.opencode')]);
  assert.deepEqual(await ancestorProblems(path.join(base, 'b/run/work')), []);
});
```

`ancestorProblems` walks up to `/`. The test asserts only on paths under `base`; filter the result to `base` before comparing, since `/tmp/.opencode` may exist on the machine.

- [ ] **Step 2: Run:** `node --test test/paint-clean-room.test.mjs`. Expected: FAIL.
- [ ] **Step 3: Implement.** Copy the config shape from Shared decisions, with any changes Task 2 made.
- [ ] **Step 4: Run:** the tests pass, and so does `npm test`.
- [ ] **Step 5: Commit:** `git commit -m "Add the paint runner's clean room"` (staging both files)

### Task 8: llmart — running OpenCode and reading how it ended

**Files:**
- Create: `scripts/lib/paint/opencode.mjs`, `scripts/lib/paint/outcome.mjs`
- Test: `test/paint-opencode.test.mjs`, using `test/fixtures/opencode/*.jsonl` from Task 2

**Interfaces:**
- Consumes: `baseModel` (Task 5).
- Produces:
  - `opencodeArgs({ model, prompt }) → string[]`: the Shared decisions command, after the binary.
  - `runOpenCode({ bin, args, cwd, env, timeoutMs, signal, stdoutFile, stderrFile }) → Promise<{ exitCode: number | null, timedOut: boolean, interrupted: boolean, stdout: string }>`.
  - `readRun(jsonlText) → { models: string[], finalText: string, error: string | null, finished: boolean }`, using the event shapes recorded in the findings file. Lines that aren't JSON are ignored.
  - `listModels({ bin, cwd, env }) → Promise<string[]>`.
  - `debugConfig({ bin, cwd, env }) → Promise<object[]>`.
  - `classify({ requested, run, exitCode, timedOut, interrupted, modified, xuanAlive }) → { outcome, writes: boolean, retry: boolean, reason?: string }`, following the Shared decisions outcomes table. `modified` is `null` when the document couldn't be read.

- [ ] **Step 1: Write the failing tests**

```js
test('opencodeArgs', () => {
  assert.deepEqual(opencodeArgs({ model: 'a/b#high', prompt: 'paint' }),
    ['run', '--standalone', '--archived', '--auto', '--format', 'json', '--title', 'run', '--model', 'a/b#high', 'paint']);
});

test('readRun reads a finished run', async () => {
  const run = readRun(await fixture('done.jsonl'));
  assert.deepEqual(run.models, ['<probe model from the findings file>']);
  assert.equal(run.finalText, '<the closing sentence in done.jsonl>');
  assert.equal(run.error, null);
  assert.equal(run.finished, true);
});

test('readRun reads provider errors and unknown models', async () => {
  const broken = readRun(await fixture('provider-error.jsonl'));
  assert.ok(broken.error); assert.equal(broken.finished, false);
  // unknown-model.jsonl: assert what the findings file recorded: an error, or a model other than the one asked for
});

test('readRun of nothing', () => {
  assert.deepEqual(readRun(''), { models: [], finalText: '', error: null, finished: false });
});

test('runOpenCode stops a run at its time limit, and on abort', async () => {
  // fake bin: a temp .mjs with a node shebang that prints one line then sleeps 60 s (chmod +x)
  const started = Date.now();
  const timed = await runOpenCode({ bin: fake, args: [], cwd: tmp, env: process.env, timeoutMs: 200, stdoutFile, stderrFile });
  assert.equal(timed.timedOut, true); assert.ok(Date.now() - started < 15_000);
  assert.match(await readFile(stdoutFile, 'utf8'), /started/);
  const controller = new AbortController(); setTimeout(() => controller.abort(), 200);
  assert.equal((await runOpenCode({ bin: fake, args: [], cwd: tmp, env: process.env, timeoutMs: 60_000, signal: controller.signal, stdoutFile, stderrFile })).interrupted, true);
});

test('classify follows the outcomes table', () => {
  const m = 'opencode-go/glm-5.3';
  const done = { models: [m], finalText: 'x', error: null, finished: true };
  const failed = { models: [m], finalText: '', error: 'rate limited', finished: false };
  const base = { requested: `${m}#high`, run: done, exitCode: 0, timedOut: false, interrupted: false, modified: true, xuanAlive: true };
  const cases = [
    [{}, 'done', true, false],
    [{ modified: false }, 'untouched', false, false],
    [{ timedOut: true, run: failed, exitCode: null }, 'timed-out', true, false],
    [{ timedOut: true, modified: false, exitCode: null }, 'untouched', false, false],
    [{ run: failed, exitCode: 1, modified: false }, 'failed-before-edits', false, true],
    [{ run: failed, exitCode: 1 }, 'failed-after-edits', false, false],
    [{ run: { ...done, models: ['other/model'] } }, 'wrong-model', false, false],
    [{ xuanAlive: false, modified: null }, 'xuan-stopped', false, false],
    [{ interrupted: true, exitCode: null }, 'interrupted', false, false],
  ];
  for (const [change, outcome, writes, retry] of cases) {
    const got = classify({ ...base, ...change });
    assert.deepEqual([got.outcome, got.writes, got.retry], [outcome, writes, retry], outcome);
  }
});
```

- [ ] **Step 2: Run:** `node --test test/paint-opencode.test.mjs`. Expected: FAIL.
- [ ] **Step 3: Implement.** `runOpenCode` spawns the process and writes stdout to both the file and a buffer. On the time limit or an abort it sends SIGTERM, then SIGKILL after 10 s.
- [ ] **Step 4: Run:** the tests pass, and so does `npm test`.
- [ ] **Step 5: Commit:** `git commit -m "Run OpenCode and classify how a portrait run ended"` (staging the four files)

### Task 9: llmart — Xuan process and MCP client

**Files:**
- Create: `scripts/lib/paint/xuan.mjs`
- Test: `test/paint-xuan.test.mjs`

**Interfaces:**
- Produces:
  - `startXuan({ bin, env, logFile, show = false, readyTimeoutMs = 30_000 }) → Promise<{ url, token, alive(): boolean, stop(): Promise<void> }>`.
    - It reads `connection.json` and `token` under `env.XDG_CONFIG_HOME` (Shared decisions).
    - It rejects with "Xuan stopped before its MCP server was ready", or with a timeout, adding the last 20 log lines. Either way the process is killed.
    - `stop()` sends SIGINT, waits 10 s, then SIGKILL.
  - `connectXuan({ url, token }) → Promise<XuanClient>`, with:
    - `newDocument(width, height) → Promise<string>`;
    - `isModified(id) → Promise<boolean | null>`, from `list_documents`; `null` when the document isn't open;
    - `exportPng(id, file)` and `saveXuan(id, file)`, which call `export_document`/`save_document` with `{document, path}` and never `overwrite`;
    - `close()`.

    A tool result with `isError` throws an `Error` with the tool's text.

- [ ] **Step 1: Write the failing tests**
  - Most of them skip unless `XUAN_BIN` is set: `{ skip: !process.env.XUAN_BIN && 'set XUAN_BIN (and XUAN_PLUGIN_PATH) to a Xuan build with new_document' }`.
  - `headless Xuan makes, exports and saves a canvas`:
    - start with `xuanEnv` on a temp folder;
    - `newDocument(1080, 1920)` matches a UUID, and `isModified` is `false`;
    - `exportPng` gives a file whose `sharp` metadata is 1080×1920 with alpha;
    - `saveXuan` gives a non-empty file;
    - a second `exportPng` to the same path rejects, and the file is unchanged;
    - after `stop()`, `alive()` is false within 10 s.
  - `startXuan rejects when Xuan exits early` (always runs): `bin: '/bin/false'` rejects with `/stopped before its MCP server was ready/`.

- [ ] **Step 2: Run:** `XUAN_BIN=~/Projects/xuan-new-document/target/release/xuan XUAN_PLUGIN_PATH=~/Projects/xuan-new-document/plugins node --test test/paint-xuan.test.mjs`. Expected: FAIL.
- [ ] **Step 3: Implement** with `Client` and `StreamableHTTPClientTransport` from `@modelcontextprotocol/sdk`, passing the `Authorization` header through `requestInit.headers`. Xuan's stdout and stderr go to `logFile`.
- [ ] **Step 4: Run:** the same command passes, and so does `npm test` (the Xuan tests skip there).
- [ ] **Step 5: Commit:** `git commit -m "Drive headless Xuan from the paint runner"` (staging both files)

### Task 10: llmart — painting one model

**Files:**
- Create: `scripts/lib/paint/paint-one.mjs`
- Test: `test/paint-one.test.mjs`

**Interfaces:**
- Consumes: Tasks 5–9.
- Produces: `paintOne(entry, options, deps = realDeps) → Promise<Result>`.
  - `options = { root, xuanBin, opencodeBin, runsDir, timeoutMs, retries, retryPauseMs = 60_000, keep, show, signal, globalConfigFile, pluginFile, log }`.
  - `deps = { startXuan, connectXuan, runOpenCode, listModels, debugConfig, sleep }`.
  - `Result = { name, model, outcome, reason?, durationMs, files: string[], runFolder?, attempts }`. `files` holds paths relative to `root`; `runFolder` is set when it was kept.

Steps, in order:
1. `refusal` → `refused`. PNG exists → `skipped` ("already painted"). `.xuan` or `.txt` exists without the PNG → `failed` ("images/<file> exists; move it away first").
2. Read and fill `prompt.md`, and read the providers from `globalConfigFile`.
3. Each attempt:
   1. `makeRunFolder`. If `ancestorProblems(work)` finds anything → `failed` ("clean room: …").
   2. `startXuan` → `connectXuan` → `newDocument(1080, 1920)`.
   3. `writeOpenCodeConfig`. If `debugConfig` gives any `sourceProblems` → `failed` ("clean room: …"). If `listModels` lacks `baseModel(model)` → `failed` ("OpenCode doesn't know <model>").
   4. `runOpenCode`, then `readRun` on its stdout. Read `isModified` only while `alive()`. Then `classify`.
   5. When it writes: export the PNG, save the `.xuan`, write the `.txt` when `finalText` isn't empty, and `addGalleryEntry` when `creator` or `stealth` is given. When the canvas was modified but it doesn't write: `saveXuan` to `files.canvas`.
   6. Always, even on throw: close the client and stop Xuan. Remove the run folder only on `done`/`timed-out` without `--keep`.
   7. On `retry` with attempts left and no abort, `sleep(retryPauseMs)` and go again.

   A throw inside an attempt becomes `failed` with its message, and the run folder is kept.

- [ ] **Step 1: Write the failing tests** with fake deps and a temp `root` holding `prompt.md` (`'paint {{model}}\n'`), `images/` and `gallery.json` (`'{\n}\n'`).
  - Fake Xuan client: `newDocument` → `'doc-1'`; `exportPng`/`saveXuan` write a few bytes, and refuse an existing path; `isModified` is scripted.
  - Fake `runOpenCode` returns scripted results with `stdout` built from `done.jsonl`. `listModels` returns `['opencode-go/glm-5.3']`. `debugConfig` returns clean sources for the folder in `env.XDG_CONFIG_HOME`.
  - Entry: `{ model: 'opencode-go/glm-5.3', name: 'GLM 5.3 Prime', creator: 'Z.ai' }`.

  Tests:
  - `done writes the piece and its gallery entry`:
    - outcome `done`;
    - `images/GLM 5.3 Prime - Self-Portrait.{png,xuan,txt}` exist, and the `.txt` is the fixture's final text;
    - `gallery.json` parses with that key → `{ creator: 'Z.ai' }`;
    - `runOpenCode` got args ending `['--model', 'opencode-go/glm-5.3', 'paint GLM 5.3 Prime']`;
    - `newDocument` got `(1080, 1920)`;
    - the run folder is gone, and `stop` was called once.
  - `an empty closing message writes no thoughts file`.
  - `an existing PNG is skipped without starting anything`: no dep is called.
  - `a .xuan without its PNG fails and nothing is overwritten`: the `.xuan` bytes are unchanged.
  - `a Claude model is refused without starting anything`.
  - `an unknown model fails before OpenCode runs`: `runOpenCode` is not called and `stop` is called once.
  - `a leaking config source fails before OpenCode runs`: `debugConfig` adds `/tmp/.opencode`; the reason matches `/clean room/`.
  - `an early provider error is retried once`:
    - the first run is `failed-before-edits`, the second `done`;
    - `attempts === 2`, `sleep` was called once with `60000`, and the files are written once.
  - `two early errors give up after --retries`: `failed-before-edits`, `attempts === 2`.
  - `a failure after edits keeps the canvas in the run folder`:
    - nothing is in `images/`;
    - `runFolder` is set and `<runFolder>/canvas.xuan` exists;
    - `gallery.json` is unchanged.
  - `a wrong model saves nothing to images/`.
  - `Xuan stopping mid-run gives xuan-stopped`: `alive()` turns false during `runOpenCode`; nothing is written and `stop` is still called.
  - `an existing gallery key is left alone`: the files are written, `gallery.json` is byte-identical, and `reason` mentions `gallery.json`.

- [ ] **Step 2: Run:** `node --test test/paint-one.test.mjs`. Expected: FAIL.
- [ ] **Step 3: Implement `paintOne`** as above.
- [ ] **Step 4: Run:** the tests pass, and so does `npm test`.
- [ ] **Step 5: Commit:** `git commit -m "Paint one model's portrait end to end"` (staging both files)

### Task 11: llmart — `npm run paint`, the report, the README

**Files:**
- Create: `scripts/paint.mjs`
- Modify: `package.json` (`"paint": "node scripts/paint.mjs"`), `README.md` (a new section after "Add a piece")
- Test: `test/paint-cli.test.mjs`

**Interfaces:**
- Consumes: `entriesFromFlags`, `entriesFromQueue`, `paintOne`.
- Produces:
  - `parsePaintArgs(argv) → { entries, options }`, with `node:util` `parseArgs`. Flags and defaults:
    - `--model`, `--name`, `--creator`, `--stealth`;
    - `--queue <file>`;
    - `--xuan` (`xuan`), `--opencode` (`opencode`);
    - `--timeout <minutes>` (60), `--retries` (1);
    - `--runs-dir` (`/var/tmp`), `--root` (the repo);
    - `--keep`, `--show`.

    `options` also carries `globalConfigFile` (`<home>/.config/opencode/opencode.json`) and `pluginFile` (`<home>/.config/opencode/plugins/kimi-empty-fix.js`), with `home` from `os.homedir()`.
  - `formatReport(results) → string`.
  - `main(argv)`: the exit code is 0 when every result is `done` or `skipped`, 1 otherwise, and 130 after Ctrl-C.

- [ ] **Step 1: Write the failing tests**

```js
test('parsePaintArgs reads one model from flags', () => {
  const { entries, options } = parsePaintArgs(['--model', 'opencode-go/glm-5.3', '--name', 'GLM 5.3 Prime', '--creator', 'Z.ai']);
  assert.deepEqual(entries, [{ model: 'opencode-go/glm-5.3', name: 'GLM 5.3 Prime', creator: 'Z.ai' }]);
  assert.equal(options.timeoutMs, 3_600_000);
  assert.equal(options.retries, 1);
  assert.equal(options.runsDir, '/var/tmp');
  assert.deepEqual([options.xuanBin, options.opencodeBin, options.keep, options.show], ['xuan', 'opencode', false, false]);
});

test('parsePaintArgs refuses mixed or missing input and bad numbers', () => {
  assert.throws(() => parsePaintArgs(['--queue', 'q.json', '--model', 'a/b', '--name', 'X']), /either/);
  assert.throws(() => parsePaintArgs([]), /--model.*--queue/);
  for (const t of ['0', '-5', 'soon']) assert.throws(() => parsePaintArgs(['--model', 'a/b', '--name', 'X', '--timeout', t]), /timeout/);
});

test('formatReport gives one line per model', () => {
  assert.equal(formatReport([
    { name: 'GLM 5.3 Prime', outcome: 'done', durationMs: 1_394_000, files: ['images/GLM 5.3 Prime - Self-Portrait.png', 'images/GLM 5.3 Prime - Self-Portrait.xuan', 'images/GLM 5.3 Prime - Self-Portrait.txt'] },
    { name: 'Kimi K3.1 Pro', outcome: 'skipped', reason: 'already painted', durationMs: 0, files: [] },
    { name: 'Cat Jam', outcome: 'failed-after-edits', reason: 'rate limited', durationMs: 45_000, files: [], runFolder: '/var/tmp/run-abc123' },
  ]),
  '✓ GLM 5.3 Prime: done (23m 14s), images/GLM 5.3 Prime - Self-Portrait.{png,xuan,txt}\n' +
  '– Kimi K3.1 Pro: skipped, already painted\n' +
  '✗ Cat Jam: failed while painting (45s), rate limited\n    run folder: /var/tmp/run-abc123\n');
});
```

Outcome labels:

| Outcome | Label |
|---|---|
| `done` | done |
| `timed-out` | timed out, check it |
| `skipped` | skipped |
| `refused` | refused |
| `failed-before-edits` | failed before painting |
| `failed-after-edits` | failed while painting |
| `untouched` | never touched the canvas |
| `wrong-model` | wrong model answered |
| `xuan-stopped` | Xuan stopped |
| `interrupted` | stopped |
| `failed` | failed |

Icons: `✓` for done, `!` for timed out, `–` for skipped or refused, `✗` for the rest. Durations: `45s`, `3m 05s`, `1h 02m`. No duration is shown for 0 ms.

- [ ] **Step 2: Run:** `node --test test/paint-cli.test.mjs`. Expected: FAIL.
- [ ] **Step 3: Implement.**
  - Print `Painting <name> (<model>)…` before each model, and the report at the end.
  - The first SIGINT aborts the shared `AbortController`, so the current model stops with `interrupted`, the queue ends, and the report prints.
  - Guard `main` like `build.mjs` does, so tests can import the module.
  - README section "Paint pieces with `npm run paint`" covers:
    - both input forms and the queue format;
    - that until the next Xuan release it needs a `develop` build: `--xuan ~/Projects/xuan-new-document/target/release/xuan` with `XUAN_PLUGIN_PATH=~/Projects/xuan-new-document/plugins`;
    - what is written, and that only done and timed-out pieces reach `images/`;
    - that failed runs keep their run folder;
    - that Claude models stay manual;
    - that nothing is committed.
- [ ] **Step 4: Run:** `npm test` passes, and `npm run paint` with no flags prints the usage error and exits 1.
- [ ] **Step 5: Commit:** `git commit -m "Add npm run paint"` (staging `scripts/paint.mjs`, the test, `package.json` and `README.md`)

### Task 12: llmart — bubblewrap sandbox (only if Task 2 says "Sandbox needed: yes")

**Files:**
- Create: `scripts/lib/paint/sandbox.mjs`
- Modify: `scripts/lib/paint/paint-one.mjs`, `scripts/paint.mjs` (`--no-sandbox`), `README.md`
- Test: `test/paint-sandbox.test.mjs`

**Interfaces:**
- Produces:
  - `sandboxCommand({ bin, args, folder, home }) → { command: 'bwrap', args: string[] }`, where `bin` is the absolute path of the OpenCode binary;
  - `prepareSandbox(folder, home, env) → Promise<env>`:
    - it makes `<run>/data/opencode/auth.json`, a 0600 copy of `~/.local/share/opencode/auth.json`, and `<run>/state`;
    - it sets `XDG_DATA_HOME=<run>/data` and `XDG_STATE_HOME=<run>/state`.

    Claude's call: OpenCode's sessions database holds earlier portraits' messages, so it must not be inside the sandbox.

Sandbox arguments, in order:

```
--die-with-parent --new-session --unshare-all --share-net
--ro-bind /usr /usr --ro-bind /etc /etc
--symlink usr/bin /bin --symlink usr/sbin /sbin --symlink usr/lib /lib --symlink usr/lib64 /lib64
--proc /proc --dev /dev --tmpfs /tmp
--ro-bind <home>/.opencode <home>/.opencode
--bind <home>/.cache/opencode <home>/.cache/opencode
--bind <run>/data <run>/data --bind <run>/state <run>/state
--ro-bind <run>/opencode <run>/opencode
--bind <run>/work <run>/work
--chdir <run>/work
-- <bin> <args…>
```

- [ ] **Step 1: Write the failing tests**
  - `sandboxCommand` deep-equals the list above for `home = '/h'`, `folder.root = '/var/tmp/run-x'`.
  - The rest skip unless `/usr/bin/bwrap` exists. With a temp run folder, running `sh -c` under the sandbox:
    - `cat <repo>/prompt.md` exits non-zero;
    - `ls <run>/xuan` exits non-zero;
    - `touch <run>/work/ok` succeeds.
- [ ] **Step 2: Run:** `node --test test/paint-sandbox.test.mjs`. Expected: FAIL.
- [ ] **Step 3: Implement.**
  - `paintOne` wraps OpenCode in the sandbox by default.
  - Without `bwrap` it fails with "bubblewrap is needed for the fence; pass --no-sandbox to run without it".
  - `--no-sandbox` turns the sandbox off.
- [ ] **Step 4: Run Task 2 Step 5's fence probe through the sandbox:** probes 1–5 and 7 fail, and 6 shows no token. Then run `npm test`.
- [ ] **Step 5: Commit:** `git commit -m "Run OpenCode in a bubblewrap sandbox"` (staging the changed files)

### Task 13: llmart — `--show`, to watch a run

**Files:**
- Modify: `scripts/lib/paint/xuan.mjs`, `README.md`
- Test: `test/paint-xuan.test.mjs`

**Interfaces:**
- Produces: `showConfigToml() → string`. With `show: true`, `startXuan` writes it to `<XDG_CONFIG_HOME>/xuan/config.toml`, runs `xuan` without flags, uses a 5-minute `readyTimeoutMs`, and prints once: "In the Xuan window, allow the MCP Server (open its pane if it hasn't started)."

Claude's call: the run's Xuan doesn't copy the everyday grant. With `--show` you're watching, so you answer Xuan's prompts in its window, including the save and export at the end.

- [ ] **Step 1: Test** that `showConfigToml()` returns exactly `'[plugins.mcp-server]\nenabled = true\n\n[plugins.mcp-server.settings]\nport = 0\n'`.
- [ ] **Step 2: Run:** FAIL. **Step 3: Implement.** **Step 4: Run:** passes.
- [ ] **Step 5: Try it by hand.** Run `npm run paint -- --show --root <a scratch copy of the repo> --model <cheap model> --name "Show Test"`. Expected: the window shows the canvas being painted, and the piece lands in the copy's `images/`. If the keys in `config.toml` don't enable the plugin, read `src/config.rs` on `develop` for the right ones and fix the test to match.
- [ ] **Step 6: Commit:** `git commit -m "Add --show to watch a portrait being painted"` (staging the changed files)

### Task 14: Acceptance — a real queue

- [ ] **Step 1:** Ask the user which models to paint first.
- [ ] **Step 2:** Write `paint-queue.json` (not committed) and run it with `npm run paint -- --queue paint-queue.json --xuan … ` (plus `XUAN_PLUGIN_PATH` until the Xuan release). Expected: one report line per model.
- [ ] **Step 3:** Check the results:
  - `git status` shows only the new pieces and the `gallery.json` lines;
  - `npm test` and `npm run build` pass, and the build lists the new pieces;
  - each PNG looks like a painting;
  - each run's `opencode.jsonl`, kept with `--keep` for this check, shows only `xuan_*` tools and fenced built-ins being called.
- [ ] **Step 4:** Leave everything uncommitted for the user to review. Then remove the Xuan worktree once its branch is merged (`git -C ~/Projects/xuan worktree remove ~/Projects/xuan-new-document`).
