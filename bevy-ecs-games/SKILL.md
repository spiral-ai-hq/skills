---
name: bevy-ecs-games
description: Builds and reviews Bevy games with correct ECS patterns for the exact Bevy version in the project - narrow-query systems, components and resources instead of statics, explicit system ordering and FixedUpdate, events or observers between systems, AssetServer handles and States, and headless tests with MinimalPlugins. Use when the user asks to "make a game in Bevy", "add a system/component", "fix system ordering in Bevy", "upgrade Bevy" or "review my Bevy code".
---

# Bevy ECS games

Use this for game code built on the Bevy engine.

## 1. Pin the Bevy version first

Read `bevy = "0.x"` in `Cargo.toml` (and `Cargo.lock`). Bevy breaks APIs every minor release; never mix patterns from two versions. Check the official migration guides (bevyengine.org/learn/migration-guides) for the version in use. Examples of version-sensitive APIs:

| Topic | Older | Newer |
|---|---|---|
| Spawning visuals | bundles (`SpriteBundle`, `Camera2dBundle`) | required components (`Sprite`, `Camera2d`) from 0.15 |
| Single-entity query | `query.single()` panics | `query.single()` returns `Result` from 0.16; `Single<D, F>` system param from 0.15 |
| Observers | not available | `app.add_observer`, `Trigger<E>` from 0.14/0.15 |
| Events | `EventReader`/`EventWriter` | still current in 0.16; check later versions' guide for renames |
| States | `add_state` | `init_state` from 0.13 |

If unsure whether an API exists in the pinned version, check docs.rs/bevy/<version> rather than guessing. When the user wants to upgrade, do it one minor version at a time following each migration guide.

## 2. ECS rules

1. **Data in components, global state in resources.** No `static mut`, `lazy_static` or `OnceLock` singletons for game state. `#[derive(Component)]` for per-entity data, `#[derive(Resource)]` for global (score, settings, RNG seed).
2. **Systems with narrow queries**: query only the components needed, with filters: `Query<&mut Transform, (With<Player>, Without<Enemy>)>`. Use `Changed<T>` / `Added<T>` to skip unchanged entities. Avoid one giant system that does everything.
3. **Conflicting queries**: two queries touching `&mut T` on possibly overlapping entities must be disjoint (`Without<>`) or use a `ParamSet`; Bevy panics at startup otherwise.
4. **Ordering**: when order matters, make it explicit:
   ```rust
   #[derive(SystemSet, Debug, Clone, PartialEq, Eq, Hash)]
   enum GameSet { Input, Movement, Collision }
   app.configure_sets(FixedUpdate, (GameSet::Input, GameSet::Movement, GameSet::Collision).chain())
      .add_systems(FixedUpdate, (read_input.in_set(GameSet::Input), apply_velocity.in_set(GameSet::Movement)));
   ```
   Or `(a, b, c).chain()`, `.before(x)`, `.after(x)`. Never rely on registration order.
5. **Fixed timestep for gameplay and physics**: put physics, movement and gameplay ticks in `FixedUpdate` (use `Res<Time>`, which there is fixed time); input reading and rendering-related systems in `Update`. Set the rate with `Time::<Fixed>::from_hz(60.0)`.
6. **Cross-system messages**: events (`EventWriter<Damage>` / `EventReader<Damage>`, registered with `add_event::<Damage>()`) or observers for entity-targeted reactions. Avoid shared mutable resources as a message bus.
7. **Commands** are deferred: spawned entities and inserted components are not visible until the next sync point. Despawn hierarchies with the version's recursive despawn API.
8. **Assets**: load via `asset_server.load("sprites/player.png")` returning a `Handle<T>`; keep handles in a resource during loading; drive loading screens with `States` (`OnEnter(GameState::Loading)`, `run_if(in_state(GameState::Playing))`) and check `AssetServer::is_loaded_with_dependencies`.
9. **Plugins**: group related systems in a `Plugin` per feature (`PlayerPlugin`, `CombatPlugin`).

## 3. Performance basics

- Build dependencies optimized in dev for playable frame rates:
  ```toml
  [profile.dev.package."*"]
  opt-level = 3
  ```
- Enable `dynamic_linking` feature for faster dev iteration on supported platforms (not for release builds).
- Avoid per-frame allocations in hot systems; use `Local<T>` for scratch buffers.

## 4. Tests (headless)

```rust
#[test]
fn velocity_moves_player() {
    let mut app = App::new();
    app.add_plugins(MinimalPlugins)
       .add_systems(Update, apply_velocity);
    let e = app.world_mut().spawn((Transform::default(), Velocity(Vec3::X))).id();
    app.update();
    let t = app.world().get::<Transform>(e).unwrap();
    assert!(t.translation.x > 0.0);
}
```

(`world_mut()` / `world()` are the accessors in 0.13+; older versions use `app.world` field.) Assert on world state after `app.update()`; for time-based systems insert a controlled `Time` or advance it manually. Run with `cargo test`. Also run `cargo clippy --all-targets -- -D warnings`.

## Review checklist

| Check | Bad sign |
|---|---|
| Version | APIs from another Bevy release |
| State | `static mut`, global singletons |
| Queries | `Query<&mut Transform>` with no filter in many systems |
| Order | gameplay depends on implicit order |
| Timestep | physics in `Update` with frame-dependent delta |
| Messaging | systems polling a shared `Resource<Vec<..>>` as a queue |

## Output

```
Bevy <version>
| System | Schedule | Set / order | Query | Notes |
|---|---|---|---|---|
Findings: <file:line — problem — fix (migration guide link if version-related)>
cargo test: <result>; clippy: <result>
```
