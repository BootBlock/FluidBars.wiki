# Google Setup for Google-Enabled Plugins

Google-enabled FluidBars plugins share one desktop OAuth registration so you only need to configure the Google client once per machine.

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

## Notes

- FluidBars uses a loopback redirect and chooses an available localhost port at runtime.
- Do not commit the credentials file or any real client secret.
- If the file is missing, Google-enabled plugins remain signed out and show setup guidance.

## Related Pages

- [Troubleshooting](Troubleshooting)
- [LLM Chat Setup and Storage](LLM-Chat-Setup-and-Storage)