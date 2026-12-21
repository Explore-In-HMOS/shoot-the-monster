# Shoot The Monster Game Application For Wearable

HarmonyOS smart watch game on one screen. Tilting the watch moves a red dot; when the dot is on the monster, a tap scores 10 points and a new monster appears after 1 second. Touching the edge of the circle ends the round, and the game restarts after 3 seconds. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 5.1.0(18), compatible; no `targetSdkVersion` set (`build-profile.json5`); `modelVersion` 5.1.0 |
| Kits | Sensor Service Kit (`sensor`), ArkUI (`promptAction`), Basic Services Kit; `@ohos.display` |
| Permissions | `ohos.permission.ACCELEROMETER`, `ohos.permission.GYROSCOPE` |
| Bundle | `com.hmosdemos.wearable.shootthemoster` (typo is in the identifier) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Whole game: sensors, dot movement, hit test, score, restart, drawing |
| `entry/src/main/resources/base/media/monster.png` | Monster image |
| `entry/src/test/`, `entry/src/ohosTest/` | DevEco template tests only |

## Before it runs

- Needs a real watch, or an emulator that can simulate the accelerometer.

## How the game works

- Only the accelerometer moves the dot: `x -= accelX * sensitivity`, `y += accelY * sensitivity` on every event (interval 10,000,000 ns = 10 ms). Gyroscope values are stored but not used.
- The play area is a circle with diameter `display.width / 2`. This treats half the pixel width as vp, so it is right only at a density of 2; use `px2vp` for other screens.
- The round ends when the dot center is within `edgeThreshold` (10) of the edge. Sensors stop and `restartGame` runs from a 3 second timer.
- A tap hits when the distance between the centers is less than `dotRadius` + half of `monsterSize`. A miss shows the dot coordinates in a toast.
- `spawnMonster` takes its random values from the clock (`getTime() % 10000`), so angle and distance are linked. Use `Math.random` for an even spread.
- Timers are not cleared in `aboutToDisappear`; a pending restart can switch the sensors on again.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Call `sensor.off` for both sensors whenever a round stops or the page goes away.
- `entry/src/test/`, `entry/src/ohosTest/` hold only the DevEco template tests. They import `@ohos/hypium`, which no `oh-package.json5` declares: add it to `devDependencies` before running tests.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
