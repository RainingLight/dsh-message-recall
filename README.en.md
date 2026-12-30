[简体中文](./README.md) | **English**

# dsh-message-recall

> ## ⚠️ Important: purely vibe-coded output, NOT human-verified
>
> **This repository's v0.4.0 (including all of its DSH 0.4.x compatibility work) is purely vibe-coded output and has not been verified by any human.**
> The code, documentation, tests and any "verified" claims were produced by AI without **human review, re-testing or approval**. Passing automated tests is not the same as human verification.
> Do not treat this as production-grade or safe software. Review the code yourself, back up your data, and test it in an isolated environment before use. You use it at your own risk.
>
> **中文：** 本版本纯属 Vibe Coding 产物，未经任何人工验证；自动化测试通过不等于经过人工验证。使用前请自行审阅代码、备份数据并在隔离环境测试，风险自负。

> **In short: let yourself Edit any sent prompt or AI reply in place, Recall a prompt (together with its AI reply), Reroll an answer in place, Delete a single message, or Trim everything from a point onward in [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/dsh) — without forking a new session or having changes lost after a restart.**

> 📦 This repository is a fork of [kyle123740/dsh-message-recall](https://github.com/kyle123740/dsh-message-recall); **v0.4.0** adds DSH `0.4.x` compatibility.

Right **underneath every prompt and AI reply** (always visible, no hovering required), you get a crisp pill toolbar:

```text
Your prompt         [ ✎ Edit ] [ ↩ Recall ]  |  [ 🗑 Delete ]  [ ✂ Trim ]
AI reply / tool row [ ✎ Edit ] [ ↻ Reroll ]  |  [ 🗑 Delete ]  [ ✂ Trim ]   (tool rows omit Edit)
```

---

## The Five Actions at a Glance

| Button | Appears on | What happens when you click it | When to use |
| --- | --- | --- | --- |
| **✎ Edit** | Your prompts & AI text replies | Opens an inline editor in place (`Ctrl+Enter` to save) and updates the message text while preserving images/files/tool calls across both the model context and UI. | Fix a typo in your prompt or adjust an AI reply directly to steer the next turns. |
| **↩ Recall** | Your prompts | **One click**: removes your prompt **together with its AI reply**, and drops your original text **back into the input box** so you can edit and resend. | Sent a typo, forgot context, and want both the question and answer gone cleanly. |
| **↻ Reroll** | AI replies & tool rows | Keeps your prompt intact (including images/files) and **regenerates the answer in place**.<br>• **Latest reply**: 1 click to regenerate immediately<br>• **Earlier reply**: 2 clicks to confirm (trims later turns) | The model gave a weak answer or you switched models and want another take. |
| **🗑 Delete** | Any message | **Two clicks to confirm**: deletes just that message.<br>(Deleting an AI reply with tool calls removes that step's tool results together so the next API call stays valid.) | Remove one unwanted message while keeping surrounding turns intact. |
| **✂ Trim** | Any message | **Two clicks to confirm**: deletes that message and everything after it in place. | The conversation drifted off-track and you want to cut back to an earlier point. |

> **Tip**: If you want **Recall** to remove *only* your prompt without touching the AI reply, set `recallWithReply: false` in the plugin config (see [Optional Config](#optional-config) below), or simply use the **🗑 Delete** button.

---

## Quick Install (3 Steps)

### Step 1: Install the plugin

Run one of the commands below in DSH's built-in terminal (or any terminal with `dsh`):

```bash
# DSH Desktop: install the v0.4.0 release from this repository (recommended)
dsh plugin --profile desktop add github:RainingLight/dsh-message-recall#v0.4.0

# Or track this repository's main branch
dsh plugin --profile desktop add github:RainingLight/dsh-message-recall

# DSH Web (swap profile to web)
dsh plugin --profile web add github:RainingLight/dsh-message-recall#v0.4.0
```

> ℹ️ This fork's `v0.4.0` is distributed through GitHub Releases, not npm. The upstream npm package `@kyle123740/dsh-message-recall` is still `0.3.x` and does not include this 0.4 compatibility work, so the install commands above point at `RainingLight/dsh-message-recall`.
>
> The package name stays `@kyle123740/dsh-message-recall` (same as upstream, so it replaces the old plugin seamlessly); no plugin configuration change is needed when installing from GitHub.

> ⚠️ **Check the scoped package name**: The bare npm package `dsh-message-recall` belongs to a different author's plugin ([Jipcon/DSH-plugins](https://github.com/Jipcon/DSH-plugins)) and is **unrelated** to this repository. This fork's package name stays `@kyle123740/dsh-message-recall` (same as upstream); installing the upstream npm package still gives `0.3.x`.

### Step 2: Enable it in Settings

Open **Settings → Plugins** in DSH and toggle on `message-recall` (`@kyle123740/dsh-message-recall`).

### Step 3: Restart DSH

Restart DSH Desktop (or restart the target profile and reload the page), and the action buttons will appear right underneath every prompt and AI reply.

### Update & Uninstall

```bash
# Update to latest
dsh plugin --profile desktop add github:RainingLight/dsh-message-recall

# Uninstall (use the full scoped package name)
dsh plugin --profile desktop remove @kyle123740/dsh-message-recall
```

Uninstalling is non-destructive: session files remain intact and previously hidden rows simply become visible again.

---

## Compatibility

| Item | Details |
| --- | --- |
| **Supported range** | DSH `0.1.7`, `0.2.x`, `0.3.x`, `0.4.x` (Node `>=22.19`; DSH 0.4 itself requires Node `^24.22.3` / `>=26.13.1`) |
| **Tested on** | **DSH Desktop `0.4.0-rc.2`**, `0.3.0-rc.2`, `0.3.0-rc.1`, **`0.2.2-rc.5`**, as well as `0.2.1` / `0.2.0` / `0.1.7` |
| **Check your version** | Run `dsh --version` |

**DSH 0.4.x adaptation (v0.4.0)**

- DSH 0.4 removed `InputActions.focus()`: recall still puts the prompt back into the composer, but no longer auto-focuses it. The plugin now checks that the method exists, so older hosts keep the previous auto-focus.
- DSH 0.4's process folding renders one assistant reply as two rows — reasoning and response — and the reasoning row's `data-chat-flow-key` is a composite key. The plugin maps both rows back to the same message through `data-chat-node-key`, puts the action cluster only on the response row, and hides both rows together when the message is deleted, recalled, or trimmed.
- Bubble and editor widths now use `--dsh-chat-bubble-max-width` and row-relative percentages, following 0.4's reset of the message-column width variables.

---

## FAQ

<details>
<summary><b>1. Will the AI still remember deleted/recalled messages, or will they come back after a restart?</b></summary>

**No.** Removed messages leave both the **model context** and the **chat UI**, and tombstones are flushed to the durable session log so deletions stay gone across reloads and restarts.

</details>

<details>
<summary><b>2. Why don't the buttons appear underneath messages?</b></summary>

Common causes:
1. **The Agent is currently running**: buttons hide while a response or tool call is in flight to prevent race conditions;
2. **DSH has not been restarted after installation**;
3. **System prompts** cannot be recalled or deleted;
4. **Compacted history** already folded by compaction cannot be split row-by-row.

</details>

<details>
<summary><b>3. Can I undo a deletion? Is the text gone forever?</b></summary>

There is **no in-UI undo button**. However, DSH session logs are append-only (`$DSH_HOME/sessions/<project>/<session-id>/session.v4.jsonl.zstd`), so the raw events remain on disk and can be inspected if needed with `scripts/read-session-log.mjs`.

</details>

<details>
<summary><b>4. How do I recall only my own prompt without deleting the AI reply?</b></summary>

Either use the **🗑 Delete** button on your prompt row (which only removes that single row), or set `recallWithReply: false` in the plugin config below.

</details>

---

## Optional Config

No configuration is needed out of the box. If you want `Recall` to leave the AI reply intact, add:

```yaml
- id: message-recall
  name: '@kyle123740/dsh-message-recall'
  config:
    recallWithReply: false     # set false to recall only the prompt itself (default: true)
    emptyContentGuard: true    # auto-migrate legacy empty tombstones & guard blank user messages (default: true)
```

---

## Technical Internals, HTTP API & Development (For Developers)

<details>
<summary><b>Expand for architecture, append-only tombstones, HTTP API, test suites & diagnostics</b></summary>

### 1. How It Works

1. **Append-only tombstones**: Uses the same `Session.append("user/message", ..., { surfaceOp: { op: "replace", startSeq, endSeq } })` surface replacement mechanism as official compaction.
2. **Durable v4 source identity**: Format v4 rejects `source.kind: "plugin"`, so tombstones declare `source.kind: "user"` with `source.producer: "message-recall"`.
3. **Non-empty placeholder & clean reroll**: Standard tombstones carry `content: [{ type: "text", text: "[已撤回]" }]` so strict OpenAI-compatible gateways never return HTTP 400 on empty user messages. `reroll` carries the cloned original user prompt (preserving images/files) and triggers regeneration via `agent.followup` rewritten to `runtime-context` in `agent/pre-step`.
4. **Client-derived transcript hiding**: Mounts into `conversation.input.overlay`, subscribes to `eventSource`, derives hidden rows via `shadowRanges`, and hides orphaned `turn-tail` / `turn-process` rows and empty `ChatGroupSeat` wrappers.
5. **Security & capability boundaries**: The client only sends same-origin `POST /dsh-message-recall` requests to the local DSH process (no external network access); the host performs persistence strictly through DSH's session storage APIs with no subprocess execution or direct credential access.

### 2. HTTP Endpoint

```http
POST /dsh-message-recall
Content-Type: application/json

{ "sessionId": "session-…", "action": "recall" | "delete" | "deleteFrom" | "reroll" | "edit", "seq": 42 }
// Or use "messageId" instead of "seq"; optional boolean "includeReply" for action:"recall"; string "text" for action:"edit"
// Diagnostic / migration: { "sessionId": "session-…", "action": "inspect" | "migrate" }
```

### 3. Tests & Support Scripts

```bash
npm install
npm test   # runs verify.mjs, verify-persistence.mjs, verify-client.mjs
```

Read-only log inspection tools (no running DSH needed):

```bash
node scripts/explain-session.mjs "<session-dir>/session.v4.jsonl.zstd" --rows
node scripts/list-sessions.mjs "$DSH_HOME/sessions" --hours 6
node scripts/scan-replace.mjs "$DSH_HOME/sessions" --hours 24
node scripts/read-session-log.mjs "<session-dir>/session.v4.jsonl.zstd"
```

UI Console diagnostics:

```js
JSON.stringify(window.__MCR_DEBUG__, null, 1)
```

</details>

---

## Credits

Design informed by community DSH plugins: [dsh-turn-hard-delete](https://github.com/shuanzhe/dsh-turn-hard-delete), [dsh-rewind](https://github.com/SiriLee/dsh-rewind), and `dsh-plugin-session-delete`.

## Licence

[MIT](./LICENSE)
