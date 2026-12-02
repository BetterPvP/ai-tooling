# BetterPvP architecture

A multi-module Minecraft plugin suite for a clan PvP network, plus the standalone services the network runs on.
Paper 26.3, Java 25, Gradle Kotlin DSL.

Servers are split by role (hub, resource, camp, dungeon, event, or all of them on one server) and run behind Velocity
proxies on Kubernetes with Agones and Shulker. They talk over NATS and keep what must survive in Postgres. Placement,
Sessions, Clans and the Ledger each own one kind of record. A single server with role `all` and no NATS runs
everything by itself. `docs/core-network.md` covers the whole network.

## Modules

| Gradle id | What it is |
|---|---|
| `:core` | Shared framework: DI, database, items, menus, scenes, sites, networking, utilities |
| `:clans` | Clans, territory, world content, sailing, camps, auction house UI |
| `:champions` | Roles and skills |
| `:progression` | Professions (fishing, mining, woodcutting) |
| `:shops` | NPC shops and auction house backend |
| `:game` | Mini-game framework (CTF, Domination) |
| `:hub` | Lobby server, routing into other servers |
| `:lunar` | Lunar Client API integration |
| `:orchestration`, `:orchestration-service` | Cross-server queueing, and the service that also runs Placement |
| `:proxy` | Velocity proxy plugin: joins through Placement, presence, account claims in Sessions |
| `:network-protocol` | The NATS wire format shared by servers and services, with no Bukkit |
| `:sessions`, `:sessions-service` | Client and service that give each player one owning server |
| `:clans-protocol`, `:clans-service` | Messages and the service that is the only writer of clans |
| `:ledger`, `:ledger-service` | Client and service that are the only writer of coins |
| `:structure-format` | The structure file format, with no Core |
| `:private:*` | Private subrepo in `private/` (events, dungeons, store, store-proxy, compatability) |

`private/` is a separate git repository. `settings.gradle.kts` includes its modules only when the folder exists, so the
public modules build without it. The services are plain Java programs, and `docker/` and `deploy/` build their images
and run them on a local cluster.

Each module has a `CLAUDE.md` with its package map. Larger subsystems have a write-up in `docs/` (see the map below).

## Build

```bash
./gradlew :clans:compileJava   # compile one module
./gradlew shadowJar            # every module's fat JAR into $rootDir/build/
```

Shadow relocates Caffeine to `me.mykindos.betterpvp.caffeine` and MorePersistentDataTypes to
`me.mykindos.morepersistentdatatypes`. Paperweight userdev gives NMS access.

## Framework

### Plugins and dependency injection

Every module's main class extends `BPvPPlugin` (a `JavaPlugin`). Each plugin builds one Dagger component that depends
on `CoreServices`, and registers its features through a `FeatureRegistry`. Core is part-way through the same move: a
Dagger `CoreComponent` builds most services, and a Guice injector, bridged to it, builds the rest. Services take their
dependencies through package-private `@Inject` constructors. `docs/core-dependency-injection.md` covers components,
features, typed config, the bridge and the duplicate-copy trap.

### Listeners and ticks

A class annotated `@BPvPListener @Singleton` that `implements Listener` is found by the module's `ListenerLoader`
through classpath scanning and registered with Bukkit.

`@UpdateEvent(delay = ms)` marks a method to run periodically. `UpdateEventExecutor` only scans the registered listener
instances, so the method must live on a `@BPvPListener` class. The listener instance is the same singleton injected
elsewhere, so ticked state is shared.

### Config

```java
@Inject
@Config(path = "clans.energy.maxEnergy", defaultValue = "1000")
private double maxEnergy;
```

Values come from the module's YAML files under `src/main/resources/configs/`.

### Events

Custom events extend `CustomEvent`:

```java
@Data
@EqualsAndHashCode(callSuper = true)
public class MyEvent extends CustomEvent {
    private final Player player;
}
```

Use `@Getter @EqualsAndHashCode(callSuper = true)` with explicit constructors when `@Data` doesn't fit.

### Database

jOOQ over PostgreSQL through `database.getDslContext()`. Always give columns an explicit type,
`field(name("column"), Long.class)`, or jOOQ picks an ambiguous overload. Flyway migrations live in
`<module>/src/main/resources/<module>-migrations/postgres/` and are named `V{YYYYMMDD}_{n}__{Description}.sql`.

