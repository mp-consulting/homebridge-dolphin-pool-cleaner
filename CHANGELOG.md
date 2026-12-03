# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.6] - 2026-12-03

### Fixed

- **Sign-in with an email and password**: MyDolphin Plus 3.6 signs in with a code Maytronics emails and gives the accounts it creates a random password, so a configured `password` cannot work for most accounts. A refused password now says so, with Cognito's own reason (a disabled account or too many attempts read the same), and points to the setup wizard.
- **Setup wizard**: a refused sign-in read "Invalid email or password", though the wizard asks for no password. It now says "Sign-in refused" with Cognito's reason, and to start again (a code session that expired or too many wrong codes).
- **README**: the setup wizard asks for the email and a code (by email, SMS or an authenticator app), not a password; the manual configuration and the troubleshooting no longer suggest a password most accounts do not have.

### Changed

- **Dolphin cloud sign-in**: `@aws-sdk/client-cognito-identity-provider` 3.1171.0 (patch-level SDK updates).
- **Settings page**: `@homebridge/plugin-ui-utils` 2.3.0.
- **Robot connection**: `mqtt` 5.16.1.

### Notes

- Development dependencies: vitest 5.1.1, ESLint 10.15, typescript-eslint 8.73.0, `@types/node` 26.6.6, vite 8.3.8; `actions/setup-node` 7.1.0 in CI; a security policy (`SECURITY.md`).

## [1.1.5] - 2026-10-22

### Changed

- **Dolphin cloud sign-in**: `@aws-sdk/client-cognito-identity-provider` 3.1152.0, the AWS SDK client used to sign in (patch-level SDK update).

### Notes

- Development dependencies: vitest 5.0.5, ESLint 10.13, typescript-eslint 8.71.2, `@types/node` 26.6.5, vite 8.3.4.

## [1.1.4] - 2026-10-22

### Changed

- **Assistant** uses `@mp-consulting/homebridge-ai-core` 2.2.0. Cancelling an Assistant request now stops the provider call instead of letting it run to the end. Provider requests are retried on network errors, HTTP 408, 429 and 5xx (`maxRetries` in the `HomebridgeAiKit` block, default 2, 0 turns it off). OpenAI uses the Responses API by default (`openaiApi: 'chat'` keeps Chat Completions for proxies and local servers), and Claude requests use prompt caching. The default OpenAI model is now `gpt-6.1-sol` and the default Gemini model `gemini-3.8-flash`; configs that name a model are unaffected.

## [1.1.3] - 2026-10-21

### Changed

- **Settings page** uses `@mp-consulting/homebridge-ui-kit` 1.4.0: long device names wrap to two lines, tabs scroll instead of wrapping, buttons press in, hover effects only apply with a mouse or trackpad, dialogs and toasts ease in and out, and the Assistant glow no longer repaints every frame.
- **Setup wizard**: steps fade in over 200ms with an ease-out curve, robot cards press in when tapped, and the decorative pulsing LED on the robot image is gone. Reduced motion keeps only the fade.

## [1.1.2] - 2026-10-04

### Fixed

- **Assistant suggested-config header in narrow panels** (`@mp-consulting/homebridge-ui-kit` 1.2.2). The header of the suggested config diff now wraps like the answer panel header: the title stays next to the "Assistant" badge only when there is room for it, otherwise it moves onto its own line below the badge (with the +/− stats at its end), so in a narrow panel it is no longer squeezed and broken word by word. Normal widths are unchanged.

### Changed

- **The publish workflow skips a version that is already on npm**, so re-running it (or a release whose version was already published) no longer fails on `npm publish`.

## [1.1.1] - 2026-10-04

### Fixed

- **Assistant panel layout.** `@mp-consulting/homebridge-ui-kit` 1.2.1 (copied into `homebridge-ui/public/lib/` at build): the Assistant answer panel now fills its slot (`width: 100%`, `box-sizing: border-box`, `min-width: 0`), long words and URLs wrap instead of widening the wizard, and the panel header wraps so a long title moves onto its own line instead of being squeezed next to the "Assistant" badge. The Explain answers under the sign-in and verification steps already sit in full-width slots below the error, so no other change was needed.

