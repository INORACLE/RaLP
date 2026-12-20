# RaLP

RaLP is a server-side registration/login authorization plugin for Minecraft. When a player joins, they are put into
Spectator mode and receive a `/register` (new accounts) or `/login` (existing accounts) prompt. Movement and all
commands are blocked until the player authenticates.

This repository contains the source code decompiled (CFR) from the original `RaLP-Forge-1.20-0.0.1.jar`
and ported from **Forge 1.20.1** to **NeoForge 1.21.1** (`neoforge/`, Mojang mappings),
**Fabric 1.21.1** (repository root, Yarn mappings) and **NeoForge 26.1.2** (`neoforge-26.1.2/`,
Mojang mappings). All three are maintained side by side.

## Downloads / build

All loader builds are produced automatically by [GitHub Actions](.github/workflows/build.yml) on every
push to `main`. Grab the artifacts from the latest run, or build them yourself:

| Loader | Target | Gradle project | Output | JDK |
| --- | --- | --- | --- | --- |
| NeoForge | 26.1.2.130 (MC 26.1.2) | `neoforge-26.1.2/` | `neoforge-26.1.2/build/libs/RaLP-NeoForge-26.1.2-<version>.jar` | 25 |
| NeoForge | 21.1.251 (MC 1.21.1) | `neoforge/` | `neoforge/build/libs/RaLP-NeoForge-1.21.1-<version>.jar` | 21 |
| Fabric | 1.21.1 | repository root | `build/libs/RaLP-Fabric-1.21.1-<version>.jar` | 21 |

```
./gradlew build                          # Fabric
./gradlew -p neoforge build              # NeoForge 1.21.1
./neoforge-26.1.2/gradlew -p neoforge-26.1.2 build   # NeoForge 26.1.2
```