### Roles

`BPVP_ROLE` picks a server's role when it starts. A feature declares where it runs with `@RunsOn(...)` on a class or a
`package-info.java`, and undeclared features run on every role. Listeners, ticks, commands, plugin adapters,
leaderboards and reloadables follow the role. Items, blocks and config load everywhere, since players carry them
between servers. Inject `RoleGate` to read the role. Where a feature writes differently on a networked server, such as
the clan writer or the ledger, its Guice module picks the implementation from `RoleGate`, and role `all` keeps the
local one.

### Stores and networking

Persistence stores, server orchestration and player transfer sit behind interfaces bound in a Guice module, so another
network can swap an implementation without touching callers. `core/framework/net/` carries messages between servers,
`core/framework/agones/` reports a server's lifecycle and drains it, `core/playerstate/` saves a player's state and
hands it between servers, `core/framework/economy/ledger/` moves coins, and `core/world/site/` models the places a
player can be. See `docs/core-network.md` and `docs/core-sites.md`.

### Translations

Player-facing text goes through `Translations.component("key", args...)`. Keys live in
`plugins/core/src/main/resources/translations/core_<lang>.properties` for en, ar, de, es, fr, ja, ko, ms, nl, pl, ru and zh.
Values use MessageFormat (`{0}` arguments, apostrophes doubled) and carry no colour. Colour is applied in code. The files
are UTF-8 with CRLF line endings.

### Logging

`@CustomLog` gives a fluent logger. `log.warn("x {}", a)` builds a message and `.submit()` emits it.

### Boss bars

Show and hide with `BossBar.addViewer(Player)` and `removeViewer(Player)`. Keep your own `Set<Player>` of viewers,
because `BossBar.viewers()` returns `BossBarViewer`s, which are not `Audience`s.

A gamer's `BossBarOverlay` and `BossBarQueue` are cleared when the player quits (`GamerBossBarListener`). The
`Gamer` can outlive a quit when the player rejoins before the client unloads. Re-add per-player overlays on
`ClientJoinEvent`, not `AsyncClientLoadEvent`, and reuse one `DisplayObject` per feature (remove, then add) so a
double join still leaves one.

`PlayerHeadProvider.head(...)` always returns a painted head. It shows a bundled question-mark head until the
skin loads, and keeps the old head while a refresh runs. Key any memo on the exact `(scale, top)` you paint.

## Documentation map

| Where | What |
|---|---|
| `CLAUDE.md` (root) | How to work in this repo |
| `<module>/CLAUDE.md` | A module's package map and gotchas |
| `CONTEXT.md`, `<module>/CONTEXT.md` | Domain language and lifecycles |
| `docs/core-item-access.md` | Item capability gating by scope |
| `docs/core-cutscenes.md` | Camera and dialogue cutscenes |
| `docs/core-dialogs.md` | Full-screen custom dialogs: the dialog canvas library |
| `docs/core-gui-screens.md` | GUI screen files: JSON screens, schema, runtime, pack generation |
| `docs/core-sites.md` | Sites, instances, residency, crews, owned sites |
| `docs/core-construction.md` | Structures, jobs, checks, blueprints and structure views |
| `docs/core-mob-ai.md` | Code-driven mobs: AI components, arbitration, navigation and animation |
| `docs/core-settlers.md` | Settlers: rosters, rolling, crews, wages, morale, recruiting and bodies |
| `docs/core-network.md` | The network: roles, NATS, Placement, Sessions, Clans and Ledger services, drains, image and cluster |
| `docs/core-dependency-injection.md` | Dagger components, CoreServices, features, typed config and the Guice bridge |
| `docs/clans-resource-nodes.md` | Resource-node POIs (ores, trees, fishing) authoring |
| `docs/clans-props.md` | Data-driven props authoring |
| `docs/clans-sailing.md` | Voyages, ships and crews |
| `docs/clans-camps.md` | Camps: records, structures, upgrades, settlers |
| `docs/SCENES.md` | Scene and world-content authoring |
| Outline, https://outline.betterpvp.net | Designs, PRDs and plans |
