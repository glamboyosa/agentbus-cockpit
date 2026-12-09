## What and why

When renaming a session with an input method, Enter confirming a candidate also saves the name and closes the editor. `TitleEdit` now leaves composing Enter to the input method, matching the existing message-box guard. A separate Enter after composition ends saves normally. Both the Sessions list and conversation header use this editor.

The change is one keyboard guard, with regression tests for both entry points. No dependencies or styles changed.

## How it was tested

- Added two regression cases in `src/__tests__/start.test.tsx`. Both fail against main at `dfa5bb231d6572330a8dddd7c8086794daec7200`: a composing Enter sends a PATCH. Both pass with the fix, and check that a subsequent non-composing Enter saves exactly once.
- `npm test`: 84 files, 1,091 tests passed.
- `npm run build`: TypeScript and Vite passed.
- Opened the recorded cockpit in Chrome and inspected the rendered app.
- Scripted Chromium checks of the real App with recorded data and an in-memory rename handler: list and header, light and dark. Composing Enter keeps the input enabled and open without a rename; the next Enter saves once. No app console errors in those checks.
The screenshots show the real App with recorded data and an in-memory rename handler, after a synthetic composing Enter. The editor remains open.

| Entry point | Light | Dark |
| --- | --- | --- |
| Sessions list | ![List editor, light](https://raw.githubusercontent.com/glamboyosa/agentbus-cockpit/b9cb6c5df64df69ad18b37f21ecaeb557285911f/ime-list-light.png) | ![List editor, dark](https://raw.githubusercontent.com/glamboyosa/agentbus-cockpit/b9cb6c5df64df69ad18b37f21ecaeb557285911f/ime-list-dark.png) |
| Conversation header | ![Header editor, light](https://raw.githubusercontent.com/glamboyosa/agentbus-cockpit/b9cb6c5df64df69ad18b37f21ecaeb557285911f/ime-header-light.png) | ![Header editor, dark](https://raw.githubusercontent.com/glamboyosa/agentbus-cockpit/b9cb6c5df64df69ad18b37f21ecaeb557285911f/ime-header-dark.png) |

Composition events were simulated in the regression and browser checks. A real operating-system IME was not tested.

## Coding agents

Codex identified the bug, implemented the guard and regression tests, ran the failing-before/passing-after checks, the full test suite, the production build, and the browser checks, and inspected the screenshots. No human verification is claimed. A contributor other than the author still needs to review the change before merge.


Additional independent validation is pending; this pull request is a draft.
