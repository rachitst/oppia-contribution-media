# oppia-contribution-media

Screen recordings for my contributions to [oppia/oppia](https://github.com/oppia/oppia), linked from issue and PR comments.

## 27787/ (Save Progress and Sign In keyboard access)

Recorded on a local dev server (localhost:8181), logged out, on demo exploration 24 with its middle card marked as a checkpoint (2 checkpoints in total).

| File | Branch | Shows |
|---|---|---|
| `before.gif` | `develop` | After opening Save Progress with Enter, focus doesn't move into the panel, and Tab never reaches Sign in |
| `after.gif` | my local fix branch for #27787 | Focus moves into the panel, Tab and Shift+Tab stay inside it, Sign in is reachable and Enter on it opens the login page, and closing returns focus to Save Progress |
| `footer-bug.gif` | `develop` | First visit: Enter on Save Progress opens a second Lesson Info card (separate footer bug) |

How they were recorded:
- A real, headed Google Chrome window captured with ffmpeg (`x11grab`). Not edited, only converted to GIF (the .mp4 files are the original recordings).
- Key presses are sent through the Chrome DevTools Protocol (Puppeteer's `page.keyboard`), which Chrome handles like real key presses (Tab moves focus natively). Mouse clicks are used only to reach the checkpoint and open the Lesson Info card.
- The black box in the bottom-right corner was added by the recording script. It shows the last key pressed and the current step. It can't take focus and doesn't change the page's behaviour.

### 27787/ PR proof (prepared for the pull request)
- `after-3g.gif` / `.mp4`: same keyboard steps as `after`, with the network throttled to Chrome's "3G" preset (562.5 ms latency, 1.6 Mbps down, 750 kbps up) after the page loaded.
- `pr-proof/mobile-*`: 390×844 touch viewport (headless Chrome emulation). The panel looks the same on develop and on the fix branch, and tapping Sign in opens the login page.
- `pr-proof/arabic-*`: site language set to Arabic. On the fix branch, Sign in (تسجيل الدخول) has keyboard focus; on develop, Tab never reaches it.

## 18752/ (TypeError when a failed exploration fetch has no body)

Recorded on a local dev server (localhost:8181) on `/embed/exploration/0` (demo exploration 0), the page in the issue report.

| File | Branch | Shows |
|---|---|---|
| `demo-before.gif` | `develop` (a346ddf34e) | Scene 1: the lesson loads normally. Scenes 2–3: `/explorehandler/init/0` answers HTTP 500 / 404 with an empty body, and the console shows `Uncaught (in promise): TypeError: Cannot read properties of null (reading 'error')` |
| `demo-after.gif` | my local fix branch for #18752 | Scene 1: the lesson still loads normally. Scenes 2–3: same responses, and the console shows `Http failure response for …/explorehandler/init/0: 500 Internal Server Error` (or 404) and no TypeError |

How they were recorded:
- A real, headed Google Chrome window with its own DevTools docked at the bottom on the Console panel, captured with ffmpeg (`x11grab`). Not edited, only converted to GIF (the .mp4 files are the original recordings).
- The empty-body error responses are served to the page by Puppeteer request interception; nothing in Oppia was changed to produce them.
- The caption bar at the top was added by the recording script (`aria-hidden`, `pointer-events: none`). The Console is scrolled up with a mouse-wheel event so the error text, not the end of its stack trace, is visible.
