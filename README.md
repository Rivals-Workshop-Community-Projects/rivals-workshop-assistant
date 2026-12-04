# Rivals Workshop Assistant

There was/is a very impressive modding community for the fighting game Rivals of Aether, but the dev experience was absolutely horrible. 

This is a companion toolset made for those modders to eliminate many of the pains. It runs in the background and runs scripts after project file saves to automate many parts of the workflow, so modders can spend their time on the character itself. Releases have been downloaded about 3,700 times, which is more than I'd expected from a niche community.



Docs site: [rivalslib.com/assistant](https://rivalslib.com/assistant/)



## What it does

* **Aseprite to spritesheet.** Animators work only with Aseprite, and on saving the Assistant prepares the animations for use in game. It handles renaming, generating hurtbox collisions, compatibility resizing, and more. Aseprite users can tag animation windows, and the exporter will update the animation loading code with the new window start indices and durations.
* **Shared function library.** Rivals works on a subset of GML which doesn't allow importing, leading most modders to avoid functions entirely, and others to rely on updating copy-pasted helpers. The Assistant finds which functions and constants each script uses from a standard library and user library, and copies their definitions in automatically, and removes the definition when it's no longer required.
* **Large new standard library**. I wrote an extensive collection of helpers. A variable sized list memory safe list and efficient datatype. A random library that didn't require user bookkeeping and couldn't cause desyncs. Many short-hands to reduce common code constructs. Safe versions of functions that could cause desyncs or crashes. Constants with interpretable names rather than indices.
* **Code generation.** Common boilerplate, such as loops over arrays, is written for you from a short marker.
* **Placeholder assets.** Referencing a shape like `red\_circle\_20` that doesn't exist yet makes the Assistant draw it, so projectiles and other objects can be tested before any art exists.
* **Warnings.** Common mistakes and potentially dangerous code are flagged with warning comments as you work. Can be fully disabled in config, along with many other settings.
* **Self-updating.** The tool and its library keep themselves up to date, by default.



## Engineering

Python, testing in GitHub Actions, and releases packaged as a standalone Windows executable with PyInstaller. Developed from 2021 to 2023.



MIT licensed

