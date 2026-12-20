# KOrunner · A Kotlin endless runner for Android

[Case study](https://icey-portfolio.vercel.app/projects/korunner) · [Run locally](#run-locally) · [Game loop](#game-loop)

Guide a duck past a stream of mushrooms. Pick **Easy**, **Medium** or **Hard**, then tap the screen to jump. Try changing the timing of your jump as the gaps between obstacles shift.

## Game loop

KOrunner uses Android's SurfaceView, Canvas and Paint directly. The loop targets 60 frames per second. Actual frame rate depends on the device.

| Stage | What happens |
| --- | --- |
| Input | A tap requests a jump. |
| Update | Gravity changes vertical velocity. Obstacles and clouds move across the scene. |
| Collision | Axis-aligned bounding boxes check whether the player overlaps an obstacle. |
| Draw | Canvas draws the current frame on the surface. |

Bounding boxes make collision tests inexpensive. They also approximate the shape of the duck and mushrooms, so the corners of a box can touch before the visible sprites do.

## Run locally

Use Android Studio and a device or emulator running Android 12 (API 31) or later.

```bash
git clone https://github.com/Icey067/KOrunner-Android.git
cd KOrunner-Android
```

1. Open the cloned folder in Android Studio and let Gradle sync.
2. Choose the app configuration and select a device.
3. Press **Run**, select a difficulty and tap to jump.

## Manual checks

- Try all three difficulty settings and compare obstacle timing.
- Jump just before an obstacle, then try a run without jumping to check collisions.
- Background and resume the app to check that rendering recovers correctly.

## License

Apache-2.0
