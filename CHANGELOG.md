# Changelog

## 1.1.0 (2026-12-12)

- Renamed from Claude tools: it works in any agent's chat, and Tidy asks the chat's own agent
  (Codex through `codex exec`). Installing it removes Claude tools and keeps its settings and captures. Needs Deck 1.24.0.

## 1.0.0 (2026-11-14)

- First version, split out of Claude status: buttons in a Claude chat's message box row to capture the
  phone's screen or snip this one into the message, add a recent capture again, and tidy the draft
  with Claude (and undo it).
- Settings: which buttons show, which end of the row they sit at, the model a tidy uses, and how long
  captures are kept.
