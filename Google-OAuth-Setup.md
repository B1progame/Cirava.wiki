# Google OAuth Setup

This guide configures Cirava to call the Google Drive API using your own Google Cloud project. Google changes Console labels over time; the resource types and settings below are the important part.

## Before you start

- A Google account with Google Drive enabled.
- Access to [Google Cloud Console](https://console.cloud.google.com/).
- The Cirava Windows desktop app. The browser inspection preview cannot perform native OAuth or access local files.

Cirava needs an OAuth **Desktop app** client, not a Web application client, API key, service account, or downloaded `credentials.json` file. Cirava's setup screen takes the OAuth client ID; never upload a secret or token to GitHub.

## Step 1 — Create or select a Cloud project

Open Google Cloud Console and select a project from the project picker, or create one for Cirava. Keep a separate project for development/testing if you also manage a production OAuth app. Google Cloud may ask you to select a billing account or configure billing for unrelated products; Drive OAuth setup itself does not require starting a promotional free trial.

## Step 2 — Enable Google Drive API

In the selected project, open **APIs & Services → Library** (or search the Console for API Library), find **Google Drive API**, open it, and click **Enable**. Confirm the project selector still shows the intended project if the API page appears empty or reports a project-selection problem.

## Step 3 — Configure the OAuth consent / Google Auth Platform

Open **Google Auth Platform** (some projects/Console layouts may still label this **OAuth consent screen**).

### Branding

Set the application name and user-support email. Add developer contact information where prompted and save the changes. Use accurate information for the project owner; Cirava does not need your password.

### Audience

- Choose **External** if you are authorizing personal Google accounts or accounts outside one Google Workspace organization.
- Choose **Internal** only when the app is restricted to users in the owning Google Workspace organization and the Cloud project supports that audience.
- If an External app is in **Testing**, add every Google account that will sign in to the **Test users** list and save. An account not listed there cannot finish authorization while the app is in this state.

Testing is appropriate for your own development project. For External apps in Testing, Google currently limits the test-user list and expires test-user authorizations after seven days for scopes outside the basic profile/email/OpenID set. Because Cirava requests `drive.file`, expect to authorize again periodically until the OAuth project is appropriately published. See Google's current [test/publishing status guidance](https://support.google.com/cloud/answer/15549945).

### Data Access / scopes

Cirava's code requests this Drive scope:

```text
https://www.googleapis.com/auth/drive.file
```

Declare only scopes the app needs in the consent configuration. Do not add the broad `drive` or `drive.readonly` scopes just to make the file list look fuller. Those are restricted scopes with additional verification and policy requirements. Review Google's [Drive API scope table](https://developers.google.com/workspace/drive/api/guides/api-specific-auth) before changing scope configuration.

## Step 4 — Create a Desktop OAuth client

In **Google Auth Platform → Clients** (or **APIs & Services → Credentials**):

1. Select **Create client** / **Create credentials → OAuth client ID**.
2. Set the application type to **Desktop app**.
3. Give the client a recognizable name, such as `Cirava on my PC`, and create it.
4. Copy the entire client ID. It typically ends with `.apps.googleusercontent.com`.
5. Keep any client secret Google displays private and local. Do not paste it into chat, a public issue, a screenshot, or a committed file.

Cirava starts a local HTTP listener on `127.0.0.1` at an available port for each sign-in. The port is selected at runtime, so do not invent a Web-client redirect URI or replace the credential with a Web application client. Google's [native-app OAuth guide](https://developers.google.com/identity/protocols/oauth2/native-app) documents the installed-app loopback flow and PKCE.

## Step 5 — Configure Cirava and authorize

1. Open Cirava's first-run setup or **Settings → Google account**.
2. Paste the full Desktop client ID.
3. If the UI offers a client secret field and your client requires one, enter it directly into Cirava. Desktop OAuth clients are installed clients; do not treat an embedded secret as a server-side secret.
4. Run **Test configuration**. A successful result verifies the ID format and network reachability, not that the consent screen is fully correct.
5. Choose **Continue with Google** and use an account allowed by the Audience setting.
6. Review and approve the Google consent screen. After the local callback reports success, return to Cirava and verify the connected account appears.

The full browser-to-token sequence and local token protection are described in [Authentication Internals](https://github.com/B1progame/Cirava/wiki/Authentication-Internals).

## Important: `drive.file` scope limitation

`drive.file` is a per-file scope, not permission to enumerate and modify every existing item in the user's Drive. Google describes it as allowing the app to create files and work with files the user opens with the app or explicitly shares with it. Cirava uses a custom Drive browser, so a folder that exists in Drive may not be visible to Cirava if it has not been made accessible to the app under this scope.

If existing folders are missing, first confirm the account is correct, the OAuth consent was granted to this client, and the folder is accessible to the signed-in user and app. Do not “fix” this by silently requesting `drive` or `drive.readonly`; broader access needs an explicit product/security decision and, for restricted scopes, Google's required verification. See [Troubleshooting](https://github.com/B1progame/Cirava/wiki/Troubleshooting#drive-shows-fewer-files-or-folders-than-expected).

## Official Google references

- [OAuth 2.0 for desktop apps](https://developers.google.com/identity/protocols/oauth2/native-app)
- [Google Drive API Python quickstart — enable API, consent, Desktop client](https://developers.google.com/workspace/drive/api/quickstart/python)
- [Choose Drive API scopes](https://developers.google.com/workspace/drive/api/guides/api-specific-auth)
- [Manage OAuth app audience and testing users](https://support.google.com/cloud/answer/15549945)
