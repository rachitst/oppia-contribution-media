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
