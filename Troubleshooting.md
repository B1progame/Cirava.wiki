# Troubleshooting

## Google says the app is not configured or the account is not allowed

- Confirm the OAuth client is **Desktop app**, not Web application.
- Confirm the Google Drive API is enabled in the same Cloud project as the OAuth client.
- For an External app in Testing, add the exact Google account to **Google Auth Platform → Audience → Test users**.
- Check whether the project is Internal: only eligible accounts in its Workspace organization can authorize it.
- Recheck that the full client ID was pasted into Cirava and that it belongs to the project whose consent screen you configured.
- Run Cirava's Test configuration, then retry sign-in in the system browser.

Google Console wording can change; use the official [Google Drive quickstart](https://developers.google.com/workspace/drive/api/quickstart/python) and [Desktop OAuth guide](https://developers.google.com/identity/protocols/oauth2/native-app) if the navigation labels differ.

## Sign-in works, then stops working about a week later

For an External OAuth app left in Testing, Google currently expires test-user authorizations after seven days for scopes such as `drive.file`; the associated refresh token expires too. This is Google OAuth publishing behavior, not Cirava's separate **Test data** toggle. See Google's [Audience and testing-user guidance](https://support.google.com/cloud/answer/15549945). Reauthorize while developing; an app intended for broader ongoing use needs the correct publishing/verification review.

## Drive shows fewer files or folders than expected

Cirava requests `https://www.googleapis.com/auth/drive.file`, a per-file scope. It does not grant full-Drive listing/access. Check that:

1. Cirava is connected to the intended Google account.
2. The specific file/folder is accessible to that user and has been opened/shared with the app as required by Google's `drive.file` model.
3. The selected location is in the expected personal or shared Drive and the user's inherited permissions allow the operation.

Do not create a broader OAuth scope as an ad hoc workaround. Full-drive scopes are restricted and introduce significant verification and privacy requirements. See [Google's scope explanation](https://developers.google.com/workspace/drive/api/guides/api-specific-auth).

## Cirava says the desktop bridge or file picker is unavailable

Native file/folder picking and real Google transfers require the installed desktop app. They do not work in a normal browser or in the inspection preview. Close the preview and launch the Windows app. If the desktop app has just opened, wait briefly for the bridge to initialize and retry.

## Upload or download pauses, retries, or fails

- Check the Transfers page for the specific failure status and retry details.
- Verify connectivity and that the local source still exists and is readable.
- Confirm the Google account has access to the destination and sufficient quota.
- Leave a paused transfer in the queue and use Resume; do not delete its local transfer state if you want resumability.
- `429`/rate-limit and transient server/network responses are retried with backoff. Persistent permission, quota, or invalid-file errors require correcting the underlying condition.
- For Google Docs/Sheets/Slides, use the export-aware download route; those formats are not ordinary binary Drive downloads.

## OAuth or transfer debugging data

Never post OAuth codes, tokens, client secrets, `Authorization` headers, resumable-upload URLs, private file paths, or an unredacted `transfers.db`. Share only the exact error text after removing account/file identifiers. The [security model](https://github.com/B1progame/Cirava/blob/main/SECURITY.md) describes what must not be logged.

If the issue persists, report the Cirava version, Windows version, the action being performed, and the redacted error message in a [GitHub issue](https://github.com/B1progame/Cirava/issues).
