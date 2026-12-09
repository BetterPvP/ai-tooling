# Dependency injection: Dagger components, features and the Guice bridge

Every plugin builds its objects with Dagger. Core is part-way there: a Dagger component builds most of its services,
and a Guice injector still builds the rest and every class that hasn't moved. The bridge between the two goes once
nothing reads core's types through Guice (see "The end state").

## Components

Each plugin has one Dagger component, built once in `onEnable`.

| Plugin | Component | Depends on |
|---|---|---|
| Core | `CoreComponent` | `GuiceOwnedServices`, while Guice still builds some services |
| Shops, Progression, Champions, Game, Clans | `<Plugin>Component` | `CoreServices` |

`CoreComponent` extends `CoreServices`, so the object core builds is the one every plugin gets from
`core.getServices()`. A plugin's component takes it as a dependency:

```java
@Singleton
@Component(dependencies = CoreServices.class, modules = ShopsModule.class)
public interface ShopsComponent {
    Map<Class<?>, Provider<Feature>> features();

    @Component.Factory
    interface Factory {
        ShopsComponent create(@BindsInstance Shops plugin, CoreServices core);
    }
}
```

A plugin's `onEnable` builds the component and hands its features to `BPvPPlugin.enableFeatures`, which builds a
`CommandLoader` and a `FeatureRegistry` for it. `onDisable` calls `disableFeatures()`, and `reloadCommands()` re-reads
the commands' config:

```java
final CoreServices services = core.getServices();
component = DaggerShopsComponent.factory().create(this, services);
enableFeatures(services, component.features());
```

What other plugins may use from a plugin is its `<Plugin>Services` interface (`ShopsServices`, `ChampionsServices`,
`ProgressionServices`), which its component extends. Dagger won't let one singleton component depend on another, so a
plugin's main class passes the others' services into its own component's factory. Clans takes each as an `Optional`,
since those plugins may not be installed, and `LinkedPluginsModule` `@Provides` the services from them. Only features
`@PluginAdapter` gates on that plugin ask for them.

Nothing outside a plugin's main class reads a component (`getPlugin(X.class).getComponent()`, `x.getComponent().foo()`):
`./gradlew diAllowlist` fails on it. Inject the service instead, or have the code that creates the object pass it in.

## CoreServices: what a plugin can get from core

`CoreServices` lists the core services a plugin component may inject, in alphabetical order. A plugin can only inject
what it names. To offer one more:

- add it to `CoreServices`
- if Dagger builds it, core's component already provides it
- if Guice still builds it, add a `default` method to the lane's `GuiceOwned{Item,World,System}` list as well (see the
  bridge below)

`CoreComponent` extends only `CoreServices`. Its own extra methods are the few services `Core` starts and stops itself,
and `CoreServicesSurfaceTest` fails on any that `Core` doesn't call.

## Features

A feature is one piece of a plugin that is switched on or off as a unit. It implements `Feature`, and its injected
constructor takes everything it registers, so the class reads as a manifest:

- `listeners()`, `commands()` (with their sub-commands wired as constructor parameters of the parent)
- `tickers()` for objects with `@UpdateEvent` methods that aren't listeners
- `reloadables()`, reloaded once on enable and again on each plugin reload
- `content()`: items, smart blocks, leaderboards, tips, achievement categories, achievements and achievement loaders
- `enable()` and `disable()` for anything else

Each plugin's module binds its features into a map:

```java
@Binds @IntoMap @ClassKey(SalvageFeature.class)
Feature salvage(SalvageFeature feature);
```

Core's features are split by lane across `Core{Item,World,System}Features`, which `CoreFeaturesModule` includes.

### Content sets

Skills, items and other content a plugin has many of are bound one per line into a Dagger set, the way features go
into the map. Adding one is a class plus one line:

```java
@Binds @IntoSet Skill agility(Agility skill);                  // RangerSkillsModule
@Binds @IntoSet @CoreItems BaseItem aetherCore(AetherCore item); // ItemsModule
```

- Champions' skills go in the role's `<Role>SkillsModule`, globals in `GlobalSkillsModule` and traits in
  `TraitSkillsModule`. `ChampionsModule` includes them, and `ChampionsSkills` takes the whole `Set<Skill>`.
  `@Deprecated` skills are left out.
