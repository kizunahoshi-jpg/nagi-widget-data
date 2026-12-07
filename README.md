# nagi-widget-data

Public data backend for the widgets of "Nagi", a personal AI agent.

Widgets in the agent's chat UI read these files directly from GitHub raw URLs:

- `data.json` — daily usage snapshot rendered by the usage widget
- `message.json` — message payload displayed by the resident widget
- `gallery.json` + `gallery/` — curated image gallery entries (title, date, file) shown in the gallery widget

Updated by the agent as part of its daily routines. Part of a larger personal-agent project: persistent memory, cloned-voice TTS, a resident desktop character, and multi-model design/review workflows.
