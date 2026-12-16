# Changelog

Notable changes for each published extension version. Dates follow the corresponding version-bump commit dates in the repository history.

## [20.3] — 2026-12-16

- Replaced the password-only webhook setup with a standard Discord Webhook URL field.
- Valid webhook URLs can now be saved directly. The existing encrypted webhook password remains available as a hidden fallback in the same field; a successfully decrypted URL is saved to the existing `webhookUrl` setting.
- Added a separate Reset action for removing the configured webhook.
- Updated webhook status messages and setup instructions in English, Japanese, and Chinese.
- Restored the original animated demo GIF and embedded it in all three README versions.

## [20.2] — 2026-11-25

- Collapsed the Activity panel by default to give the main controls more room.
- Added a persistent expand/collapse toggle; its state is saved in local extension storage.

## [20.1] — 2026-11-25

- Fixed Discord webhook requests returning error 40333 by applying request-header rules to webhook uploads.
- Fixed Auto Next stalling after completed matching activities.
- Added backoff retries for Check actions.
- Cleaned up and simplified the English and Japanese READMEs.

## [20.0] — 2026-11-25

- Added password-protected Discord webhook configuration using an AES-GCM encrypted URL and a password-derived key.
- Added Chinese UI localization alongside English and Japanese.
- Expanded answer support for image-only choices and category-sorting activities.
- Improved activity logs with timestamps and duplicate-event counts.
- Improved answer-data parsing and webhook configuration handling.

## [19.9] — 2026-11-25

- Expanded bug reports to include a session summary, recent logs, page HTML, frame information, and a visible-tab screenshot.
- Added HTML size and file-count limits to keep debug uploads bounded.
- Added the browser permissions and host access needed to collect and send the expanded report.

## [19.8] — 2026-11-12

- Added English and Japanese UI localization for controls, status messages, and logs.
- Added a language selector with automatic browser-language detection and manual English/Japanese selection.
- Added extension description locale files and localized the debug-report messages.

## [19.7] — 2026-11-12

- Initial release of the Manifest V3 CambridgeOne answer extractor and auto-filler.
- Added extraction for common CambridgeOne/QTI question formats and a popup for controls, status, logs, and Q&A.
- Added Auto Answer, Auto Next, Auto Activity, Auto Wrong Stop, and five speed levels.
- Added an optional Discord webhook path for debug reports.
