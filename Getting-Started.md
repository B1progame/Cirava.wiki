# Getting Started

## 1. Install Cirava

Download the current Windows installer from [GitHub Releases](https://github.com/B1progame/Cirava/releases/latest), run it, and start Cirava. Use the signed-in Windows profile where you want the app's locally protected OAuth credentials to remain available.

## 2. Configure Google Drive access

On first launch, Cirava guides you through Google OAuth setup. You need a Google Cloud project with the Drive API enabled and a **Desktop app** OAuth client. Follow [Google OAuth Setup](https://github.com/B1progame/Cirava/wiki/Google-OAuth-Setup) for the full walkthrough.

Paste the complete client ID into Cirava's setup screen. The ID normally ends in `.apps.googleusercontent.com`. A desktop client secret may be provided by Google, but the app's installed-client flow does not require one for the standard PKCE exchange. If Cirava explicitly asks for an optional secret, enter it only in the app; never put it in source control, screenshots, chat, or the Wiki.

Use Cirava's **Test configuration** step before signing in. It checks the client-ID shape and that Google's OAuth discovery and Drive API endpoints are reachable. It does not validate the OAuth consent configuration or prove the credentials are accepted; the real browser sign-in is the end-to-end authorization check.

Choose **Continue with Google**, select the intended Google account, review Google's consent page, and approve. After Google redirects back to the local Cirava callback, return to the app. The setup should report that Drive is connected.

## 3. Move files

### Upload

1. Choose **Upload to Drive** from Home or **Upload** from the Drive page.
2. Pick local files or a folder, or explicitly choose the Cobalt 20 GB test payload if that option is available in your build.
3. Choose a destination folder in Drive.
4. Press and hold the upload control until its hold indicator completes. Releasing early cancels confirmation.
5. Cirava queues the batch and opens **Transfers**, where progress, retries, and completion are shown.

The Cobalt item is generated test data, not a real file shipped with Cirava. It is a genuine 20 GB upload and can consume 20 GB of Drive storage. Do not start it unless you intend to transfer that amount. Test upload availability can also depend on Cirava's **Test data** preference.

### Download

Open Drive, browse to the item, choose a local destination, and hold to confirm. Cirava writes to the selected local path and keeps resumable progress for interrupted downloads.

## 4. Understand two different “Testing” settings

- **Google OAuth publishing status = Testing** is configured in Google Cloud Console. It limits which Google accounts may authorize the OAuth client; Google also applies a seven-day authorization/refresh-token expiry to External test users for scopes such as `drive.file`.
- **Cirava Settings → Test data** is an app preference for sample/test workflows. It does not change Google's OAuth audience, consent screen, or token lifetime.

## 5. Where local app data lives

Cirava uses `%APPDATA%\Cirava` for local application data. OAuth token/secret blobs are DPAPI-protected on Windows; transfer records and resumable-transfer state are stored locally. Do not manually copy token files between Windows accounts. Signing out clears the saved OAuth token; it does not revoke the app's grant in Google Account settings.

For errors, continue to [Troubleshooting](https://github.com/B1progame/Cirava/wiki/Troubleshooting). For the actual login and transfer implementation, see [Authentication Internals](https://github.com/B1progame/Cirava/wiki/Authentication-Internals) and [Architecture and Data Flow](https://github.com/B1progame/Cirava/wiki/Architecture-and-Data-Flow).
