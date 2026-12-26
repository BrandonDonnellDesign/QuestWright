# QuestWright

A standalone, browser-based editor for building **FTB Quests** chapter files. Design a quest tree visually, preview how progression will feel in-game, and export the chapter as SNBT.

## Features

- Create and arrange quests on a large, draggable grid.
- Edit chapter metadata, quest titles, subtitles, descriptions, icons, and shapes.
- Add tasks such as item collection, entity kills, XP, advancements, dimensions, and checkmarks.
- Add item, XP, XP-level, and command rewards.
- Link prerequisite quests and prevent circular dependency links.
- Preview quest availability and simulate completion to test progression.
- Export a chapter as an `.snbt` file, or copy the generated text.
- Optionally use an AI provider to draft a quest or generate a questline.

## Run it

QuestWright is a single-page app; there is no build step or package installation.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Build your chapter and use **Export SNBT**.
4. Save the exported file under your Minecraft instance or server's `config/ftbquests/quests/chapters/` directory.
5. Back up existing quest data before replacing files, then reload FTB Quests or restart the game/server as appropriate.

For browser features that require a secure context, such as clipboard access, serve the folder through a local static web server instead of opening the file directly.

## Saving and AI settings

- The editor stores its working chapter in this browser's `localStorage`. Export a backup if you need to move work to another browser or device.
- AI assistance is optional. The app can call supported providers directly from the browser using a key you enter; the key is stored in that browser's local storage.
- Treat a browser-stored API key as accessible to anyone who can use that browser profile. Do not save a personal key on a shared device, and configure provider spending limits.
- Provider availability, model names, browser CORS rules, and FTB Quests SNBT compatibility can change. Review generated content and test exported chapters in a backup instance before using them on a live world.

## Project structure

```text
QuestWright/
├── index.html   # UI, editor logic, preview, AI integration, and SNBT export
└── README.md
```

## Notes

The in-browser preview is a progression simulator, not a live Minecraft renderer. It uses placeholder item-letter icons and simulated quest completion; the game supplies the actual textures and runtime behavior.
