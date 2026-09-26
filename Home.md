# Cirava Wiki

**Cirava is a Windows desktop client for moving files to and from Google Drive.** This Wiki explains how to connect Google OAuth, what happens under the hood, and how to troubleshoot common setup and transfer problems.

> Cirava is independent software and is not affiliated with Google LLC. Never send OAuth client secrets, access tokens, refresh tokens, or account credentials to anyone.

## Start here

- [Getting Started](https://github.com/B1progame/Cirava/wiki/Getting-Started) — install, connect Drive, and run your first transfer.
- [Google OAuth Setup](https://github.com/B1progame/Cirava/wiki/Google-OAuth-Setup) — configure a Google Cloud project and Desktop OAuth client.
- [Authentication Internals](https://github.com/B1progame/Cirava/wiki/Authentication-Internals) — PKCE, loopback callback, token refresh, and local protection.
- [Architecture and Data Flow](https://github.com/B1progame/Cirava/wiki/Architecture-and-Data-Flow) — frontend/backend boundary and resumable transfer lifecycle.
- [Troubleshooting](https://github.com/B1progame/Cirava/wiki/Troubleshooting) — resolve consent, connection, folder-visibility, and transfer errors.

## At a glance

Cirava has a React + TypeScript interface running in a `pywebview` desktop window and a Python backend. The UI requests actions through a narrow bridge; the backend owns Google credentials, local filesystem access, Drive API calls, and the durable transfer queue. OAuth uses Google's installed-app authorization-code flow with PKCE and a loopback callback. On Windows, token material is protected with DPAPI for the current Windows user.

The app currently requests the narrow `drive.file` scope. This is not blanket access to every item in a Google Drive. See [Google OAuth Setup](https://github.com/B1progame/Cirava/wiki/Google-OAuth-Setup#important-drivefile-scope-limitation) before diagnosing a Drive folder that does not appear.

## Project links

- [Source code](https://github.com/B1progame/Cirava)
- [Latest release](https://github.com/B1progame/Cirava/releases/latest)
- [Google Drive API quickstart](https://developers.google.com/workspace/drive/api/quickstart/python)
- [Google OAuth for desktop apps](https://developers.google.com/identity/protocols/oauth2/native-app)

## Contributing / building

For local development and tests, see the repository's [README](https://github.com/B1progame/Cirava#build-it-yourself), [architecture notes](https://github.com/B1progame/Cirava/blob/main/ARCHITECTURE.md), and [testing guide](https://github.com/B1progame/Cirava/blob/main/TESTING.md).
