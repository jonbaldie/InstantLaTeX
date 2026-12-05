# Exploratory testing: InstantLaTeX, 2026-12-05

The pass used the local checkout at `534b952` (version 2.0.1, `origin/master`), Node v26.13.1, and Google Chrome 158.0.8127.108 headless on macOS. `npm ci --ignore-scripts` installed the lockfile in this workspace. A local static server served `public_html/` on 127.0.0.1. KaTeX 0.16.9 came from the jsDelivr CDN (CSS, script, and the two used woff2 fonts all returned HTTP 200). This was not a customer-promise pass. The README live-preview limit was the grounded expectation for the size-limit journey.

Evidence is in [exploratory-evidence/2026-12-05/](../../exploratory-evidence/2026-12-05/). `explore.json` is the first run. `replay.json` is the follow-up from fresh pages. `summary.json` indexes both.

## Journeys

1. **Compose and correct a formula.** The default quadratic rendered. Replacing it with `A=\pi r^2` updated the preview and fragment after about 400 ms. Typing `(` inserted `()` and left the caret between the pair; typing `x` and `)` produced `A=\pi r^2+(x)`, and the preview and fragment caught up after about 430 ms. Adding `+^` showed a red KaTeX parse error; removing that suffix restored the rendered formula. Backspace at the end deleted one character. `50\%` rendered as 50% and survived reload. `$x\$$` rendered and reopened from its share URL. At 375×667 the editor and preview were both on screen, and replacing the default with `E=mc^2` rendered. Forced light mode used dark text on white; the system scheme and forced dark mode used light text on `rgb(30, 30, 30)`.
2. **Share a formula and recover bad links.** Opening `#E%3Dmc%5E2` restored `E=mc^2`. Editing it to `E=mc^2+1` and reopening that URL restored the edit. A fresh document at `#%ZZ` kept the default quadratic and did not throw. A bare `#` also kept the default. `\alpha + \beta = café` round-tripped through the fragment. Back and forward between `#a%2Bb` and `#c%2Bd` restored each formula. After an edit, one Back left the editor for the previous document. `$x^2$`, `$$x^2$$`, `\(x^2\)`, and `\[x^2\]` all rendered as \(x^2\).
3. **Cross the live-preview size limit.** Replacing a rendered formula with 10,001 `x` characters replaced the preview with the too-large message instead of leaving the old math. The editor length and decoded fragment both stayed 10,001. Shortening by one character resumed KaTeX at 10,000 `x` characters. A fresh load of exactly 10,000 `y` characters rendered. `$` plus 10,000 `x` characters plus `$` still rendered; one more `x` inside `$...$` showed the message. `$$` plus 10,000 `x` characters plus `$$` also rendered. A raw 10,001 `x` characters showed the message. That is the formatted-TeX rule in the README. `\(...\)` and `\[...\]` were checked only as the short forms `\(x^2\)` and `\[x^2\]`, not at this boundary. Reloading a 10,050-character share URL showed the message again and kept the editor and fragment in sync. Two thousand nested brace pairs around `x` showed a `.katex-error` and did not throw a page error. The driver then replaced that input with `a+b` and waited 494 ms until the editor value, a KaTeX preview, and the fragment were all `a+b`. That recovered value is not stored as its own snapshot.

A formula wider than the preview pane scrolled inside the preview. After scrolling to the end, `END` was visible in the pane. The editor stayed on screen and the page did not grow wider than the viewport.

## Confirmed bug

[#73](https://github.com/jonbaldie/InstantLaTeX/issues/73). The README quotes the too-large sentence with `limit 10,000`. The preview shows `limit 10000`. The same sentence appeared on the first run and on three fresh loads (system, light, and dark). The limit behaviour otherwise matched the README.

## Not filed

| Observation | Why it is not a new bug |
| --- | --- |
| First wide-formula screenshot still showed `$x\$$` | Captured inside the debounce. Three fresh replays updated the preview and fragment in 366–374 ms. |
| Wrap-selection snapshot at 87 ms still had the previous fragment | Same debounce window. Not replayed on its own. Waited edits on that page synced. |
| Empty editor reloaded as the default quadratic | Matches closed [#3](https://github.com/jonbaldie/InstantLaTeX/issues/3): a bare fragment is the default, not an empty formula. |
| Headless Meta+Z and Control+Z did not undo | Those key events did not carry the editing command. A Chrome `undo` command, and `execCommand('undo')`, both undid `a{}` back to `a`. |
| Typing, then immediately setting the fragment, kept the fragment | The hash change won. The pending keystroke did not overwrite it. |
| Console 404 | Chrome requested `/favicon.ico`. The page does not link a favicon. |
| Google ads request returned HTTP 400 | Localhost ad request. Screenshots do not show a rendered ad. Not treated as a product failure. |
| [#72](https://github.com/jonbaldie/InstantLaTeX/issues/72) snippet-insert stale URL | Not reachable. The shipped page has no `.pre-made` buttons and no tabs. [#72](https://github.com/jonbaldie/InstantLaTeX/issues/72) already notes the message wording; its acceptance criteria do not cover it, so [#73](https://github.com/jonbaldie/InstantLaTeX/issues/73) is the message only. |

## Blocked or not explored

Snippet insert and tab insert are blocked: those controls are not in `public_html/index.html`. This pass did not open the embedded editor, the live GitHub Pages site, Safari, Firefox, a headed window, IME input, or drag-and-drop. The 2026-11-06 report covered embed navigation. Advertising was not judged beyond the localhost 400 above.