Runtime requirements: Fabric Loader `0.16.14+`, Fabric API `0.116.17+1.21.1`. The
[Fabric Permissions API](https://github.com/FabricMC/fabric-permissions-api) (`0.3.1`) is bundled
inside the jar, so it does not need to be installed separately.

The NeoForge 26.1.2 build is server-side only and requires no permissions plugin: op-only commands are
gated by the vanilla command permission level.

## Fixed in 0.0.3 - players stuck in mid-air after login

**Symptom:** after joining a NeoForge 1.21.1 server and running `/login` or `/register`, a player could only
move horizontally. They hovered in mid-air and could neither descend nor jump.

**Root cause:** unauthenticated players are held in `SPECTATOR`, which grants flight. NeoForge deliberately
preserves `abilities.flying` when the game mode changes (`ServerPlayerGameMode#setGameModeForPlayer`:
`flying = wasFlying || newFlying`), unlike vanilla. Switching straight back to survival therefore emitted
one or more ability packets with `flying = true` while `mayfly = false`. The client enters a flying state it
is not permitted to leave, so it keeps hovering and never touches the ground (see also
[NeoForge #1454](https://github.com/neoforged/NeoForge/issues/1454)).

**Fix:** `AuthSupport#completeLogin` clears the flight flags *before* the mode change (so NeoForge has
nothing to carry over), re-asserts a clean survival ability set afterwards, forces an ability sync, and
resets velocity and fall distance. Verified on a local NeoForge 21.1.251 server with packet capture: the
old jar emitted `flying=1 mayfly=0` right after authentication, the fixed jar goes straight to
`flying=0 mayfly=0`, and jump tests return to the ground normally. The same hardening is applied to the
Fabric build.


## Commands

| Command | Permission | Description |
| --- | --- | --- |
| `/register <password> <repeat>` | everyone | Register a new account and log in |
| `/login <password>` | everyone | Log in to an existing account |
| `/changepassword <old> <new> <repeat>` | everyone | Change your password (logs you out) |
| `/unreg <player>` | admin | Delete a player's account |
| `/ralp` / `/ralp help` | admin | Show help |
| `/ralp set max-attempts <N>` | admin | Max login attempts before blocking |
| `/ralp set block-time <sec>` | admin | Block duration after failed logins |
| `/ralp set min-length <N>` | admin | Minimum password length |
| `/ralp set language <lang>` | admin | Message language (`en ru de es fr pt tr it ko ja zh pl`) |
| `/ralp reload` | admin | Reload config from `config/ralp/config.json` |

## Configuration

- `config/ralp/config.json` - mod settings (`maxLoginAttempts`, `blockTimeSeconds`, `minPasswordLength`, `language`)
- `config/ralp/players.json` - registered players and their SHA-256 password hashes

## Permissions

| Node | Default |
| --- | --- |
| `ralp.register` | allow |
| `ralp.login` | allow |
| `ralp.changepassword` | allow |

Op-only commands (`/unreg`, `/ralp ...`) require the **admin** command permission level: `level 4` on
Forge 1.20.1 and NeoForge 1.21.1, `LEVEL_ADMINS` on NeoForge 26.1.2. The three nodes above are resolved
through the Fabric Permissions API on the Fabric build, so any permission provider (for example
LuckPerms) works out of the box. **If no provider is installed the API returns `DEFAULT`, which RaLP
treats as "allowed"**, i.e. all players may register/log in. The NeoForge builds have no such nodes;
`/register`, `/login` and `/changepassword` are open to everyone.

## Porting notes (Forge 1.20.1 -> NeoForge 1.21.1 -> Fabric 1.21.1)

- `net.minecraftforge.*` / `net.neoforged.*` imports -> `net.fabricmc.fabric.api.*` callbacks
- `@Mod` constructor + `NeoForge.EVENT_BUS` -> `ModInitializer.onInitialize()`
- `RegisterCommandsEvent` -> `CommandRegistrationCallback.EVENT` (fabric-command-api-v2)
- `PlayerEvent.PlayerLoggedInEvent` / `PlayerLoggedOutEvent` -> `ServerPlayConnectionEvents.JOIN` / `.DISCONNECT`
- `TickEvent.PlayerTickEvent` -> `ServerTickEvents.END_SERVER_TICK` (no per-player tick event exists in this API version, so the player list is iterated once per server tick)
- `CommandEvent` -> `CommandManagerMixin` injecting into `CommandManager.execute(ParseResults, String)` and cancelling it for unauthenticated players
- Mojang-mapped names -> Yarn names (`Component` -> `Text`, `ServerPlayer` -> `ServerPlayerEntity`, `Vec3` -> `Vec3d`, `getUUID()` -> `getUuid()`, ...)
- `net.minecraftforge.common.FMLPaths.CONFIGDIR` -> `FabricLoader.getInstance().getConfigDir()`
- Mod metadata moved from `META-INF/neoforge.mods.toml` to `fabric.mod.json` (+ `ralp.mixins.json`)
- Loom remaps the mixin references to intermediary at build time, so no refmap file is shipped

## Porting notes (NeoForge 1.21.1 -> NeoForge 26.1.2)

- `CommandSourceStack#hasPermission(int)` is gone. The permission level became a `PermissionCheck`, so
  `/unreg` and `/ralp` use `.requires(Commands.hasPermission(Commands.LEVEL_ADMINS))`. Old level 4
  (`ADMINS`) maps to `LEVEL_ADMINS` (id 3); the new id 4 is `OWNERS`.
- `ServerPlayer#serverLevel()` was removed; `level()` on a `ServerPlayer` already returns `ServerLevel`.
- `ServerPlayer#teleportTo` takes `(ServerLevel, double, double, double, Set<Relative>, float, float, boolean)`.
- `PlayerEvent#getEntity()` is now inherited from `LivingEvent` and returns `LivingEntity`, so both
  handlers narrow with `instanceof ServerPlayer`. `PlayerTickEvent.Pre` is unchanged otherwise.
- `GameProfile#getName()` became a record accessor, `name()` (authlib `7.0.63`).
- `pack.mcmeta` declares `min_format` / `max_format`: from data pack format 82 the single `pack_format`
  field is rejected unless the pack targets a pre-82 version.
- The `@Mod` constructor receives the mod event bus (`IEventBus`); game events stay on `NeoForge.EVENT_BUS`.
- Toolchain moved to Java 25, Gradle to 9.5.1, moddev plugin to 2.0.151.

## License

GPL-3.0 (see [LICENSE](LICENSE)).
