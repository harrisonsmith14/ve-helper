# Hotkey Answer Overlay — Design

**Date:** 2026-04-20
**Status:** Approved (pending spec review)

## Summary

A small Windows desktop app that lets the user press **Alt+G** to draw a rectangle around any part of their screen, sends that region to Claude, and displays the answer as a small always-on-top label near the cursor. Intended for use while studying — a fast "what is this" helper that does not require context-switching to a chat window.

The app runs entirely on the host machine. There is no VM, no network service, no cloud storage, and no telemetry. The user's Anthropic API key is stored locally and used only for direct calls to the Anthropic API.

## Goals

- Press a hotkey, drag a box, see an answer. Sub-two-second perceived latency on a typical broadband connection.
- Answers are short and direct — no explanation, no preamble.
- Zero install friction: a single `.exe` the user can drop on any Windows machine they own.
- Privacy-respecting: no third party other than Anthropic sees the screenshots or answers.

## Non-goals

- No active computer-use agent. Claude never clicks, types, or controls the machine.
- No continuous screen monitoring. Claude only sees what the user explicitly captures.
- No VM, no file sync, no multi-machine coordination. Those are separate problems for later.
- No user accounts, no server, no analytics.
- Not intended for proctored exams or any monitored testing context.

## User Experience

### First run

1. User double-clicks the `.exe`.
2. A tray icon appears. A one-time notification pops up: *"Set your Anthropic API key in Settings to get started."*
3. User right-clicks the tray icon → **Settings** → pastes `sk-ant-…` key → closes.
4. App is ready.

### Normal use

1. User presses **Alt+G** anywhere in Windows.
2. Screen dims to ~40% opacity. Cursor becomes a crosshair.
3. User drags a rectangle around the question.
4. On mouse release: dim overlay disappears. A small always-on-top label appears near the bottom-right of the selection, showing **"thinking…"**.
5. ~1–2 seconds later, the label text updates to the answer (e.g. `B`, `x = 7`, `mitochondria`).
6. The label auto-fades and disappears after 15 seconds, or immediately when the user presses **Esc** or clicks the label.

### Tray menu

Right-click the tray icon:
- **Settings** — opens a small window with fields for API key, model, hotkey, and a "launch on Windows startup" checkbox.
- **Pause** — temporarily disables the hotkey (useful if another app needs Alt+G). Becomes **Resume** when paused.
- **Quit** — exits cleanly.

### Defaults

| Setting | Default |
|---|---|
| Hotkey | `Alt+G` |
| Model | `claude-haiku-4-5` |
| Label auto-fade | 15 seconds |
| Launch on Windows startup | On |
| Minimum selection size | 10×10 px (smaller selections are silently cancelled to prevent accidental API spend) |

## Architecture

Single-process Python app. Six small modules, each with one responsibility.

```
main.py           Startup, tray, lifecycle
├── hotkey.py     Global Alt+G registration, pause/resume
├── selector.py   Dim-screen overlay, drag-rectangle, returns cropped PIL image
├── claude_client.py  Wraps Anthropic SDK: image → answer string
├── overlay.py    Near-cursor "thinking…" → answer label, Esc/fade logic
└── settings.py   Config load/save, settings window
```

### Data flow (one Alt+G press)

```
User presses Alt+G
    ↓
hotkey.py fires callback in main.py
    ↓
main.py calls selector.capture() → returns cropped PIL.Image
    ↓
main.py calls overlay.show_thinking(x, y)  (shown immediately near selection)
    ↓
main.py calls claude_client.answer(image) in a background thread
    ↓
claude_client returns string (or error)
    ↓
main.py calls overlay.update(text)
    ↓
label fades after 15s or on Esc/click
```

The Claude call runs on a background thread so the UI thread stays responsive and the "thinking…" label appears without delay.

## Component design

### `selector.py`

A fullscreen, semi-transparent Tkinter window spans all monitors. Listens for mouse down / drag / mouse up. Draws a rectangle as the user drags. On release, closes itself and returns the captured region as a `PIL.Image`. If the selection is smaller than 10×10 px, returns `None` (caller treats this as a silent cancel).

Multi-monitor: uses `mss` to screenshot the full virtual desktop, then crops.

Cancel with **Esc**: closes and returns `None`.

### `claude_client.py`

Single function:

```python
def answer(image: PIL.Image, api_key: str, model: str) -> str
```

Encodes the image as base64 PNG, sends a vision message to the Anthropic API with:

