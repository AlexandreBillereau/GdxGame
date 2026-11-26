# Into the Free Assets

2D deck-building card game in **Java** with **libGDX**, inspired by *Slay the Spire* and built only with free assets.

![Gameplay screenshot](game_image/game.png)

## What's in it

- Card hand with 2D animations along Bézier curves
- Sprite animation, camera handling and scene management
- Turn-based combat between characters
- Reusable UI containers and input / event handling

## Code

```
core/src/com/mygdx/game/       game logic (cards, characters, scenes)
desktop/src/com/mygdx/game/    DesktopLauncher.java (entry point)
```

## Run it

Requirements: JDK 13 or later.

```bash
./gradlew desktop:run
```

Or open the project in IntelliJ IDEA and run `DesktopLauncher`.
