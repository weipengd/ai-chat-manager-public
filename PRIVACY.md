# Privacy Policy — AI Chat Manager

Effective date: December 7, 2026. Applies to the initial release (version 0.7.40).

AI Chat Manager is an independent Chrome extension for personal AI conversation management. This policy explains how the extension handles information on supported ChatGPT, Gemini and Claude pages.

## What the extension processes

- Available conversation content: user messages, AI responses, conversation titles and source URLs, message identifiers and local observation/save timestamps, supported visible images and attachment metadata.
- User-created content: saved prompts, knowledge cards, highlights, tags, projects, favorites, notes, and selected messages used to construct a task handoff.
- Extension preferences and temporary session state: theme, enabled features, platform-specific auto-save settings and information needed to complete an explicitly requested insertion or interface action.

Conversation text may contain personal, confidential or sensitive information that the user or AI service placed in a message. The extension does not intentionally request account credentials, payment details, health data, geolocation, or general browsing history as separate product features. It does not automatically redact sensitive information from archived messages. Users should avoid archiving information they do not want retained on their device.

## When and why information is used

The extension reads available messages on supported AI chat pages to display navigation tools. Persistent automatic archiving is opt-in, with separate switches for each platform. Manual save actions store the content the user selects. Local archives are used to enable search, organization, knowledge reuse, export and restoration. When a user requests a screenshot, the extension captures the visible active chat area and downloads the result. A user-requested prompt or knowledge-card insertion places content into the chosen chat composer; the extension does not automatically submit the message.

## Storage and sharing

Conversation archives and other saved content are stored in browser-local IndexedDB; preferences and temporary coordination state use Chrome local/session storage. The initial release has no developer-operated conversation upload server, cloud synchronization, advertising tracking, analytics reporting, or external AI API integration. The extension does not sell user data or send it to the developer or unrelated third parties. Exports and backups are files under the user's control. They may contain private information and should be stored and shared carefully. Local browser storage is not a guarantee of encryption at rest or protection from anyone with access to the browser profile.

If a user inserts content into a supported AI website and then chooses to submit it, the website processes that content under its own privacy policy and terms. Opening original chats or external links also follows those services' own policies. GitHub hosts the separate public documentation and has its own privacy policy; it is not used to upload extension conversation data.

## User control and retention

Users can disable auto-save individually in the extension settings; doing so stops future automatic archiving for that platform but does not delete previously saved records. Saved records are retained locally until the user removes them or clears the extension's stored data. Users can remove saved conversations, knowledge cards or prompts via the applicable library controls, export a local backup and restore supported backup files. Uninstalling the extension normally removes its local extension storage; downloaded backups or exports are not automatically removed. Keep a backup before uninstalling. The extension only archives messages it can read and verify; it cannot guarantee a complete account-level backup or capture all interactive content and attachments.

## Permissions

The extension uses `storage` to keep preferences and local extension state, `sidePanel` for its browser-side workspace, `contextMenus` for user-requested prompt saving and screenshots, and `activeTab` for temporary active-page access such as user-requested screenshots. Content scripts are restricted to chatgpt.com, chat.openai.com, gemini.google.com and claude.ai. They support navigation, reading available conversations, local archiving and user-directed insertion. Executable extension code is bundled with the extension.

## Limited Use

AI Chat Manager's use of user data adheres to the Chrome Web Store User Data Policy, including its Limited Use requirements. User data is used only for the disclosed single purpose. It is not sold, transferred for unrelated purposes, or used to determine creditworthiness or for lending purposes.

## Changes and contact

If future releases change how information is processed, this policy will be updated and users will receive any necessary disclosures and consent controls before those changes take effect. For privacy questions, contact the developer through the Chrome Web Store support channel or open an issue in this public product repository. Do not include private chats, credentials or other sensitive information in public issues.
