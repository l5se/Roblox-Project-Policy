# Privacy Policy for RoKitty Client

**Last updated:** December 6, 2026

RoKitty Client ("RoKitty", "the app") is a local desktop application for browsing Roblox content. This policy explains what data the app handles.

## Summary
- RoKitty runs locally on your PC.
- RoKitty does not operate its own backend server and does not sell your data.
- Your Roblox password is never entered into RoKitty. Sign-in happens on Roblox's official website.

## Information the App Handles

### 1. Account sign-in (optional)
If you choose to connect a Roblox account, RoKitty uses Roblox OAuth 2.0 (authorization code with PKCE) through Roblox's official sign-in page. With your permission, Roblox may provide:
- Basic profile/account identifiers (such as user ID and username/display name)
- OAuth tokens needed to keep you signed in

RoKitty stores OAuth tokens locally on your device using Electron's secure storage (`safeStorage`) when available. You can disconnect your account in Settings, which removes the locally stored session.

### 2. Local settings
RoKitty stores local app settings on your device (for example, your Roblox OAuth Client ID).

### 3. Roblox data you request
When you use features like game search, profile lookup, group search, friends, or avatar preview, RoKitty sends requests directly from your device to Roblox's official APIs/endpoints to retrieve the information you asked for.

## Data Sharing
RoKitty does not send your personal data to any RoKitty-operated server because there is no RoKitty backend. Data is shared only with Roblox as needed to provide the features you use (for example, OAuth sign-in and API requests).

## Data Storage and Security
- Settings and session data are stored locally on your device.
- OAuth tokens are encrypted using OS-backed secure storage when available.
- You can remove local session data by disconnecting your account.

## Children's Privacy
RoKitty is not intended to collect personal information from children. Any Roblox account use is subject to Roblox's own terms and policies.

## Third-Party Services
RoKitty interacts with Roblox services. Your use of Roblox is governed by Roblox's own policies and terms:
- https://en.help.roblox.com/hc/en-us/articles/115004630823-Roblox-Privacy-and-Cookie-Policy

## Changes to This Policy
This policy may be updated from time to time. The "Last updated" date will reflect the latest version.

## Contact
For questions about this policy, open an issue at:
https://github.com/l5se/Roblox-Project-Policy/issues

