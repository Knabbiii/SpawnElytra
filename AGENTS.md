# AGENTS.md

SpawnElytra is a server-side Minecraft Fabric mod (Minecraft 26.3, Java 25, Fabric Loom 1.16) that grants temporary elytra flight near spawn, with an F-key boost, LuckPerms-optional permissions, and an update notifier.

## Layout and branches

- Active development branch: `fabric` (checked out in the main project). Open PRs against `fabric` unless told otherwise.
- `main` is the legacy Spigot/Paper plugin (`de/knabbiii/...`, `build.gradle.kts`). Do not port Fabric changes there unless asked.
- Source: `src/main/java/dev/kkazi/spawnelytra/` (`SpawnElytraMod` entrypoint, `SpawnElytraListener`, mixins, config, commands, utils).
- Resources: `src/main/resources/` (`fabric.mod.json`, `spawnelytra.mixins.json`) and `src/client/resources/spawnelytra.client.mixins.json`.
- Versions and dependencies live in `gradle.properties` and `build.gradle`.

## Commands

- Full verification gate: `./scripts/check` (requires JDK 25+; the script uses `JAVA_HOME` or finds a local JDK 25).
- Build directly: `./gradlew --no-daemon build` (same JDK requirement).
- Output: `build/libs/SpawnElytra-Fabric-<mod_version>.jar` and `-sources.jar`.
- Build outputs are gitignored; never commit `build/`, `.gradle/`, `run/`, or IDE files.

## Project invariants

- `fabric.mod.json` version and loader dependency are expanded by Gradle `processResources` from `gradle.properties`; never hardcode them in JSON.
- Keep entrypoints and mixin classes in `fabric.mod.json`, `spawnelytra.mixins.json`, and `spawnelytra.client.mixins.json` in sync with Java classes; mixin configs use `compatibilityLevel: JAVA_21`.
- The mod is server-side (`"environment": "server"`); client-only code belongs in the client source set.
- Config keys (`spawnRadius`, `boostEnabled`, ...) and permission nodes (`spawnelytra.use`, `spawnelytra.useboost`, `spawnelytra.admin`) are public interfaces; change them only with intent.
- Leave the release workflow and tags alone unless explicitly asked; releases are tag-driven (`v*`).

## Rules and boundaries

- Make small, focused changes; do not refactor unrelated code or reformat whole files.
- Use conventional commit messages (`fix:`, `feat:`, `chore:`, ...).
- Never commit secrets, tokens, local `run/` data, or untracked user files.
- Do not merge PRs, push directly to protected branches, deploy, or push tags unless explicitly asked.
- Fleet workers do not commit, push, or open PRs; the node agent handles git operations.

## Definition of done

- `./scripts/check` passes from a fresh worktree (compiles, builds the jar, validates jar contents and expanded version).
- Report files changed, commands/checks run, and anything not verified (no live Minecraft server is started by the gate).
- Update `README.md` when commands, config, or permissions change.