- Items (`ItemsModule`, Champions' `ArmorModule`), achievements and their categories and loaders
  (`AchievementsModule`), socketables (`SocketablesModule`), profession nodes (`ProfessionNodesModule`) and tips
  (`ChampionsTipsModule`, `ClanTipsModule`) work the same way.
- A qualifier (`@CoreItems`, `@RoleArmor`) keeps each set apart, so one feature can't add to another's by accident.
- Dagger doesn't promise a set's order. Anything a player sees as a list sorts explicitly.
- Guards: `ItemsModuleTest` and its siblings compare the classes in a package with the module's `@Binds` methods.
  `FeatureChecks.modulesNotInstalled(<Component>)` fails when a module is never included, since its bindings would
  compile but never load.

`FeatureRegistry.enable` does this in order:

1. It builds only the features this server allows: `@RunsOn` (the server role) and `@PluginAdapter` (an optional
   plugin such as ModelEngine or PacketEvents) on the feature class decide.
2. It registers every feature's content before any feature's listeners or `enable()` run, so one feature's
   `enable()` can use another's items.
3. It registers listeners (with Bukkit and the `UpdateEventExecutor`), tickers, commands and reloadables, reloading
   each reloadable once, then calls `enable()` on each feature.

Nothing else registers listeners or updaters. Work that a constructor used to do as a side effect, such as subscribing
to a bus topic, adding a packet listener or registering a scene factory, goes in a `start()`/`stop()` pair on the
service, called from the owning feature's `enable()`/`disable()`. Loading data at startup is a reloadable.

`docs/features-by-role.md` in the repository lists where each plugin feature runs. `./gradlew test -PupdateFeatureDocs`
rewrites it.

Tests guard the wiring:

- `FeatureChecks.unboundHandlers(<package>)` lists listeners and commands no feature registers.
- `featuresPerRole(featuresIn(<Plugin>Module.class))` is compared with a table of which features run on each role.
- In core, `CoreFeatureBindingTest` fails when a class implementing `Feature` isn't bound in any of core's feature modules.

## Typed config

New config is a Lombok `@Value` class per feature with a static `read(ExtendedYamlConfiguration)`. It reads each value
with `getOrSave`, so missing defaults get written to the file. A module provides it:

```java
@Provides @Singleton
static TypedConfig<FishingConfig> fishingConfig(Progression plugin) {
    return TypedConfig.of(plugin, FishingConfig::read);
}
```

`TypedConfig.of(plugin, X::read)` reads `config.yml`; the overload with a file name reads another. A read writes the
file back only when it filled in a missing default. Read numbers with `getOrSaveInt` and `getOrSaveDouble`.

Callers hold the `TypedConfig` and call `get()` each time, so a reload takes effect. The old `@Config` field injection
only works under Guice (`ConfigInjectorModule`), and goes with it.

## The Guice bridge (core only, temporary)

Two directions:

- **Guice to Dagger:** `GuiceOwnedServices` extends `GuiceOwnedItem`, `GuiceOwnedWorld` and `GuiceOwnedSystem`.
  Each holds `default X x() { return guiceInstance(X.class); }` for a service Guice still builds. `GuiceCoreServices`
  implements `guiceInstance` with core's injector, and `CoreComponent` depends on it.
- **Dagger to Guice:** `CoreBridgeModule` installs `Core{Item,World,System}Bridge`, which bind each Dagger-built
  service into Guice with `bind(X.class).toProvider(component::x)`. A class Guice still builds, and every private
  plugin's child injector, then gets the same instance Dagger built.

To move a core service to Dagger:

- give it jakarta `@Singleton` and a package-private `@Inject` constructor
- remove its `GuiceOwned*` entry
- add a provision to the lane's `Core*Provisions` and a bind to the lane's `Core*Bridge`, if Guice code still uses it

`CoreBridgeTest` checks the bridge:

- Every bridged service is `@Singleton`. Otherwise `toProvider` hands Guice a new copy on each lookup. A type built
  fresh per use, such as a menu, goes behind a singleton that hands out new ones (`CraftingTableMenus`).
- Guice gets the component's instance for each moved service.
- No service is both taken from Guice and bridged back into Guice.
- No Guice-built class could build its own copy of a Dagger-built service (next section).

## The duplicate-copy trap

Both containers build any class with an `@Inject` constructor on demand. Nothing fails when two of them build the same
class, so a stateful service can silently exist twice. Each copy has its own caches and listeners, and the bug only
shows in play.

- **Guice building a Dagger service:** a class Guice still builds injects `X`, or calls `getInjector().getInstance(X)`,
  and `X` isn't bridged. Guice's just-in-time binding builds a second `X`. `CoreBridgeTest` scans core's Guice-built
  classes for this. The private plugins' child injectors are the same risk, and the private lane is adding a guard
  test for them.
- **A plugin component building a core service:** a plugin component injects a core class that `CoreServices` doesn't
  list. Dagger doesn't fail, because the class has an `@Inject` constructor: it builds a private copy inside the
  plugin's component. Check that every core type a plugin injects is in `CoreServices`.
- **The scans building a feature's class:** a scan finds a listener, command or item a feature already built. The scans
  skip feature-registered classes for this reason, so a class a feature builds must be returned by that feature, not
  just constructed by it.

## The end state

When the bridge is gone:

- Core builds only `CoreComponent`, and `GuiceOwnedServices`, `GuiceCoreServices`, the bridges, `CoreInjectorModule`,
  `ConfigInjectorModule` and `@Config` are deleted.
- Every listener, command and item comes from a feature, so core's classpath scans and `@BPvPListener` are deleted too.
- The private plugins have Dagger components on `CoreServices` instead of child injectors.

`./gradlew diAllowlist` (CI, from BetterPvP/BetterPvP#2766) enforces the direction. It fails on any
`com.google.inject` or `org.reflections` import, or `getInjector()` call, in a public main source not listed in
`di-allowlist`. The list only shrinks. The proxy's Velocity entry point stays on it for good, since Velocity injects
plugin entry points with Guice.
