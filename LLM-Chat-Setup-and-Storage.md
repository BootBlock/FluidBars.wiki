# LLM Chat Setup and Storage

LLM Chat is a first-party FluidBars plugin that combines shared provider account selection with panel-local conversation workflows.

## What It Includes Today

- Shared account and model selection from app-wide LLM settings
- Local conversation management
- Approved host-action execution with transcript logging
- Scheduled prompts
- Copied or linked draft attachments
- A detached transcript workspace for longer history

## Setup

1. Open Settings and go to the LLM section.
2. Configure policy defaults such as persistence and attachment handling.
3. Add or edit provider accounts.
4. Refresh model lists when needed.
5. Add the LLM Chat plugin to a bar and choose the account, model, and conversation.

## Provider Notes

- Gemini OAuth uses the shared Google desktop registration used by Google-enabled FluidBars features.
- Azure OpenAI OAuth uses the built-in Microsoft Entra device-code flow exposed through Settings.

## Storage

Shared LLM data lives under `%LOCALAPPDATA%\FluidBars\Llm`.

Common locations include:

- `store.json`
- `conversations\{conversationId}.json`
- `models\{accountId}.json`
- `attachments\{conversationId}\...`
- `exports\...`
- `Secrets\...`

## Security Notes

- Plaintext provider secrets are not stored in panel settings.
- Panel settings keep local selection state such as the chosen account, model, conversation, and draft state.
- Treat the LLM storage area as local user data and protect it the same way you would other profile-scoped application data.

## Current Limitation

The current shipped panel focuses on account configuration, local workspace state, attachments, and transcript handling. Live provider prompt submission from the panel surface is not yet the main delivered focus of the current build.

## Related Pages

- [LLM Chat](LLM-Chat)
- [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security)