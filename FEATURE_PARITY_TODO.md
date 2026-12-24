# Fabric feature parity TODO

Scope: **features only** — no bugfixes, refactors, Bedrock/Geyser work, or platform-specific fixes.

Reference: `main` latest feature release is v2.6.0 (2026-09-06). v2.6.1 is a hotfix only.

## v2.6.0 feature drop (September)

- [ ] **Rectangular spawn areas**
  - Add `spawnAreaMode: circle | rectangle`, custom box bounds config/storage, and auto-square fallback (`2 × spawnRadius`).
  - Links: [408468d](https://github.com/Knabbiii/SpawnElytra/commit/408468dca19d23e4178df09b1601996ce229ee52), merge [1863c7d](https://github.com/Knabbiii/SpawnElytra/commit/1863c7d71cdaccf3857cbf4effdedb7c08e05a05), final code in [SpawnBoostListener.java](https://github.com/Knabbiii/SpawnElytra/blob/main/src/main/java/de/knabbiii/spawnelytra/listener/SpawnBoostListener.java).

- [ ] **`/spawnelytra setup` wizard**
  - `pos1` / `pos2` / `save` / `cancel` / `reset`, pending corner selection, preview particles, saved gold flash.
  - Links: [1b6c9ce](https://github.com/Knabbiii/SpawnElytra/commit/1b6c9cedef3a5174fac52747018d0a3e6cbdccb6), [SpawnElytraCommand.java](https://github.com/Knabbiii/SpawnElytra/blob/main/src/main/java/de/knabbiii/spawnelytra/commands/SpawnElytraCommand.java), [AreaConfig.java](https://github.com/Knabbiii/SpawnElytra/blob/main/src/main/java/de/knabbiii/spawnelytra/data/AreaConfig.java).

- [ ] **`/spawnelytra center [reset]`**
  - Custom center point separate from world spawn, reset back to vanilla spawn.
  - Link: [1b6c9ce](https://github.com/Knabbiii/SpawnElytra/commit/1b6c9cedef3a5174fac52747018d0a3e6cbdccb6).

- [ ] **`/spawnelytra visualize [seconds]` + particles**
  - Circle/rectangle outline, sphere/box wireframe, 2D indicators depending on ignore-Y mode.
  - Links: [47339a9](https://github.com/Knabbiii/SpawnElytra/commit/47339a91dd3337f2e6bdf262d7fdd4c6e30e7672), [e1341c8](https://github.com/Knabbiii/SpawnElytra/commit/e1341c84fdd28ed00f053de894f27e52c7e84205), [1b6c9ce](https://github.com/Knabbiii/SpawnElytra/commit/1b6c9cedef3a5174fac52747018d0a3e6cbdccb6).

- [ ] **`maxFlightDuration`**
  - Timed flight with boss bar, last-3-second title countdown, sounds, timeout force-land + timeout messages.
  - Config toggles: `flightTimerSound`, `showFlightTimerBossBar`, `showFlightTimerCountdown`, `showFlightTimerTimeoutMessage`.
  - Link: [b9e4e69](https://github.com/Knabbiii/SpawnElytra/commit/b9e4e6970bac820f922742bc25332bb2b471fa9f), merge [13a3fa1](https://github.com/Knabbiii/SpawnElytra/commit/13a3fa1f4f4bd2a063c455022280d51455c368c6).

- [ ] **Multiple boosts per flight + cooldown**
  - `totalBoosts`, `boostToBoostCooldown`, boost count, actionbar cooldown countdown, ready message.
  - Links: [8502c83](https://github.com/Knabbiii/SpawnElytra/commit/8502c83b9f37c546c2419d990e7bfe8064e35cbd), [a006029](https://github.com/Knabbiii/SpawnElytra/commit/a006029f9205fb0bfd44d16e5b156078666ce722), merge [4865f55](https://github.com/Knabbiii/SpawnElytra/commit/4865f55584b9491bcb4d8f6f4252d22c93abb028).

- [ ] **`disableFireworksInSpawnElytra`**
  - Block firework boosting during spawn-elytra flight, without affecting real elytra use.
  - Link: [6d98106](https://github.com/Knabbiii/SpawnElytra/commit/6d98106875d916f499226ea0fefcf42bfb484048).

- [ ] **`disableInAdventure`**
  - Config toggle for Adventure mode; Creative/Spectator stay excluded.
  - Link: [14444b1](https://github.com/Knabbiii/SpawnElytra/commit/14444b1c3d077e6085c83e7379468d15a94ca4a1).

- [ ] **`messages.yml`**
  - Separate player-facing messages file, `&` colors, placeholders `%key%`, `%count%`, `%total%`, `%seconds%`.
  - Links: [b9e4e69](https://github.com/Knabbiii/SpawnElytra/commit/b9e4e6970bac820f922742bc25332bb2b471fa9f), [messages.yml](https://github.com/Knabbiii/SpawnElytra/blob/main/src/main/resources/messages.yml), [MessagesConfig.java](https://github.com/Knabbiii/SpawnElytra/blob/main/src/main/java/de/knabbiii/spawnelytra/data/MessagesConfig.java).

- [ ] **`/spawnelytra info` area/center output + reload covers new files/options**
  - Show active area mode/source and center; ensure reload picks up new area/message config.
  - Links: [SpawnElytraCommand.java](https://github.com/Knabbiii/SpawnElytra/blob/main/src/main/java/de/knabbiii/spawnelytra/commands/SpawnElytraCommand.java), [SpawnElytraListener.java](https://github.com/Knabbiii/SpawnElytra/blob/main/src/main/java/dev/kkazi/spawnelytra/SpawnElytraListener.java).

## Older feature parity gaps (not the September release)

- [ ] **`ignoreYInSpawnRadius`** (v2.5.0) — required for the circle/rectangle/visualize behavior anyway.
  - Link: [11f9e51](https://github.com/Knabbiii/SpawnElytra/commit/11f9e511efbd3c94792fdefbb7f436c95ea4b070).

- [ ] **`debugMode`** (v2.5.1) — optional config/logging feature.
  - Link: [f6cfe7e](https://github.com/Knabbiii/SpawnElytra/commit/f6cfe7e49290534cea1528df2864b63a2bbcdde8).

- [ ] **Persistent flying/boost state** (PR [#4](https://github.com/Knabbiii/SpawnElytra/pull/4)) — optional/infrastructure parity; Fabric currently keeps state in memory only.
  - Links: [08660e4](https://github.com/Knabbiii/SpawnElytra/commit/08660e48567cabaffb348c7d634f62e2b1466ae1), [DataManager.java](https://github.com/Knabbiii/SpawnElytra/blob/main/src/main/java/de/knabbiii/spawnelytra/data/DataManager.java).

## Explicitly not in scope

- v2.6.1 / chestplate wipe fix
- Bedrock/Geyser support and related fixes
- Permission/reload/game-mode bug fixes
- Update checker (Fabric already has an equivalent)
- bStats metrics
