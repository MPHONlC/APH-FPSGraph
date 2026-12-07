# APH FPS GRAPH

*A frame-rate graph that times every frame, with average FPS, 1% and 0.1% lows, frame time, stutters and ping.*

## Dependencies

Requires **LibAPH** (shared helper library, hard dependency).

Optionals for additional features:
- **LibAddonMenu-2.0:** required for the PC Settings Menu.
- **LibHarvensAddonSettings:** required for the Console Settings Menu.

Without the optional dependencies, the addon still runs entirely independently and can be controlled via built-in slash commands as a standalone utility.

## Slash Commands

- `/fpsgraph`: shows or hides the graph.
- `/fpsgraph record`: starts recording a session.
- `/fpsgraph stop`: stops the recording.
- `/fpsgraph reset`: clears the numbers.
- `/fpsgraph report`: prints a session summary to chat.

## Controller

On console, and on PC in gamepad mode, the graph, summary and timeline move with the RIGHT ANALOG STICK and resize with the LEFT ANALOG STICK, and the mouse handles are off. Switching mode while they are open switches the controls too. On the graph, pressing the stick again goes on to a detached FPS or ping graph, then stops.

**Console Testing Notes:** This addon was developed and tested on **PC / Steam Deck** (using Force Console Flow for console testing).

## License

Copyright © 2026 @APHONlC. All rights reserved. See LICENSE.md

This add-on is not created by, affiliated with, or sponsored by ZeniMax Media Inc. or its affiliates. The Elder Scrolls® and related logos are registered trademarks or trademarks of ZeniMax Media Inc. in the United States and/or other countries. All rights reserved.

For permissions or inquiries, contact @APHONlC on ESOUI.

Testers & Suggestions:
- @Drakius192

Check out my other addons/projects:
- Auto Lua Memory Cleaner
- Permanent Memento
- Tamriel Trade Center, HarvestMap, ESO-Hub, ESOUI Auto-Updater (Linux, macOS, SteamDeck, & Windows)
- APH Search
- APH-On Manager
- APH Profiler
- APH FPS Graph
- APH CodeRunner
- Character Bound Item Hider
- One APH a Time
- ALC Benchmark
- LibAPH

## Bug Reports

If you encounter any issues, please submit a report on ESOUI

For feature requests, please submit them on ESOUI
