---
name: unity-dots
description: Writes and reviews Unity DOTS code with the Entities package, including IComponentData components, bakers and subscenes, ISystem systems, SystemAPI queries, IJobEntity jobs, entity command buffers, Burst compilation and the C# Job System with native collections. Use when a user asks for ECS code in Unity, wants to convert MonoBehaviours to entities, needs to move hot loops into Burst jobs, or hits errors about structural changes, job safety, managed types in Burst, or leaked NativeArrays.
---

# Unity DOTS

Writes data-oriented Unity code with Entities, Burst and jobs that compiles, runs in parallel and stays safe.

## When to use

- Thousands of similar objects (units, projectiles, crowds) where per-object MonoBehaviours are too slow.
- CPU-heavy math that can run in Burst jobs, even without Entities.

## When not to use

- Small games or UI work where GameObjects are fast enough. DOTS adds complexity.
- Features that only exist for GameObjects in the user's Unity version. Check before converting.

## Before you start

- Read `Packages/manifest.json` for versions of `com.unity.entities`, `com.unity.burst`, `com.unity.collections`, `com.unity.mathematics` and `com.unity.entities.graphics`. The examples here follow Entities 1.x. Older 0.x APIs (`SystemBase` with `Entities.ForEach`, conversion workflow) differ; check the Entities manual for the installed version.
- Ask what should be entities and what stays GameObjects (cameras, UI, audio often stay).

## Workflow

1. **Components are plain data.**
   ```csharp
   using Unity.Entities; using Unity.Mathematics;
   public struct Speed : IComponentData { public float Value; }
   public struct Target : IComponentData { public float3 Position; }
   ```
   Use `IBufferElementData` for lists, `IEnableableComponent` to toggle state without structural changes, and tag components (empty structs) for filtering.
2. **Bake from authoring.** Put authoring GameObjects in a SubScene.
   ```csharp
   public class SpeedAuthoring : MonoBehaviour { public float speed = 5; }
   public class SpeedBaker : Baker<SpeedAuthoring> {
       public override void Bake(SpeedAuthoring a) {
           var e = GetEntity(TransformUsageFlags.Dynamic);
           AddComponent(e, new Speed { Value = a.speed });
       }
   }
   ```
3. **Systems as Burst-compiled ISystem.**
   ```csharp
   using Unity.Burst; using Unity.Transforms;
   [BurstCompile]
   public partial struct MoveSystem : ISystem {
       [BurstCompile]
       public void OnUpdate(ref SystemState state) {
           float dt = SystemAPI.Time.DeltaTime;
           foreach (var (xf, speed) in SystemAPI.Query<RefRW<LocalTransform>, RefRO<Speed>>())
               xf.ValueRW.Position += math.forward(xf.ValueRO.Rotation) * speed.ValueRO.Value * dt;
       }
   }
   ```
   Use `state.RequireForUpdate<T>()` in `OnCreate` so the system idles until data exists.
4. **Parallelize with IJobEntity** when the work is heavy:
   ```csharp
   [BurstCompile]
   partial struct MoveJob : IJobEntity {
       public float Dt;
       void Execute(ref LocalTransform xf, in Speed s) =>
           xf.Position += math.forward(xf.Rotation) * s.Value * Dt;
   }
   // in OnUpdate:
   new MoveJob { Dt = SystemAPI.Time.DeltaTime }.ScheduleParallel();
   ```
5. **Structural changes** (create, destroy, add or remove components) go through an entity command buffer, never inside a query loop or job directly:
   ```csharp
   var ecb = SystemAPI.GetSingleton<EndSimulationEntityCommandBufferSystem.Singleton>()
       .CreateCommandBuffer(state.WorldUnmanaged);
   ```
   In parallel jobs use `ecb.AsParallelWriter()` with a `[ChunkIndexInQuery] int sortKey` parameter in `Execute`.
6. **Order systems** with `[UpdateInGroup(typeof(SimulationSystemGroup))]` and `[UpdateBefore]` or `[UpdateAfter]`.
7. **Jobs without Entities:** `IJob`, `IJobParallelFor` with `NativeArray<T>`. Pick the allocator by lifetime: `Allocator.Temp` within a frame, `TempJob` for short jobs, `Persistent` for long-lived data, and dispose every non-Temp allocation.
8. **Profile.** Use the Profiler timeline, the Entities windows (Systems, Entities Hierarchy, Components), and the Burst Inspector to confirm code is compiled by Burst.

## Checks / Common mistakes

- Burst code cannot touch managed types: no classes, strings, `List<T>` or most `UnityEngine` APIs. Use `Unity.Collections` types and `FixedString`.
- Use `Unity.Mathematics` (`float3`, `math.*`), not `Vector3` and `Mathf`, in hot code.
- Mark read-only access as `RefRO` or `in`; needless write access blocks parallel scheduling.
- Job safety errors usually mean two jobs write the same data or a job reads data the main thread changes. Fix dependencies, do not disable safety checks.
- Leaked native memory warnings mean a missing `Dispose`. Enable full stack traces for leak detection in the Jobs menu to find it.
- Systems and jobs must be `partial` so source generators can extend them.
- Entities in a SubScene need the SubScene open or closed correctly; a closed SubScene streams baked data at runtime.

## Output

Component, authoring, baker and system code, where each file goes, required packages, and a note on how the user can verify it (expected entity counts in the Entities Hierarchy, profiler timing before and after).
