# How to Build Auto Clear Storage Manager

HarmonyOS smart watch codelab for size-capped local storage: one screen adds 4 KB BLOB rows to a relational store database, shows used bytes against a 20 KB limit, and deletes the oldest rows when the limit is passed. An "Auto-clear" switch turns cleanup off below the limit and is locked on above it. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, state management V2 (`@ComponentV2`, `@Local`) |
| SDK | Compatible HarmonyOS 6.0.0(20), target 6.1.1(24) (`build-profile.json5`); hvigor model 6.1.1 |
| Kits | ArkData (`relationalStore`), Ability Kit (`common`), Basic Services Kit (`BusinessError`), Performance Analysis Kit (`hilog`) |
| Permissions | None |
| Tested on | Huawei Watch 5/6, Huawei Watch Kids X1 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Single screen: auto-clear toggle, "Add 4 KB sample", "Clear all", status line (used/limit KB, row count) |
| `entry/src/main/ets/storage/SampleDatabase.ets` | Singleton over `samples.db` (security level S1), table `samples(id, created, data BLOB)`: insert, total bytes, count, `evictUntilUnder`, clear |
| `entry/src/main/ets/storage/StorageManager.ets` | Singleton policy: `LIMIT_BYTES` (20 KB), toggle state, `isForcedOn`, `enforce()` |
| `entry/src/main/ets/entrybackupability/EntryBackupAbility.ets` | Template backup extension (`backup_config.json` allows backup and restore) |

## How the auto-clear works

- Size is the sum of `length(data)` over all rows, not the database file size.
- After each insert `Index.addSample()` calls `StorageManager.enforce()`, which deletes rows ordered by `created, id` until the total is at or below `LIMIT_BYTES`.
- Above the limit `isForcedOn()` is true: the toggle is disabled and `setAutoClear(false, ...)` is ignored.
- The toggle state lives only in memory (`StorageManager.autoClear`); it resets to on at every launch.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later (README: 6.1.1 Release); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Close every `ResultSet` after a `querySql`, as the existing methods do.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
