# Changelog

## 2.0.1 - 2026-11-29

- Live preview skips KaTeX rendering for formulas longer than 10,000 UTF-16 code
  units. The editor and share URL still update, and the preview shows a
  "Formula too large to preview live" message until the formula is shortened.
  Typing pauses that leave the text unchanged no longer re-render (#36).

## 2.0.0 - 2026-11-01

- Embedded editors now read and update their own iframe URL fragment, so host
  anchors and hash routing do not overwrite formulas or pending edits. Same-origin
  embeds that relied on the host fragment should move the encoded formula to the
  iframe `src`. Standalone and cross-origin URL behavior remains unchanged.
