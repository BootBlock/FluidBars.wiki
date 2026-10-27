# LLM Chat Setup and Storage

LLM Chat is a first-party FluidBars plugin that combines shared provider account selection with panel-local conversation workflows.

## What It Includes Today

- Shared account and model selection from app-wide LLM settings
- Local conversation management
- Approved host-action execution with transcript logging
- Scheduled prompts
- Copied or linked draft attachments
- A detached transcript workspace for longer history

The current release stores prompt entries locally. Live provider endpoint submission is planned for a future release.

## Setup

1. Open Settings and go to the LLM section.
2. Configure policy defaults such as persistence and attachment handling.
3. Add or edit provider accounts.
4. Refresh model lists when needed.
5. Add the LLM Chat plugin to a bar and choose the account, model, and conversation.

## Provider Notes

- LM Studio is available as a local provider. Start LM Studio's local server, use the default endpoint `http://127.0.0.1:1234` or the explicit `/v1` endpoint, and refresh models to load `/v1/models` suggestions. No API key is required for the local server path.
- Ollama is available as a local provider and refreshes models from its `/api/tags` endpoint.
- Gemini OAuth uses the shared Google desktop registration used by Google-enabled FluidBars features.
- Azure OpenAI OAuth uses the built-in Microsoft Entra device-code flow exposed through Settings.
- Azure OpenAI has no default address, because every resource has its own. The endpoint field shows an example and you must enter your resource root, for example `https://your-resource.openai.azure.com`.
- Anthropic and Gemini use the provider's own fixed address, so the Add or Edit account dialog hides the endpoint field for them. Changing an existing account's provider to one of these replaces the address the account held before. The LLM section of Settings always shows the address the account will actually use.
- An account that authenticates with an API key must use an `https://` address, unless the address is on this machine. FluidBars checks this whether or not the endpoint field is on screen.
- Changing an account's provider clears the endpoint, the API key and the default model, because each of these belongs to one provider. Select the original provider again and the dialog restores what you had entered for it.
- A cached model list belongs to the server it was read from, so FluidBars discards it when you point an account at a different one. Use Refresh models to read the new server's list.
- Model lists cached by an earlier release do not record which server they came from, so FluidBars does not reuse them. Each account needs Refresh models once after upgrading. Ollama and LM Studio accounts read their list again on their own.

## Storage

Shared LLM data lives under `%LOCALAPPDATA%\FluidBars\Llm`.

Common locations include:

- `store.json`
- `conversations\{conversationId}.json`
- `models\{accountId}.json`
- `attachments\{conversationId}\...`
- `exports\...`
- `Secrets\...`

`store.json` records the format version that wrote it. If a newer version of FluidBars wrote it in a format this version cannot read, FluidBars leaves the file unchanged, does not fall back to an older copy, and reports the problem in LLM Chat and in Settings. Settings that a newer version added in the same format are kept and written back unchanged. See [Settings a Newer Version Added](Profiles-Backup-Import-and-Export#settings-a-newer-version-added).

## Security Notes

- Plaintext provider secrets are not stored in panel settings.
- Panel settings keep local selection state such as the chosen account, model, conversation, and draft state.
- Treat the LLM storage area as local user data and protect it the same way you would other profile-scoped application data.

## Current Limitation

The current shipped panel focuses on account configuration, local workspace state, attachments, and transcript handling. The flyout and detached workspace save prompts locally; they do not send prompts to provider chat-completion endpoints yet.

## Related Pages

- [LLM Chat](LLM-Chat)
- [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security)