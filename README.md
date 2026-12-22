# Battle Arena

A 2.5D RPG developed as a team project for CSCE 1101 at the American University in Cairo. The team received the class's best-project award.

Built with C++ and Qt 6, the game combines an explorable overworld, character-based combat, dungeon runs, progression, NPC interactions and local player-versus-player battles.

## Gameplay

- Warrior, Mage and Archer classes with distinct combat and projectile mechanics.
- Overworld exploration, a dungeon, house, shop and themed combat levels.
- Player profiles, inventory, upgrades and progression persisted in JSON save files.
- Local PvP arena, health and gold HUDs, animations, sound effects and music.

## Architecture

| Module | Responsibility |
| --- | --- |
| `GameEngine` and `MainWindow` | Game state and navigation between Qt screens |
| `Character`, `Warrior`, `Mage`, `Archer` | Character models and class-specific behavior |
| `GameCombatManager`, `WorldCombatManager` | Combat rules and interactions |
| `GameplayMovementManager` | Keyboard input and movement calculations |
| `DungeonRunManager`, `LevelManager`, `PvpLogicManager` | Gameplay modes and progression |
| `PlayerProfile` | Player data and JSON persistence |
| `SpriteCache`, `AudioManager` | Reusable graphics and audio resources |

## Build and run

Requirements: CMake 3.19+, Qt 6 with Widgets and Multimedia, and a compatible C++ compiler.

```sh
cmake -S . -B build
cmake --build build --config Release
```

Open the resulting `CS2-Battle-Arena` executable in the build directory (or its `Release` subdirectory). Alternatively, open `CMakeLists.txt` in Qt Creator and select a Qt 6 kit. If CMake cannot find Qt, set `CMAKE_PREFIX_PATH` to the Qt kit's installation directory.

## Repository layout

```text
include/       Game models, managers and widget declarations
src/           Game logic and Qt interface implementations
resources/     Sprites, backgrounds, music, fonts and styles
```

## Credits

This is a group project. The original [team repository](https://github.com/O-076/qt-battle-arena) and Git history preserve the contributions of the developers. Game assets remain subject to their respective owners' licensing terms.

Omar (`omar-sys11`) contributed across the project, including combat and character attack logic, game state organization, navigation, integration and build configuration.
