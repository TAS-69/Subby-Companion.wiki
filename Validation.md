# Companion validation

Checked on 13 October 2026 with Node.js 24.11.1. This stable Companion 0.1.1 release works with Subby 1.1.1; older protocol 1 preview clients remain compatible.

The current main branch adds three hosting checks to the 12 service checks below. They verify an exact runtime-only export, rejection of overlapping/nonempty output directories, the shared hosted launcher, the branch README and logo, private `.env` loading, the assigned Falix port and public binding, an actual HTTP health response, and startup refusal with missing settings or public HTTP. The first published 0.1.0 source bundle contains the original 12 service tests.

Two additional sign-in checks bring the current total to 17. They exercise the direct Twitch fallback from a prefilled pairing link, a manually typed code without a form redirect, browser-bound OAuth state, rejection of cross-origin submissions, expired codes, no credentials in the displayed URL, and explicit channel confirmation before linking.

Two console checks bring the current total to 19. They send console input through the normal store and an authenticated local Minecraft WebSocket, acknowledge delivery, preserve an offline installation's event across a store restart, isolate other channels, select an individual installation, preserve synthetic viewer identity, and reject ambiguous targets and invalid input. The hosting startup check also sends console help and stop commands to an exported process and verifies a clean exit.

All 19 automated tests pass. The original service coverage includes minimal default scopes, event normalization, encrypted SQLite storage, wrong-key rejection, durable duplicate suppression, restart replay, browser cookies and CSRF checks, explicit channel confirmation, authenticated WebSocket isolation, and a local EventSub socket.

Additional checks cover current-subscriber recovery, moderator chat permissions, duplicate chat handling, concurrent token refresh and validation, preserving scopes across installations, keeping subscription delivery running during optional permission approval, channel fencing, and saving events without waiting for slow chat replies.

The dependency lockfile pins ws 8.22.0. `npm audit --omit=dev` reported no known vulnerabilities when checked.

The pairing page and direct-link fallback were checked in a browser. Labelled controls, a 520-pixel card, buttons of at least 50 pixels, and no horizontal overflow at a 1280-pixel desktop viewport were confirmed. The maintainer confirmed working Twitch authorization on the Falix deployment.

The maintainer confirmed Twitch authorization and a simulated subscriber reaching the Minecraft book on Falix. This verifies pairing and Companion-to-Minecraft delivery, not paid Twitch EventSub intake or every optional gameplay action. No paid subscription was used in the automated checks. The optional Docker/Compose configuration was not executed here. The maintainer runs https://subby.falix.org as a test/development server with no assurances of reliability. Self-hosting is expected. A dedicated bot account is not implemented.
