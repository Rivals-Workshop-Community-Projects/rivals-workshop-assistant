# Rivals Workshop Assistant

A companion tool for people making character mods for the game Rivals of Aether. It watches a mod's files and automates the tedious parts of the workflow, so modders can spend their time on the character itself. Releases have been downloaded about 3,700 times.

Full documentation: [rivalslib.com/assistant](https://rivalslib.com/assistant/)

<!-- TODO: GIF of saving an Aseprite file and the spritesheet appearing in game -->

## What it does

- **Aseprite to spritesheet.** Animators work directly in Aseprite files, and the Assistant exports correctly named and sized spritesheets whenever an animation changes, by driving Aseprite through generated Lua scripts.
- **Shared function library.** The game's scripting language (GML) can't share helper functions between files. The Assistant finds which helpers each script uses and copies their definitions in automatically, including a community library of shorthands that updates itself.
- **Code generation.** Common boilerplate, such as loops over arrays, is written for you from a short marker.
- **Placeholder assets.** Referencing a shape like `red_circle_20` that doesn't exist yet makes the Assistant draw it, so projectiles and other objects can be tested before any art exists.
- **Warnings.** Common mistakes in mod scripts are flagged as you work.
- **Self-updating.** The tool and its library keep themselves up to date.

## Engineering

Python, with 72 test files run by pytest in GitHub Actions, and releases packaged as a standalone Windows executable with PyInstaller. Developed from 2021 to 2023 (494 commits) and MIT licensed.
