# LLM Chat

LLM Chat provides a local conversation workspace backed by shared LLM provider accounts. It supports multi-model selection, local conversation history and transcripts, file attachments, scheduled prompts, and host-provided tool actions — all accessible from a compact panel, a resizable flyout, or a detached tool window.

The current release saves prompts into the local workspace. It does not send prompts to live provider chat-completion endpoints yet.

## At A Glance

| Detail | Value |
|---|---|
| Category | Productivity |
| Panel size | Compact (icon badge) |
| Flyout | Resizable — draft, conversation, account/model selection, attachments, scheduled prompts, host actions |
| Detached window | Full conversation workspace with sidebar and transcript |
| Works well with | [Notes](Notes), [Quick Launch](Quick-Launch), [Clipboard History](Clipboard-History) |

## What It Shows

The panel displays a compact robot icon badge (🤖). All interaction happens in the flyout or the detached conversation workspace window.

### Flyout Sections

The flyout is organised into collapsible sections, each of which remembers its expanded or collapsed state:

1. **Draft** — A multi-line text box for composing prompts. Press **Ctrl+Enter** or click **Save prompt** to save the draft into the selected local conversation. A clear button resets the draft. A saving indicator appears while the workspace write is in progress.

2. **Conversation** — Shows the last assistant response (headline and body), a preview of your current draft, and a workspace summary. An **Open workspace** button launches the full detached conversation window.

3. **Account & Model** — Select which LLM provider account and model to use. Accounts are configured at the app level (see [LLM Chat Setup and Storage](LLM-Chat-Setup-and-Storage)). The model field supports both selection from provider catalogues and freeform text entry. If no accounts are configured, a guidance panel with a **Configure LLM Accounts** button is shown.

4. **Attachments** — Add files to the current draft. Choose between **Copy into workspace** (embeds the file) or **Link original file** (references the path). An attachment summary and clear button are provided.

5. **Scheduled Prompts** — Create prompts that run automatically at intervals (every 5 minutes, 15 minutes, 1 hour, or 6 hours). Schedules can be paused, run immediately, or deleted. Each scheduled prompt runs in the background even when the flyout is closed.

6. **Host Actions (Tools)** — Browse and invoke host-provided tools (actions that FluidBars exposes to the LLM). Each tool requires approval before it can be used, with a two-tier model: approve at the account level or approve for a specific panel origin.

### Detached Conversation Workspace

Clicking **Open workspace** launches a full-size tool window with:

- A **conversation sidebar** listing all conversations, with New and Delete buttons.
- A **conversation detail view** showing the title, metadata, and summary.
- A **transcript scroll viewer** with message bubbles for the full conversation history.
- An **Add current draft** button to include the flyout draft in the selected conversation.

## Settings

LLM Chat settings are stored per panel instance rather than through a global settings schema:

| Setting | Type | Default | Description |
|---|---|---|---|
| Account | Selection | *(none)* | The LLM provider account to use. Configured at the app level. |
| Model | Text / Selection | *(none)* | The model to use. Can be selected from a provider catalogue or entered as freeform text. |
| Active Conversation | Selection | *(none)* | The currently active conversation in the workspace. |

Draft text, section collapse states, and conversation selection are all automatically persisted so you return to where you left off.

## Common Uses

- **Prompt staging workspace** — Keep LLM-ready prompts and conversation context accessible from the bar without opening a separate note-taking surface. Compose a prompt, save it to the local conversation, and continue refining it in the flyout or detached workspace.
- **Scheduled background notes** — Set up recurring prompt entries for summaries, check-ins, or reminders at regular intervals. The background scheduler runs even when the flyout is closed, and entries appear in the conversation transcript.
- **Multi-model comparison** — Switch between different models (or different providers) using the account and model selectors to compare responses. Each conversation retains its full transcript.
- **Attachment-aware conversations** — Attach files to your prompts for context-rich interactions. Choose to copy files into the workspace for portability or link them from their original location.
- **Approved host actions** — When host actions are available, you can approve and run FluidBars-provided tools from the panel, with results logged back into the local transcript.
- **Dedicated workspace** — For longer, multi-turn conversations, open the detached workspace window. It provides a full conversation list, transcript view, and management controls that go beyond what the flyout offers.

## Tips

- Draft text is auto-saved with a short debounce delay (400 ms), so your in-progress prompt is never lost if the flyout closes or the bar restarts.
- **Save prompt** writes the current draft to the selected local conversation. Live provider responses are planned for a future release.
- The flyout enforces a minimum size of 420×360 pixels and supports horizontal resizing, making it comfortable for longer prompts and responses.
- If you have multiple LLM provider accounts configured, the plugin auto-resolves to the first enabled account when none is explicitly selected. You can override this at any time.
- Model discovery is asynchronous. Cached catalogues come from Settings, and local Ollama or LM Studio accounts can also refresh live model suggestions from the panel model picker while their local servers are running.
- LM Studio accounts use the OpenAI-compatible local server, default to `http://127.0.0.1:1234`, and do not require a stored API key.
- Scheduled prompts track their next due time in UTC. If a prompt is past due when the background scheduler ticks (every 30 seconds by default), it fires immediately.
- The two-tier tool approval model (account-wide vs. panel-origin) gives you granular control over what the LLM can do. Account-wide approval is more convenient; panel-origin approval is more restrictive.
- Conversation data is stored locally under `%LOCALAPPDATA%\FluidBars`. See [LLM Chat Setup and Storage](LLM-Chat-Setup-and-Storage) and [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security) for full details on data location and privacy.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [LLM Chat Setup and Storage](LLM-Chat-Setup-and-Storage)
- [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security)