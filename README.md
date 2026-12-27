<p align="center">
  <img src="docs/branding/mksc-neo.png" alt="MKSC NEO" width="600">
</p>
🏁 MK REDUX

THE CLASSIC, REIMAGINED.

MK Redux is a customized Android-focused edition of the Mario Kart: Super Circuit experience, built on a native C and SDL3 game engine.

The project brings the classic Game Boy Advance racing experience to modern platforms with a redesigned interface, improved presentation, touch controls, customization options and extensive modding support.

Developed and customized by ESI GAMES, MK Redux aims to give a legendary racing experience a fresh identity while keeping its original gameplay spirit alive.

---

🎮 ABOUT THE PROJECT

MK Redux is based on the open-source MKSC Neo project, a native re-implementation of Mario Kart: Super Circuit.

Unlike a traditional emulator-based setup, the project uses a native C implementation with SDL3 for rendering, input, audio and platform support.

The project includes custom branding, a redesigned menu experience, Android-specific adjustments and ongoing improvements.

Project Information

- Project Name: MK Redux
- Developer & Customization: ESI GAMES
- Base Project: MKSC Neo
- Original Game: Mario Kart: Super Circuit
- Main Platform: Android
- Engine: Native C / SDL3
- Programming Language: C
- Build System: CMake
- Architecture: Native Application

---

✨ FEATURES

Modernized Experience

- Custom MK Redux logo and branding
- Redesigned main menu
- Improved menu presentation
- Android-focused interface
- Touchscreen controls
- Controller support
- Customizable settings
- Multiple display resolutions and aspect ratios
- Optional enhanced rendering features

Racing Experience

The project supports several classic gameplay modes:

- Grand Prix
- Quick Run
- Time Trial
- VS Mode
- Battle Mode

Race against AI drivers, improve your lap times, explore different courses and experience classic kart racing.

Multiplayer

The underlying project supports local multiplayer for 2–4 players.

Controller requirements and platform availability may vary depending on the build.

---

📱 HOW TO INSTALL AND PLAY

1. Download

Download the latest available Android APK from the GitHub Releases section.

2. Install

Install the APK on your Android device.

3. Import Your Game ROM

On the first launch, the application asks you to select your own legally obtained Mario Kart: Super Circuit (US) ".gba" ROM.

The game imports the selected file locally.

Important: MK Redux does not include the original game ROM or copyrighted game content.

4. Start Playing

After importing the ROM:

1. Open the main menu.
2. Select your preferred game mode.
3. Choose your course and settings.
4. Start your race!

---

🕹️ CONTROLS

Android

MK Redux supports touchscreen controls for Android devices.

Touch controls can be configured through the game's Options menu.

Compatible controllers are also supported.

Keyboard

Action| Key
Steer| Left / Right
Accelerate| Z
Brake| Down
Hop / Drift| Left Shift
Use Item| C
Pause| P / Space
Confirm| Enter / Z
Back| Esc / X

Controller

Action| Button
Steering| Analog Stick / D-Pad
Accelerate| A
Brake| B
Hop / Drift| Right Shoulder
Use Item| Left Shoulder
Pause| Start

Controls can be customized through Options.

---

🧩 MODDING SUPPORT

One of the most interesting capabilities of the project is its extensive modding system.

MK Redux is built on a project that supports custom modifications, allowing players and creators to customize different parts of the experience.

What Can Mods Change?

- Custom tracks and courses
- Custom drivers
- Kart physics and performance
- Item behavior and probabilities
- Game rules and settings
- Lua scripts
- Custom 3D courses
- 3D kart and scenery models
- Visual effects and environmental settings

Lua Modding

The modding API supports Lua 5.4 scripts.

Mods can react to events such as:

- Race start
- Race updates
- Lap completion
- Item usage
- Race finish

This makes it possible to create custom gameplay mechanics and new racing experiences.

How to Install Mods

1. Open the game's data directory.
2. Locate or create the "mods" folder.
3. Place a compatible mod ZIP file or mod folder inside it.
4. Launch the game.
5. Open Options → Mods.
6. Install or enable your desired mod.

The project also includes a mod management system with load ordering and mod dependency support.

Note: Mod compatibility depends on the mod version and the features supported by the current build.

For detailed instructions, visit "docs/MODDING.md".

---

🛠️ TECHNOLOGY & DEVELOPMENT

MK Redux is built using native technologies rather than relying on a conventional Android game engine.

Core Technologies

Technology| Purpose
C11| Core game implementation
SDL3| Platform, input, rendering and audio
CMake| Build configuration
Python 3| Development and build tools
Android SDK| Android application build
Android NDK| Native Android compilation
Java JDK 17| Android build environment
Git & GitHub| Source control and collaboration
GitHub Actions| Automated builds

Android Build Configuration

The Android build uses:

- Android NDK 27.1
- SDL 3.4.18
- JDK 17
- Android SDK

The Android application is built as a native ARM64 package.

Development Philosophy

The goal is to keep the project lightweight, customizable and compatible with modern devices while preserving the original racing experience.

The project continues to receive code changes, interface improvements and platform-specific adjustments.

---

📂 PROJECT STRUCTURE

Directory| Description
"portable/"| Core game and platform implementation
"docs/"| Documentation and guides
"mods/"| Example mods and modding resources
"tools/"| Build and development utilities
"stores/official/"| Official mod catalog data
".github/"| GitHub workflows and automation

---

🚀 FUTURE DEVELOPMENT

MK Redux is an evolving project.

Future improvements may include:

- More interface customization
- Additional Android optimizations
- Improved touch controls
- Further visual enhancements
- More modding possibilities
- Additional quality-of-life improvements

Features and release schedules may change during development.

---

❤️ CREDITS & ACKNOWLEDGEMENTS

MK Redux is a customized fork of the open-source MKSC Neo project by its original developers and contributors.

The underlying project builds upon research and work from the Mario Kart: Super Circuit decompilation project.

Special thanks to the original developers, contributors and the open-source community whose work made this project possible.

Project Customization & Android Development: ESI GAMES

---

⚖️ DISCLAIMER

MK Redux is an unofficial fan-made project.

It is not affiliated with, endorsed by, or sponsored by Nintendo.

Mario Kart and related trademarks belong to their respective owners.

No original game ROM is distributed with this project. Players must provide their own legally obtained game copy.

---

🏁 MK REDUX

THE CLASSIC, REIMAGINED.

Developed & Customized by ESI GAMES

Built with passion for classic gaming. 
