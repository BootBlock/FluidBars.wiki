# Google Setup for Google-Enabled Plugins

Google-enabled FluidBars plugins share one desktop OAuth registration so you only need to configure the Google client once per machine.

Current Google-enabled surfaces include:

- [Gmail](Gmail)
- Agenda in [Calendar and Date](Calendar-and-Date)
- Google Drive in [Cloud Storage Quota](Cloud-Storage-Quota)

## Credentials File

Create the local credentials file at:

`%LOCALAPPDATA%\FluidBars\Auth\google-oauth.json`

Expected format:

```json
{
  "client_id": "YOUR_CLIENT_ID.apps.googleusercontent.com",
  "client_secret": "GOCSPX-YOUR_CLIENT_SECRET"
}
```

## Setup Flow

1. Create or select a Google Cloud project.
2. Enable the APIs required by the Google-enabled plugins you plan to use.
3. Configure the OAuth consent screen.
4. Create a Desktop app OAuth client.
5. Copy the client ID and client secret into the local JSON file.

### APIs to Enable

- **Gmail API** for [Gmail](Gmail)
- **Google Calendar API** for Agenda in [Calendar and Date](Calendar-and-Date)
- **Google Drive API** for Google Drive in [Cloud Storage Quota](Cloud-Storage-Quota)

### Consent Screen Scopes

Common identity scopes:

- `openid`
- `https://www.googleapis.com/auth/userinfo.profile`
- `https://www.googleapis.com/auth/userinfo.email`

Plugin feature scopes:

- `https://www.googleapis.com/auth/gmail.readonly`
- `https://www.googleapis.com/auth/gmail.modify`
- `https://www.googleapis.com/auth/calendar.readonly`
- `https://www.googleapis.com/auth/drive.metadata.readonly`

## How Shared Sign-In Works

- FluidBars uses a loopback redirect and chooses an available localhost port at runtime.
- The shared token cache lives under the FluidBars local app-data folder and is protected for the current Windows user.
- Signing out of one Google-enabled surface signs out the shared Google account for the other Google-enabled surfaces in the same app process.
- If the credentials file is missing, Google-enabled plugins remain signed out and show setup guidance with the expected path.

## Notes

- Do not commit the credentials file or any real client secret.
- Use a Desktop app OAuth client, not a Web application client, because FluidBars authenticates as a native desktop app.

## Related Pages

- [Calendar and Date](Calendar-and-Date)
- [Cloud Storage Quota](Cloud-Storage-Quota)
- [Gmail](Gmail)
- [Troubleshooting](Troubleshooting)
- [LLM Chat Setup and Storage](LLM-Chat-Setup-and-Storage)