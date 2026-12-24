---
name: unity-animator-timeline
description: Builds and debugs Unity Animator Controllers and Timeline sequences, including states, transitions, parameters, layers and avatar masks, blend trees, animation events, Timeline tracks, PlayableDirector bindings, signals and custom playable tracks. Use when a user asks to set up character animation states, a locomotion blend tree, an Animator Override Controller, a cutscene in Timeline, Signal Emitters and Signal Receivers, or editor scripts that generate Animator Controllers in Unity.
---

# Unity Animator and Timeline

Sets up gameplay animation with the Animator and scripted sequences with Timeline, in code or with exact editor steps.

## When to use

- Character states (idle, locomotion, jump, attack) driven by parameters.
- Blend trees for movement speed and direction.
- Cutscenes and scripted moments: camera, animation, audio and activation on one timeline.
- Firing gameplay code at points in a timeline (signals).

## When not to use

- Simple tweening of UI or properties: a tween or a coroutine is lighter.
- Entity-based (DOTS) animation, which uses different packages.

## Before you start

- Unity version (`ProjectSettings/ProjectVersion.txt`) and Timeline package version (`Packages/manifest.json`, `com.unity.timeline`). APIs below are stable across recent versions; check the Unity Manual for your version if something differs.
- Rig type of the models: Humanoid, Generic or Legacy. Retargeting and IK need Humanoid.
- Which clips exist, and whether root motion is wanted.

## Workflow: Animator

1. **Parameters first.** Define floats (Speed, DirectionX), bools (Grounded) and triggers (Jump, Attack). Cache hashes in code:
   ```csharp
   static readonly int SpeedHash = Animator.StringToHash("Speed");
   static readonly int JumpHash = Animator.StringToHash("Jump");
   animator.SetFloat(SpeedHash, speed, 0.1f, Time.deltaTime); // damped
   animator.SetTrigger(JumpHash);
   ```
2. **States and transitions.** For gameplay transitions, turn off Has Exit Time unless the clip must finish. Set Transition Duration short (around 0.1 to 0.25 s). Use Any State sparingly; it can retrigger itself unless "Can Transition To Self" is off.
3. **Blend trees** for locomotion: 1D on Speed, or 2D Freeform Directional on (DirectionX, DirectionY) for strafing. Place thresholds at the real speeds of each clip so feet do not slide.
4. **Layers and masks.** Put upper-body actions on a second layer with an Avatar Mask, weight 1, blending Override or Additive.
5. **Variants.** Use an Animator Override Controller to swap clips per character while keeping one state machine.
6. **Events.** Animation Events on clips call a public method on a component on the same GameObject. Keep them for footsteps and hit frames.
7. **Generate from code** (editor only, `UnityEditor.Animations`):
   ```csharp
   var ctrl = AnimatorController.CreateAnimatorControllerAtPath("Assets/Anim/Player.controller");
   ctrl.AddParameter("Speed", AnimatorControllerParameterType.Float);
   var sm = ctrl.layers[0].stateMachine;
   var idle = sm.AddState("Idle"); idle.motion = idleClip;
   var run = sm.AddState("Run"); run.motion = runClip;
   var t = idle.AddTransition(run);
   t.hasExitTime = false; t.duration = 0.15f;
   t.AddCondition(AnimatorConditionMode.Greater, 0.1f, "Speed");
   ```
   For a blend tree, `ctrl.CreateBlendTreeInController("Locomotion", out BlendTree tree)` then `tree.AddChild(clip, threshold)`.

## Workflow: Timeline

1. Add a PlayableDirector to a scene object and create a Timeline asset. Set Wrap Mode (Hold, Loop or None) and whether Play On Awake is on.
2. Add tracks: Animation, Activation, Audio, Control (for nested timelines or particle systems), Signal, and Cinemachine tracks if Cinemachine is installed.
3. **Bindings** are stored on the director, not the asset. When reusing a Timeline asset across scenes or spawned objects, bind in code:
   ```csharp
   foreach (var output in director.playableAsset.outputs)
       if (output.streamName == "Hero") director.SetGenericBinding(output.sourceObject, heroAnimator);
   director.Play();
   ```
4. **Signals:** create a Signal Asset, place a Signal Emitter on a Signal track (or a marker on another track), and add a Signal Receiver to the bound object with a reaction (UnityEvent) for that signal.
5. **Hand-off back to gameplay:** listen for `director.stopped` and restore control. With Wrap Mode Hold, the director does not stop on its own; end it from a signal or call `Stop()`.
6. **Custom tracks** when built-in tracks are not enough: a `PlayableAsset` clip with a `PlayableBehaviour`, and a `TrackAsset` marked `[TrackClipType(typeof(MyClip))]` and `[TrackBindingType(typeof(MyComponent))]`. Read the Timeline package docs for the mixer pattern.

## Checks / Common mistakes

- Triggers stay set until consumed; reset with `ResetTrigger` if a state can ignore them.
- Animation tracks override the Animator Controller while the timeline plays. After it ends, the character may snap; blend out or use Hold.
- Root motion: "Apply Root Motion" on the Animator and track offsets in Timeline both affect final position. Test placement in the scene, not just preview.
- String parameter names typo silently; use hashes and a constants class.
- Write Defaults setting should be consistent across states in a controller to avoid odd values.
- Test with the Animator window open in Play Mode to watch transitions live.

## Output

The controller or timeline setup (as editor steps or an editor script), runtime code that drives parameters or bindings, and a short test list: each transition and signal and what should happen.