- **System prompt:** *"You are a homework answer assistant. The user sends a screenshot of a single question. Respond with ONLY the answer — no explanation, no preamble, no 'The answer is'. For multiple choice, reply with just the letter. For math, reply with just the numeric result or expression. Maximum 20 words. If the image does not contain a clear question, reply with exactly: (no question found)."*
- **Model:** from config (default `claude-haiku-4-5`).
- **`max_tokens`:** 100.

Returns the response text, stripped. Raises typed exceptions for the error modes below; does not handle them itself.

### `overlay.py`

Always-on-top, borderless Tkinter `Toplevel` window. Displays text near the selection's bottom-right corner, nudged to stay fully on-screen. Starts with "thinking…", can be updated once to the final answer, and fades out on a 15-second timer, on **Esc**, or on click.

### `hotkey.py`

Wraps the `keyboard` library's global hotkey registration. Exposes `register(hotkey_str, callback)`, `unregister()`, `pause()`, `resume()`. On registration failure (hotkey taken by another app), raises `HotkeyConflictError` with a message suitable for display in Settings.

### `settings.py`

Config file at `%APPDATA%\ve-helper\config.json`:

```json
{
  "api_key": "sk-ant-...",
  "model": "claude-haiku-4-5",
  "hotkey": "alt+g",
  "launch_on_startup": true
}
```

Settings window is a plain Tkinter form: API key (masked entry), model (dropdown: `claude-haiku-4-5`, `claude-sonnet-4-6`, `claude-opus-4-7`), hotkey (text input validated against the `keyboard` library's syntax), launch-on-startup checkbox. Changes are saved on **Save**, applied live.

"Launch on startup" is implemented by writing a shortcut to `shell:startup`, not by editing the registry — simpler and user-removable via `Win+R shell:startup`.

### `main.py`

- Loads config on start.
- Creates the `pystray` icon with the menu described above.
- Registers the hotkey; on conflict, shows a tray notification and opens Settings.
- On hotkey fire: runs the data flow above.
- On **Quit**: unregisters hotkey, dismisses any overlay, exits.

## Error handling

Only the error modes that can actually happen in this app are handled — no speculative branches.

| Error | User sees | Recovery |
|---|---|---|
| No API key set | Overlay text: `"Set API key in Settings"` | User opens Settings via tray. |
| Network unreachable | Overlay text: `"No connection"` | Auto-fade after 5s. |
| API error (401, 429, 5xx) | Overlay text: `"API error (<code>)"` | Auto-fade after 5s. User can retry by pressing Alt+G again. |
| Selection < 10×10 px | Nothing (silent cancel) | User tries again. |
| Hotkey conflict on startup | Tray notification + Settings opens automatically | User changes hotkey. |
| Claude returns `(no question found)` | Overlay shows that string literally | Auto-fade after 5s. |

No retry loops. No queuing. No persistent error state. Each Alt+G is independent.

## Security & privacy

- API key is stored in a user-only-readable `config.json`. Not encrypted at rest — Windows file permissions are the only barrier, which matches how most developer tools (git, AWS CLI, etc.) store credentials.
- Screenshots are sent directly to `api.anthropic.com` over TLS. Not written to disk. Not logged.
- No telemetry, no crash reporting, no analytics.
- App makes no network calls other than to `api.anthropic.com`.

## Testing plan

Intentionally small — this is a ~500-line app.

- **Unit tests** for `claude_client.answer()` (mock the SDK, verify request shape + error translation).
- **Unit tests** for `settings.py` load/save (round-trip a config dict).
- **Manual smoke test** for the end-to-end UX flow: press hotkey → select → see answer. One pass on the dev machine, one pass on the target laptop.
- No integration tests against the real Anthropic API.

## Packaging & distribution

- `pyinstaller --onefile --noconsole --icon=app.ico main.py` produces a single `.exe`.
- Distribution is "copy the `.exe` to the laptop and run it." No installer.
- Python runtime is bundled inside the exe — target machine needs nothing installed.

## Out of scope (explicitly deferred)

These are real future wants, but not part of this spec:

- **File sync between PC and laptop.** Likely solution: Syncthing. Separate concern; not in this app.
- **Voice input.** Shift+Alt+G → record → transcribe → send with image.
- **"Explain" mode.** Modifier key that asks for a full explanation instead of just the answer.
- **History.** A log of recent screenshots + answers the user can scroll back through.
- **Model routing.** Auto-pick Haiku for trivial questions, Sonnet for hard ones.

## Open questions

None at time of writing. Implementation can begin once the user approves this spec.
