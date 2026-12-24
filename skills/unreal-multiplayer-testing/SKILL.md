---
name: unreal-multiplayer-testing
description: Tests Unreal Engine multiplayer games with a dedicated server and multiple clients, covering Play In Editor net modes, launching server and client processes from the command line, network emulation for lag and packet loss, replication debugging with logs and Networking Insights, and automated multi-process tests. Use when a user asks how to test replication, run a dedicated server locally, simulate bad network conditions, reproduce desync or rubber-banding bugs, or automate multiplayer tests in Unreal.
---

# Unreal Multiplayer Testing

Runs a dedicated server and several clients locally, adds realistic network conditions, and finds replication bugs with logs and traces.

## When to use

- Checking that gameplay replicates correctly to every client.
- Reproducing lag-related bugs: rubber-banding, missed hits, late spawns.
- Setting up repeatable multiplayer checks before a playtest or release.

## When not to use

- Load testing many players against a hosted fleet. That needs bots and infrastructure beyond this skill.
- Testing online services (matchmaking, sessions) that depend on a platform backend; those need the platform's test environment.

## Before you start

- Engine version and whether it is a source build. A packaged dedicated server needs a source build and a Server target.
- The map and game mode to test, and how clients join (direct IP or a session system).
- Console command and setting names change between engine versions; confirm against Epic's docs for the user's version.

## Workflow

1. **Quick loop in the editor.** In the Play dropdown, set Number of Players and Net Mode:
   - Play As Listen Server: one window hosts, others join.
   - Play As Client: the editor starts a dedicated server in the background and every window is a client. Prefer this to catch server-only logic.
   Under Advanced Settings, "Run Under One Process" is fast but shares one process; turn it off to get separate processes that behave closer to real builds.
2. **Separate processes from the command line** (development editor build, Windows example):
   ```
   UnrealEditor.exe "C:\Proj\MyGame.uproject" /Game/Maps/Arena -server -log -port=7777
   UnrealEditor.exe "C:\Proj\MyGame.uproject" 127.0.0.1:7777 -game -log -windowed -ResX=1280 -ResY=720
   ```
   Start two or more clients. On older engines the editor binary is `UE4Editor.exe`.
3. **Packaged dedicated server.** Add a server target file next to the game target:
   ```csharp
   public class MyGameServerTarget : TargetRules {
       public MyGameServerTarget(TargetInfo Target) : base(Target) {
           Type = TargetType.Server;
           DefaultBuildSettings = BuildSettingsVersion.Latest;
           ExtraModuleNames.Add("MyGame");
       }
   }
   ```
   Build and package it with the Server configuration, then run the server executable with `-log` and connect packaged clients.
4. **Network emulation.**
   - Editor: Editor Preferences > Level Editor > Play > Multiplayer Options > Enable Network Emulation, with preset profiles or custom values for client and server.
   - Console at runtime (development builds): `NetEmulation.PktLag 150`, `NetEmulation.PktLagVariance 30`, `NetEmulation.PktLoss 3`, `NetEmulation.PktDup 1`, `NetEmulation.PktOrder 1`. Older engines use `Net PktLag=150` style commands.
   - Test at least: clean, typical (around 100 ms, low loss) and bad (high lag, several percent loss).
5. **Watch replication.**
   - `stat net` for bandwidth and packet stats in game.
   - Raise log verbosity: `log LogNet Verbose`, `log LogNetTraffic Verbose` (very noisy).
   - Networking Insights: launch server and client with `-trace=net -NetTrace=1` (plus `-tracehost=127.0.0.1` or a trace file option), open Unreal Insights and inspect properties and RPCs per actor.
   - Visual checks: show each window's role on screen (`HasAuthority()`, `GetLocalRole()`) during debugging.
6. **Automate.**
   - Functional tests in a test map, run with `-ExecCmds="Automation RunTests MyGame.Net; Quit"` plus `-unattended -nullrhi` for headless runs.
   - For true multi-process tests (server plus clients), use the Gauntlet framework through `RunUAT RunUnreal`. Gauntlet setup is version specific; follow Epic's Gauntlet docs.
   - Record what each test checks, the network profile used, and pass or fail.

## Checks / Common mistakes

- Logic that works in a listen server fails on a dedicated server because the host is also a player. Always test Play As Client.
- RPCs: Server RPCs only work from a client-owned actor; Client RPCs only reach the owning client. Missing ownership is a common silent failure.
- Variables changed on a client do not replicate back; only the server's changes replicate.
- Actors spawned only on a client are invisible to others.
- Net relevancy and dormancy can hide actors at distance; test at play-sized distances.
- Default PIE settings may skip seamless travel; test map transitions in separate processes.
- Turn emulation off before profiling raw performance, and note which profile was active in every bug report.

## Output

The exact launch commands or editor settings used, the emulation profiles, a test checklist with results per profile, and for each bug: steps, net role where it fails, logs or Insights captures, and the suspected cause.