## [1.1.0] - 2026-10-04

### Added

- **Assistant in the setup wizard.** When an AI provider is set up in Homebridge AI Kit (the shared `HomebridgeAiKit` platform block), an **Explain** button appears under a failed "Send Verification Code" step and a failed code verification. The explanation streams into an Assistant panel, with MyDolphin Plus context (Cognito CUSTOM_AUTH and its challenge types, the 5-minute code session, the wizard's error messages, refresh tokens, AWS IoT shadow and robot states). Only the error message and the wizard step are sent: never the email address (masked if it appears in an error), verification codes, tokens or serial numbers. Without the AI Kit nothing changes, apart from a small tip under the sign-in form.
- `homebridge-ui/server.js` registers the `/ai/status`, `/ai/explain`, `/ai/ask` and `/ai/config` routes through `homebridge-ui/assistant.js` with `registerAiRoutes` from `@mp-consulting/homebridge-ai-core/plugin` (new runtime dependency: the slim core of Homebridge AI Kit, so the plugin does not pull in the MCP SDK, socket.io or zod).

### Changed

- **UI kit assets are copied with `mp-ui-kit-copy`** from `@mp-consulting/homebridge-ui-kit` 1.2.0 (Bootstrap's CSS is still copied next to it); `homebridge-ui/public/lib/` keeps the same layout and now also contains `ai.css`.

## [1.0.29] - 2026-10-03

### Changed

- **Dependabot is enabled.** It opens pull requests for outdated npm dependencies (weekly) and GitHub Actions (monthly), and GitHub now alerts on and fixes vulnerable dependencies. The plugin itself is unchanged.

## [1.0.28] - 2026-10-03

### Changed

- **Support footer rendered by the UI kit**: the GitHub / npm links at the bottom of the config UI are now drawn by `MpKit.Footer.render` instead of hand-written markup, so every @mp-consulting plugin shows the same links, separators and icons.
- **`@mp-consulting/homebridge-ui-kit` 1.1.0**: helper output is HTML-escaped, settings cards and tab borders are visible in the light theme, the active tab keeps WCAG AA contrast in dark mode, and the footer icons are inline SVG so they no longer depend on an icon font.

## [1.0.27] - 2026-10-03

### Changed

- **Smaller package**: removed the unused BLE command module (`src/protocol`) and its JSON command table, which were compiled and shipped but never used since the plugin talks to the robot through the AWS IoT shadow. The published package drops from 128 to 115 files. No change in behaviour.

## [1.0.26] - 2026-10-03

### Fixed

- **The default cleaning mode was never sent**: the settings form and setup wizard saved `regular`, which the plugin did not recognise, so the robot kept whatever mode it last ran. `regular` is now treated as `all`, and the form and wizard offer `all`.
- **"Filter needs cleaning" cleared itself**: a partial shadow push without filter data (a temperature update, for example) reset the filter indicator to OK. The last known status is now kept.
- **The plugin could stop responding until Homebridge restarted**:
  - Connecting to AWS IoT could wait forever when the broker rejected the handshake. Connecting now times out.
  - Concurrent requests near credential expiry could log in twice and open two MQTT connections with the same client ID. They now share one attempt.
  - Automatic MQTT reconnects reused a URL signed with expired credentials. Each attempt is now signed with the current credentials.
- **The HomeKit accessory could be removed after a network glitch**: if the robot details request failed at startup, the robot was treated as gone and its accessory (with your automations) was unregistered.
- **Startup failures are retried**: if the cloud is unreachable at launch, discovery retries with backoff (30s up to 10 min) instead of giving up. Rejected credentials are not retried.
- **Clean shutdown**: polling stops and MQTT disconnects when Homebridge shuts down.
- **Water temperature**: shows the last known reading (kept across restarts) instead of a made-up 20 °C, and reports an error until a first reading exists.

### Changed

- **Setup wizard on phones**: the configured-robot cards now stack the image above the details, so serial numbers, the account email and the cleaning mode are no longer truncated. Buttons, inputs and checkbox rows are at least 44px tall, and action buttons stack full width with the primary action first. The robot card can be opened from the keyboard, and shows an "Edit settings" hint.
- **Faster starts**: the set-mode request is skipped when the robot already has that mode queued for its next cycle.
- **Setup wizard**: the UI server no longer sends ID or access tokens to the browser, and the unused `/test-connection` and `/get-robots` endpoints (which each sent a login code) were removed. Email and password are no longer required in the settings form, because the wizard stores a refresh token instead.
- **Dependencies**: removed `axios` (replaced by native `fetch`), `@aws-sdk/client-iot` and the unused `class-validator`. A high-severity advisory in a transitive dependency (`ip-address`) is fixed.
- **CI**: actions pinned to commit SHAs. The publish job pins npm 11, and both workflows run lint and tests with coverage thresholds.

## [1.0.25] - 2026-09-10

### Changed

- **Dependencies**: Updated all dependencies to latest compatible versions, including `@aws-sdk/client-cognito-identity-provider` and `@aws-sdk/client-iot` ^3.1127.0, `axios` ^1.20.0 and `mqtt` ^5.15.2, plus dev-only major bumps for `vitest` (4→5) and `@types/node` (25→26).

## [1.0.24] - 2026-08-10

### Fixed

- **The Homebridge log showed `[DolphinPoolCleaner]` instead of `[Dolphin Pool Cleaner]`**: Homebridge derives a plugin's log prefix from `name` in its platform config, falling back to the plugin alias when that key is absent. `config.schema.json` declared a `name` property but never listed it in `layout`, so the settings form never rendered the field and never wrote its default into `config.json`. `name` is now the first control in the form and defaults to `Dolphin Pool Cleaner`.

## [1.0.23] - 2026-08-09

### Changed

- **Node.js support is now `^22.10.0 || ^24.0.0 || ^26.0.0`**: adds Node 26, which Homebridge 2.3.0 supports as of this release, and drops Node 20. Homebridge 2.x has never accepted Node 20 (it has required `^22 || ^24` since 2.0.0), so the previous range advertised a combination that could not actually run. CI now builds on Node 22.x, 24.x and 26.x.

## [1.0.22] - 2026-08-04

### Fixed

- **`Shadow operation rejected: { code: 429, message: 'TOO_MANY_REQUESTS' }` warnings in the log**: the MyDolphin AWS account is shared by all users, so shadow requests can be throttled at any time. Throttled requests are now retried with exponential backoff and jitter instead of failing, and the rejection itself is logged at debug level — a warning is only emitted when all retries are exhausted, and at most once every 10 minutes.
- **Fewer shadow requests, so throttling is hit less often**: requests are spaced at least 1s apart (a command burst no longer fires several at once), concurrent state refreshes share a single in-flight request, and polling is skipped when the robot already pushed its shadow over MQTT within the polling interval.
- **Shadow responses are correlated with their request** via `clientToken`, so a rejection meant for another operation (or another app talking to the same robot) can no longer fail an unrelated request. In particular, the `update/accepted` message the robot triggers when reporting its own state is no longer mistaken for acceptance of a command the plugin sent.
- **Plugin timers no longer delay Homebridge shutdown**: retry backoffs, shadow response timeouts, the polling interval and the deferred post-command refresh are `unref`'d, so a pending wait cannot hold the Node event loop open.
- **A command the cloud refuses now reverts the switch in HomeKit** instead of leaving it On while the robot stays idle. Commands also retry less aggressively than polling does (2 attempts, shorter backoff), so a throttled start/stop cannot stall long enough for HomeKit to report "No Response".

## [1.0.19] - 2026-07-04

### Fixed

- **Setup wizard hanging on the spinner in Safari / iPad** ([#5](https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/issues/5)): the custom UI loaded Bootstrap CSS/JS and the icon font from an external CDN (`cdn.jsdelivr.net`). On iPad Safari these requests are commonly blocked or stalled by content blockers or iCloud Private Relay, which broke the page (an inert `d-none` left the submit spinner permanently visible, and a stalled blocking `<script>` could prevent the wizard from initialising) — so entering an email just spun forever while it worked in Chrome. All assets are now self-hosted: Bootstrap CSS ships in the plugin (`homebridge-ui/public/lib/`, copied from a new `bootstrap` dev dependency), the unused Bootstrap JS bundle was removed, and the seven icon-font glyphs were replaced with inline SVGs — no external network requests remain.
- **Setup wizard could spin indefinitely on a stalled request**: `homebridge.request` calls in the auth flow are now wrapped with a 30s timeout, so a stuck request surfaces a clear error instead of an endless spinner.

## [1.0.18] - 2026-04-17

### Changed

- **Dependencies**: Updated all dependencies to latest compatible versions

## [1.0.17] - 2026-04-04

### Changed

- **Node.js**: Add Node.js 24.x support to CI matrix and standardize engines to `^20.18.0 || ^22.10.0 || ^24.0.0`

## [1.0.16] - 2026-03-30

### Changed

- **Dependencies**: Add `class-validator` as a direct dependency for `homebridge-config-ui-x` compatibility
- **Node.js**: Standardize `.tool-versions` to Node 20.22.2

## [1.0.15] - 2026-03-30

### Changed

- **Refined command grace period** - Grace period now only suppresses switch state updates; temperature and filter updates continue flowing during the 15-second window. Removed redundant `isUpdating` flag in favour of timestamp-based `lastCommandTime`. On command failure, grace period resets immediately so the real state corrects without delay. (#4)
- **Extracted grace period constant** - Replaced magic number with named `COMMAND_GRACE_PERIOD_MS` constant in `src/config/constants.ts`.
- **Improved cycleInfo fallback semantics** - Changed guard from `!== false` to `=== undefined`, making the cycle timer an explicit fallback heuristic that only applies when `pwsState` hasn't set `isCleaning` at all, regardless of parse order. (#2)

## [1.0.14] - 2026-03-30

### Fixed

- **Fixed cycleInfo timer overriding `pwsState: off`** - The cycle timer unconditionally set `isCleaning = true` if the elapsed time was within the cycle window, even when AWS IoT had already reported `pwsState: off`. The robot appeared stuck in cleaning state until the full cycle duration expired. Added guard to only infer cleaning from cycle timer when `pwsState` hasn't explicitly determined the robot is off. (#2)

### Added

- **Optimistic UI update for switch control** - HomeKit now reflects the new switch state immediately when toggling, instead of waiting for the AWS IoT round-trip. If the command fails, the state reverts automatically. Prevents the button snap-back caused by HomeKit's GET-after-SET timeout. (#3)
- **15-second grace period after commands** - Incoming MQTT shadow updates are suppressed for 15 seconds after a command is issued, giving the robot time to update its shadow state. Prevents stale MQTT messages from flickering the switch back to the old state. (#4)

## [1.0.13] - 2026-03-30

### Changed

- **Dependencies**: Updated all dependencies to latest versions including `@aws-sdk/client-cognito-identity-provider` ^3.1019.0, `@aws-sdk/client-iot` ^3.1019.0, `@homebridge/plugin-ui-utils` ^2.2.3, `axios` ^1.14.0, `mqtt` ^5.15.1, `eslint` ^10.1.0, `typescript` ^6.0.2, `vitest` ^4.1.2, and other dev dependencies.

## [1.0.12] - 2026-03-30

### Changed

- **Dependencies**: Updated all dependencies to latest versions.

## [1.0.11] - 2026-03-05

### Fixed

- **Config UI**: Fixed black screen on form submit — `homebridge.getUserSettings` throwing when unavailable caused `init()` to abort before event listeners were registered, leaving forms without `preventDefault()` so the browser navigated the iframe
- **UI server**: Fixed `authenticate-user` endpoint being called as GET instead of POST — empty string body `''` evaluated as falsy, so `body ? 'POST' : 'GET'` sent a GET; changed to `body != null` check

### Changed

- **Config UI**: Rewrote wizard HTML/CSS to use Bootstrap 5.3 natively — eliminates conflicts between custom CSS and Bootstrap
- **Config UI**: Configured robots list card uses 50/50 horizontal layout with image left, details right
- **Config UI**: Added Cancel button to login step when navigating from "Add Another Robot" or "Reconfigure"
- **Config UI**: Mode details info box styled with left accent border
- **Config UI**: Detail values truncate with ellipsis instead of wrapping

## [1.0.10] - 2026-03-05

### Changed

- **Config UI**: Migrated to `@mp-consulting/homebridge-ui-kit` design system (Bootstrap 5.3, Bootstrap Icons)
- **Config UI**: Replaced emoji icons with Bootstrap Icons (`bi-droplet-half`, `bi-lock-fill`, `bi-check-lg`, `bi-info-circle-fill`, `bi-clock`) and inline SVG edit button with `bi-pencil`
- **Config UI**: Added dark/light mode theme detection from system preference and Homebridge user settings via `data-bs-theme` attribute
- **Config UI**: Replaced `@media (prefers-color-scheme: dark)` CSS blocks with `[data-bs-theme="dark"]` selectors for Bootstrap-compatible dark mode
- **Config UI**: Added footer with GitHub and npm links
- **package.json**: Harmonized engines (`^20.0.0 || ^22.0.0 || ^24.0.0`), added `copy:ui-kit` script, added `test:ui` script

## [1.0.9] - 2026-02-17

### Security

- **Fixed XSS vulnerability in setup wizard** - User-controlled values (robot name, serial number, email, image URL) were injected into `innerHTML` without sanitization. Added HTML escaping and URL protocol validation to prevent script injection via malicious API responses.
- **Removed sensitive credential logging** - AWS `AccessKeyId`, `SecretAccessKey`, and `SessionToken` were being logged at debug level via `JSON.stringify()`. Also removed logging of the SigV4 canonical request which contained the access key.

### Fixed

- **Fixed event listener leak in MQTT client** - `getShadow()` and `updateShadow()` used `removeAllListeners()` which stripped external listeners registered by other components. Replaced with targeted `removeListener()` to only clean up operation-specific handlers.
- **Fixed BLE command data length encoding** - Data length field was encoded in big-endian but the protocol specifies little-endian (matching the checksum encoding). Commands with data payloads > 255 bytes would be malformed.
- **Fixed missing HTTP response status checks in UI server** - `fetch()` responses from Cognito and Maytronics APIs were parsed as JSON without checking for HTTP 5xx errors, producing silent garbage results on server failures.
- **Fixed session memory leak in UI server** - Pending OTP sessions were stored without TTL. Abandoned authentication flows accumulated indefinitely. Added 5-minute expiry with automatic cleanup.
- **Added overflow protection for BLE command builder** - Data payloads exceeding 65,535 bytes (the 2-byte field maximum) now return `undefined` instead of producing malformed packets.
- Fixed stale unit tests that didn't match current implementation (cleaning modes API, M-Series temperature sensor default, shadow fetch error handling)

## [1.0.8] - 2026-01-19

### Changed

- Redesigned robot configuration step with 2-column layout
  - Left column: Robot details (image, display name, serial, model, device type)
  - Right column: Settings (cleaning mode, polling interval, sensors)
- Increased robot image size for better visibility (200x150px)
- Moved Display Name field into the robot card for better UX

## [1.0.7] - 2026-01-19

### Changed

- **Major refactoring** of codebase for improved maintainability
  - Extracted authentication into dedicated `AuthenticationManager` and `CredentialManager` classes
  - Extracted shadow parsing into `parsers/` module with unified `parseShadowState()` function
  - Extracted BLE command building into `protocol/commandBuilder.ts`
  - Created custom error classes with error codes in `utils/errors.ts`
  - Reduced `MaytronicsAPI` from 622 to ~390 lines
  - Reduced `MQTTClient` from 525 to ~330 lines
  - Reduced `DolphinDevice` from 680 to ~240 lines
- Modernized `homebridge-ui/server.js` with native `fetch` API (removed curl dependency)
- Reorganized `homebridge-ui/public/wizard.js` with centralized state and DOM management
- Replaced all `any` types with proper TypeScript types
- Replaced magic numbers with named constants for better code readability

### Added

- README documentation for all `src/` modules explaining architecture and usage
- New modules: `src/api/auth/`, `src/parsers/`, `src/protocol/`, `src/utils/`
- Proper TypeScript interfaces for shadow state, filter status, and fault info
- Named constants for MQTT settings, timeouts, timestamps, and error codes

### Fixed

- Fixed incorrect `isCleaning=true` when robot is idle (`holdWeekly`, `notConnected` states)
- Fixed timestamp validation to ignore `cycleStartTime=0` (no active cycle)
- Disabled temperature sensor by default for M-Series (not all models have it)
- Security improvement: removed shell command injection risk in UI server

## [1.0.6] - 2026-01-18

### Changed

- Silenced IoT endpoint discovery message to debug level (expected behavior)

## [1.0.5] - 2026-01-18

### Added

- homebridge-config-ui-x as dev dependency for local UI testing
- Cleaning mode info box showing description and duration

### Changed

- Simplified cleaning mode dropdown options with details in info box
- Improved nodemon config to also watch homebridge-ui folder
- Fixed plugin name constant to use scoped package name

### Fixed

- Fixed server.js imports for CommonJS compatibility with ES modules
- Fixed checkmark alignment in success message using flexbox

## [1.0.4] - 2026-01-18

### Changed

- Reduced MQTT log verbosity for cleaner logs
- MQTT connection now logged once per session instead of on every reconnect

### Fixed

- Fixed import paths in dump-shadow script

## [1.0.3] - 2026-01-18

### Added

- ConfiguredName characteristic for better HomeKit display
- Maytronics logo in README

### Fixed

- Checkmark positioning in setup wizard success screen

## [1.0.2] - 2026-01-18

### Changed

- Added more npm keywords for better discoverability
- Fixed repository URLs in package.json

## [1.0.1] - 2026-01-18

### Added

- Complete test suite with Vitest (125 tests)
- Test coverage reporting

### Changed

- Improved code quality and consistency

## [1.0.0] - 2026-01-18

### Added

- **HomeKit Integration**
  - Switch service to start/stop cleaning cycles
  - Temperature sensor for water temperature (when robot is in water)
  - Filter Maintenance indicator showing filter bag status

- **MyDolphin Plus Authentication**
  - AWS Cognito authentication with email/password
  - Full OTP/MFA (two-factor authentication) support
  - Automatic token refresh

- **Real-time Communication**
  - AWS IoT Core MQTT connection for instant status updates
  - Thing Shadow integration for reliable state synchronization
  - Automatic reconnection on connection loss

- **Cleaning Modes**
  - All Surfaces (regular) - full 2.5 hour clean
  - Fast Mode (short) - 1 hour quick clean
  - Floor Only - clean floor surfaces
  - Walls Only - clean wall surfaces
  - Waterline - clean waterline
  - Ultra Clean - extended deep clean
  - Cove - focus on cove areas
  - Spot Clean - localized cleaning

- **Custom UI Wizard**
  - Step-by-step setup wizard in Homebridge UI
  - Automatic robot discovery after login
  - OTP verification flow
  - Configuration preview before saving

- **Developer Tools**
  - Shadow dump script for debugging (`test/scripts/dump-shadow.mjs`)
  - Comprehensive logging with debug mode
  - Protocol documentation in `src/protocol/`

### Supported Models

- Dolphin M400/M600 series
- Dolphin S series (S200, S300, etc.)
- Dolphin E series (E50, E60, etc.)
- Dolphin Liberty series (cordless)
- All other MyDolphin Plus compatible robots

### Technical Details

- Built with TypeScript and ES modules
- Requires Node.js 18+ and Homebridge 1.6+
- Uses AWS SDK v3 for Cognito and IoT
- MQTT 5.x for real-time communication

[1.0.23]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.23
[1.0.22]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.22
[1.0.17]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.17
[1.0.16]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.16
[1.0.15]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.15
[1.0.14]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.14
[1.0.13]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.13
[1.0.12]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.12
[1.0.11]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.11
[1.0.10]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.10
[1.0.9]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.9
[1.0.8]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.8
[1.0.7]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.7
[1.0.6]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.6
[1.0.5]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.5
[1.0.4]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.4
[1.0.3]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.3
[1.0.2]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.2
[1.0.1]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.1
[1.0.0]: https://github.com/mp-consulting/homebridge-dolphin-pool-cleaner/releases/tag/v1.0.0
